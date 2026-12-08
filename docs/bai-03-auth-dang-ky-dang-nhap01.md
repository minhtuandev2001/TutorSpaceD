# Bài 03 (tiếp) – Đăng ký và đăng nhập

Phần trước (lý thuyết, bước 1 và bước 2): [bai-03-auth-dang-ky-dang-nhap.md](./bai-03-auth-dang-ky-dang-nhap.md). Các chỗ ghi "mục 1.2", "mục 1.3" đều nằm ở file đó.

---

### Bước 3: Đăng nhập mật khẩu và cookie

**Mục đích:** `POST /api/auth/login` chỉ chạy khi bcrypt khớp, rồi đặt cookie `access_token`. `GET /api/auth/me` đọc cookie và tải user từ database.

#### 3.1. Strategy local

Tạo `api/src/modules/auth/strategies/local.strategy.ts`:

```typescript
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { Strategy } from 'passport-local';
import { AuthService } from '../auth.service.js';
import { UserEntity } from '../../../database/entities/user.entity.js';

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
  constructor(private readonly auth: AuthService) {
    super({ usernameField: 'email' });
  }

  async validate(email: string, password: string): Promise<UserEntity> {
    const user = await this.auth.validateLocal(email, password);
    if (!user) {
      throw new UnauthorizedException();
    }
    return user;
  }
}
```

Thêm vào `AuthService`:

```typescript
  async validateLocal(email: string, password: string) {
    const user = await this.users.findByEmail(email);
    if (!user?.passwordHash) {
      return null;
    }
    const ok = await bcrypt.compare(password, user.passwordHash);
    if (!ok) {
      return null;
    }
    return user;
  }
```

Giải thích:

- **`PassportStrategy(Strategy)`**
  `Strategy` ở đây là strategy local, import từ `passport-local`, không phải từ `passport-jwt`. `PassportStrategy` của Nest đăng ký nó với tên mặc định `local`. `AuthGuard('local')` tìm đúng tên đó.

- **`super({ usernameField: 'email' })`**
  Mặc định Passport local đọc `req.body.username`. Form của dự án gửi `email`. Không đổi `usernameField` thì mọi login đều thiếu username và thành 401, dù mật khẩu đúng. `super` phải được gọi trước khi dùng `this` trong constructor; Nest bắt buộc thứ tự này với class kế thừa strategy.

- **`validate(email, password)`**
  Passport gọi method này sau khi đã lấy hai field. Trả về user thì Passport gắn lên `req.user`. Ném `UnauthorizedException` thì vào handler login không chạy. Đừng trả `false` im lặng: client cần 401.

- **`if (!user?.passwordHash) return null`**
  Không có user, hoặc user Google chưa có hash, đều là thất bại đăng nhập mật khẩu. Không tiết lộ "email này dùng Google" trong message 401: câu khác nhau cho từng trường hợp giúp người lạ dò email nào đã đăng ký.

- **`bcrypt.compare`**
  So mật khẩu người dùng gửi với hash trong cột, có muối nằm trong chính chuỗi hash. Không `===`. `compare` trả boolean, không trả hash mới.

#### 3.2. Controller login và logout

Cài kiểu response của Express nếu chưa có: trong `api/`, `npm i -D @types/express`. Nest thường đã có sẵn.

Sửa `auth.controller.ts` — cả file sau bước này (phần Google thêm ở bước 4, đừng xóa register):

```typescript
import { Body, Controller, Get, Post, Req, Res, UseGuards } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';
import type { Response } from 'express';
import { AuthService } from './auth.service.js';
import { RegisterDto } from './dto/register.dto.js';
import { UserEntity } from '../../database/entities/user.entity.js';

const cookieOptions = {
  httpOnly: true,
  sameSite: 'lax' as const,
  secure: process.env.NODE_ENV === 'production',
  path: '/',
  maxAge: 7 * 24 * 60 * 60 * 1000,
};

@Controller('auth')
export class AuthController {
  constructor(private readonly auth: AuthService) {}

  @Post('register')
  register(@Body() dto: RegisterDto) {
    return this.auth.register(dto);
  }

  @Post('login')
  @UseGuards(AuthGuard('local'))
  async login(
    @Req() req: { user: UserEntity },
    @Res({ passthrough: true }) res: Response,
  ) {
    const accessToken = await this.auth.sign(req.user);
    res.cookie('access_token', accessToken, cookieOptions);
    return { id: req.user.id, role: req.user.role };
  }

  @Post('logout')
  logout(@Res({ passthrough: true }) res: Response) {
    res.clearCookie('access_token', { path: '/' });
    return { ok: true };
  }
}
```

Giải thích từng dòng của `login`:

- **`@UseGuards(AuthGuard('local'))`**
  Chạy `LocalStrategy` trước thân hàm. Sai mật khẩu thì không có `req.user`, không ký JWT, không đặt cookie. Guard đứng trên method, không đứng trên cả class, vì `register` phải mở.

- **`@Req() req: { user: UserEntity }`**
  Lấy user mà strategy vừa gắn. Kiểu tự viết hẹp, đủ cho bài này. Đừng đọc `req.body.password` lần nữa trong controller: mật khẩu đã được strategy xử lý, controller không đụng chuỗi thô.

- **`@Res({ passthrough: true }) res: Response`**
  Lấy response để gọi `cookie`. `passthrough: true` nghĩa là bạn vẫn `return` object, Nest gửi JSON giúp. Không passthrough thì Nest coi như bạn tự kết thúc response; quên `res.json` là request treo, và bài 04 không bọc được body bằng interceptor.

- **`res.cookie('access_token', accessToken, cookieOptions)`**
  Tên cookie đúng chuỗi strategy JWT sẽ đọc. Options như bảng mục 1.2. `sameSite: 'lax' as const` để TypeScript giữ literal `'lax'`, không nới thành `string` rồi Express từ chối kiểu.

- **`return { id, role }`**
  JSON cho trang web biết đẩy sang `/tutor` hay `/student`. Không trả token trong JSON. Ai cần phiên thì lấy từ cookie, và JavaScript không đọc được cookie đó.

- **`clearCookie('access_token', { path: '/' })`**
  Path phải trùng path lúc `cookie`, nếu không trình duyệt giữ cookie cũ. Logout không cần guard ở bài này: xóa cookie dù cookie hết hạn cũng vô hại. Bài 04 sẽ để route này sau guard toàn cục (phải đang đăng nhập mới logout), vẫn `clearCookie` như cũ.

`cookieOptions` đặt ngoài class để login và, ở bước 4, callback Google dùng cùng một bộ cờ. Hai chỗ mỗi nơi một `sameSite` là lỗi khó thấy: một đường login thì cookie ở lại, đường kia thì trình duyệt bỏ.

#### 3.3. Strategy JWT và `GET /me`

Tạo `api/src/modules/auth/auth-user.ts`:

```typescript
import type { UserRole } from '../../database/entities/user.entity.js';

export type AuthUser = {
  id: number;
  role: UserRole;
  email: string;
};
```

`AuthUser` là người đã đăng nhập mà controller được phép biết: không có `passwordHash`. Bài 04 dùng lại type này trong `@CurrentUser()`.

Tạo `api/src/modules/auth/strategies/jwt.strategy.ts`:

```typescript
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { ConfigService } from '@nestjs/config';
import { UsersRepository } from '../../users/users.repository.js';
import { AuthUser } from '../auth-user.js';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(
    config: ConfigService,
    private readonly users: UsersRepository,
  ) {
    super({
      jwtFromRequest: ExtractJwt.fromExtractors([
        (req: { cookies?: { access_token?: string } }) =>
          req?.cookies?.access_token ?? null,
      ]),
      secretOrKey: config.getOrThrow<string>('JWT_SECRET'),
    });
  }

  async validate(payload: { sub: number; role?: string }): Promise<AuthUser> {
    const user = await this.users.findById(payload.sub);
    if (!user) {
      throw new UnauthorizedException();
    }
    return { id: user.id, role: user.role, email: user.email };
  }
}
```

Giải thích:

- **`ExtractJwt.fromExtractors([...])`**
  JWT của dự án không nằm ở header `Authorization: Bearer`. Nó nằm trong cookie. Extractor tự viết đọc `req.cookies.access_token`. Không có cookie thì trả `null`, Passport coi như không có token, guard trả 401. `cookie-parser` ở bước 1 là lý do `req.cookies` tồn tại.

- **`secretOrKey: config.getOrThrow('JWT_SECRET')`**
  Cùng secret đã ký. Khác secret thì mọi token hợp lệ lúc ký đều fail lúc kiểm. `getOrThrow` làm app không boot khi quên env, thay vì boot rồi 401 toàn bộ.

- **`validate(payload)`**
  `payload.sub` là id. `payload.role` có thể còn trên token cũ nhưng **không** được đưa vào object trả về. `user.role` đọc từ dòng vừa `SELECT`. User đã xóa thì 401 dù chữ ký còn đúng. Object trả về trở thành `req.user` cho handler.

Thêm vào controller:

```typescript
  @Get('me')
  @UseGuards(AuthGuard('jwt'))
  me(@Req() req: { user: AuthUser }) {
    return req.user;
  }
```

Import `AuthUser`. Handler không gọi database lần nữa: strategy vừa tải xong. Không trả entity đầy đủ.

Đăng ký `LocalStrategy` và `JwtStrategy` trong `providers` của `AuthModule`, và `PassportModule` trong `imports`:

```typescript
import { PassportModule } from '@nestjs/passport';
import { LocalStrategy } from './strategies/local.strategy.js';
import { JwtStrategy } from './strategies/jwt.strategy.js';
```

```typescript
  imports: [
    UsersModule,
    PassportModule,
    JwtModule.registerAsync({ /* giữ như bước 2 */ }),
  ],
  providers: [AuthService, LocalStrategy, JwtStrategy],
```

**Kết quả mong đợi:**

```bash
curl -i -c cookies.txt -X POST http://localhost:3001/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"a@example.com","password":"matkhau1"}'
```

HTTP 201 hoặc 200, body có `id` và `role` là `tutor`, header `Set-Cookie` có `access_token` và `HttpOnly`. Không thấy chuỗi JWT trong body.

```bash
curl -i -b cookies.txt http://localhost:3001/api/auth/me
curl -i http://localhost:3001/api/auth/me
```

Lệnh thứ nhất trả `{ id, role, email }`. Lệnh thứ hai, không cookie, trả 401. Sai mật khẩu cũng 401, không có `Set-Cookie`.

`-c cookies.txt` bảo curl ghi cookie ra file. `-b` gửi lại file đó. Đó là cách curl giả lập trình duyệt. File `cookies.txt` không commit (thêm vào `.gitignore` nếu nó nằm trong repo).

**Ý nghĩa:** phiên là cookie httpOnly do API đặt. Role trong response `/me` là role đang nằm trong bảng, vì strategy vừa đọc bảng. Bài 04 sẽ bọc body thành `{ data: ... }` và chuyển 401 về `{ error: { code } }`.

```bash
git add api/src
git commit -m "bai-03 buoc-3: login cookie httponly va jwt strategy"
```

---

### Bước 4: Google

**Mục đích:** `GET /api/auth/google` đẩy sang Google; callback tạo học sinh nếu email chưa có, đặt cùng cookie như login, rồi redirect về trang Next.

Tạo `api/src/modules/auth/strategies/google.strategy.ts`:

```typescript
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { Strategy, Profile } from 'passport-google-oauth20';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class GoogleStrategy extends PassportStrategy(Strategy, 'google') {
  constructor(config: ConfigService) {
    super({
      clientID: config.get<string>('GOOGLE_CLIENT_ID') || 'chua-cau-hinh',
      clientSecret: config.get<string>('GOOGLE_CLIENT_SECRET') || 'chua-cau-hinh',
      callbackURL: config.getOrThrow<string>('GOOGLE_CALLBACK_URL'),
      scope: ['email', 'profile'],
    });
  }

  validate(_access: string, _refresh: string, profile: Profile) {
    const email = profile.emails?.[0]?.value;
    if (!email) {
      throw new UnauthorizedException('Google không trả email');
    }
    return {
      email,
      fullName: profile.displayName || email,
    };
  }
}
```

- **`PassportStrategy(Strategy, 'google')`**
  Tham số thứ hai là tên guard. Mặc định của class này có thể không phải chuỗi bạn muốn dùng trong `AuthGuard('google')`. Ghi rõ `'google'` cho khớp decorator trên controller.

- **`clientID ... || 'chua-cau-hinh'`**
  Để trống env thì app vẫn boot, đăng nhập mật khẩu vẫn chạy. Bấm nút Google khi chưa có client id thì Google từ chối, không phải Nest từ chối lúc khởi động. `getOrThrow` ở đây sẽ khóa cả `start:dev` của người chưa tạo project Google. Callback URL thì `getOrThrow`, vì URL sai là lỗi cấu hình của chính bài này, không phải "chưa kịp làm".

- **`scope: ['email', 'profile']`**
  Xin email và tên. Không xin scope khác. Email là khóa tìm user. Không có email thì `validate` ném 401, không tạo user vô danh.

- **`validate` trả `{ email, fullName }`**
  Không trả profile thô vào controller. Controller không cần ảnh Google hay access token của Google. Access token Google không phải JWT của TutorSpaceD; đừng đặt nó vào cookie `access_token`.

Thêm vào `AuthService`:

```typescript
  async findOrCreateGoogle(input: { email: string; fullName: string }) {
    const existing = await this.users.findByEmail(input.email);
    if (existing) {
      return existing;
    }
    return this.users.create({
      fullName: input.fullName,
      email: input.email,
      role: 'student',
      passwordHash: null,
    });
  }
```

Email đã có thì dùng đúng dòng đó, kể cả khi role đang là `tutor`. Email chưa có thì tạo `student`, hash null (mục 1.5).

Thêm hai route. Callback dùng `@Res()` **không** passthrough vì việc cần làm là `redirect`, không phải JSON:

```typescript
  @Get('google')
  @UseGuards(AuthGuard('google'))
  google() {
    return;
  }

  @Get('google/callback')
  @UseGuards(AuthGuard('google'))
  async googleCallback(
    @Req() req: { user: { email: string; fullName: string } },
    @Res() res: Response,
  ) {
    const user = await this.auth.findOrCreateGoogle(req.user);
    const accessToken = await this.auth.sign(user);
    res.cookie('access_token', accessToken, cookieOptions);
    const dest = user.role === 'tutor' ? '/tutor' : '/student';
    const web = process.env.WEB_PUBLIC_URL ?? 'http://localhost:3000';
    res.redirect(`${web}${dest}`);
  }
```

- **`GET google` thân rỗng**
  Guard google tự redirect sang Google trước khi vào thân hàm. Thân không chạy trong lượt đi. Vẫn cần method để Nest có route.

- **`res.cookie` rồi `res.redirect`**
  Cùng `cookieOptions` với login. Redirect về host web, path theo role. Vì callback URL là cổng 3000, cookie và redirect cùng một host. `WEB_PUBLIC_URL` không có dấu `/` cuối; `dest` có dấu `/` đầu. Ghép ngược sẽ thành `//tutor` hoặc mất dấu.

Đăng ký `GoogleStrategy` trong `providers`. Khai báo callback trong Google Cloud Console đúng `GOOGLE_CALLBACK_URL`.

**Kết quả mong đợi:** chưa có client id thì `GET /api/auth/login` vẫn như bước 3. Khi đã điền id và secret, mở `http://localhost:3000/api/auth/google` trên trình duyệt, đồng ý, rơi vào `/student` nếu email là mới, cookie `access_token` hiện ở host `localhost:3000` (DevTools → Application → Cookies). Cột `password_hash` của user mới là null, `role` là `student`.

**Ý nghĩa:** Google chứng minh email. Nest vẫn là nơi ký JWT của TutorSpaceD. Hai token không trộn.

```bash
git add api/src
git commit -m "bai-03 buoc-4: dang nhap google va cookie"
```

---

### Bước 5: Trang trên web

**Mục đích:** form đăng ký và đăng nhập gọi `/api` cùng origin; middleware chỉ nhìn cookie có mặt hay không; trang hồ sơ đọc `/api/auth/me` từ server Next.

#### 5.1. Hai trang form

Tạo `web/src/app/(auth)/login/page.tsx` và `web/src/app/(auth)/register/page.tsx`. Nhóm `(auth)` không thêm đoạn URL: route vẫn là `/login` và `/register`.

Trang là client component vì có `useState` và `onSubmit`. Đầu file: `'use client'`. Dùng `Input`, `Label`, `Button` đã cài ở bài 01.

Đăng ký gửi:

```typescript
await fetch('/api/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ fullName, email, password, role }),
});
```

Đăng nhập gửi kèm cookie và chuyển trang theo role:

```typescript
const res = await fetch('/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  credentials: 'include',
  body: JSON.stringify({ email, password }),
});
const body = await res.json();
if (!res.ok) {
  throw new Error('Sai email hoặc mật khẩu');
}
router.push(body.role === 'tutor' ? '/tutor' : '/student');
```

- **`fetch('/api/...')` không ghi cổng 3001**
  Trình duyệt gọi cùng origin với trang (cổng 3000). Rewrite bài 01 đưa sang Nest. Gọi thẳng `localhost:3001` từ JavaScript thì cookie không thuộc host của trang.

- **`credentials: 'include'`**
  Bảo `fetch` nhận và gửi cookie. Mặc định của `fetch` với cùng origin thường đã gửi cookie; ghi rõ để khi ai đó đổi URL tuyệt đối thì vẫn nhớ cờ này. Login cần nhận `Set-Cookie`.

- **`router.push` theo `body.role`**
  Bài này body còn trần `{ id, role }`. Bài 04 đổi thành `body.data.role`. Khi làm bài 04, sửa đúng một chỗ này. Zod trên form được phép báo "mật khẩu dưới 8 ký tự" trước khi gửi. Tắt JavaScript thì form không chạy zod; `ValidationPipe` trên API vẫn trả 400. Server là lớp còn lại.

Nút Google không `fetch`. OAuth cần cả trang điều hướng:

```tsx
<Button type="button" onClick={() => { window.location.href = '/api/auth/google'; }}>
  Tiếp tục với Google
</Button>
```

Tạo hai trang trống `web/src/app/tutor/page.tsx` và `web/src/app/student/page.tsx` với một dòng chữ "Khu gia sư" / "Khu học sinh" để có chỗ redirect. Bài 04 và 05 mới đổ nội dung.

#### 5.2. Middleware chỉ kiểm tra cookie có mặt

Tạo `web/src/middleware.ts`:

```typescript
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('access_token')?.value;
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ['/tutor/:path*', '/student/:path*'],
};
```

- **`request.cookies.get('access_token')`**
  Middleware chạy trên server Next, đọc được header cookie kể cả cookie httpOnly. Đọc được **tên và giá trị** ở đây không có nghĩa là JavaScript của trang đọc được. Đừng `jwt.verify` trong file này: làm vậy phải copy `JWT_SECRET` sang `web/`, phá mục 1.4.

- **`matcher`**
  Chỉ hai khu. `/login` và `/register` không nằm trong matcher, nếu không người chưa đăng nhập không bao giờ mở được form. `/profile` để bước 5.3 tự xử lý khi `/me` trả 401.

Cookie có mặt nhưng giả, hoặc hết hạn: middleware vẫn cho vào layout. `GET /api/auth/me` sau đó trả 401. Bài 04 layout sẽ đẩy người sai role. Middleware không biết role.

#### 5.3. Hồ sơ

Tạo `web/src/app/profile/page.tsx` là **server component** (không `'use client'`):

```typescript
import { cookies } from 'next/headers';

export default async function ProfilePage() {
  const cookie = (await cookies()).toString();
  const res = await fetch(`${process.env.API_INTERNAL_URL}/api/auth/me`, {
    headers: { cookie },
    cache: 'no-store',
  });
  if (!res.ok) {
    return <p>Bạn chưa đăng nhập.</p>;
  }
  const me = await res.json();
  return (
    <main className="mx-auto max-w-lg px-6 py-16 text-neutral-100">
      <h1 className="text-2xl font-semibold">{me.fullName ?? me.email}</h1>
      <p>{me.email}</p>
      <p>{me.role}</p>
    </main>
  );
}
```

Bước 3 `GET /me` trả `{ id, role, email }`, chưa có `fullName`. Thêm `fullName` vào object `AuthUser` và vào `return` của `JwtStrategy.validate` nếu bạn muốn hiện tên ở trang này. Đó là cùng một user vừa đọc từ database, không phải claim mới trong JWT.

- **`fetch(API_INTERNAL_URL + '/api/auth/me')`**
  Server Component chạy trên process Next, không đi qua rewrite của trình duyệt. Gọi thẳng Nest và tự gắn header `cookie` của request gốc. Không mở TypeORM trong `web/`.

- **`cache: 'no-store'`**
  Hồ sơ đổi thì trang không được giữ bản cũ. Cache mặc định của `fetch` trên server có thể nuốt 401 hoặc nuốt tên cũ.

Form đổi tên, client, gọi `PATCH /api/users/me` với body `{ fullName }` và `credentials: 'include'`. Phía API, DTO chỉ có `fullName` (`@IsString`, `@MinLength(2)`, `@MaxLength(120)`). Controller:

```typescript
@Controller('users')
export class UsersController {
  constructor(private readonly users: UsersService) {}

  @Patch('me')
  @UseGuards(AuthGuard('jwt'))
  updateMe(@Req() req: { user: AuthUser }, @Body() dto: UpdateProfileDto) {
    return this.users.updateFullName(req.user.id, dto.fullName);
  }
}
```

`updateFullName` trong `UsersService` gọi repository `update` theo `req.user.id`, không nhận id từ body. Client gửi `"id": 1` của người khác thì `forbidNonWhitelisted` trả 400 vì DTO không có `id`.

**Kết quả mong đợi:**

- Đăng ký một tutor và một student trên `/register`. Cột `password_hash` là chuỗi bcrypt.
- Login xong, DevTools của `localhost:3000` có cookie `access_token`, cờ HttpOnly.
- `GET /api/auth/me` không cookie → 401; có cookie → đúng email.
- Vào `/tutor` khi chưa có cookie → `/login`.
- `JWT_SECRET` không có trong `web/.env`.

**Ý nghĩa:** trình duyệt không giữ secret. Nó giữ một cookie không đọc được bằng script. Mọi quyết định "đây là user nào" nằm ở `JwtStrategy` khi nó đọc lại bảng `users`.

```bash
git add web/src api/src
git commit -m "bai-03 buoc-5: trang login register profile"
```

---

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-03.md`](./tra-loi/bai-03.md), rồi:

```bash
git add docs/tra-loi/bai-03.md
git commit -m "bai-03 buoc-6: tra loi cau hoi kiem tra"
git tag bai-03
```

1. `bcrypt.hash` khác `bcrypt.compare` thế nào? Vì sao không so sánh mật khẩu người dùng gửi với cột `password_hash` bằng `===`?
2. Cookie `httpOnly` chặn được kiểu tấn công nào, và không chặn được kiểu nào? `sameSite: 'lax'` đứng ở chỗ nào trong câu trả lời đó?
3. Vì sao `JwtStrategy.validate` trả `user.role` từ database thay vì `payload.role`? Gia sư bị đổi thành `student` trong bảng khi token chưa hết hạn thì request tiếp theo thấy role nào?
4. Gửi đăng ký với `password` 3 ký tự thì ai trả 400 khi form còn JavaScript? Tắt JavaScript trên form thì còn lớp nào?
5. Vì sao `GOOGLE_CALLBACK_URL` là cổng 3000 chứ không phải cổng 3001? Cookie sẽ thuộc host nào nếu bạn đăng ký nhầm callback thẳng vào Nest?
6. Middleware Next kiểm tra điều gì, và cố ý không kiểm tra điều gì? `JWT_SECRET` nằm sai file thì hỏng quy ước nào?

## Checklist

- [ ] Hai user, hash bcrypt trong `password_hash`, không có mật khẩu thô
- [ ] Login đặt cookie httpOnly trên host 3000
- [ ] `/api/auth/me` 401 khi không cookie
- [ ] Google user mới là `student`, `password_hash` null
- [ ] `/tutor` không cookie thì về `/login`
- [ ] `web/.env` không có `JWT_SECRET`
- [ ] Câu trả lời nằm trong `docs/tra-loi/bai-03.md`

Xong thì nhắn **"xong bài 03"**. Bài 04: khóa mặc định, `@Public()`, role guard, body `{ data }` và `{ error }`.
