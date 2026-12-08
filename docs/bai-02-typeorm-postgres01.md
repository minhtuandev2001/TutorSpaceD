# Bài 02 (tiếp) – TypeORM và PostgreSQL

Phần trước (lý thuyết, bước 1 đến bước 4): [bai-02-typeorm-postgres.md](./bai-02-typeorm-postgres.md). Các chỗ ghi "xem 1.2", "mục 1.3" đều nằm ở file đó.

---

### Bước 5: Nối Nest với Postgres

**Mục đích:** app boot chỉ khi có `DATABASE_URL`, không tự sửa schema, và module `users` đăng ký repository.

Sửa `api/src/app.module.ts` thành:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AppController } from './app.controller.js';
import { AppService } from './app.service.js';
import { UsersModule } from './modules/users/users.module.js';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'postgres' as const,
        url: config.getOrThrow<string>('DATABASE_URL'),
        autoLoadEntities: true,
        synchronize: false,
        logging: ['error'],
      }),
    }),
    UsersModule,
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

`UsersModule` viết ngay bên dưới; nếu bạn start app trước khi có file đó thì Nest báo không tìm thấy module. Viết nốt bước này rồi mới bật `start:dev`.

Giải thích từng dòng mới so với bài 01:

- **`import { ConfigModule, ConfigService } from '@nestjs/config';`**
  `ConfigModule` đã dùng ở bài 01. Thêm `ConfigService` vì factory của TypeORM cần nó để đọc URL. Không gọi `process.env` rải trong factory: `getOrThrow` ném lỗi rõ tên biến khi thiếu, còn `process.env.DATABASE_URL` thiếu thì chỉ là `undefined` chui vào driver và thành lỗi kết nối khó đọc.

- **`import { TypeOrmModule } from '@nestjs/typeorm';`**
  Module Nest bọc TypeORM. Chính nó đăng ký `DataSource` vào DI, để bài health inject được. Không `new DataSource()` trong `main.ts`: làm vậy thì Nest không biết đưa kết nối cho ai.

- **`import { UsersModule } from './modules/users/users.module.js';`**
  Module nghiệp vụ người dùng. Đuôi `.js`. `AppModule` không import mảng `entities`: `autoLoadEntities` lấy entity từ `forFeature` bên trong `UsersModule`. Mảng `entities` chỉ dành cho `data-source.ts`. Import mảng vào `AppModule` mà không dùng thì ESLint báo biến thừa, và bạn dễ tưởng `forRoot` cần một danh sách entity thứ ba.

- **`TypeOrmModule.forRootAsync({`**
  `forRootAsync` đợi DI sẵn sàng rồi mới tạo options. `forRoot` thường nhận object tĩnh, không inject được `ConfigService`. Async là đúng vì URL nằm trong env, không nằm trong code.

- **`inject: [ConfigService],`**
  Bảo Nest truyền instance `ConfigService` vào tham số factory. Thiếu `inject` thì tham số `config` là `undefined` và dòng `config.getOrThrow` đổ lúc boot.

- **`useFactory: (config: ConfigService) => ({`**
  Hàm trả về options DataSource. Nest gọi hàm này một lần lúc khởi động. Không gọi lại mỗi request.

- **`type: 'postgres' as const,`**
  Chọn driver Postgres. `as const` giữ kiểu literal `'postgres'` để TypeScript chọn đúng nhánh options (option `url` hợp lệ với postgres). Viết `type: 'postgres'` không `as const` thường vẫn được; thêm `as const` khi bản TypeORM của bạn hẹp kiểu union.

- **`url: config.getOrThrow<string>('DATABASE_URL'),`**
  Đúng biến bước 3. `getOrThrow` dừng boot nếu quên `.env`. Generic `<string>` chỉ là kiểu TS, không kiểm tra định dạng URL. URL sai user thì lỗi đến từ Postgres lúc mở kết nối, vẫn trong lúc boot.

- **`autoLoadEntities: true,`**
  Nạp mọi entity đã `forFeature` trong các module được import. Không liệt kê entity một lần nữa trong `forRoot`. Quên `forFeature` thì entity không có trong DataSource dù file class tồn tại.

- **`synchronize: false,`**
  Không `ALTER` bảng lúc boot (xem 1.2). Khóa này là quyết định của dự án, không phải tạm thời. Đừng bật `true` cho "nhanh một lần" rồi quên tắt: lần đó có thể đã sửa database mà không có file migration.

- **`logging: ['error'],`**
  Chỉ log câu SQL lỗi. `logging: true` in mọi câu, ồn khi bạn đã có nhiều request. Khi cần soi một câu QueryBuilder ở bài 05, tạm thêm `'query'` rồi bỏ lại.

- **`UsersModule,`**
  Phần tử trong `imports`. Module không được import thì `forFeature` bên trong không chạy, `autoLoadEntities` không thấy `UserEntity`, và repository không tồn tại trong DI.

Tạo `api/src/modules/users/users.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {}
```

Tạo `api/src/modules/users/users.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UserEntity } from '../../database/entities/user.entity.js';
import { UsersService } from './users.service.js';

@Module({
  imports: [TypeOrmModule.forFeature([UserEntity])],
  providers: [UsersService],
  exports: [UsersService, TypeOrmModule],
})
export class UsersModule {}
```

Giải thích từng dòng:

- **`@Injectable()`** và **`export class UsersService {}`**
  Class rỗng, có mặt để module đăng ký provider. Bài 03 đổ hàm đăng ký vào đây hoặc vào `AuthService`. Decorator `@Injectable()` cho phép Nest tạo instance. Class không decorator thì không đưa vào `providers` được.

- **`import { UserEntity } from '../../database/entities/user.entity.js';`**
  Đuôi `.js`. Hai dấu `..` vì file nằm trong `modules/users/`. Module này chỉ nhận entity của người dùng. Mảng `entities` trong `index.ts` là danh sách cho CLI (`data-source.ts`), không phải danh sách nhét vào mọi module. Thêm bảng ở bài sau nghĩa là thêm class vào mảng đó **và** `forFeature` ở đúng module nghiệp vụ. Quên một trong hai cửa thì cửa đó không thấy bảng (mục 1.3).

- **`imports: [TypeOrmModule.forFeature([UserEntity])]`**
  Đăng ký `Repository<UserEntity>` trong module này. `forRoot` mở kết nối; `forFeature` đăng ký repository trên kết nối đó. `autoLoadEntities` chỉ nạp class xuất hiện ở một `forFeature` nào đó. Đưa cả mảng `entities` vào đây thì sau này `UsersModule` vô tình sở hữu repository của lớp học.

- **`providers: [UsersService]`**
  Service của module. Chưa có controller users. Chưa cần HTTP để có bảng.

- **`exports: [UsersService, TypeOrmModule]`**
  Module khác (auth, bài 03) import `UsersModule` rồi inject `UsersService` và repository user. Export `TypeOrmModule` thì repository đăng ký bởi `forFeature` dùng được ở module nhập vào. Không export thì auth không inject được `Repository<UserEntity>` dù đã import `UsersModule`.

- **`export class UsersModule {}`**
  Class giá treo cho `@Module`, giống mọi module Nest. `AppModule` import đúng tên class này.

Xóa `api/src/modules/.gitkeep` nếu còn.

**Kết quả mong đợi:** `npm run start:dev` trong `api/` log đã khởi động, **không** có dòng SQL `CREATE TABLE`. Tắt Postgres (`docker compose stop postgres`) rồi start API thì boot lỗi kết nối. Bật lại Postgres, API kết nối được. Đó là dấu hiệu `getOrThrow` đã lấy đúng URL và `synchronize` không tạo bảng âm thầm.

**Ý nghĩa:** process API giờ là khách của Postgres, nhưng schema vẫn trống cho đến khi CLI chạy migration. Hai việc tách bạch.

```bash
git add api/src
git commit -m "bai-02 buoc-5: noi nest voi postgres synchronize false"
```

---

### Bước 6: `data-source.ts` cho CLI

**Mục đích:** một `DataSource` thứ hai, cùng URL và cùng entity, để lệnh migration chạy ngoài `NestFactory` (xem 1.3).

Tạo `api/src/database/data-source.ts`:

```typescript
import 'reflect-metadata';
import { DataSource } from 'typeorm';
import { config } from 'dotenv';
import { fileURLToPath } from 'node:url';
import { dirname, join } from 'node:path';
import { entities } from './entities/index.js';

config();

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

export default new DataSource({
  type: 'postgres',
  url: process.env.DATABASE_URL,
  entities,
  migrations: [join(__dirname, 'migrations', '*{.ts,.js}')],
  synchronize: false,
});
```

Giải thích từng dòng:

- **`import 'reflect-metadata';`**
  Import để kích hoạt thư viện, không lấy tên nào ra. CLI không đi qua `NestFactory`, nên không ai import hộ thư viện này trước khi decorator của entity chạy. Đặt dòng đầu file. Thiếu nó, `migration:generate` có thể không đọc được kiểu cột.

- **`import { DataSource } from 'typeorm';`**
  Lớp kết nối mà cờ `-d` của CLI nhận. Default export phía dưới là một instance, không phải class.

- **`import { config } from 'dotenv';`**
  Hàm đọc file `.env` vào `process.env`. Tên hàm là `config`, đừng nhầm với `ConfigService` của Nest. CLI không có `ConfigService`.

- **`import { fileURLToPath } from 'node:url';`**
  Đổi `import.meta.url` thành đường dẫn file. Tiền tố `node:` là module có sẵn của Node, không phải gói npm. ESM không có biến sẵn `__filename`.

- **`import { dirname, join } from 'node:path';`**
  `dirname` lấy thư mục chứa file. `join` ghép đường dẫn đúng dấu phân cách của Windows và Linux. Đừng ghép bằng chuỗi `'\\migrations'` rồi mới phát hiện CI Ubuntu không hiểu.

- **`import { entities } from './entities/index.js';`**
  Mảng cho CLI. Đuôi `.js`. `UsersModule` không import mảng này; nó `forFeature` riêng `UserEntity`. Thêm entity mà chỉ sửa mảng thì migration thấy bảng mới, còn Nest thì chưa có repository cho đến khi đúng module `forFeature` class đó.

- **`config();`**
  Nạp `.env` ngay khi file được import. `dotenv` mặc định tìm `.env` ở **thư mục làm việc hiện tại**, không phải thư mục của file. Vì vậy mọi lệnh `npx typeorm` ở bài này chạy **trong** `api/`, nơi có `api/.env`. Đứng ở gốc repo mà trỏ `-d api/src/database/data-source.ts` thì `DATABASE_URL` có thể trống.

- **`const __filename = fileURLToPath(import.meta.url);`**
  Đường dẫn tuyệt đối tới `data-source.ts` lúc dev, hoặc `data-source.js` trong `dist/` sau build. `import.meta.url` luôn là file đang thực thi.

- **`const __dirname = dirname(__filename);`**
  Thư mục `database/`. Biến đặt tên `__dirname` chỉ để dễ đọc với người quen CommonJS. Nó không phải biến toàn cục ESM.

- **`export default new DataSource({`**
  CLI mặc định tìm default export. Named export `export const dataSource` thì phải cấu hình thêm. Giữ default cho đúng cờ `-d` mà tài liệu TypeORM dùng.

- **`type: 'postgres',`**
  Cùng loại với `forRootAsync`. Hai cửa lệch `type` thì một bên nói Postgres, một bên nói driver khác, migration và app không nhìn cùng server.

- **`url: process.env.DATABASE_URL,`**
  Cùng biến với Nest. Ở đây là `process.env` vì không có `ConfigService`. `config()` ở trên phải chạy trước dòng này. Trong file, `new DataSource` nằm sau `config()`, đúng thứ tự.

- **`entities,`**
  Viết tắt của `entities: entities`. CLI so các class này với database hiện tại khi generate. Thiếu `UserEntity` trong mảng thì generate không tạo bảng `users`.

- **`migrations: [join(__dirname, 'migrations', '*{.ts,.js}')],`**
  Mọi file trong `database/migrations/`. `{.ts,.js}` để lúc dev CLI đọc `.ts`, lúc chạy bản build đọc `.js`. Đường dẫn tính từ file data-source, không tính từ chỗ bạn đứng trong shell. Glob không khớp thì `migration:run` báo không có migration nào, dù file đang nằm trên đĩa.

- **`synchronize: false,`**
  CLI cũng không được tự sửa schema. Generate chỉ **viết file**. Run chỉ chạy file. Không có đường nào `ALTER` ngầm.

Tạo folder `api/src/database/migrations` (để trống cũng được đến bước 7).

**Kết quả mong đợi:** file tồn tại. Chưa chạy lệnh typeorm ở bước này. Nếu bạn muốn thử nạp file:

```bash
cd api
npx typeorm schema:log -d src/database/data-source.ts
```

Lệnh in các câu SQL TypeORM **muốn** chạy để khớp entity với DB trống (có `CREATE TABLE "users"`). Nó không thực thi các câu đó. Đó là bằng chứng data-source nhìn thấy `UserEntity` và nối được Postgres. Nếu báo thiếu `DATABASE_URL`, bạn không đứng trong `api/` hoặc `.env` chưa có dòng URL.

**Ý nghĩa:** app Nest và CLI là hai process, hai lần tạo kết nối, một mô tả schema. Sửa entity mà quên mảng `entities` thì một trong hai cửa bị mù.

```bash
git add api/src/database/data-source.ts
git commit -m "bai-02 buoc-6: data-source cho typeorm cli"
```

---

### Bước 7: Migration đầu tiên

**Mục đích:** sinh file migration từ khác biệt giữa entity và database trống, đọc file, rồi áp lên Postgres.

Trong `api/`, Postgres đang chạy:

```bash
npx typeorm migration:generate -d src/database/data-source.ts src/database/migrations/CreateUsers
npx typeorm migration:run -d src/database/data-source.ts
```

Giải thích từng tham số:

- **`npx typeorm`**
  Binary CLI trong `api/node_modules`. Không cài typeorm global, để khóa đúng bản trong `package-lock.json`.

- **`migration:generate`**
  So entity với database, viết file `up`/`down` cho phần khác. Không sửa database. Database trống nên file sẽ `CREATE TABLE "users"` và bảng lịch sử migration nếu chưa có.

- **`-d src/database/data-source.ts`**
  Trỏ file bước 6. Mọi lệnh migration trong khóa học đều có cờ này. Quên `-d` thì CLI không biết nối vào đâu.

- **`src/database/migrations/CreateUsers`**
  Đường dẫn và tên. CLI thêm timestamp phía trước, ví dụ `1730000000000-CreateUsers.ts`. Đừng sửa timestamp. Tên `CreateUsers` để người đọc lịch sử biết file này tạo bảng user.

- **`migration:run`**
  Chạy mọi file trong thư mục migrations mà bảng `migrations` chưa ghi nhận. Lần đầu nó tạo bảng `migrations` rồi chạy `CreateUsers`. Chạy lại lần hai thì không làm gì thêm, vì đã ghi nhận.

Mở file vừa sinh. Kiểm tra tên cột: `full_name`, `email`, `role`, `password_hash`, `created_at`, khóa chính `id`, unique trên `email`. Nếu thấy cột `fullName`, entity đã quên `name: 'full_name'`. Sửa entity, rồi trên database còn trống:

```bash
npx typeorm migration:revert -d src/database/data-source.ts
```

Xóa file migration sai, generate lại, run lại. Đừng sửa tay file cho "qua" rồi để entity và SQL lệch nhau. Generate là bản ghi của entity; sửa tay một bên là bắt đầu lệch.

Kiểm tra:

```bash
docker compose exec postgres psql -U tutorspace -d tutorspace -c "\dt"
```

Lệnh này chạy từ **gốc repo** (nơi có `docker-compose.yml`). Nếu shell vẫn ở `api/`, dùng `docker compose -f ../docker-compose.yml exec ...` hoặc `cd ..` trước.

- **`exec postgres`**
  Chạy lệnh trong container service `postgres`.

- **`psql -U tutorspace -d tutorspace`**
  Client Postgres, user và database đúng compose. `-c` chạy một câu rồi thoát.

- **`\dt`**
  Liệt kê bảng schema `public`.

**Kết quả mong đợi:** có `users` và `migrations`. `\d users` cho thấy `full_name`, `password_hash`, `created_at`.

**Ý nghĩa:** bảng do file trong Git tạo ra, không do lần khởi động Nest. Bạn review được diff schema như review code.

```bash
git add api/src/database/migrations
git commit -m "bai-02 buoc-7: migration tao bang users"
```

---

### Bước 8: Health check

**Mục đích:** một route chứng minh request HTTP đi từ Nest xuống Postgres và đếm được bảng `users`. Cùng URL qua rewrite của Next.

Trong `api/`:

```bash
npx nest g module health modules
npx nest g controller health modules --flat
```

Nếu bản CLI của bạn không nhận đối số `modules` như trên, tạo tay hai file ở đúng đường dẫn bên dưới và thêm `HealthModule` vào `imports` của `AppModule`. Đường dẫn chuẩn của khóa học là `api/src/modules/health/`, không phải `api/src/health/`.

`api/src/modules/health/health.controller.ts`:

```typescript
import { Controller, Get } from '@nestjs/common';
import { DataSource } from 'typeorm';

@Controller('health')
export class HealthController {
  constructor(private readonly dataSource: DataSource) {}

  @Get()
  async check() {
    const users = await this.dataSource.getRepository('users').count();
    return { ok: true, users };
  }
}
```

`api/src/modules/health/health.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { HealthController } from './health.controller.js';

@Module({
  controllers: [HealthController],
})
export class HealthModule {}
```

Nhớ đuôi `.js` nếu CLI sinh import không đuôi. Thêm `HealthModule` vào mảng `imports` của `AppModule`.

Giải thích controller:

- **`import { Controller, Get } from '@nestjs/common';`**
  Decorator route. Không lấy từ `typeorm`. Controller chỉ nhận HTTP; câu đếm nằm trong method này **một lần** vì đây là route kiểm tra sống còn, chưa có repository nghiệp vụ.

- **`import { DataSource } from 'typeorm';`**
  Kết nối Nest đã tạo ở `forRootAsync`. Inject cả kết nối, không mở thêm connection riêng. `getRepository('users')` tìm metadata đã nạp tên bảng `users`.

- **`@Controller('health')`**
  Path của class. Cộng prefix toàn cục bài 01, URL là `/api/health`. Không viết `@Controller('api/health')` vì `api` đã là prefix, viết thêm sẽ thành `/api/api/health`.

- **`constructor(private readonly dataSource: DataSource) {}`**
  Parameter property: vừa tham số vừa thuộc tính `this.dataSource`. Nest thấy kiểu `DataSource` và đưa đúng instance `forRoot` đã tạo. `private readonly` không cho class khác gán lại kết nối.

- **`@Get()`**
  `GET /api/health`, không thêm đoạn path. Method `check` không cần body.

- **`async check()`**
  `async` vì `count()` là Promise. Nest đợi Promise này trước khi gửi response. Quên `await` thì response thành object Promise, JSON hỏng, và lỗi SQL đến sau khi đã trả 200.

- **`const users = await this.dataSource.getRepository('users').count();`**
  Đếm số dòng bảng `users`. Bảng mới thì `0`. Tên `'users'` khớp `@Entity({ name: 'users' })`. Đây là chỗ **duy nhất** được đếm thô bằng `DataSource` để biết database còn trả lời. Mọi truy vấn nghiệp vụ từ bài 05 đi qua class repository, không inject `DataSource` vào controller nghiệp vụ.

- **`return { ok: true, users };`**
  JSON tạm. Bài 04 bọc mọi response thành `{ data: ... }`, lúc đó body health đổi thành `{ data: { ok: true, users: 0 } }`. Cố ý. Đừng gắn format đó từ bây giờ rồi không thấy interceptor bài 04 làm gì.

**Kết quả mong đợi:** API đang chạy.

```bash
curl http://localhost:3001/api/health
curl http://localhost:3000/api/health
```

Cả hai trả `{"ok":true,"users":0}`. Web dev server phải đang chạy thì curl cổng 3000 mới có rewrite. Nếu 3001 được mà 3000 không, lỗi ở rewrite bài 01. Nếu ngược lại, lỗi ở Nest hoặc Postgres.

**Ý nghĩa:** một request đã đi trình duyệt (hoặc curl) → Next → Nest → Postgres → JSON. Web không import `typeorm`. Route này còn là URL cho uptime monitor ở bài deploy.

```bash
git add api/src
git commit -m "bai-02 buoc-8: health check dem bang users"
```

---

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-02.md`](./tra-loi/bai-02.md), rồi:

```bash
git add docs/tra-loi/bai-02.md
git commit -m "bai-02 buoc-9: tra loi cau hoi kiem tra"
git tag bai-02
```

1. `synchronize: true` làm gì lúc app khởi động? Vì sao dự án cấm, kể cả trên máy dev?
2. `@PrimaryGeneratedColumn()` sinh cột kiểu gì trong PostgreSQL? Ai cấp giá trị `id` khi đăng ký user?
3. Khi nào `migration:generate`, khi nào bạn viết file migration tay? Sửa tay file vừa generate rồi để nguyên entity thì lệch chỗ nào?
4. Vì sao CLI cần `data-source.ts` trong khi Nest đã có `TypeOrmModule.forRootAsync`? Hai cửa lệch nhau ở đâu nếu bạn thêm entity mà chỉ sửa một file?
5. `reflect-metadata` và `emitDecoratorMetadata` mỗi cái đứng ở tầng nào? Thiếu metadata thì triệu chứng là gì, khác gì thiếu `@Column`?
6. `GET /api/health` đếm user bằng `DataSource` trong controller. Vì sao bài này cho phép, và từ bài nào thì truy vấn nghiệp vụ không được viết kiểu đó?
7. `DATABASE_URL` nằm ở `api/.env`. Chuyện gì xảy ra với bí mật đó nếu ai đó đặt cùng chuỗi vào biến `NEXT_PUBLIC_DATABASE_URL` bên `web/`?

## Checklist

- [ ] `docker compose ps` thấy postgres và redis
- [ ] Bảng `users` có cột snake_case, do `migration:run` tạo
- [ ] `synchronize` là `false` cả ở `AppModule` lẫn `data-source.ts`
- [ ] `GET :3001/api/health` và `GET :3000/api/health` đều `{"ok":true,"users":0}`
- [ ] `web/` không phụ thuộc `typeorm`
- [ ] Câu trả lời nằm trong `docs/tra-loi/bai-02.md`

Xong thì nhắn **"xong bài 02"**. Bài 03: đăng ký, đăng nhập, JWT trong cookie httpOnly, Google.
