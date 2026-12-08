# Bài 02 – TypeORM và PostgreSQL

**Mục tiêu:** API nói chuyện được với PostgreSQL. Có bảng `users` do migration tạo. Web vẫn không đụng database.

```
  web/  (cổng 3000)                api/  (cổng 3001)
  không import typeorm                  │
       │ rewrite /api/health            │  TypeOrmModule.forRootAsync
       └────────────────────────────────►│         │
                                         │         ▼
  docker compose                         PostgreSQL 16  :5432
  ├── postgres (volume pgdata)           bảng users, bảng migrations
  └── redis    :6379   (chưa có code; BullMQ dùng ở bài sau)
```

Bài này chia hai file:

- File này: lý thuyết, bước 1 đến bước 4 (Docker, gói, env, entity).
- [bai-02-typeorm-postgres01.md](./bai-02-typeorm-postgres01.md): bước 5 đến hết (nối Nest, CLI, migration, health, câu hỏi).

---

## Phần 1 – Lý thuyết

### 1.1. Postgres cho dữ liệu có quan hệ, Redis để sẵn

Lớp, học sinh, buổi học, bài nộp là các bảng trỏ vào nhau bằng khóa ngoại. PostgreSQL 16 làm việc đó. Redis không thay Postgres. Redis trong `docker-compose.yml` từ bài này vì hàng đợi BullMQ (email, job nền) sẽ dùng nó. Bài 02 chưa có dòng code nào nói chuyện với Redis. Bật container sớm để máy bạn chỉ học một lệnh `docker compose up`.

Chạy database bằng Docker, không cài bộ cài Postgres riêng trên từng máy: file compose là cách dựng lại môi trường. Volume `pgdata` giữ dữ liệu khi container tắt. Xóa volume là xóa dữ liệu, khác với tắt container.

### 1.2. Entity, cột, và `synchronize: false`

**Entity** là class TypeScript mô tả một bảng. Decorator bảo TypeORM tên bảng, tên cột, kiểu.

| Trong class | Trong Postgres | Vì sao lệch |
| --- | --- | --- |
| `fullName` | `full_name` | Code TS camelCase cho dễ đọc; cột SQL snake_case theo quy ước dự án |
| `UserEntity` | bảng `users` | Tên bảng số nhiều, snake_case |
| `passwordHash` | `password_hash` | Tên cột nói rõ đây là bản đã băm, không phải mật khẩu |

`synchronize: true` bảo TypeORM, mỗi lần app khởi động, tự `ALTER` bảng cho khớp entity. Tiện lúc thử. Nguy hiểm lúc đã có dữ liệu: đổi tên thuộc tính có thể thành "xóa cột cũ, tạo cột mới", dữ liệu mất, không có file nào trong Git mô tả việc vừa xảy ra.

> Schema chỉ đổi bằng migration. `synchronize` luôn là `false`, cả trong Nest lẫn trong file CLI.

**Migration** là file TypeScript trong Git, có `up` và `down`, ghi lại từng lần đổi schema. Entity là nguồn sự thật của "bảng nên trông thế nào". Migration là lần áp dụng sự thật đó lên database đang chạy.

### 1.3. Hai cửa vào cùng một database

Nest và TypeORM CLI không sống cùng một vòng đời.

| Cửa | File | Ai gọi | Cần gì |
| --- | --- | --- | --- |
| App đang chạy | `TypeOrmModule.forRootAsync` trong `AppModule` | `NestFactory` | Dependency injection, `ConfigService` |
| Lệnh migration | `api/src/database/data-source.ts` | `typeorm migration:generate` | Một `DataSource` tạo được **không** boot cả app |

CLI không đi qua `AppModule`, nên nó không thấy `ConfigModule`. File `data-source.ts` tự gọi `dotenv` để đọc `api/.env`. Hai cửa phải cùng URL và cùng danh sách entity. Lệch danh sách thì `migration:generate` so sánh với một tập bảng khác với tập bảng app đang dùng, và file migration sinh ra thiếu hoặc thừa.

`autoLoadEntities: true` chỉ nạp entity nào đã được `TypeOrmModule.forFeature([...])` trong một module. Entity viết rồi mà quên `forFeature` thì app không có repository của nó. CLI lại cần một danh sách riêng, vì nó không đọc `forFeature`. Bài này có mảng `entities` trong `database/entities/index.ts` cho `data-source.ts`. Mỗi module vẫn `forFeature` đúng class của mình. Thêm bảng là thêm class vào mảng đó và vào `forFeature` của module sở hữu bảng. Quên một trong hai cửa thì cửa đó không thấy bảng.

### 1.4. Repository của TypeORM và service của Nest

`TypeOrmModule.forFeature([UserEntity])` đăng ký `Repository<UserEntity>` vào DI. Service inject repository đó. Bài 02 chưa viết câu truy vấn nghiệp vụ. Bài 05 sẽ khóa quy ước: QueryBuilder chỉ nằm trong class repository của riêng dự án, không viết trong controller.

`@EntityRepository` là API cũ, đã bỏ. Không dùng.

### 1.5. `emitDecoratorMetadata`

TypeORM đọc kiểu của `fullName: string` lúc chạy nhờ metadata do TypeScript phát ra. Cần cả hai khóa trong `tsconfig`:

- `experimentalDecorators` — biên dịch được `@Column`, `@Entity`.
- `emitDecoratorMetadata` — ghi kiểu thuộc tính vào metadata. Thiếu khóa này, TypeORM không biết cột là chuỗi hay số, entity thành bảng sai hoặc lỗi lúc chạy.

Nest CLI thường bật sẵn hai khóa. Bước 2 bắt bạn mở file kiểm tra, không giả định.

### 1.6. ESM và `__dirname`

`data-source.ts` cần đường dẫn thư mục `migrations/`. Trong CommonJS có sẵn `__dirname`. Trong ESM không có. Cách làm: `import.meta.url` là URL của file đang chạy (`file:///...`), `fileURLToPath` đổi thành đường dẫn hệ điều hành, `dirname` lấy thư mục. Viết tay `'src/database/migrations'` cũng được lúc dev, nhưng sau build file nằm trong `dist/`, đường dẫn tương đối theo thư mục file đang chạy mới đúng cả hai lúc.

Import entity trong file đó vẫn có đuôi `.js`, như bài 01 mục 1.3.

---

## Phần 2 – Thực hành

Postgres và API cùng lúc: một terminal cho `npm run start:dev`, terminal khác cho Docker và lệnh `typeorm`. Đứng ở gốc repo khi chạy `docker compose`. Đứng trong `api/` khi chạy `npm` và `npx typeorm`.

---

### Bước 1: Bật PostgreSQL và Redis

**Mục đích:** có Postgres 16 ở cổng 5432 và Redis 7 ở cổng 6379, dữ liệu Postgres nằm trong volume.

Tạo `docker-compose.yml` ở **gốc** TutorSpaceD (cạnh `docs/`, `web/`, `api/`, không đặt trong `api/`):

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: tutorspace
      POSTGRES_PASSWORD: devpass
      POSTGRES_DB: tutorspace
    ports: ['5432:5432']
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:
    image: redis:7
    ports: ['6379:6379']
volumes:
  pgdata:
```

Giải thích từng dòng:

- **`services:`**
  Danh sách container Compose quản lý. Mỗi khóa con (`postgres`, `redis`) là một service, có tên để bạn `docker compose exec postgres ...`. Tên này không phải tên image.

- **`image: postgres:16`**
  Ảnh Docker Hub, major 16, khớp stack đã chốt. Không ghi tag thì Compose lấy `latest`, và một máy trong nhóm có thể chạy Postgres 17 trong khi máy kia chạy 16, migration không còn đối chiếu được.

- **`POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB`**
  Ba biến ảnh Postgres chỉ đọc **lần đầu** khởi tạo data directory. Chúng tạo user `tutorspace`, mật khẩu `devpass`, database `tutorspace`. `devpass` chỉ dành cho máy dev. Đổi mật khẩu sau khi volume đã có dữ liệu thì sửa file không đủ: Postgres không tạo lại user. Phải đổi bằng SQL, hoặc xóa volume rồi lên lại.

- **`ports: ['5432:5432']`**
  Dạng `cổng-máy-bạn:cổng-trong-container`. Nest trên máy host nối `localhost:5432`. Trong một mạng Docker sau này, service khác nối hostname `postgres`. Bài này API chạy trên host, nên cần map cổng ra.

- **`volumes: [pgdata:/var/lib/postgresql/data]`**
  Gắn volume có tên `pgdata` vào đúng thư mục Postgres lưu file dữ liệu. Tắt container (`docker compose stop`) rồi bật lại, bảng vẫn còn. Không có dòng này thì dữ liệu nằm trong lớp ghi của container và mất khi container bị xóa.

- **`image: redis:7`** và **`ports: ['6379:6379']`**
  Redis 7, cổng mặc định. Không có volume: dữ liệu hàng đợi dev mất khi xóa container là chấp nhận được. Chưa có dòng code nào cần Redis ở bài này. Cổng mở để bạn biết service sống (`docker compose ps`).

- **`volumes:` / `pgdata:`**
  Khai báo volume ở cấp file. Khóa `pgdata` ở đây tạo volume Docker có tên, khác với đường dẫn thư mục trên máy. Compose đặt tên đầy đủ kiểu `tutorspaced_pgdata`.

```bash
docker compose up -d
```

- **`docker compose`**
  CLI đọc `docker-compose.yml` ở thư mục hiện tại. Bạn phải đứng ở gốc repo. Đứng trong `api/` thì Compose không thấy file và báo không có project.

- **`up`**
  Tạo container nếu chưa có, rồi khởi động. Lần đầu sẽ tải ảnh, có thể mất vài phút.

- **`-d`**
  Detached: chạy nền, shell trả về. Không có `-d` thì terminal bị chiếm bởi log Postgres và bạn không gõ được lệnh migration.

**Kết quả mong đợi:**

```bash
docker compose ps
```

Cả `postgres` và `redis` ở trạng thái chạy, cổng `0.0.0.0:5432` và `0.0.0.0:6379`.

**Ý nghĩa:** database là process thứ ba, ngoài `web/` và `api/`. API là khách hàng của nó. Web không xuất hiện trong sơ đồ nối tới cổng 5432.

```bash
git add docker-compose.yml
git commit -m "bai-02 buoc-1: docker compose postgres va redis"
```

---

### Bước 2: Cài TypeORM trong `api/`

**Mục đích:** thêm các gói để Nest mở được Postgres, và xác nhận TypeScript phát metadata cho decorator.

```bash
cd api
npm i @nestjs/typeorm @nestjs/config typeorm pg reflect-metadata dotenv
npm i -D ts-node
```

`@nestjs/config` có thể đã có từ bài 01. `npm i` lại cùng tên thì npm giữ một bản, không cài đôi.

| Gói | Vai trò |
| --- | --- |
| `@nestjs/typeorm` | `TypeOrmModule.forRootAsync`, `forFeature`, đưa repository vào DI |
| `@nestjs/config` | Đọc `.env`, `ConfigService.getOrThrow` |
| `typeorm` | Entity, DataSource, CLI migration |
| `pg` | Driver nói chuyện với PostgreSQL. TypeORM không tự kèm driver |
| `reflect-metadata` | API `Reflect` để đọc kiểu decorator lúc chạy. Nest đã import nó; gói vẫn phải có trong `package.json` |
| `dotenv` | `data-source.ts` nạp `.env` khi CLI chạy ngoài Nest |
| `ts-node` (dev) | CLI đọc được file `.ts` của data-source lúc dev |

Mở `api/tsconfig.json`. Trong `compilerOptions` phải có:

```json
"experimentalDecorators": true,
"emitDecoratorMetadata": true
```

Giải thích từng dòng:

- **`"experimentalDecorators": true`**
  Compiler chấp nhận cú pháp `@Entity()`, `@Column()`. Tắt thì bản thân file entity không build được, lỗi nằm ở parser chứ không phải lúc chạy SQL.

- **`"emitDecoratorMetadata": true`**
  Khi gặp `@Column()` trên `fullName: string`, TypeScript ghi thêm metadata "thuộc tính này kiểu string". TypeORM đọc metadata đó để chọn kiểu cột. Tắt khóa này mà decorator vẫn biên dịch được, nên lỗi rất dễ bỏ qua: bảng sinh ra sai kiểu, hoặc TypeORM báo không xác định được column type. Khóa đi cùng `experimentalDecorators`, không thay thế nó.

**Kết quả mong đợi:** `api/package.json` liệt kê các gói trên. `npx tsc --showConfig` (chạy trong `api/`) in ra hai khóa decorator là `true`.

**Ý nghĩa:** chưa có bảng nào. Bạn chỉ vừa đưa công cụ vào package. Schema vẫn do migration tạo ở bước sau, không do `npm i`.

```bash
cd ..
git add api/package.json api/package-lock.json api/tsconfig.json
git commit -m "bai-02 buoc-2: cai typeorm pg va config"
```

---

### Bước 3: `DATABASE_URL`

**Mục đích:** một chuỗi kết nối duy nhất, Nest và CLI cùng đọc. Chuỗi không được nằm trong `web/`.

Thêm vào `api/.env` và `api/.env.example` (example giữ đúng giá trị dev, không phải mật khẩu production):

```bash
DATABASE_URL=postgresql://tutorspace:devpass@localhost:5432/tutorspace
```

Giải thích từng phần của giá trị, từ trái sang phải:

- **`postgresql://`**
  Scheme. Bảo driver đây là URL Postgres, không phải MySQL hay chuỗi tự đặt. `pg` chấp nhận URL dạng này; TypeORM đưa nguyên vào driver khi bạn cấu hình `url`.

- **`tutorspace:devpass`**
  User và mật khẩu, khớp `POSTGRES_USER` và `POSTGRES_PASSWORD` ở bước 1. Sai một ký tự thì bước migration báo lỗi xác thực, không phải lỗi entity. Dấu `:` ngăn user với mật khẩu, `@` ngăn phần bí mật với host.

- **`localhost:5432`**
  API chạy trên host, nên host là `localhost` và cổng là cổng đã map. Khi API cũng nằm trong Compose, host đổi thành tên service `postgres`. Bài này chưa đưa API vào Compose.

- **`/tutorspace`**
  Tên database, khớp `POSTGRES_DB`. Postgres có nhiều database trong một server. URL thiếu tên thì bạn nối vào database mặc định của user, dễ tạo bảng nhầm chỗ.

`ConfigModule.forRoot({ isGlobal: true })` đã có trong `AppModule` từ bài 01. Bước 5 sẽ gọi `config.getOrThrow('DATABASE_URL')`. Thiếu biến thì app **không** khởi động. Đó là cố ý: chạy API mà không có database, rồi nhận lỗi ở request đầu tiên, khó lần hơn là fail ngay lúc boot.

**Kết quả mong đợi:** `api/.env.example` có dòng `DATABASE_URL`. `git check-ignore api/.env` vẫn khớp (file thật không vào Git). `web/.env` không có dòng này.

**Ý nghĩa:** bí mật database có một nhà, là process API. Biến `NEXT_PUBLIC_` mà lỡ chứa URL này sẽ bị Next nhúng vào JS gửi cho trình duyệt.

```bash
git add api/.env.example
git commit -m "bai-02 buoc-3: them database-url vao env example"
```

---

### Bước 4: Entity `users` và mảng dùng chung

**Mục đích:** mô tả bảng người dùng một lần, để cả Nest lẫn CLI nhìn cùng một class.

Tạo `api/src/database/entities/user.entity.ts`:

```typescript
import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn } from 'typeorm';

export type UserRole = 'tutor' | 'student';

@Entity({ name: 'users' })
export class UserEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'full_name', type: 'varchar', length: 120 })
  fullName: string;

  @Column({ type: 'varchar', length: 160, unique: true })
  email: string;

  @Column({ type: 'varchar', length: 20, default: 'student' })
  role: UserRole;

  @Column({ name: 'password_hash', type: 'varchar', length: 255, nullable: true })
  passwordHash?: string;

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;
}
```

Giải thích từng dòng:

- **`import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn } from 'typeorm';`**
  Bốn decorator từ package `typeorm`, không thêm đuôi `.js`. `Entity` đánh dấu class là bảng. `PrimaryGeneratedColumn` là khóa chính tự tăng. `Column` là cột thường. `CreateDateColumn` là cột thời điểm TypeORM tự gán lúc `INSERT`.

- **`export type UserRole = 'tutor' | 'student';`**
  Union hai chuỗi. DTO đăng ký ở bài 03 dùng lại tên này để form và cột database không mỗi nơi một tập role. `type` xóa khi biên dịch; Postgres không có enum TypeScript. Cột vẫn là `varchar`. Ràng buộc "chỉ hai giá trị" ở tầng ứng dụng (DTO), trừ khi bạn viết thêm `CHECK` trong migration.

- **`@Entity({ name: 'users' })`**
  Bảng tên `users`, số nhiều, snake_case. Không truyền `name` thì TypeORM lấy tên class, ra bảng `user_entity` hoặc `UserEntity` tùy naming strategy. Dự án không bật naming strategy toàn cục; mỗi cột tự khai báo `name` khi khác tên thuộc tính.

- **`export class UserEntity {`**
  Class vừa là kiểu TypeScript vừa là mô tả bảng. Export để module và `data-source.ts` import. Không `new UserEntity()` trong controller để rồi gắn vào response có `passwordHash`. Bài 03 sẽ chọn field trả ra.

- **`@PrimaryGeneratedColumn()`**
  Cột `id` kiểu `integer` (serial / identity) do Postgres cấp khi insert. Bạn không gửi `id` từ form đăng ký. Một tham số hay gặp là `type: 'increment'`, đó cũng là mặc định.

- **`id: number;`**
  Kiểu số trong TS. Giá trị thật đến từ database sau `save`. Trước khi save, `id` có thể chưa có. Đừng dùng `id` của object vừa `create()` mà chưa `save()` để làm khóa ngoại.

- **`@Column({ name: 'full_name', type: 'varchar', length: 120 })`**
  Cột SQL tên `full_name`, không phải `fullName`. `varchar(120)` chặn chuỗi quá dài ngay tại database. Khớp `MaxLength(120)` của DTO ở bài 03. Quên `name` thì cột sinh ra là `fullName`, lệch quy ước, và mọi câu SQL tay sau này phải nhớ kiểu viết lạc.

- **`fullName: string;`**
  Tên bạn dùng trong code. TypeORM map sang `full_name` nhờ option `name`. Hai tên là một cột.

- **`@Column({ type: 'varchar', length: 160, unique: true })`**
  Email tối đa 160 ký tự, có unique index. Hai tài khoản không cùng một email. Tên thuộc tính `email` trùng tên cột, nên không cần `name`. Unique là việc của database: dù service quên kiểm tra, `INSERT` trùng vẫn bị Postgres từ chối.

- **`email: string;`**
  Dùng để đăng nhập ở bài 03. Lưu đúng chuỗi người dùng gửi sau khi DTO đã kiểm `@IsEmail()`. Bài này chưa chuẩn hóa hoa thường. Nếu sau này bạn muốn `A@x.com` và `a@x.com` là một, phải chốt `lower()` trước khi save, vì unique của Postgres phân biệt hoa thường.

- **`@Column({ type: 'varchar', length: 20, default: 'student' })`**
  Role là chuỗi ngắn, mặc định `student` khi insert không đưa role. Default này nằm trong schema, không chỉ trong code TypeScript. `length: 20` đủ cho `student` và `tutor`, và chặn một chuỗi rác dài.

- **`role: UserRole;`**
  Trong code chỉ gán `'tutor'` hoặc `'student'`. Database vẫn nhận mọi chuỗi vừa `varchar(20)` nếu ai đó insert SQL tay. Unique và default không thay một `CHECK`. Khóa học chấp nhận điều đó ở bài này; DTO là cửa chính.

- **`@Column({ name: 'password_hash', type: 'varchar', length: 255, nullable: true })`**
  Cột được phép `NULL`. Đăng nhập Google (bài 03) tạo user không có mật khẩu. `length: 255` đủ cho chuỗi bcrypt. Tên `password_hash` nhắc người đọc đây không phải mật khẩu gốc. Đừng đặt tên cột `password`.

- **`passwordHash?: string;`**
  `?` khớp `nullable: true`. Thiếu `?` thì TypeScript bắt bạn luôn có chuỗi, trong khi Google user không có. Không bao giờ gán mật khẩu thô vào thuộc tính này. Service bài 03 gán kết quả `bcrypt.hash`.

- **`@CreateDateColumn({ name: 'created_at' })`**
  TypeORM ghi thời điểm insert. Bạn không gửi field này từ client. Tên cột `created_at`. Kiểu Postgres là timestamp. Quy ước dự án: thời điểm lưu UTC (`timestamptz` khi bạn chỉ định type; `CreateDateColumn` mặc định timestamp — bài sau nếu cần múi giờ chặt, thêm `type: 'timestamptz'` vào decorator và một migration).

- **`createdAt: Date;`**
  Trong JS là `Date`. Đọc từ database ra object `Date`, không phải chuỗi, khi TypeORM hydrate entity. Đừng format ngày ở tầng entity.

Tạo `api/src/database/entities/index.ts`:

```typescript
import { UserEntity } from './user.entity.js';

export const entities = [UserEntity];
```

Giải thích từng dòng:

- **`import { UserEntity } from './user.entity.js';`**
  Đuôi `.js` vì ESM (bài 01). File này là danh sách duy nhất. Thêm bảng ở bài 05 nghĩa là thêm một dòng import và một phần tử mảng, không sửa rải rác `forRoot` và `data-source`.

- **`export const entities = [UserEntity];`**
  Mảng class, chưa phải bảng. `data-source.ts` nhận cả mảng. `UsersModule` không nhận cả mảng: nó `forFeature([UserEntity])`, và `UserEntity` phải nằm trong mảng này. Thứ tự phần tử không quan trọng với TypeORM. Thêm bảng mà chỉ sửa `forFeature` thì app chạy, nhưng `migration:generate` không thấy bảng mới.

Xóa `api/src/database/.gitkeep` nếu nó còn, cho đỡ nhiễu. Giữ folder.

**Kết quả mong đợi:** hai file mới. Chưa có bảng trên Postgres. `docker compose exec postgres psql -U tutorspace -c "\dt"` chỉ báo chưa có quan hệ nào, hoặc chỉ các bảng hệ thống không hiện với `\dt` ở schema public trống.

**Ý nghĩa:** class entity không tự tạo bảng. `synchronize` đang tắt (bước 5 sẽ khóa điều đó trong cấu hình). Bảng xuất hiện khi bạn `migration:run`.

```bash
git add api/src/database
git commit -m "bai-02 buoc-4: entity users va mang entities dung chung"
```

---

**Tiếp theo:** nối Nest, file CLI, migration, và route health nằm ở [bai-02-typeorm-postgres01.md](./bai-02-typeorm-postgres01.md).
