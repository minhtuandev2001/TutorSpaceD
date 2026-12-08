# Bài 25 – Báo cáo sau buổi học

**Mục tiêu:** khi gia sư kết thúc buổi, một hộp thoại mở ngay để viết báo cáo: đã dạy gì, nhận xét chung, và vài câu riêng từng học sinh. Lưu xong, mỗi học sinh nhận thông báo trong app và một email. Trên trang xem lại bài 22 có thêm tab Báo cáo. Học sinh chỉ đọc câu riêng của mình.

```
 Kết thúc buổi (bài 21)
        │
        ▼
 Dialog báo cáo  ── POST /api/sessions/:id/report
        │
        ├─► notifyUser từng học sinh   (bài 14, type session_report)
        └─► job email                  (bài 15, template session-report)
        │
        ▼
 GET báo cáo: tutor thấy mọi note; học sinh thấy một note
```

Một buổi có đúng một báo cáo. Viết lại là cập nhật dòng đó, không tạo lịch sử phiên bản.

---

## Phần 1 – Lý thuyết

### 1.1. Thời điểm viết là một quyết định sản phẩm

Gia sư còn nhớ buổi học trong khoảng vài phút sau khi tắt phòng. Hôm sau thì quên chi tiết "Bình nhầm dấu ở câu 2". Hộp thoại mở ngay sau "Kết thúc buổi", trước khi quay về lịch. Bỏ qua được, nhưng lần sau vẫn viết được từ trang buổi. Đây là cách tăng số báo cáo thật, không phải một ràng buộc kỹ thuật.

### 1.2. Một dòng cho một buổi

`UNIQUE (session_id)` trên `session_reports`. Nội dung chung là cột `text`. Nhận xét từng người là jsonb:

```json
[{ "studentId": 4, "note": "Nắm nhanh phần hệ." }]
```

Lớp nhóm nhỏ, ít người, nên một mảng jsonb đủ. Tách bảng `session_report_notes` khi bạn cần query "mọi nhận xét của Bình trong năm". Bài này chưa cần.

### 1.3. Quyền đọc không phải quyền của cả lớp

Chat buổi học (bài 20) là lời nói trong phòng, cả lớp đọc được. Nhận xét "Bình chậm hơn cả lớp" không phải lời đó. `GET` báo cáo, nếu người gọi là học sinh, server lọc `studentNotes` còn đúng một phần tử có `studentId` của họ, hoặc mảng rỗng. Không trả cả mảng rồi nhờ UI giấu. Gia sư chủ lớp nhận đủ.

---

## Phần 2 – Thực hành

---

### Bước 1: Bảng `session_reports`

**Mục đích:** lưu một báo cáo chính thức cho mỗi buổi.

`api/src/modules/reports/session-report.entity.ts`:

```typescript
import {
  Column,
  CreateDateColumn,
  Entity,
  JoinColumn,
  ManyToOne,
  PrimaryGeneratedColumn,
  Unique,
  UpdateDateColumn,
} from 'typeorm';
import { UserEntity } from '../users/user.entity.js';

export type StudentNote = { studentId: number; note: string };

@Entity({ name: 'session_reports' })
@Unique(['sessionId'])
export class SessionReportEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'session_id', type: 'int' })
  sessionId: number;

  @Column({ type: 'text' })
  content: string;

  @Column({ name: 'student_notes', type: 'jsonb', default: [] })
  studentNotes: StudentNote[];

  @ManyToOne(() => UserEntity)
  @JoinColumn({ name: 'created_by' })
  createdBy: UserEntity;

  @Column({ name: 'created_by', type: 'int' })
  createdById: number;

  @CreateDateColumn({ name: 'created_at', type: 'timestamptz' })
  createdAt: Date;

  @UpdateDateColumn({ name: 'updated_at', type: 'timestamptz' })
  updatedAt: Date;
}
```

Giải thích từng dòng:

- `@Entity({ name: 'session_reports' })` — một báo cáo, một dòng. Tên bảng số nhiều.
- `@Unique(['sessionId'])` — Postgres từ chối báo cáo thứ hai của cùng buổi. Sửa bài là `UPDATE`, không `INSERT` thêm.
- `sessionId` — buổi được kể. Không unique trên `class_id`: mỗi buổi một báo cáo, một lớp có nhiều buổi.
- `content: string` — phần chung: đã dạy gì, bài tập về nhà, nhận xét cả lớp. Bắt buộc có chữ. DTO sẽ `@MinLength(1)`.
- `studentNotes` jsonb default `[]` — mảng có thể rỗng. Mỗi phần tử có `studentId` và `note`. Không nhét nhận xét này vào `tutor_notes` bài 24: ghi chú bài 24 là hồ sơ lâu dài của học sinh trong lớp; báo cáo là của một buổi.
- `@ManyToOne(() => UserEntity)` và `@JoinColumn({ name: 'created_by' })` — khóa ngoại tới người viết, tức gia sư.
- `@Column({ name: 'created_by', type: 'int' }) createdById` — vừa có quan hệ vừa có id trần để gán mà không cần load entity user. Hai decorator cùng cột `created_by`. TypeORM cho phép kiểu này khi `@JoinColumn` trỏ đúng tên cột.
- `createdAt` — lần đầu lưu.
- `updatedAt` — lần sửa. `@UpdateDateColumn` tự đổi mỗi `save`. Phụ huynh thấy "cập nhật lúc" trên tab báo cáo.

Generate và chạy migration.

**Kết quả mong đợi:** `\d session_reports` có unique trên `session_id`, `student_notes` jsonb không null mặc định `[]`, `updated_at` timestamptz.

**Ý nghĩa:** buổi không có dòng tức là chưa viết. UI hiện nút "Viết báo cáo", không hiện một báo cáo rỗng giả.

```bash
git add api/src/modules/reports api/src/database/migrations
git commit -m "bai-25 buoc-1: bang session_reports"
```

---

### Bước 2: API tạo, sửa, đọc

**Mục đích:** chủ lớp ghi một lần hoặc ghi đè. Thành viên lớp đọc bản đã lọc.

DTO `api/src/modules/reports/upsert-report.dto.ts`:

```typescript
import { Type } from 'class-transformer';
import {
  ArrayMaxSize,
  IsArray,
  IsInt,
  IsOptional,
  IsString,
  MaxLength,
  MinLength,
  ValidateNested,
} from 'class-validator';

export class StudentNoteDto {
  @IsInt()
  studentId: number;

  @IsString()
  @MinLength(1)
  @MaxLength(500)
  note: string;
}

export class UpsertReportDto {
  @IsString()
  @MinLength(1)
  @MaxLength(5000)
  content: string;

  @IsOptional()
  @IsArray()
  @ArrayMaxSize(40)
  @ValidateNested({ each: true })
  @Type(() => StudentNoteDto)
  studentNotes?: StudentNoteDto[];
}
```

Giải thích từng dòng:

- `studentId` `@IsInt()` — id học sinh. Service còn kiểm tra id này thuộc lớp của buổi. Pipe chỉ kiểm tra kiểu.
- `note` từ 1 đến 500 ký tự — câu ngắn. Phần dài để ở `content`.
- `content` từ 1 đến 5000 — không lưu báo cáo trắng, cũng không lưu một bài luận dán nhầm.
- `@ArrayMaxSize(40)` — lớp của sản phẩm này là nhóm nhỏ. Mảng vài trăm phần tử là request bất thường.
- `@Type(() => StudentNoteDto)` — để `@ValidateNested` chạy trên từng phần tử, cùng lý do bài 23.

Service `api/src/modules/reports/reports.service.ts`:

```typescript
async upsert(sessionId: number, tutorId: number, dto: UpsertReportDto) {
  const session = await this.sessions.findById(sessionId);
  if (!session) throw new NotFoundException('Không có buổi học');
  await this.sessions.assertTutorOwns(session.classId, tutorId);
  const memberIds = await this.classes.listStudentIds(session.classId);
  const notes = dto.studentNotes ?? [];
  for (const n of notes) {
    if (!memberIds.includes(n.studentId)) {
      throw new BadRequestException('Có nhận xét cho người không ở trong lớp');
    }
  }
  const saved = await this.reports.upsert({
    sessionId,
    content: dto.content,
    studentNotes: notes,
    createdById: tutorId,
  });
  await this.notifyClass(session, saved);
  return this.toTutorView(saved);
}

async read(sessionId: number, user: AuthUser) {
  const session = await this.sessions.findById(sessionId);
  if (!session) throw new NotFoundException('Không có buổi học');
  await this.sessions.assertMember(session.classId, user.id);
  const row = await this.reports.findBySession(sessionId);
  if (!row) return null;
  if (user.role === 'tutor') return this.toTutorView(row);
  return {
    id: row.id,
    content: row.content,
    updatedAt: row.updatedAt,
    studentNotes: row.studentNotes.filter((n) => n.studentId === user.id),
  };
}
```

Repository:

```typescript
async upsert(input: {
  sessionId: number;
  content: string;
  studentNotes: StudentNote[];
  createdById: number;
}): Promise<SessionReportEntity> {
  const existing = await this.repo.findOneBy({ sessionId: input.sessionId });
  if (!existing) return this.repo.save(this.repo.create(input));
  existing.content = input.content;
  existing.studentNotes = input.studentNotes;
  return this.repo.save(existing);
}
```

Giải thích từng dòng của service và repository:

- `assertTutorOwns` — học sinh không ghi báo cáo hộ. Tutor lớp khác không ghi.
- `listStudentIds` — danh sách id đang ở trong lớp. Nhận xét cho id lạ là 400, tránh lưu một `studentId` của lớp khác rồi lỡ trả nhầm nếu lọc hỏng.
- `dto.studentNotes ?? []` — field vắng thành mảng rỗng, xóa hết note cũ khi gia sư gửi content mà không gửi notes. UI luôn gửi mảng hiện tại, kể cả rỗng, để ý này rõ ràng.
- `reports.upsert` — có dòng thì sửa `content` và `studentNotes`, giữ `id` và `createdAt`. Không có thì INSERT. `createdById` lần sửa không đổi người tạo gốc; nếu bạn muốn biết ai sửa cuối, thêm cột `updated_by` sau. Bài này một chủ lớp.
- `notifyClass` — bước 4. Gọi sau khi `save` thành công. Lỗi gửi mail không được làm hỏng response đã lưu; bên trong `notifyClass` bắt lỗi từng người và log, không ném ra ngoài.
- `read` + `assertMember` — cả lớp đọc được phần chung.
- `return null` khi chưa có dòng — HTTP 200, `{ data: null }`. UI phân biệt "chưa viết" với 404 "không có buổi".
- `user.role === 'tutor'` — bản đủ. Tutor không chủ lớp đã bị `assertMember` chặn nếu method đó yêu cầu đúng lớp. Chủ lớp là tutor và là member theo luật `assertMember` của bạn (chủ lớp phải được tính là thành viên). Nếu `assertMember` chỉ kiểm học sinh, thêm nhánh owner trước.
- `.filter((n) => n.studentId === user.id)` — một phần tử hoặc rỗng. Các note khác không có trong JSON.

Controller:

```typescript
@Put('sessions/:id/report')
@Roles('tutor')
put(
  @Param('id', ParseIntPipe) id: number,
  @CurrentUser() user: AuthUser,
  @Body() dto: UpsertReportDto,
) {
  return this.reports.upsert(id, user.id, dto);
}

@Get('sessions/:id/report')
@Roles('tutor', 'student')
get(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
  return this.reports.read(id, user);
}
```

`PUT` vì gửi cả trạng thái báo cáo (content + toàn bộ notes), không phải vá một field.

**Kết quả mong đợi:** PUT lần một tạo dòng. PUT lần hai cùng buổi vẫn một dòng, `updated_at` đổi, `id` giữ. GET bằng học sinh A chỉ có note của A trong `studentNotes`. GET bằng học sinh B không thấy câu của A. GET khi chưa viết trả `{ "data": null }`.

**Ý nghĩa:** lọc note ở service là hàng rào. UI có giấu thêm cũng chỉ là cho đỡ rối.

```bash
git add api/src/modules/reports
git commit -m "bai-25 buoc-2: api tao va doc bao cao buoi hoc"
```

---

Phần tiếp (thông báo, email, tab, tỷ lệ trên dashboard): [bai-25-bao-cao-sau-buoi01.md](./bai-25-bao-cao-sau-buoi01.md).
