# Bài 07 (tiếp) – Tải file lên Cloudflare R2

Phần trước (lý thuyết, bước 1 và bước 2): [bai-07-upload-file-r2.md](./bai-07-upload-file-r2.md). Các chỗ ghi "mục 1.2", "mục 1.3" đều nằm ở file đó.

---

### Bước 3: Route xin chữ ký

**Mục đích:** `POST /api/uploads/presign` chỉ ký khi folder đúng role và content-type nằm trong whitelist. Sai thì không có URL.

Thêm `DeleteObjectCommand` vào dòng import `@aws-sdk/client-s3` đã có trong `storage.service.ts`, rồi thêm method:

```typescript
  async deleteObject(key: string) {
    await this.s3.send(
      new DeleteObjectCommand({
        Bucket: this.config.getOrThrow<string>('R2_BUCKET'),
        Key: key,
      }),
    );
  }
```

Hàm xóa đúng key trong bucket. Không nhận URL public và không có route HTTP riêng: client gửi key tùy ý sẽ xóa file của người khác. Chỉ service hồ sơ gọi hàm này, với key đang nằm trên dòng user của chính người đó.

`api/src/modules/storage/dto/presign.dto.ts`:

```typescript
import { IsIn, IsString, MaxLength } from 'class-validator';
import type { UploadFolder } from '../storage.service.js';

const FOLDERS = ['avatars', 'assignments', 'submissions', 'boards', 'recordings'] as const;

export class PresignDto {
  @IsIn(FOLDERS as unknown as string[])
  folder: UploadFolder;

  @IsString()
  @MaxLength(200)
  fileName: string;

  @IsString()
  @MaxLength(100)
  contentType: string;
}
```

`api/src/modules/storage/uploads.service.ts`:

```typescript
import { BadRequestException, ForbiddenException, Injectable } from '@nestjs/common';
import type { AuthUser } from '../auth/auth-user.js';
import { StorageService, type UploadFolder } from './storage.service.js';
import { PresignDto } from './dto/presign.dto.js';

const tutorOnly: UploadFolder[] = ['assignments', 'recordings'];
const studentOnly: UploadFolder[] = ['submissions'];

@Injectable()
export class UploadsService {
  constructor(private readonly storage: StorageService) {}

  presign(dto: PresignDto, user: AuthUser) {
    if (tutorOnly.includes(dto.folder) && user.role !== 'tutor') {
      throw new ForbiddenException();
    }
    if (studentOnly.includes(dto.folder) && user.role !== 'student') {
      throw new ForbiddenException();
    }
    if (!allowedType(dto.folder, dto.contentType)) {
      throw new BadRequestException('Loại file không được phép');
    }
    return this.storage.createUploadUrl(dto);
  }
}

function allowedType(folder: UploadFolder, contentType: string): boolean {
  if (folder === 'avatars') {
    return contentType.startsWith('image/');
  }
  if (folder === 'submissions') {
    return contentType.startsWith('image/') || contentType === 'application/pdf';
  }
  return contentType.startsWith('image/') || contentType === 'application/pdf';
}
```

Controller:

```typescript
@Controller('uploads')
export class UploadsController {
  constructor(private readonly uploads: UploadsService) {}

  @Post('presign')
  presign(@Body() dto: PresignDto, @CurrentUser() user: AuthUser) {
    return this.uploads.presign(dto, user);
  }
}
```

Không `@Public()`. Không cookie thì 401. Không `@Roles` trên cả route vì cả hai role đều xin được `avatars` và `boards`. Phân nhánh folder nằm trong service, nơi có bảng mục 1.3.

Giải thích:

- **`tutorOnly` / `studentOnly`**
  Học sinh xin `assignments` → 403, `createUploadUrl` không chạy, không có URL nào bị ký. Gia sư xin `submissions` cũng 403. `avatars` và `boards` không nằm trong hai mảng nên cả hai role đều qua được nhánh role.

- **`allowedType` trước khi ký**
  Content-type sai là 400, không phải 403. 403 là sai người. 400 là đúng người, sai loại file. `avatars` không nhận pdf. `submissions` nhận ảnh hoặc pdf, đúng bài nộp. Các folder kia chưa nhận `video/*`. Khi bài ghi hình cần video, sửa hàm này có chủ đích và viết thêm một dòng test, đừng nới `return true`.

- **DTO không có field `key`**
  `forbidNonWhitelisted` từ chối `"key": "avatars/ai-do/a.jpg"`. Key chỉ do `createUploadUrl` sinh. Đó là cách chặn ghi đè.

- **`deleteObject` không phải route công khai**
  Không có `DELETE /api/uploads` nhận key từ client. Client gửi key tùy ý sẽ xóa file của người khác. Xóa avatar cũ là việc của service hồ sơ, dùng key đang nằm trên dòng user của chính họ.

**Kết quả mong đợi:** cookie học sinh, body `{ "folder": "assignments", "fileName": "a.jpg", "contentType": "image/jpeg" }` → 403. Cùng cookie, folder `avatars`, content-type `image/png` → 200 và `data.uploadUrl` là URL https, `data.key` bắt đầu bằng `avatars/`. `contentType` là `text/plain` với folder `avatars` → 400. Không cookie → 401.

**Ý nghĩa:** URL ký ra là quyền đã thu hẹp. Kiểm tra sau khi đã PUT thì file nằm trong bucket rồi.

```bash
git add api/src
git commit -m "bai-07 buoc-3: presign theo role va content-type"
```

---

### Bước 4: Hai bước trên trình duyệt

**Mục đích:** một hàm `uploadFile` xin URL rồi PUT thẳng lên R2. Các trang sau gọi hàm này, không viết lại hai `fetch`.

`web/src/lib/upload.ts`:

```typescript
export type UploadFolder = 'avatars' | 'assignments' | 'submissions' | 'boards' | 'recordings';

export async function uploadFile(file: File, folder: UploadFolder) {
  const presign = await fetch('/api/uploads/presign', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    credentials: 'include',
    body: JSON.stringify({
      folder,
      fileName: file.name,
      contentType: file.type,
    }),
  });
  const body = await presign.json();
  if (!presign.ok) {
    throw new Error(body.error?.message ?? 'Không xin được URL');
  }
  const put = await fetch(body.data.uploadUrl, {
    method: 'PUT',
    body: file,
    headers: { 'Content-Type': file.type },
  });
  if (!put.ok) {
    throw new Error('Tải file lên kho thất bại');
  }
  return body.data as { key: string; publicUrl: string; uploadUrl: string };
}
```

Giải thích:

- **`fetch('/api/uploads/presign')` cùng origin**
  Đi qua rewrite, kèm cookie vì `credentials: 'include'`. Thiếu cờ thì guard 401 và bạn tưởng R2 hỏng. Không gọi cổng 3001 từ trình duyệt cho bước này.

- **`body.data.uploadUrl`**
  Interceptor bài 04 bọc `{ data }`. Đọc `body.uploadUrl` sẽ là `undefined`, PUT đi vào URL hỏng. Lỗi đó không phải lỗi chữ ký.

- **`PUT` thẳng `uploadUrl`**
  Bước hai không qua Nest. Body là file. Header `Content-Type` phải trùng `file.type` đã ký. Lệch thì R2 403. Method phải là `PUT` vì lệnh đã ký là `PutObject`, không phải `POST`.

- **Giá trị trả về có `key` và `publicUrl`**
  Chỗ gọi lưu `key` vào API của riêng nghiệp vụ (hồ sơ, bài nộp). `publicUrl` để hiện ngay. Đừng lưu `uploadUrl`: nó hết hạn sau 10 phút và mang chữ ký.

**Kết quả mong đợi:** gọi `uploadFile` từ một nút tạm với ảnh nhỏ, folder `avatars`, thấy object trong bucket đúng key. Quá 10 phút dùng lại `uploadUrl` cũ thì PUT thất bại, phải gọi `uploadFile` lại.

**Ý nghĩa:** hai chặng cố định. Nest không thấy byte file. Bucket thấy object.

```bash
git add web/src/lib/upload.ts
git commit -m "bai-07 buoc-4: ham uploadFile hai buoc"
```

---

### Bước 5: Avatar trên hồ sơ

**Mục đích:** vòng đủ "xin URL → PUT → lưu key → hiện ảnh", và đổi ảnh thì xóa object cũ.

Thêm cột vào `UserEntity`:

```typescript
  @Column({ name: 'avatar_key', type: 'varchar', length: 300, nullable: true })
  avatarKey?: string;
```

`select` mặc định vẫn lấy cột này (không `select: false`). Generate migration `AddUserAvatarKey`, đọc file thấy `avatar_key`, rồi `migration:run`.

DTO `UpdateAvatarDto` chỉ một field:

```typescript
export class UpdateAvatarDto {
  @IsString()
  @MaxLength(300)
  avatarKey: string;
}
```

Trong `UsersService`, method `updateAvatar(userId, avatarKey)`:

- Tải user theo id.
- Nếu key mới không bắt đầu bằng `avatars/` thì `BadRequestException`. Chặn client gửi key của folder `submissions` vào cột avatar.
- Nếu user đã có `avatarKey` khác key mới, gọi `storage.deleteObject(avatarKey cũ)` rồi mới lưu key mới.
- Lưu và trả `{ avatarKey, publicUrl }` hoặc chỉ `{ avatarKey }`. UI ghép public URL từ key **hoặc** nhận `publicUrl` do service ghép bằng `R2_PUBLIC_BASE`. Ghép ở service cho một chỗ. Đừng bắt trình duyệt biết tên biến env.

`UsersModule` import `StorageModule` để inject `StorageService`.

Route `PATCH /api/users/me/avatar`, không `@Public()`, dùng `@CurrentUser()`. Không nhận user id từ URL.

Trang profile: `<input type="file" accept="image/*">`. Đổi file thì `uploadFile(file, 'avatars')`, rồi PATCH key lên API, rồi hiện `<img src={publicUrl} alt="">`. `accept` chỉ là gợi ý của ô chọn file. API vẫn từ chối content-type không phải ảnh ở bước 3.

**Kết quả mong đợi:**

- Ảnh hiện trên hồ sơ sau khi tải.
- Tải ảnh thứ hai: key trong database đổi, object cũ không còn trong bucket (hoặc lệnh xóa đã được gọi; nếu R2 trả 404 vì key cũ không tồn tại thì service bỏ qua lỗi 404 và vẫn lưu key mới).
- Học sinh xin presign folder `assignments` → 403.
- Đợi quá 10 phút, PUT bằng URL cũ thất bại.

**Ý nghĩa:** avatar là file nhỏ để chứng minh cả vòng. Đề bài và bài nộp các bài sau gọi `uploadFile` với folder khác, không mở thêm một kiểu upload thứ hai.

```bash
git add api/src web/src
git commit -m "bai-07 buoc-5: avatar ho so qua r2"
```

---

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-07.md`](./tra-loi/bai-07.md), rồi:

```bash
git add docs/tra-loi/bai-07.md
git commit -m "bai-07 buoc-6: tra loi cau hoi kiem tra"
git tag bai-07
```

1. Presigned URL cho phép hành động gì, trong bao lâu, và ai kiểm tra role — Nest lúc xin URL hay R2 lúc PUT?
2. Vì sao key có UUID? Hai người cùng tải file tên `anh-de-bai.jpg` nếu key chỉ là tên file thì chuyện gì xảy ra trên bucket?
3. Kiểm tra loại file ở những tầng nào? Vì sao `accept="image/*"` trên ô input không đủ?
4. Lưu `key` thay vì URL đầy đủ thì được gì khi đổi `R2_PUBLIC_BASE`? `uploadUrl` có được lưu vào cột `avatar_key` không?
5. Học sinh xin folder `assignments` nhận mã nào? Gia sư xin `avatars` với `contentType` là `text/plain` nhận mã nào? Hai mã đó khác nhau vì sao?
6. Vì sao API không nhận multipart của chính file ảnh hồ sơ, dù ảnh rất nhỏ?

## Checklist

- [ ] Avatar hiện trên hồ sơ
- [ ] Đổi avatar thì object cũ được xóa (hoặc key cũ không còn là key đang lưu)
- [ ] Học sinh xin presign `assignments` → 403
- [ ] URL quá 10 phút thì phải xin lại
- [ ] Secret R2 không nằm trong `web/.env`
- [ ] Câu trả lời nằm trong `docs/tra-loi/bai-07.md`

Xong thì nhắn **"xong bài 07"**. Trạm giai đoạn A: gia sư tạo lớp, học sinh vào bằng mã. Ảnh hồ sơ đi đường R2, không đi qua đĩa của Nest.
