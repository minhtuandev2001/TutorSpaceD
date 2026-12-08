# Bài 08 – Buổi học đơn lẻ

**Mục tiêu:** Gia sư tạo được một buổi học cho đúng lớp của mình (ngày, giờ, chủ đề). Buổi lưu giờ UTC. Buổi chồng giờ bị chặn. `GET /api/sessions` trả lịch đúng vai trò và đúng khoảng đang xem. Trạng thái tự chuyển `upcoming` → `live` → `done`.

```
Trình duyệt (datetime-local, giờ máy)
        │  toISOString()  →  "2026-11-24T12:00:00.000Z"
        ▼
POST /api/sessions  ──rewrite──►  SessionsController
                                      │
                                      ▼
                               SessionsService
                          (chủ lớp, giờ, chồng giờ)
                                      │
                                      ▼
                               SessionRepository
                                      │
                                      ▼
                               bảng sessions (timestamptz)
```

Làm bài này khi đã có lớp và `class_students` (bài 05), Redis từ Docker (bài 02), guard và format `{ data }` / `{ error }` (bài 04).

---

## Phần 1 – Lý thuyết

### 1.1. Buổi học là một dòng, không phải một phép tính

Lịch gia sư có hai thứ dễ trộn:

| Thứ | Sống ở đâu | Ví dụ |
| --- | --- | --- |
| Luật lặp | Bảng `recurring_rules` (bài 09) | "T3 và T5, 19:00, 90 phút" |
| Buổi thật | Bảng `sessions` (bài này) | Tối 24/11, 19:00–20:30, chủ đề "Hàm số" |

Bài này chỉ làm buổi tạo tay. Cột `rule_id` để trống. Bài 09 sẽ điền cột đó khi một luật sinh ra nhiều dòng. Query lịch không cần biết buổi sinh từ đâu: nó đọc `sessions`.

> Một buổi là một dòng có giờ bắt đầu, giờ kết thúc và trạng thái. Màn hình chỉ việc đọc dòng đó.

### 1.2. Lưu UTC, hiển thị theo múi giờ người xem

Postgres `timestamptz` giữ một mốc thời gian tuyệt đối. `19:00` không phải mốc tuyệt đối: đó là 19:00 ở một múi giờ. Giờ Việt Nam (ICT) đi trước UTC 7 tiếng, nên 19:00 ngày 24/11 tại Việt Nam là `2026-11-24T12:00:00.000Z`.

Input `datetime-local` của trình duyệt trả chuỗi **không** kèm múi giờ, ví dụ `2026-11-24T19:00`. `new Date(chuỗi-đó)` hiểu theo múi giờ của máy người dùng, rồi `toISOString()` ra UTC. Server lưu nguyên chuỗi UTC, không cộng thêm 7 tiếng lần nữa.

### 1.3. Bốn trạng thái

| `status` | Nghĩa | Ai đổi |
| --- | --- | --- |
| `upcoming` | Chưa tới giờ | Mặc định lúc tạo |
| `live` | Đang trong khoảng bắt đầu–kết thúc | Job mỗi phút |
| `done` | Đã qua giờ kết thúc | Job mỗi phút |
| `rested` | Nghỉ buổi này | Gia sư, kèm ghi chú (siết bắt buộc ở bài 09) |

`live` tồn tại trong database để banner "Đang diễn ra" (bài 17), báo cáo chuyên cần và lịch dùng cùng một sự thật. Nếu mỗi màn tự tính "đang diễn ra" theo đồng hồ của nó, các màn sẽ lệch nhau.

### 1.4. Hai khoảng thời gian chồng nhau

Buổi `[startsAt, endsAt]` đụng khoảng đang xem `[from, to]` khi buổi bắt đầu trước lúc khung kết thúc **và** buổi kết thúc sau lúc khung bắt đầu:

```
startsAt < to  AND  endsAt > from
```

`BETWEEN` trên mỗi `startsAt` chỉ hỏi "buổi có **bắt đầu** trong khung không". Buổi 18:30–20:00 vẫn đang diễn ra lúc 19:00–19:30, nhưng `startsAt` nằm ngoài khung nên `BETWEEN` bỏ sót.

Cùng điều kiện đó dùng để chặn hai buổi của **một lớp** đè lên nhau. Buổi `rested` không chiếm phòng, nên không tính vào chồng giờ.

### 1.5. Job nền đổi trạng thái

Mỗi phút, một worker đọc Redis và chạy hai lệnh cập nhật: `upcoming` mà đã tới `startsAt` thành `live`; `live` mà đã qua `endsAt` thành `done`.

BullMQ giữ lịch chạy trong Redis. Nest chỉ là nơi đăng ký hàng đợi và viết hàm xử lý. Bài 15 dùng lại cùng Redis để gửi email; bài này cài thư viện và chạy job trạng thái trước.

`@nestjs/schedule` (`@Cron` trong process) cũng chạy được một phút một lần. Nó lệch khi bạn bật hai process API: cả hai cùng đếm. Job BullMQ chỉ một worker nhận một tick. Dự án đã chọn Redis từ bài 02 cho đường này.

### 1.6. Ba tầng, QueryBuilder chỉ ở repository

```
SessionsController  →  SessionsService  →  SessionRepository
     HTTP, DTO            luật nghiệp vụ         QueryBuilder
```

Controller không viết SQL. Service không gọi `createQueryBuilder`. Mọi câu lịch, chồng giờ và cập nhật trạng thái nằm trong `SessionRepository`.

---

## Phần 2 – Thực hành

### Bước 1: Entity `sessions` và module

**Mục đích:** Có bảng buổi trong code, Nest inject được repository, CLI migration nhìn thấy entity.

Tạo `api/src/modules/sessions/entities/session.entity.ts`:

```typescript
import {
  Column,
  CreateDateColumn,
  Entity,
  Index,
  JoinColumn,
  ManyToOne,
  PrimaryGeneratedColumn,
} from 'typeorm';
import { ClassEntity } from '../../classes/entities/class.entity.js';

export type SessionStatus = 'upcoming' | 'live' | 'done' | 'rested';

@Entity({ name: 'sessions' })
@Index(['classId', 'startsAt'])
export class SessionEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'class_id' })
  classId: number;

  @ManyToOne(() => ClassEntity, { nullable: false, onDelete: 'CASCADE' })
  @JoinColumn({ name: 'class_id' })
  class: ClassEntity;

  @Column({ type: 'timestamptz' })
  startsAt: Date;

  @Column({ type: 'timestamptz' })
  endsAt: Date;

  @Column({ type: 'varchar', length: 200, nullable: true })
  topic: string | null;

  @Column({
    type: 'enum',
    enum: ['upcoming', 'live', 'done', 'rested'],
    enumName: 'session_status',
    default: 'upcoming',
  })
  status: SessionStatus;

  @Column({ type: 'text', nullable: true })
  note: string | null;

  @Column({ name: 'rule_id', type: 'integer', nullable: true })
  ruleId: number | null;

  @CreateDateColumn({ name: 'created_at', type: 'timestamptz' })
  createdAt: Date;
}
```

Giải thích từng dòng:

- `import {` — mở danh sách decorator TypeORM mà file này dùng. Import cả cụm để entity không phụ thuộc đường dẫn lẻ của từng decorator.
- `Column,` — đánh dấu một thuộc tính là cột thường.
- `CreateDateColumn,` — cột thời điểm tạo, TypeORM tự ghi lúc `save` lần đầu.
- `Entity,` — đánh dấu class là một bảng.
- `Index,` — tạo index phụ để câu lịch theo lớp và giờ không phải quét cả bảng.
- `JoinColumn,` — chỉ cột khóa ngoại nằm ở bảng này, vì quan hệ nhiều-buổi-một-lớp.
- `ManyToOne,` — nhiều buổi thuộc một lớp.
- `PrimaryGeneratedColumn,` — khóa chính số, Postgres tự tăng.
- `} from 'typeorm';` — đóng import. Gói npm không thêm đuôi `.js`.
- `import { ClassEntity } from '../../classes/entities/class.entity.js';` — lớp đã có từ bài 05. Đuôi `.js` vì `api` là ESM: Node nạp file biên dịch, không nạp `.ts`.
- `export type SessionStatus = 'upcoming' | 'live' | 'done' | 'rested';` — tên riêng cho bốn trạng thái, để DTO và service dùng cùng một union, không gõ lại chuỗi rải rác.
- `@Entity({ name: 'sessions' })` — bảng tên `sessions`, số nhiều, snake_case, đúng quy ước dự án.
- `@Index(['classId', 'startsAt'])` — index trên cặp lớp + giờ bắt đầu. Lịch lớp và kiểm tra chồng giờ đều lọc theo hai cột này.
- `export class SessionEntity {` — một dòng buổi trong TypeScript.
- `@PrimaryGeneratedColumn()` — cột `id` integer, identity của Postgres.
- `id: number;` — khóa chính trên object.
- `@Column({ name: 'class_id' })` — cột thật tên `class_id`. Không ghi `name` thì TypeORM tạo cột `classId`, lệch quy ước snake_case.
- `classId: number;` — id lớp, đọc được mà không cần join khi chỉ muốn biết buổi thuộc lớp nào.
- `@ManyToOne(() => ClassEntity, { nullable: false, onDelete: 'CASCADE' })` — buổi không tồn tại nếu không có lớp. Xóa lớp thì Postgres xóa buổi của lớp đó. Hàm mũi tên trì hoãn tham chiếu, tránh vòng import lúc class chưa khởi tạo xong.
- `@JoinColumn({ name: 'class_id' })` — khóa ngoại dùng đúng cột `class_id` đã khai ở trên, không sinh thêm cột thứ hai.
- `class: ClassEntity;` — quan hệ để query `innerJoinAndSelect` lấy tên và màu lớp cho lịch.
- `@Column({ type: 'timestamptz' })` — timestamp có múi giờ. Postgres đổi mọi giá trị về UTC lúc lưu.
- `startsAt: Date;` — giờ bắt đầu tuyệt đối.
- `@Column({ type: 'timestamptz' })` — cùng kiểu cho giờ kết thúc, lưu riêng chứ không lưu "số phút".
- `endsAt: Date;` — giờ kết thúc. Dời giờ mà giữ nguyên thời lượng, hoặc đổi thời lượng mà giữ giờ bắt đầu, đều sửa được từng cột.
- `@Column({ type: 'varchar', length: 200, nullable: true })` — chủ đề tối đa 200 ký tự, buổi không có chủ đề vẫn hợp lệ.
- `topic: string | null;` — `null` nghĩa là chưa đặt chủ đề. Optional `?` dễ bị lẫn với "quên gán"; cột nullable trong DB thì kiểu nên có `null`.
- `@Column({` — mở options của cột trạng thái.
- `type: 'enum',` — Postgres enum, không phải chuỗi tự do. Giá trị lạ không vào được bảng.
- `enum: ['upcoming', 'live', 'done', 'rested'],` — bốn giá trị đúng mục 1.3.
- `enumName: 'session_status',` — tên kiểu enum cố định. Để TypeORM tự đặt tên, lần generate sau dễ tạo kiểu trùng.
- `default: 'upcoming',` — buổi mới chưa diễn ra.
- `})` — đóng options cột.
- `status: SessionStatus;` — thuộc tính dùng union đã export.
- `@Column({ type: 'text', nullable: true })` — ghi chú nghỉ hoặc dời, độ dài không chốt 200 vì lý do phụ huynh đôi khi dài.
- `note: string | null;` — trống khi buổi bình thường.
- `@Column({ name: 'rule_id', type: 'integer', nullable: true })` — số nguyên, được null. Bài 09 mới có bảng luật, nên bài này chưa gắn khóa ngoại: gắn bây giờ thì migration đòi bảng chưa tồn tại.
- `ruleId: number | null;` — `null` là buổi tạo tay. Có số là buổi sinh từ chuỗi, bài 09 điền.
- `@CreateDateColumn({ name: 'created_at', type: 'timestamptz' })` — cột `created_at`. Ghi rõ `timestamptz` để không rơi về `timestamp` không múi giờ.
- `createdAt: Date;` — lúc dòng được insert.
- `}` — đóng class.

Tạo `api/src/modules/sessions/sessions.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { SessionEntity } from './entities/session.entity.js';

@Module({
  imports: [TypeOrmModule.forFeature([SessionEntity])],
  exports: [TypeOrmModule],
})
export class SessionsModule {}
```

Giải thích từng dòng:

- `import { Module } from '@nestjs/common';` — decorator khai báo module Nest.
- `import { TypeOrmModule } from '@nestjs/typeorm';` — `forFeature` đăng ký repository của entity cho module này.
- `import { SessionEntity } from './entities/session.entity.js';` — entity vừa viết, đuôi `.js`.
- `@Module({` — bắt đầu metadata module.
- `imports: [TypeOrmModule.forFeature([SessionEntity])],` — trong module này mới inject được `Repository<SessionEntity>`. `autoLoadEntities` chỉ nạp entity đã `forFeature`.
- `exports: [TypeOrmModule],` — module sau (bài 09, 12) dùng lại repository buổi nếu cần, không đăng ký entity lần thứ hai.
- `})` — đóng decorator. Controller và service thêm ở các bước sau, khi file đó đã có.
- `export class SessionsModule {}` — class để `AppModule` import.

Trong `api/src/app.module.ts`, thêm import và đưa `SessionsModule` vào mảng `imports` (cạnh `ClassesModule`). Trong `api/src/database/data-source.ts`, thêm `SessionEntity` vào mảng `entities` cạnh entity các bài trước. Quên một trong hai chỗ thì hoặc Nest không có bảng, hoặc `migration:generate` không thấy cột mới.

**Kết quả mong đợi:** `npm run build` trong `api/` xong, chưa có bảng `sessions` trên Postgres vì chưa migration. Lỗi thường gặp là import thiếu `.js`, Node báo `ERR_MODULE_NOT_FOUND`.

**Ý nghĩa:** Entity là hợp đồng cột. Module và `data-source.ts` là hai cửa vào cùng hợp đồng đó: cửa Nest và cửa CLI.

```bash
git add api/src/modules/sessions api/src/app.module.ts api/src/database/data-source.ts
git commit -m "bai-08 buoc-1: entity sessions"
```

### Bước 2: Migration

**Mục đích:** Postgres có bảng `sessions` đúng cột, không bật `synchronize`.

Trong `api/`:

```bash
npx typeorm migration:generate -d src/database/data-source.ts src/database/migrations/CreateSessions
npx typeorm migration:run -d src/database/data-source.ts
```

Giải thích từng tham số:

- `npx` — chạy CLI trong `node_modules` mà không cần cài global.
- `typeorm` — bộ lệnh của TypeORM.
- `migration:generate` — so entity với database hiện tại, viết file migration cho phần chưa có. Không viết tay nếu generate ra đúng, để entity và SQL không kể hai câu chuyện.
- `-d` — chỉ file DataSource cho CLI.
- `src/database/data-source.ts` — cửa CLI đã có từ bài 02, đã thêm `SessionEntity` ở bước 1.
- `src/database/migrations/CreateSessions` — đường dẫn file sẽ sinh. Phần tên bạn chọn; TypeORM thêm timestamp phía trước.
- `npx` — lần chạy thứ hai.
- `typeorm` — cùng CLI.
- `migration:run` — áp các migration chưa chạy.
- `-d` — lại chỉ data-source, cùng URL database với server.
- `src/database/data-source.ts` — cùng file, nên cùng danh sách entity.

Mở file migration vừa sinh. Cần thấy bảng `sessions`, kiểu `session_status`, cột `starts_at` và `ends_at` là `timestamptz`, cột `rule_id` nullable, index theo `class_id` và `starts_at`, khóa ngoại `class_id` trỏ `classes`. Nếu generate ra cột `classId` thì entity thiếu `name: 'class_id'` — sửa entity, `migration:revert`, generate lại trên database dev còn trống lịch sử buổi.

**Kết quả mong đợi:** Lệnh run in `CreateSessions... has been executed successfully`. Trong `psql` hoặc một client Postgres, `\d sessions` hiện các cột trên. Chạy lại `migration:run` không làm gì thêm.

**Ý nghĩa:** Schema đổi bằng file có thể review. `synchronize: true` sửa bảng lúc boot và dễ mất dữ liệu; dự án đã khóa cửa đó từ bài 02.

```bash
git add api/src/database/migrations
git commit -m "bai-08 buoc-2: migration sessions"
```

### Bước 3: DTO

**Mục đích:** `ValidationPipe` loại body lạ và sai kiểu trước khi service chạy. Giờ vẫn là chuỗi ISO ở biên HTTP; service mới đổi thành `Date`.

Tạo `api/src/modules/sessions/dto/create-session.dto.ts`:

```typescript
import { IsInt, IsISO8601, IsOptional, IsString, MaxLength, Min } from 'class-validator';

export class CreateSessionDto {
  @IsInt()
  @Min(1)
  classId: number;

  @IsISO8601()
  startsAt: string;

  @IsISO8601()
  endsAt: string;

  @IsOptional()
  @IsString()
  @MaxLength(200)
  topic?: string;
}
```

Giải thích từng dòng:

- `import { IsInt, IsISO8601, IsOptional, IsString, MaxLength, Min } from 'class-validator';` — các decorator pipe toàn cục đã dùng từ bài 04. API không dùng zod; zod chỉ ở form trình duyệt.
- `export class CreateSessionDto {` — kiểu body của `POST /api/sessions`.
- `@IsInt()` — `classId` phải là số nguyên. Chuỗi `"3"` được `transform: true` của pipe đổi thành số nếu bật transform; số thập phân vẫn bị loại.
- `@Min(1)` — id lớp bắt đầu từ 1. Số 0 hoặc âm không phải khóa của bảng `classes`.
- `classId: number;` — lớp nhận buổi.
- `@IsISO8601()` — chuỗi có dạng thời điểm, ví dụ `2026-11-24T12:00:00.000Z`. `datetime-local` trần (`2026-11-24T19:00`) không qua cổng này: client phải gửi ISO có múi giờ hoặc hậu tố `Z`.
- `startsAt: string;` — giờ bắt đầu còn là chữ. So sánh `string <= string` trên ISO cùng dạng thì đúng thứ tự, nhưng service vẫn parse `Date` để tính thời lượng theo mili-giây.
- `@IsISO8601()` — cùng luật cho giờ kết thúc.
- `endsAt: string;` — giờ kết thúc dạng chữ.
- `@IsOptional()` — thiếu `topic` hoặc `topic: undefined` thì bỏ qua các decorator phía dưới. `null` không phải optional; client đừng gửi `null` nếu không có chủ đề, hãy bỏ field.
- `@IsString()` — khi có mặt, phải là chuỗi.
- `@MaxLength(200)` — khớp `varchar(200)` của cột, lỗi 400 rõ trước khi Postgres từ chối.
- `topic?: string;` — chủ đề không bắt buộc.
- `}` — đóng DTO.

Tạo `api/src/modules/sessions/dto/update-session.dto.ts`:

```typescript
import { IsISO8601, IsOptional, IsString, MaxLength } from 'class-validator';

export class UpdateSessionDto {
  @IsOptional()
  @IsISO8601()
  startsAt?: string;

  @IsOptional()
  @IsISO8601()
  endsAt?: string;

  @IsOptional()
  @IsString()
  @MaxLength(200)
  topic?: string;

  @IsOptional()
  @IsString()
  @MaxLength(2000)
  note?: string;
}
```

Giải thích từng dòng:

- `import { IsISO8601, IsOptional, IsString, MaxLength } from 'class-validator';` — sửa buổi không nhận `classId`. Đổi lớp của một buổi là xóa rồi tạo, không phải PATCH, để khỏi mang lịch sang lớp khác bằng một field.
- `export class UpdateSessionDto {` — body của `PATCH /api/sessions/:id`.
- `@IsOptional()` — được phép không đổi giờ bắt đầu.
- `@IsISO8601()` — nếu gửi thì phải là ISO.
- `startsAt?: string;` — giờ bắt đầu mới.
- `@IsOptional()` — được phép giữ giờ kết thúc cũ.
- `@IsISO8601()` — cùng chuẩn ISO.
- `endsAt?: string;` — giờ kết thúc mới.
- `@IsOptional()` — không bắt buộc đổi chủ đề.
- `@IsString()` — chủ đề mới là chuỗi.
- `@MaxLength(200)` — cùng trần với lúc tạo.
- `topic?: string;` — chủ đề mới.
- `@IsOptional()` — ghi chú có thể bỏ trống trong lần sửa giờ.
- `@IsString()` — ghi chú là chữ.
- `@MaxLength(2000)` — trần riêng cho ghi chú, rộng hơn chủ đề.
- `note?: string;` — nội dung ghi chú.
- `}` — đóng DTO.

Tạo `api/src/modules/sessions/dto/schedule-query.dto.ts`:

```typescript
import { Type } from 'class-transformer';
import { IsISO8601, IsInt, IsOptional, Min } from 'class-validator';

export class ScheduleQueryDto {
  @IsISO8601()
  from: string;

  @IsISO8601()
  to: string;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  classId?: number;
}
```

Giải thích từng dòng:

- `import { Type } from 'class-transformer';` — query string luôn là chữ. `Type` bảo pipe đổi `classId` thành số trước `@IsInt`.
- `import { IsISO8601, IsInt, IsOptional, Min } from 'class-validator';` — luật cho ba query.
- `export class ScheduleQueryDto {` — query của `GET /api/sessions`.
- `@IsISO8601()` — `from` bắt buộc. Thiếu khung thời gian thì một gia sư nhiều năm học sẽ kéo cả bảng về.
- `from: string;` — đầu khoảng đang xem.
- `@IsISO8601()` — `to` bắt buộc.
- `to: string;` — cuối khoảng đang xem.
- `@IsOptional()` — lịch tổng không lọc một lớp. Tab lịch của một lớp (bài 10) sẽ gửi thêm `classId`.
- `@Type(() => Number)` — `"5"` thành `5`. Không có dòng này, `@IsInt` fail vì query là string.
- `@IsInt()` — sau khi đổi kiểu, phải là số nguyên.
- `@Min(1)` — id lớp hợp lệ.
- `classId?: number;` — lọc thêm theo một lớp, vẫn chịu luật vai trò ở service.
- `}` — đóng DTO.

**Kết quả mong đợi:** Chưa gọi được API vì chưa có controller. Đọc lại DTO: body thừa field `teacherId` sẽ 400 khi có route, vì `forbidNonWhitelisted` đã bật từ bài 04. Người gọi không được tự khai "tôi là chủ lớp".

**Ý nghĩa:** DTO chặn kiểu và field lạ. "Giờ kết thúc sau giờ bắt đầu", "không quá 6 giờ", "không chồng buổi khác" cần hai mốc đã parse và cần đọc bảng — việc đó của service, không nhét vào decorator.

```bash
git add api/src/modules/sessions/dto
git commit -m "bai-08 buoc-3: dto tao sua va xem lich"
```

### Bước 4: Repository, nơi viết câu lịch

**Mục đích:** Một chỗ duy nhất biết buổi nào chồng buổi nào, và lịch của tutor khác lịch của student thế nào.

Tạo `api/src/modules/sessions/session.repository.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { SessionEntity, type SessionStatus } from './entities/session.entity.js';

@Injectable()
export class SessionRepository {
  constructor(
    @InjectRepository(SessionEntity)
    private readonly repo: Repository<SessionEntity>,
  ) {}

  findOneById(id: number) {
    return this.repo.findOne({ where: { id }, relations: { class: true } });
  }

  save(row: Partial<SessionEntity>) {
    return this.repo.save(row);
  }

  async remove(row: SessionEntity) {
    await this.repo.remove(row);
  }

  findOverlap(classId: number, startsAt: Date, endsAt: Date, exceptId?: number) {
    const qb = this.repo
      .createQueryBuilder('s')
      .where('s.classId = :classId', { classId })
      .andWhere('s.status != :rested', { rested: 'rested' })
      .andWhere('s.startsAt < :endsAt', { endsAt })
      .andWhere('s.endsAt > :startsAt', { startsAt });
    if (exceptId !== undefined) {
      qb.andWhere('s.id != :exceptId', { exceptId });
    }
    return qb.getOne();
  }

  findSchedule(input: {
    userId: number;
    role: 'tutor' | 'student';
    from: Date;
    to: Date;
    classId?: number;
  }) {
    const qb = this.repo
      .createQueryBuilder('s')
      .innerJoinAndSelect('s.class', 'c')
      .where('s.startsAt < :to', { to: input.to })
      .andWhere('s.endsAt > :from', { from: input.from })
      .orderBy('s.startsAt', 'ASC');
    if (input.classId !== undefined) {
      qb.andWhere('s.classId = :classId', { classId: input.classId });
    }
    if (input.role === 'tutor') {
      qb.andWhere('c.teacherId = :uid', { uid: input.userId });
    } else {
      qb.andWhere(
        `EXISTS (
          SELECT 1 FROM class_students cs
          WHERE cs.class_id = c.id AND cs.student_id = :uid
        )`,
        { uid: input.userId },
      );
    }
    return qb.getMany();
  }

  markLive(now: Date) {
    return this.repo
      .createQueryBuilder()
      .update(SessionEntity)
      .set({ status: 'live' satisfies SessionStatus })
      .where('status = :upcoming', { upcoming: 'upcoming' })
      .andWhere('starts_at <= :now', { now })
      .execute();
  }

  markDone(now: Date) {
    return this.repo
      .createQueryBuilder()
      .update(SessionEntity)
      .set({ status: 'done' satisfies SessionStatus })
      .where('status = :live', { live: 'live' })
      .andWhere('ends_at < :now', { now })
      .execute();
  }
}
```

Giải thích từng dòng:

- `import { Injectable } from '@nestjs/common';` — class này là provider, Nest tạo một instance và tiêm vào service.
- `import { InjectRepository } from '@nestjs/typeorm';` — token để lấy `Repository<SessionEntity>` đã đăng ký bằng `forFeature`.
- `import { Repository } from 'typeorm';` — kiểu của object TypeORM, không kế thừa nó. API `@EntityRepository` đã bỏ từ TypeORM 0.3.
- `import { SessionEntity, type SessionStatus } from './entities/session.entity.js';` — entity và union trạng thái. `type` trên `SessionStatus` để import kiểu bị xóa lúc biên dịch, không tạo import thừa lúc chạy.
- `@Injectable()` — đánh dấu provider.
- `export class SessionRepository {` — mọi QueryBuilder của buổi nằm trong class này.
- `constructor(` — nhận repository TypeORM.
- `@InjectRepository(SessionEntity)` — bảo Nest đưa repo của bảng `sessions`, không phải bảng khác.
- `private readonly repo: Repository<SessionEntity>,` — giữ repo, chỉ dùng bên trong class. Service không được đụng `repo` này.
- `) {}` — constructor không có thân. Việc gán đã xong nhờ parameter property.
- `findOneById(id: number) {` — tải một buổi kèm lớp, để service kiểm tra chủ lớp và để UI có tên lớp.
- `return this.repo.findOne({ where: { id }, relations: { class: true } });` — `findOne` không phải QueryBuilder. Quan hệ `class` được join để có `teacherId` và `color`. Không có dòng thì trả `null`, service sẽ đổi thành 404.
- `}` — đóng method.
- `save(row: Partial<SessionEntity>) {` — ghi một dòng mới hoặc dòng đã có `id`.
- `return this.repo.save(row);` — TypeORM insert khi thiếu id, update khi có id.
- `}` — đóng method.
- `async remove(row: SessionEntity) {` — xóa buổi tạo nhầm.
- `await this.repo.remove(row);` — xóa theo entity đã tải, không nhận id từ client rồi xóa mù.
- `}` — đóng method.
- `findOverlap(classId: number, startsAt: Date, endsAt: Date, exceptId?: number) {` — tìm một buổi khác của cùng lớp đang đè khoảng mới. `exceptId` là buổi đang sửa, kẻo nó tự đè chính nó.
- `const qb = this.repo` — bắt đầu câu, giữ biến để thêm điều kiện id sau.
- `.createQueryBuilder('s')` — alias `s` cho `sessions`.
- `.where('s.classId = :classId', { classId })` — chỉ trong một lớp. Hai lớp của cùng gia sư được phép cùng giờ; cảnh báo lịch tổng để backlog, không chặn ở bài này.
- `.andWhere('s.status != :rested', { rested: 'rested' })` — buổi đã nghỉ không chiếm chỗ. Tham số hóa giá trị, không nối chuỗi.
- `.andWhere('s.startsAt < :endsAt', { endsAt })` — buổi cũ bắt đầu trước lúc buổi mới kết thúc. Đây là nửa đầu của điều kiện chồng khoảng.
- `.andWhere('s.endsAt > :startsAt', { startsAt });` — buổi cũ kết thúc sau lúc buổi mới bắt đầu. Hai vế cùng đúng thì hai khoảng giao nhau.
- `if (exceptId !== undefined) {` — chỉ lúc sửa mới loại chính buổi đó. `0` không phải id thật, nhưng so `!== undefined` vẫn đúng nếu một ngày id có thể là 0.
- `qb.andWhere('s.id != :exceptId', { exceptId });` — bỏ buổi đang sửa khỏi tập "buổi khác".
- `}` — đóng if.
- `return qb.getOne();` — cần biết có ít nhất một buổi đè. `getOne` đủ, không kéo cả danh sách.
- `}` — đóng `findOverlap`.
- `findSchedule(input: {` — lịch của một người trong một khung.
- `userId: number;` — người đang đăng nhập, lấy từ JWT, không lấy từ query.
- `role: 'tutor' | 'student';` — hai cách lọc khác nhau.
- `from: Date;` — đầu khung, đã parse ở service.
- `to: Date;` — cuối khung.
- `classId?: number;` — lọc thêm một lớp nếu tab lớp gửi lên.
- `}) {` — đóng kiểu tham số và mở thân.
- `const qb = this.repo` — câu lịch.
- `.createQueryBuilder('s')` — alias buổi.
- `.innerJoinAndSelect('s.class', 'c')` — mỗi buổi phải có lớp, và select luôn lớp để UI lấy `name` và `color` trong một round-trip. Buổi mồ côi không hiện.
- `.where('s.startsAt < :to', { to: input.to })` — buổi bắt đầu trước cuối khung.
- `.andWhere('s.endsAt > :from', { from: input.from })` — buổi kết thúc sau đầu khung. Đây là overlap với khung xem, không phải `BETWEEN`.
- `.orderBy('s.startsAt', 'ASC');` — buổi sớm đứng trước, lịch đọc từ trên xuống.
- `if (input.classId !== undefined) {` — có lọc lớp thì thêm điều kiện.
- `qb.andWhere('s.classId = :classId', { classId: input.classId });` — vẫn nằm trong các buổi người này được xem, vì điều kiện vai trò ở dưới chưa nới lỏng.
- `}` — đóng if lọc lớp.
- `if (input.role === 'tutor') {` — gia sư chỉ thấy lớp mình dạy.
- `qb.andWhere('c.teacherId = :uid', { uid: input.userId });` — `teacher_id` trên bảng lớp, bài 05. Gia sư khác không đọc lịch lớp này dù biết `classId`.
- `} else {` — nhánh học sinh.
- `qb.andWhere(` — thêm `EXISTS`.
- `` `EXISTS ( `` — subquery trả đúng/sai, không nhân dòng buổi.
- `SELECT 1 FROM class_students cs` — chỉ cần biết có dòng thành viên, không cần cột dữ liệu. `1` là hằng.
- `WHERE cs.class_id = c.id AND cs.student_id = :uid` — đúng lớp của buổi và đúng học sinh.
- `)` — đóng `EXISTS`.
- `` `, `` — hết chuỗi SQL.
- `{ uid: input.userId },` — giá trị của `:uid`.
- `);` — hết `andWhere`.
- `}` — đóng else.
- `return qb.getMany();` — danh sách entity buổi, mỗi buổi có `class`.
- `}` — đóng `findSchedule`.
- `markLive(now: Date) {` — mọi buổi tới giờ thì sang `live`.
- `return this.repo` — câu update, không cần alias select.
- `.createQueryBuilder()` — QueryBuilder update.
- `.update(SessionEntity)` — bảng `sessions`.
- `.set({ status: 'live' satisfies SessionStatus })` — gán trạng thái mới. `satisfies` bắt chuỗi phải thuộc union, gõ nhầm `lived` thì TypeScript báo trước khi chạy.
- `.where('status = :upcoming', { upcoming: 'upcoming' })` — chỉ buổi chưa bắt đầu. Buổi `rested` không bị job kéo thành `live`.
- `.andWhere('starts_at <= :now', { now })` — đã tới giờ bắt đầu. Cột trong `where` của update dùng tên cột SQL.
- `.execute();` — chạy update, trả số dòng. Không `getMany` vì đây không phải câu đọc.
- `}` — đóng `markLive`.
- `markDone(now: Date) {` — buổi đã hết giờ thì sang `done`.
- `return this.repo` — cùng kiểu câu update.
- `.createQueryBuilder()` — builder mới, không tái sử dụng builder của `markLive`.
- `.update(SessionEntity)` — cùng bảng.
- `.set({ status: 'done' satisfies SessionStatus })` — trạng thái kết thúc.
- `.where('status = :live', { live: 'live' })` — chỉ buổi đang diễn ra. `upcoming` chưa được `markLive` xử lý trong cùng tick vẫn còn một phút nữa; job gọi `markLive` trước `markDone`.
- `.andWhere('ends_at < :now', { now })` — đã qua giờ kết thúc, không tính đúng giây kết thúc là xong (buổi kết thúc lúc 20:00 vẫn `live` tại đúng 20:00).
- `.execute();` — chạy.
- `}` — đóng `markDone`.
- `}` — đóng class repository.

Trong `sessions.module.ts`, thêm provider:

```typescript
providers: [SessionRepository],
exports: [TypeOrmModule, SessionRepository],
```

`SessionRepository` phải nằm trong `providers` thì service mới inject được. Export nó để bài 09 gọi từ module luật lặp trong cùng transaction.

**Kết quả mong đợi:** Build vẫn qua. Chưa có HTTP. Đọc lại `findSchedule`: học sinh không bị nhân đôi buổi khi lớp có nhiều bạn, vì `EXISTS` không join ra nhiều dòng.

**Ý nghĩa:** Overlap là một công thức, dùng hai lần (chặn lúc ghi, lọc lúc xem) nhưng không copy hai kiểu điều kiện khác nhau. `EXISTS` giữ mỗi buổi một dòng; join thẳng vào `class_students` sẽ nhân bản nếu sau này có `COUNT`.

```bash
git add api/src/modules/sessions/session.repository.ts api/src/modules/sessions/sessions.module.ts
git commit -m "bai-08 buoc-4: repository lich va chong gio"
```

Phần tiếp: [Bài 08 – phần 2](./bai-08-buoi-hoc-don-le01.md) (service, controller, job trạng thái, form tạo buổi, câu hỏi kiểm tra).
