# Bài 04 – Phân quyền theo vai trò

**Mục tiêu:** mọi route API mặc định đòi cookie hợp lệ. Route nào mở thì phải ghi `@Public()`. Sai role thì 403. Mọi JSON thành công có dạng `{ data }`, mọi lỗi có dạng `{ error: { message, code } }`.

```
  Request
     │
     ▼
  JwtAuthGuard          không cookie / token hỏng  → 401 UNAUTHORIZED
     │ @Public() thì bỏ qua
     ▼
  RolesGuard            có @Roles mà role DB không khớp → 403 FORBIDDEN
     │
     ▼
  Controller → Service
     │
     ▼
  ResponseInterceptor   { data: ... }     trừ @RawResponse()
  ApiExceptionFilter    { error: { message, code } }
```

Bài này chia hai file:

- File này: lý thuyết, bước 1 và bước 2 (decorator và guard).
- [bai-04-phan-quyen-role-guard01.md](./bai-04-phan-quyen-role-guard01.md): bước 3 đến hết (format JSON, layout, thử 401/403, câu hỏi).

---

## Phần 1 – Lý thuyết

### 1.1. 401 không phải 403

| Mã | Nghĩa trong TutorSpaceD | Ví dụ |
| --- | --- | --- |
| 401 | Chưa chứng minh được bạn là ai | Không cookie, cookie giả, user đã bị xóa |
| 403 | Đã biết bạn là ai, và bạn không được làm việc này | Học sinh gọi route `@Roles('tutor')` |

Đừng trả 401 khi học sinh cố tạo lớp. Họ đã đăng nhập. Trả 401 khiến trang web đá họ về `/login` dù phiên còn sống. 403 thì ở lại phiên, chỉ báo không đủ quyền.

### 1.2. Mặc định là khóa

Gắn `@UseGuards(AuthGuard('jwt'))` từng route, như bài 03, sẽ sót. Một route mới quên guard là lỗ hổng. Dự án đảo ngược: `JwtAuthGuard` và `RolesGuard` đăng ký `APP_GUARD`, chạy trên **mọi** handler. Muốn mở thì gắn `@Public()`. Dấu mở nằm ngay trên method, nhìn thấy khi review.

Thứ tự đăng ký trong `AppModule` là thứ tự chạy: JWT trước, role sau. Role guard đọc `req.user`. User đó chỉ có sau khi strategy JWT chạy xong. Đảo thứ tự thì role guard thấy `req.user` trống và trả 403 cho cả người đã đăng nhập.

Bài 03 gắn `@UseGuards(AuthGuard('jwt'))` trên `/me`, `/logout`, `PATCH /users/me`. Khi guard đã toàn cục, gỡ các `@UseGuards` đó. Giữ lại thì strategy chạy hai lần, kết quả vẫn đúng, nhưng bạn không còn thấy đâu là "đã khóa bởi mặc định". `@UseGuards(AuthGuard('local'))` và `AuthGuard('google')` **giữ**: chúng không phải jwt, chúng là cách chứng minh danh tính của chính route đó. Đồng thời gắn `@Public()` để guard jwt toàn cục không đòi cookie trước khi người dùng kịp login.

### 1.3. Role trên method, chủ sở hữu trong service

`@Roles('tutor')` trả lời câu "có phải gia sư không". Nó không trả lời "có phải gia sư **của lớp này** không". Hai gia sư đều qua được `@Roles('tutor')`. Người không phải chủ lớp bị chặn trong service bằng `ForbiddenException` khi so `teacherId` (bài 05).

Guard đọc `req.user.role` do `JwtStrategy` gắn từ **database** (bài 03). Đổi role trong bảng thì request sau thấy role mới, không cần đợi JWT hết hạn.

### 1.4. Một dạng JSON

Thành công: `{ "data": ... }`. Handler trả `undefined` thì `{ "data": null }`.

Lỗi: `{ "error": { "message", "code", "details"? } }`.

| Exception | HTTP | `error.code` |
| --- | --- | --- |
| `UnauthorizedException` | 401 | `UNAUTHORIZED` |
| `ForbiddenException` | 403 | `FORBIDDEN` |
| `BadRequestException` (kể cả ValidationPipe) | 400 | `BAD_REQUEST` |
| `ConflictException` | 409 | `CONFLICT` |
| `NotFoundException` | 404 | `NOT_FOUND` |
| Còn lại | 500 | `INTERNAL` |

Lỗi 500 trả message "Lỗi hệ thống", không trả stack ra client. Stack ghi log trên server. `details` chỉ gắn khi 400 đến từ class-validator (mảng lỗi từng field).

`@RawResponse()` bỏ qua lớp bọc `{ data }`. Bài 24 trả file Excel: bọc JSON sẽ làm hỏng file. Decorator là lối thoát có tên, không phải tắt interceptor cả app.

Sau bước 3, health không còn `{"ok":true,"users":0}`. Nó thành `{"data":{"ok":true,"users":0}}`. Sửa kỳ vọng trong đầu trước khi gọi lại route bài 02.

### 1.5. Layout biết role, middleware thì không

Middleware bài 03 chỉ biết cookie có mặt. Nhét role vào middleware thì phải verify JWT hoặc gọi API trong middleware, và phải copy logic với guard. Layout server của `/tutor` gọi `/api/auth/me`. `role !== 'tutor'` thì `redirect('/student')`. Layout `/student` làm ngược lại. Đây là lưới cho người gõ URL. API không tin layout. Học sinh gọi `POST /api/classes` vẫn 403 dù họ sửa JS trên trình duyệt.

---

## Phần 2 – Thực hành

Làm trong `api/src/common/` (folder bài 01). Giữ `AuthUser` ở `api/src/modules/auth/auth-user.ts`.

---

### Bước 1: `@CurrentUser()`, `@Public()`, `@Roles()`

**Mục đích:** controller không tự đào `req` để lấy user và không tự nhớ chuỗi metadata.

`api/src/common/decorators/current-user.decorator.ts`:

```typescript
import { createParamDecorator, ExecutionContext } from '@nestjs/common';
import type { AuthUser } from '../../modules/auth/auth-user.js';

export const CurrentUser = createParamDecorator(
  (_data: unknown, ctx: ExecutionContext) => {
    const req = ctx.switchToHttp().getRequest<{ user: AuthUser }>();
    return req.user;
  },
);
```

Giải thích từng dòng:

- **`createParamDecorator`**
  Tạo decorator dùng trên tham số, giống `@Body()` và `@Req()`. Controller viết `@CurrentUser() user: AuthUser` thay vì nhận cả request. Đổi chỗ Passport gắn user thì sửa một file, không sửa từng method.

- **`(_data: unknown, ctx: ExecutionContext)`**
  Tham số thứ nhất là đối số bạn truyền vào decorator, ví dụ `@CurrentUser('email')`. Bài này không dùng, nên tên bắt đầu bằng `_`. `ctx` là ngữ cảnh handler Nest đang chạy, không phải object Express. Từ `ctx` mới lấy ra request.

- **`ctx.switchToHttp().getRequest()`**
  Guard và interceptor dùng được cho HTTP lẫn WebSocket. `switchToHttp()` nói "tôi đang ở request HTTP". Strategy JWT gắn `user` lên request đó. Lấy nhầm execution context của socket thì không có cookie.

- **`return req.user`**
  Chính object `AuthUser` mà `JwtStrategy.validate` đã trả: `id`, `role`, `email`, không có `passwordHash`. Decorator không gọi database. Ép kiểu nằm ở generic của `getRequest`, một lần, thay vì `as AuthUser` rải ở 30 controller.

`api/src/common/decorators/public.decorator.ts`:

```typescript
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC, true);
```

`api/src/common/decorators/roles.decorator.ts`:

```typescript
import { SetMetadata } from '@nestjs/common';
import type { UserRole } from '../../database/entities/user.entity.js';

export const ROLES_KEY = 'roles';
export const Roles = (...roles: UserRole[]) => SetMetadata(ROLES_KEY, roles);
```

- **`SetMetadata(IS_PUBLIC, true)`**
  Ghi một cờ lên method (hoặc class, nếu bạn gắn decorator lên class). Bản thân decorator không chặn và không mở khóa. Guard ở bước 2 mới đọc cờ. Tách tên hằng `IS_PUBLIC` để guard và decorator không mỗi nơi một chuỗi `'isPublic'` dễ gõ sai.

- **`Roles(...roles)`**
  Rest tham số: `@Roles('tutor')` hoặc `@Roles('tutor', 'student')`. Mảng này là metadata, chưa phải kiểm tra. Không gắn `@Roles` thì guard role không cấm thêm ai: vẫn phải qua JWT, trừ `@Public()`.

**Kết quả mong đợi:** ba file, chưa đổi hành vi HTTP. Gọi `/api/auth/me` vẫn như bài 03.

**Ý nghĩa:** metadata là dữ liệu gắn trên hàm, sống sót đến lúc chạy nhờ `reflect-metadata`. Guard không import controller. Nó hỏi Reflector "method này có cờ gì".

```bash
git add api/src/common
git commit -m "bai-04 buoc-1: decorator current-user public roles"
```

---

### Bước 2: Hai guard toàn cục

**Mục đích:** thiếu cookie thì 401; sai role thì 403; đăng nhập và health vẫn mở vì `@Public()`.

`api/src/common/guards/jwt-auth.guard.ts`:

```typescript
import { ExecutionContext, Injectable } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { AuthGuard } from '@nestjs/passport';
import { IS_PUBLIC } from '../decorators/public.decorator.js';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private readonly reflector: Reflector) {
    super();
  }

  canActivate(ctx: ExecutionContext) {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC, [
      ctx.getHandler(),
      ctx.getClass(),
    ]);
    if (isPublic) {
      return true;
    }
    return super.canActivate(ctx);
  }
}
```

`api/src/common/guards/roles.guard.ts`:

```typescript
import { CanActivate, ExecutionContext, ForbiddenException, Injectable } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { ROLES_KEY } from '../decorators/roles.decorator.js';
import type { AuthUser } from '../../modules/auth/auth-user.js';
import type { UserRole } from '../../database/entities/user.entity.js';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(ctx: ExecutionContext) {
    const roles = this.reflector.getAllAndOverride<UserRole[]>(ROLES_KEY, [
      ctx.getHandler(),
      ctx.getClass(),
    ]);
    if (!roles?.length) {
      return true;
    }
    const req = ctx.switchToHttp().getRequest<{ user?: AuthUser }>();
    if (!req.user || !roles.includes(req.user.role)) {
      throw new ForbiddenException();
    }
    return true;
  }
}
```

Giải thích những dòng dễ gắn sai:

- **`extends AuthGuard('jwt')`**
  Tái sử dụng strategy bài 03, gồm đọc cookie và gọi `validate`. Đừng viết lại phần giải mã JWT trong guard. `canActivate` của lớp con quyết định có gọi `super` hay không.

- **`getAllAndOverride(IS_PUBLIC, [handler, class])`**
  Đọc metadata method trước, rồi đến class. Method ghi đè class. Gắn `@Public()` trên một method của controller còn lại không public thì chỉ method đó mở. Mảng thứ tự này là hợp đồng của `getAllAndOverride`: phần tử đứng trước thắng.

- **`if (isPublic) return true`**
  Không gọi `super`. Strategy JWT không chạy. Route public không cần cookie. Quên nhánh này thì `POST /login` cũng đòi cookie, và không ai login được.

- **`return super.canActivate(ctx)`**
  Vào Passport. Thất bại thì 401 `UnauthorizedException`, chưa tới controller. Thành công thì `req.user` là `AuthUser`.

- **`RolesGuard` không kế thừa Passport**
  Nó chỉ đọc metadata và `req.user`. `implements CanActivate` là đủ. Không có `@Roles` thì `return true` ngay: guard này không biến mọi route thành "phải là tutor".

- **`throw new ForbiddenException()`**
  403, không phải 401 (mục 1.1). User thiếu (route public không có `req.user` nhưng lại gắn `@Roles`) cũng 403. Đừng gắn `@Roles` trên route `@Public()`: không có user để so.

Trong `AppModule`, thêm provider. Thứ tự mảng là thứ tự chạy:

```typescript
import { APP_GUARD } from '@nestjs/core';
import { JwtAuthGuard } from './common/guards/jwt-auth.guard.js';
import { RolesGuard } from './common/guards/roles.guard.js';

providers: [
  AppService,
  { provide: APP_GUARD, useClass: JwtAuthGuard },
  { provide: APP_GUARD, useClass: RolesGuard },
],
```

- **`provide: APP_GUARD`**
  Token đặc biệt của Nest: mọi class đăng ký bằng token này thành guard toàn cục. Hai object, cùng một token, cả hai đều chạy. Không phải cái sau đè cái trước. `useClass` để Nest inject `Reflector` vào constructor. `useValue: new JwtAuthGuard(...)` thì bạn phải tự `new Reflector`, và guard không nằm trong DI.

Gắn `@Public()` lên các handler sau. Import decorator từ `common/decorators/public.decorator.js`.

- `HealthController.check`
- `POST auth/register`
- `POST auth/login` (giữ thêm `@UseGuards(AuthGuard('local'))`)
- `GET auth/google`
- `GET auth/google/callback`

Gỡ `@UseGuards(AuthGuard('jwt'))` khỏi `GET auth/me`, `POST auth/logout`, và `PATCH users/me`. Các route đó không `@Public()`. Không cookie thì 401 do guard toàn cục.

Đổi `GET me` và `PATCH me` sang `@CurrentUser() user: AuthUser` thay cho `@Req()`.

**Kết quả mong đợi:**

- `curl -i http://localhost:3001/api/health` vẫn 200 (public).
- `curl -i http://localhost:3001/api/auth/me` → 401.
- Login như bài 03 vẫn được, vì login là public và guard local vẫn kiểm mật khẩu.
- `curl` có cookie tới `/api/auth/me` → 200 và đúng user.

Chưa có route `@Roles('tutor')` để thử 403. Bước 5 của file tiếp theo thêm một method tạm, hoặc bạn đợi `POST /api/classes` ở bài 05. Filter chưa bọc body: 401 lúc này vẫn là JSON mặc định của Nest. Bước 3 đổi vỏ JSON.

**Ý nghĩa:** cửa mặc định đã khóa. Mở cửa là một dòng `@Public()` nhìn thấy được. Role chưa gắn thì guard thứ hai im. Nó sẽ nói khi bài 05 gắn `@Roles('tutor')` lên tạo lớp.

```bash
git add api/src
git commit -m "bai-04 buoc-2: guard toan cuc jwt va roles"
```

---

**Tiếp theo:** vỏ `{ data }` / `{ error }`, layout hai khu, và bài thử 401/403 nằm ở [bai-04-phan-quyen-role-guard01.md](./bai-04-phan-quyen-role-guard01.md).
