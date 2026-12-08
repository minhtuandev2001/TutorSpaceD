# Bài 03 – Đăng ký và đăng nhập

**Mục tiêu:** tạo được tài khoản bằng email và mật khẩu, đăng nhập bằng email hoặc Google, và đọc được người dùng hiện tại. Web không băm mật khẩu và không giữ `JWT_SECRET`.

```
  Trình duyệt ──POST /api/auth/login──► Next :3000 ──rewrite──► Nest :3001
                                                    │
                         Set-Cookie: access_token   │  bcrypt so sánh
                         (httpOnly, host của web)   │  JwtService ký { sub, role }
                                                    ▼
                                               bảng users
                                               password_hash | NULL nếu Google
```

- Cookie do **Nest** đặt, trên response đi qua rewrite, nên trình duyệt gắn cookie với `localhost:3000`.
- `GET /api/auth/me` đọc cookie đó, tải user từ database, trả hồ sơ không có `passwordHash`.

Bài này chia hai file:

- File này: lý thuyết, bước 1 và bước 2 (gói, đăng ký).
- [bai-03-auth-dang-ky-dang-nhap01.md](./bai-03-auth-dang-ky-dang-nhap01.md): bước 3 đến hết (cookie, Google, trang web, câu hỏi).

---

## Phần 1 – Lý thuyết

### 1.1. Không lưu mật khẩu

Bảng `users` có cột `password_hash`, không có cột mật khẩu. Khi đăng ký, API đưa mật khẩu qua **bcrypt** rồi mới `INSERT`. Bcrypt là hàm một chiều: cùng một mật khẩu mỗi lần hash ra một chuỗi khác (vì có muối ngẫu nhiên), và không có phép tính ngược ra mật khẩu.

`bcrypt.hash(password, 10)` tạo chuỗi. Số `10` là số vòng (cost). Tăng vòng thì chậm hơn, khó brute-force hơn. `bcrypt.compare(password, hash)` kiểm tra lúc đăng nhập. Không so sánh `password === passwordHash`: hai hash của cùng mật khẩu không bằng nhau từng ký tự, và so sánh chuỗi còn lộ thời gian so sánh nếu bạn tự viết.

Dùng **bcryptjs**, bản thuần JavaScript. Gói `bcrypt` native phải biên dịch trên máy, hay gãy trên Windows. bcrypt chỉ dùng 72 byte đầu của mật khẩu. DTO chặn `MaxLength(72)` để người dùng không tưởng chuỗi dài hơn thì an toàn hơn.

### 1.2. JWT nằm trong cookie httpOnly

Sau khi mật khẩu đúng, API ký một **JWT**: chuỗi ba phần, phần giữa là payload JSON (`sub` là id user, `role` là role lúc ký), phần cuối là chữ ký HMAC bằng `JWT_SECRET`. Ai cũng đọc được payload (nó chỉ là base64). Ai không có secret thì không sửa được payload mà chữ ký còn khớp.

Chuỗi đó không trả trong JSON cho JavaScript giữ trong `localStorage`. API đặt cookie:

| Thuộc tính | Giá trị | Việc nó làm |
| --- | --- | --- |
| tên | `access_token` | Đúng tên `JwtStrategy` sẽ đọc |
| `httpOnly` | `true` | JavaScript trên trang không đọc được. XSS không lấy token đi gọi API từ máy khác |
| `sameSite` | `lax` | Trình duyệt gửi cookie khi người dùng được điều hướng vào site, và không gửi kèm request nhúng tùy tiện từ site khác |
| `secure` | `true` chỉ khi production | Localhost dùng HTTP. Production chỉ gửi cookie trên HTTPS |
| `path` | `/` | Mọi path trên host web đều kèm cookie |
| `maxAge` | 7 ngày | Khớp hạn JWT `7d` |

httpOnly chặn script đọc token. Nó **không** chặn request giả mạo từ chính trình duyệt của nạn nhân (CSRF) nếu site khác lừa trình duyệt gửi cookie. `sameSite: 'lax'` thu hẹp cửa đó. Khóa học không thêm CSRF token ở bài này.

### 1.3. Ba strategy của Passport

Passport là nơi gắn các cách "chứng minh bạn là ai". Mỗi strategy là một class. Nest bọc chúng bằng `AuthGuard('tên')`.

| Strategy | Tên guard | Làm gì |
| --- | --- | --- |
| `passport-local` | `local` | Đọc `email` + `password` trong body, so bcrypt |
| `passport-jwt` | `jwt` | Đọc cookie `access_token`, kiểm chữ ký, tải user |
| `passport-google-oauth20` | `google` | Đưa trình duyệt sang Google rồi nhận profile về |

Guard **local** chỉ đứng trên `POST /login`. Guard **jwt** đứng trên route cần biết bạn là ai (`/me`, sửa hồ sơ). Route đăng ký không có guard: người chưa có cookie vẫn phải gọi được.

`JwtStrategy.validate` nhận payload đã giải mã. Nó dùng `payload.sub` để `SELECT` user. Role trả về cho phần còn lại của request là role **trong database**, không phải `payload.role`. Gia sư bị hạ xuống học sinh thì token cũ vẫn ghi `tutor` cho đến khi hết hạn; request tiếp theo vẫn thấy role mới vì vừa đọc bảng `users`. Token chỉ là chìa tìm id.

### 1.4. Vì sao không dùng Auth.js trên Next

Auth.js (NextAuth) muốn giữ session trong app Next. Mật khẩu, role, và các bảng lớp nằm trong Postgres của API. Nếu Next cũng ký session, có hai nơi quyết định "ai đang đăng nhập". Khóa học chốt một nơi ký: Nest. Web là trang. Middleware Next chỉ nhìn **cookie có mặt hay không** để đẩy về `/login`. Nó không có `JWT_SECRET`, không tự verify chữ ký. 401 và 403 là việc của Nest, từ bài 04 trở đi là Guard.

### 1.5. Callback Google đi vào cổng 3000

Google chuyển trình duyệt về `GOOGLE_CALLBACK_URL`. URL đó phải là host của **web** (`http://localhost:3000/api/auth/google/callback`). Next rewrite sang Nest. `Set-Cookie` trên response đó thuộc `localhost:3000`. Nếu callback trỏ thẳng `localhost:3001`, cookie thuộc API, trang Next không gửi kèm cookie đó, và bạn vừa đăng nhập Google xong vẫn như chưa đăng nhập.

User tạo từ Google có `role: 'student'` và `passwordHash` null. Tự khai "tôi là gia sư" ngay trên màn hình đồng ý của Google thì quá dễ. Muốn role gia sư thì đăng ký bằng form (bước 2), nơi người dùng chủ động chọn role. Email đã tồn tại thì Google đăng nhập vào đúng user đó, giữ role cũ, không tạo dòng thứ hai (cột email unique).

### 1.6. Thứ tự 409 và unique

Service tìm email trước khi insert. Có rồi thì `ConflictException` (HTTP 409) với câu "Email đã được dùng". Unique của Postgres vẫn là lưới cuối. Lỗi driver khi đụng unique khó đọc hơn 409. Kiểm tra trước không thay unique: hai request đồng thời vẫn có thể cùng thấy "chưa có email" rồi một trong hai bị Postgres từ chối. Bài này chấp nhận lưới unique cho trường hợp hiếm đó; bài 06 mới dùng transaction cho đường vào lớp.

---

## Phần 2 – Thực hành

API bài 02 đang nối Postgres, bảng `users` đã có. Làm trong `api/` trừ khi bước nói sang `web/`.

---

### Bước 1: Cài auth và đọc cookie

**Mục đích:** đưa Passport, JWT, bcrypt, cookie-parser vào `api/`, và khai báo biến bí mật trước khi viết strategy.

```bash
cd api
npm i @nestjs/passport @nestjs/jwt passport passport-local passport-jwt passport-google-oauth20 bcryptjs cookie-parser
npm i -D @types/passport-local @types/passport-jwt @types/passport-google-oauth20 @types/bcryptjs @types/cookie-parser
```

| Gói | Việc |
| --- | --- |
| `@nestjs/passport`, `passport` | Gắn strategy vào DI và `AuthGuard` |
| `@nestjs/jwt` | `JwtModule`, `JwtService.signAsync` |
| `passport-local`, `passport-jwt`, `passport-google-oauth20` | Ba cách chứng minh danh tính ở mục 1.3 |
| `bcryptjs` | Hash và compare, không biên dịch native |
| `cookie-parser` | Đổi header `Cookie` thành `req.cookies` để strategy JWT đọc |
| các `@types/*` | Chỉ kiểu TypeScript, `devDependencies` |

Thêm vào `api/.env` và `api/.env.example`. `JWT_SECRET` trong example là chuỗi giả. Trên máy bạn, đổi thành một chuỗi dài ngẫu nhiên trước khi gọi login thật. Không đưa secret sang `web/.env`.

```bash
JWT_SECRET=doi-thanh-chuoi-dai-ngau-nhien
JWT_EXPIRES=7d
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=http://localhost:3000/api/auth/google/callback
WEB_PUBLIC_URL=http://localhost:3000
```

- **`JWT_SECRET`**
  Khóa HMAC. Lộ secret là ai cũng ký token giả. Example chỉ để bạn nhớ tên biến. File `.env` thật không commit.

- **`JWT_EXPIRES=7d`**
  Hạn ghi trong token. Cookie `maxAge` ở bước 3 cũng là 7 ngày. Hai hạn lệch nhau thì một trong hai hết trước, người dùng bị 401 trong khi cookie vẫn còn hoặc ngược lại.

- **`GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`**
  Lấy từ Google Cloud Console khi bạn bật OAuth. Để trống vẫn làm được đăng ký và đăng nhập mật khẩu. Nút Google chỉ chạy sau khi điền và khai đúng callback URL.

- **`GOOGLE_CALLBACK_URL`**
  Đúng URL cổng 3000 ở mục 1.5. Khai cùng URL trong console của Google. Sai một ký tự thì Google từ chối redirect.

- **`WEB_PUBLIC_URL`**
  Nơi API `redirect` sau Google: `/tutor` hoặc `/student` trên Next, không phải URL nội bộ cổng 3001.

Mở `api/src/main.ts`. Thêm import và `app.use(cookieParser())` **sau** `enableCors`, **trước** `listen`:

```typescript
import cookieParser from 'cookie-parser';
```

```typescript
  app.use(cookieParser());
  await app.listen(process.env.PORT ?? 3001);
```

Giải thích:

- **`import cookieParser from 'cookie-parser';`**
  Middleware Express. `tsconfig` của Nest có `esModuleInterop`, nên default import được. Nó không phải gói Nest. Không gắn thì `req.cookies` là `undefined`, strategy JWT luôn coi như không có token, mọi route bảo vệ trả 401 dù bạn vừa login.

- **`app.use(cookieParser());`**
  Đứng trước `listen` để mọi request đã có `req.cookies` khi guard chạy. Đứng sau `listen` thì dòng đó không bao giờ chạy. Không cần đứng trước `ValidationPipe`: pipe đọc body, parser đọc header cookie, hai việc độc lập.

**Kết quả mong đợi:** `npm run start:dev` vẫn boot. Chưa có route `/api/auth`. `api/.env.example` có `JWT_SECRET`. `web/.env` không có khóa đó.

**Ý nghĩa:** bí mật ký token và mã bcrypt sống trong process API. Web chưa đổi.

```bash
git add api/package.json api/package-lock.json api/.env.example api/src/main.ts
git commit -m "bai-03 buoc-1: cai passport jwt bcrypt cookie-parser"
```

---

### Bước 2: Đăng ký

**Mục đích:** `POST /api/auth/register` nhận DTO, từ chối email trùng bằng 409, lưu hash, trả `{ id }` không có hash.

#### 2.1. Repository

Tạo `api/src/modules/users/users.repository.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { UserEntity, UserRole } from '../../database/entities/user.entity.js';

@Injectable()
export class UsersRepository {
  constructor(
    @InjectRepository(UserEntity)
    private readonly repo: Repository<UserEntity>,
  ) {}

  findByEmail(email: string) {
    return this.repo.findOne({ where: { email } });
  }

  findById(id: number) {
    return this.repo.findOne({ where: { id } });
  }

  create(input: {
    fullName: string;
    email: string;
    role: UserRole;
    passwordHash: string | null;
  }) {
    const user = this.repo.create({
      fullName: input.fullName,
      email: input.email,
      role: input.role,
      passwordHash: input.passwordHash ?? undefined,
    });
    return this.repo.save(user);
  }
}
```

Giải thích từng dòng:

- **`@Injectable()`**
  Nest được phép tạo class này và inject vào `AuthService`. Quên decorator thì khai báo trong `providers` sẽ lỗi lúc boot, không phải lúc gọi register.

- **`@InjectRepository(UserEntity)`**
  Token DI của repository do `TypeOrmModule.forFeature([UserEntity])` đăng ký ở bài 02. Không có decorator này, Nest thấy kiểu `Repository<UserEntity>` nhưng không chắc bạn muốn repository của entity nào khi sau này có nhiều `Repository<...>` cùng kiểu generic. Token tường minh hơn kiểu generic.

- **`private readonly repo: Repository<UserEntity>`**
  Parameter property. Mọi câu SQL user của bài này đi qua `this.repo`, không qua `dataSource.query`. `readonly` chặn gán lại repository giữa chừng.

- **`findByEmail`**
  `findOne` trả entity hoặc `null`, không ném lỗi khi không thấy. Đăng ký cần `null` để biết email còn trống. `findOneByOrFail` thì biến "chưa có email" thành exception, sai nghĩa với bước kiểm tra 409.

- **`findById`**
  Dùng ở strategy JWT bước 3. Cùng lý do trả `null`: user đã bị xóa thì strategy đổi thành 401, không để TypeORM ném 500.

- **`create`**
  `repo.create` chỉ tạo object, chưa `INSERT`. `save` mới ghi. Tách hai bước để chỗ gọi truyền hash đã tính, không truyền mật khẩu thô. `passwordHash: null` (Google) đổi thành `undefined` để cột nullable để trống; `null` đưa vào `create` cũng được với cột `nullable: true`. Giữ một cách cho khỏi lẫn.

Sửa `api/src/modules/users/users.module.ts` để repository có trong DI. Giữ `forFeature` như bài 02:

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UserEntity } from '../../database/entities/user.entity.js';
import { UsersRepository } from './users.repository.js';
import { UsersService } from './users.service.js';

@Module({
  imports: [TypeOrmModule.forFeature([UserEntity])],
  providers: [UsersService, UsersRepository],
  exports: [UsersService, UsersRepository, TypeOrmModule],
})
export class UsersModule {}
```

- **`providers: [UsersService, UsersRepository]`**
  Cả hai class đều `@Injectable()`. Thiếu `UsersRepository` trong mảng thì `AuthService` không được Nest tạo repository, dù file repository tồn tại trên đĩa.

- **`exports` gồm `UsersRepository`**
  `AuthModule` import `UsersModule` rồi mới inject được repository. Export không làm repository thành API công khai trên HTTP. Nó chỉ mở DI cho module khác.

#### 2.2. DTO

Tạo `api/src/modules/auth/dto/register.dto.ts`:

```typescript
import { IsEmail, IsIn, IsString, MaxLength, MinLength } from 'class-validator';

export class RegisterDto {
  @IsString()
  @MinLength(2)
  @MaxLength(120)
  fullName: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(72)
  password: string;

  @IsIn(['tutor', 'student'])
  role: 'tutor' | 'student';
}
```

Giải thích từng dòng:

- **`import { IsEmail, IsIn, IsString, MaxLength, MinLength } from 'class-validator';`**
  Decorator mà `ValidationPipe` bài 01 đã bật toàn cục sẽ chạy. Không import từ `zod`. Web được dùng zod để báo lỗi sớm trên form; API không đọc schema zod. Hai lớp độc lập, server là nơi chốt.

- **`export class RegisterDto`**
  Class, không phải interface. Interface bị xóa khi biên dịch, decorator không còn chỗ bám, pipe không kiểm tra được gì. Pipe cần class thật.

- **`@IsString()` `@MinLength(2)` `@MaxLength(120)` trên `fullName`**
  Chuỗi từ 2 đến 120 ký tự, khớp `varchar(120)` của cột `full_name`. Ba decorator cùng áp lên một thuộc tính. Thiếu `@IsString`, một số JSON kiểu số có thể lọt tùy cấu hình transform.

- **`@IsEmail()` trên `email`**
  Từ chối `khong-phai-email` bằng 400 trước khi đụng unique index. `@IsEmail` không đổi hoa thường. Bài này lưu đúng chuỗi đã qua kiểm tra.

- **`@MinLength(8)` `@MaxLength(72)` trên `password`**
  Ngắn hơn 8 ký tự thì 400, chưa hash. Dài hơn 72 thì 400, vì bcrypt bỏ phần dư và tạo cảm giác an toàn giả (mục 1.1). Mật khẩu không có cột riêng; nó chỉ sống trong DTO đến khi service hash xong.

- **`@IsIn(['tutor', 'student'])`**
  Chỉ hai role của `UserRole`. Gửi `"admin"` là 400. `forbidNonWhitelisted` từ chối field lạ như `teacherId` hay `passwordHash`: client không được tự ghi hash hoặc tự gán id người khác.

#### 2.3. Service và controller

Tạo `api/src/modules/auth/auth.service.ts`:

```typescript
import { ConflictException, Injectable } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import bcrypt from 'bcryptjs';
import { UsersRepository } from '../users/users.repository.js';
import { UserEntity } from '../../database/entities/user.entity.js';
import { RegisterDto } from './dto/register.dto.js';

@Injectable()
export class AuthService {
  constructor(
    private readonly users: UsersRepository,
    private readonly jwt: JwtService,
  ) {}

  async register(dto: RegisterDto) {
    const existing = await this.users.findByEmail(dto.email);
    if (existing) {
      throw new ConflictException('Email đã được dùng');
    }
    const passwordHash = await bcrypt.hash(dto.password, 10);
    const user = await this.users.create({
      fullName: dto.fullName,
      email: dto.email,
      role: dto.role,
      passwordHash,
    });
    return { id: user.id };
  }

  sign(user: UserEntity) {
    return this.jwt.signAsync({ sub: user.id, role: user.role });
  }
}
```

Giải thích những dòng quyết định hành vi:

- **`constructor(... users, jwt)`**
  Repository để đọc và ghi user. `JwtService` để bước 3 ký token. `register` chưa gọi `sign`: đăng ký xong người dùng vẫn phải login, cookie chưa đặt. Tách hai việc để response 201 không vô tình mở phiên.

- **`findByEmail` rồi `ConflictException`**
  409 trước khi `INSERT` (mục 1.6). `ConflictException` là exception có sẵn của Nest, map sẵn HTTP 409. Đừng `throw new Error(...)`: cái đó thành 500, client không phân biệt được email trùng với lỗi server.

- **`bcrypt.hash(dto.password, 10)`**
  `await` vì hash tốn CPU và API của bcryptjs trả Promise. Số `10` là cost. Kết quả gán vào biến tên `passwordHash`, rồi chỉ biến đó được đưa vào `create`. `dto.password` không xuất hiện trong object trả về.

- **`return { id: user.id }`**
  Không trả `user` nguyên entity. Entity có `passwordHash`. Một field thừa trong JSON là lộ hash. Bài 04 bọc thành `{ data: { id } }`. Bây giờ body là `{ id }` trần, để bạn thấy interceptor sau này thêm lớp bọc.

- **`sign`**
  Payload có `sub` và `role`. `role` trong token **không** được guard dùng để phân quyền (mục 1.3). Vẫn ký kèm để debug khi bạn giải mã token trên [một công cụ local]. Phương thức này để controller login gọi, không để client gọi trực tiếp.

Tạo `api/src/modules/auth/auth.controller.ts`:

```typescript
import { Body, Controller, Post } from '@nestjs/common';
import { AuthService } from './auth.service.js';
import { RegisterDto } from './dto/register.dto.js';

@Controller('auth')
export class AuthController {
  constructor(private readonly auth: AuthService) {}

  @Post('register')
  register(@Body() dto: RegisterDto) {
    return this.auth.register(dto);
  }
}
```

- **`@Controller('auth')`**
  Cộng prefix `api`, URL là `/api/auth/...`. Không viết `'api/auth'`.

- **`@Post('register')`**
  `POST /api/auth/register`. GET sẽ không vào method này. Đăng ký có tác dụng phụ (ghi database) nên không dùng GET.

- **`@Body() dto: RegisterDto`**
  Pipe toàn cục kiểm tra body theo class. Sai thì 400, `register` trong service không chạy, bcrypt không chạy. Đúng thì object chỉ còn các field của DTO.

Tạo `api/src/modules/auth/auth.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { ConfigService } from '@nestjs/config';
import { UsersModule } from '../users/users.module.js';
import { AuthController } from './auth.controller.js';
import { AuthService } from './auth.service.js';

@Module({
  imports: [
    UsersModule,
    JwtModule.registerAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        secret: config.getOrThrow<string>('JWT_SECRET'),
        signOptions: { expiresIn: '7d' },
      }),
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService],
})
export class AuthModule {}
```

- **`imports: [UsersModule]`**
  Để `AuthService` inject được `UsersRepository`. Repository phải nằm trong `exports` của `UsersModule`. Quên export thì boot báo không resolve được dependency, trước khi bạn kịp gửi request.

- **`JwtModule.registerAsync`**
  `secret` lấy bằng `getOrThrow`. Thiếu `JWT_SECRET` thì API không boot. `expiresIn: '7d'` là literal đúng kiểu mà `@nestjs/jwt` nhận, khớp `JWT_EXPIRES` trong env. Giữ hai chỗ cùng `7d`. Đừng để env nói `1d` còn code ký `7d`.

- **`providers: [AuthService]`**
  Strategy thêm ở bước 3. Bước này chưa cần Passport để đăng ký.

Thêm `AuthModule` vào `imports` của `AppModule`.

**Kết quả mong đợi:** API chạy. Gửi đăng ký (một dòng, từ thư mục bất kỳ):

```bash
curl -i -X POST http://localhost:3001/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"fullName":"Gia Su A","email":"a@example.com","password":"matkhau1","role":"tutor"}'
```

HTTP 201, body dạng `{"id":1}`. Gửi lại cùng email: 409. Gửi `"password":"123"`: 400. Trong psql, `select email, password_hash, role from users;` — cột hash bắt đầu bằng `$2`, không phải `matkhau1`.

**Ý nghĩa:** cửa tạo user đã khóa field lạ và không trả hash. Chưa có phiên đăng nhập. Cookie là bước 3.

```bash
git add api/src
git commit -m "bai-03 buoc-2: dang ky email va bcrypt"
```

---

**Tiếp theo:** đăng nhập, cookie, Google, và trang trên `web/` nằm ở [bai-03-auth-dang-ky-dang-nhap01.md](./bai-03-auth-dang-ky-dang-nhap01.md).
