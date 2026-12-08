# Bài 04 (tiếp) – Phân quyền theo vai trò

Phần trước (lý thuyết, bước 1 và bước 2): [bai-04-phan-quyen-role-guard.md](./bai-04-phan-quyen-role-guard.md). Các chỗ ghi "mục 1.4", "mục 1.5" đều nằm ở file đó.

---

### Bước 3: Filter và interceptor

**Mục đích:** một dạng lỗi và một dạng thành công, dùng lại cho mọi bài sau. Controller không tự nghĩ ra `{ message: "nope" }`.

`api/src/common/filters/api-exception.filter.ts`:

```typescript
import { ArgumentsHost, Catch, ExceptionFilter, HttpException, HttpStatus, Logger } from '@nestjs/common';

@Catch()
export class ApiExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger(ApiExceptionFilter.name);

  catch(exception: unknown, host: ArgumentsHost) {
    const res = host.switchToHttp().getResponse<{ status: (n: number) => { json: (b: unknown) => void } }>();
    const status = exception instanceof HttpException ? exception.getStatus() : HttpStatus.INTERNAL_SERVER_ERROR;
    const code = codeOf(status);
    let message = 'Lỗi hệ thống';
    let details: unknown;

    if (exception instanceof HttpException) {
      const body = exception.getResponse();
      if (status === HttpStatus.BAD_REQUEST && typeof body === 'object' && body && 'message' in body) {
        const raw = (body as { message: unknown }).message;
        details = Array.isArray(raw) ? raw : undefined;
        message = Array.isArray(raw) ? 'Dữ liệu không hợp lệ' : String(raw);
      } else if (status < 500) {
        message = exception.message;
      }
    }

    if (status >= 500) {
      this.logger.error(exception instanceof Error ? exception.stack : exception);
    }

    res.status(status).json({ error: { message, code, ...(details ? { details } : {}) } });
  }
}

function codeOf(status: number): string {
  switch (status) {
    case 401:
      return 'UNAUTHORIZED';
    case 403:
      return 'FORBIDDEN';
    case 400:
      return 'BAD_REQUEST';
    case 409:
      return 'CONFLICT';
    case 404:
      return 'NOT_FOUND';
    default:
      return status >= 500 ? 'INTERNAL' : 'HTTP_ERROR';
  }
}
```

Giải thích những quyết định, không lặp lại từng dấu ngoặc:

- **`@Catch()` không tham số**
  Bắt mọi exception, kể cả lỗi không phải `HttpException` (lỗi Postgres, lỗi gõ `undefined`). `@Catch(HttpException)` sẽ bỏ sót lỗi 500 dạng `TypeError`, và client nhận HTML hoặc body rỗng tùy adapter.

- **`exception instanceof HttpException`**
  `UnauthorizedException`, `ForbiddenException`, `BadRequestException`, `ConflictException` đều là `HttpException`. Chúng có `getStatus()` và message. Lỗi thường thì status 500 và message cố định "Lỗi hệ thống", không nối `exception.message` ra JSON: message nội bộ có thể chứa tên bảng hoặc câu SQL.

- **Nhánh 400 và `details`**
  ValidationPipe nhét mảng câu lỗi vào `message`. Đưa mảng đó vào `details` để form chỉ được field nào sai. `message` chung vẫn là một câu. Các 400 khác (bạn `throw new BadRequestException('Mã đã hết hạn')` ở bài 06) giữ nguyên câu đó, không bị đè thành "Dữ liệu không hợp lệ".

- **`logger.error` chỉ khi status ≥ 500**
  401 và 403 là đường đi bình thường của guard, không phải sự cố cần stack trong log mỗi lần học sinh bấm nhầm. 500 thì cần stack trên server, và stack đó không có trong body.

`api/src/common/interceptors/response.interceptor.ts`:

```typescript
import { CallHandler, ExecutionContext, Injectable, NestInterceptor } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { map } from 'rxjs';

export const RAW_RESPONSE = 'rawResponse';

@Injectable()
export class ResponseInterceptor implements NestInterceptor {
  constructor(private readonly reflector: Reflector) {}

  intercept(ctx: ExecutionContext, next: CallHandler) {
    const raw = this.reflector.get<boolean>(RAW_RESPONSE, ctx.getHandler());
    if (raw) {
      return next.handle();
    }
    return next.handle().pipe(map((data) => ({ data: data ?? null })));
  }
}
```

`api/src/common/decorators/raw-response.decorator.ts`:

```typescript
import { SetMetadata } from '@nestjs/common';
import { RAW_RESPONSE } from '../interceptors/response.interceptor.js';

export const RawResponse = () => SetMetadata(RAW_RESPONSE, true);
```

- **`next.handle()`**
  Observable của giá trị controller `return`. Chưa subscribe thì handler chưa được coi là xong theo nghĩa RxJS; Nest subscribe hộ. Bạn `return` observable đã `pipe`, không tự `subscribe`.

- **`map((data) => ({ data: data ?? null }))`**
  Bọc một lớp. `??` chỉ đổi `null` và `undefined`. Số `0` và chuỗi rỗng vẫn nằm trong `data`, không bị nuốt. Health trả `{ ok: true, users: 0 }` trở thành `{ data: { ok: true, users: 0 } }`. `users: 0` vẫn là số không.

- **`if (raw) return next.handle()`**
  Không `map`. Dành cho file tải về sau này. Route JSON không gắn `@RawResponse()`.

Trong `main.ts`, sau khi `create` và trước `listen`:

```typescript
import { ApiExceptionFilter } from './common/filters/api-exception.filter.js';
import { ResponseInterceptor } from './common/interceptors/response.interceptor.js';

app.useGlobalFilters(new ApiExceptionFilter());
app.useGlobalInterceptors(new ResponseInterceptor(app.get(Reflector)));
```

Import `Reflector` từ `@nestjs/core`. `app.get(Reflector)` lấy đúng reflector của app. `new ResponseInterceptor(new Reflector())` cũng đọc được metadata, nhưng lấy từ app thì cùng một kiểu reflector với guard.

Filter bản này không cần service nên `new` trong `main.ts` được. Khi filter cần inject repository, chuyển sang `APP_FILTER` trong module, cùng kiểu với `APP_GUARD`. Đừng trộn hai cách cho cùng một filter.

Sửa trang login ở `web/`: body thành công giờ là `{ data: { id, role } }`. Đọc `body.data.role` khi `router.push`. Body lỗi là `body.error.message`.

**Kết quả mong đợi:**

```bash
curl -s http://localhost:3001/api/health
curl -s -i http://localhost:3001/api/auth/me
```

Dòng một: `{"data":{"ok":true,"users":0}}`. Dòng hai: HTTP 401 và `{"error":{"message":"Unauthorized","code":"UNAUTHORIZED"}}` (message có thể đúng câu mặc định của Nest). Đăng ký email trùng: 409, `error.code` là `CONFLICT`.

**Ý nghĩa:** client và log chỉ cần nhìn `data` hoặc `error.code`. Không controller nào trả thêm một kiểu phong bì riêng. Health đổi vỏ, cố ý, so với bài 02.

```bash
git add api/src web/src
git commit -m "bai-04 buoc-3: envelope data va error"
```

---

### Bước 4: Layout theo vai trò

**Mục đích:** học sinh gõ `/tutor` thì về `/student`, và ngược lại, mà không đưa `JWT_SECRET` vào Next.

`web/src/app/tutor/layout.tsx` (server component):

```typescript
import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';

export default async function TutorLayout({ children }: { children: React.ReactNode }) {
  const cookie = (await cookies()).toString();
  const res = await fetch(`${process.env.API_INTERNAL_URL}/api/auth/me`, {
    headers: { cookie },
    cache: 'no-store',
  });
  if (!res.ok) {
    redirect('/login');
  }
  const body = await res.json();
  if (body.data.role !== 'tutor') {
    redirect('/student');
  }
  return <>{children}</>;
}
```

`web/src/app/student/layout.tsx` giống vậy, đổi điều kiện: role khác `student` thì `redirect('/tutor')`.

Giải thích:

- **`fetch` tới `API_INTERNAL_URL`**
  Cùng cách trang hồ sơ bài 03. Layout là server component, gọi thẳng Nest, gửi cookie của request. Không verify JWT tại layout.

- **`body.data.role`**
  Đúng vỏ interceptor bước 3. Đọc `body.role` sẽ thành `undefined`, mọi tutor bị đá sang `/student`. Đó là lỗi dễ gặp ngay sau khi bọc `{ data }`.

- **`redirect`**
  Ném exception đặc biệt của Next để chuyển URL. Không `router.push`: `router` là đồ của client. Layout này không có `'use client'`.

- **Middleware vẫn chỉ kiểm tra cookie có mặt**
  Không nhét role vào `middleware.ts` (mục 1.5). Hai lớp: middleware chặn người chưa có cookie; layout chặn người sai khu. Guard trên API là lớp thứ ba, lớp duy nhất được tin khi ghi dữ liệu.

**Kết quả mong đợi:** đăng nhập tutor, gõ `/student` → về `/tutor`. Đăng nhập student, gõ `/tutor` → về `/student`. Chưa login, gõ `/tutor` → `/login` (middleware hoặc layout, tùy request có cookie hay không).

**Ý nghĩa:** lạc màn được sửa trên UI. Quyền sửa dữ liệu không nằm ở layout. Bài 05 sẽ chứng minh học sinh vẫn 403 khi gọi API tạo lớp dù họ mở được một trang.

```bash
git add web/src/app
git commit -m "bai-04 buoc-4: layout tutor va student theo role"
```

---

### Bước 5: Thử 401 và 403 trước khi viết lớp học

**Mục đích:** thấy ba mã 401, 403, 200 từ guard, khi chưa có SQL của lớp học. Lỗi quyền và lỗi câu query không bị trộn.

Thêm method tạm trên `AuthController` (xóa ở cuối bước hoặc để đến bài 05 rồi xóa khi đã có `POST /classes`):

```typescript
  @Get('tutor-only')
  @Roles('tutor')
  tutorOnly(@CurrentUser() user: AuthUser) {
    return { ok: true, id: user.id };
  }
```

`GET /api/auth/tutor-only`. Không `@Public()`.

Ba lần gọi:

1. Không cookie → 401, `error.code` là `UNAUTHORIZED`.
2. Cookie học sinh → 403, `error.code` là `FORBIDDEN`.
3. Cookie gia sư → 200, `{"data":{"ok":true,"id":...}}`.

Tạo học sinh bằng `POST /api/auth/register` với `"role":"student"` nếu bạn chưa có. Login từng user, lưu cookie bằng `curl -c`.

Có thể gom ba lần gọi vào `api/scripts/test-guard.mjs` bằng `fetch` tuần tự và `console.log` status. Chưa cần framework test. Script không được in `JWT_SECRET`.

**Kết quả mong đợi:** đúng ba mã như trên. `POST /api/auth/login` không cookie vẫn 200 hoặc 201 khi mật khẩu đúng (route public). Nếu login trả 401 trước cả khi sai mật khẩu, bạn quên `@Public()` trên login và guard jwt đã chặn.

**Ý nghĩa:** guard hỏng mà đã viết CRUD lớp thì không biết 403 đến từ role hay từ câu "không phải chủ lớp" trong service. Bài 05 giả định bước này đã xanh.

```bash
git add api/src
git commit -m "bai-04 buoc-5: thu 401 403 va route tutor-only"
```

---

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-04.md`](./tra-loi/bai-04.md), rồi:

```bash
git add docs/tra-loi/bai-04.md
git commit -m "bai-04 buoc-6: tra loi cau hoi kiem tra"
git tag bai-04
```

1. 401 khác 403 thế nào? Cho một URL thật của dự án với mỗi mã, và nói cookie lúc đó là gì.
2. Vì sao guard mặc định là khóa, `@Public()` là ngoại lệ? Làm ngược lại (mở mặc định, nhớ gắn guard) thì sót route sẽ thành lỗi loại nào?
3. Học sinh gọi `POST /api/classes` (bài 05) bị chặn ở guard nào? Gia sư khác chủ lớp sửa lớp đó thì chặn ở guard hay ở service? Vì sao không nhét cả hai vào `@Roles`?
4. Role đổi trong database khi token chưa hết hạn. Request tiếp theo thấy role mới hay role cũ? Nhờ đoạn code nào ở bài 03, và guard bài này đọc field nào?
5. Interceptor làm gì với `return { ok: true, users: 0 }` của health? `@RawResponse()` dùng để tránh chuyện gì khi response không phải JSON?
6. Layout `/tutor` có thay được guard không? Middleware có biết role không? Mỗi lớp đang kiểm tra điều gì?

## Checklist

- [ ] Không cookie tới `/api/auth/me` → 401 và `error.code`
- [ ] Học sinh tới route `@Roles('tutor')` → 403
- [ ] Gia sư tới route đó → 200 và `{ data: ... }`
- [ ] `POST /api/auth/login` vẫn `@Public()`
- [ ] Học sinh mở `/tutor` bị chuyển về `/student`
- [ ] Câu trả lời nằm trong `docs/tra-loi/bai-04.md`

Xong thì nhắn **"xong bài 04"**. Bài 05: bảng lớp, bảng nối học sinh, QueryBuilder trong repository.
