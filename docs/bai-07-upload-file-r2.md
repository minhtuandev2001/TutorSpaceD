# Bài 07 – Tải file lên Cloudflare R2

**Mục tiêu:** một cách tải file cho cả dự án. Bài này dùng cho ảnh hồ sơ. Các bài sau dùng lại đúng cơ chế cho đề bài, bài nộp, ảnh bảng, video ghi hình.

```
  Trình duyệt                Nest                         R2
       │  POST /api/uploads/presign                       │
       │  { folder, fileName, contentType }               │
       │─────────────────────────►│                       │
       │   { uploadUrl, key, publicUrl }                  │
       │◄─────────────────────────│   (ký PUT, 10 phút)  │
       │                                                  │
       │  PUT uploadUrl, body = file                      │
       │─────────────────────────────────────────────────►│
       │                                                  │
       │  PATCH hồ sơ, lưu key (không lưu file trong API) │
```

API không nhận byte của file. API ký một URL cho đúng một object, hết hạn sau 10 phút.

Bài này chia hai file:

- File này: lý thuyết, bước 1 và bước 2 (bucket, client S3, hàm ký URL).
- [bai-07-upload-file-r201.md](./bai-07-upload-file-r201.md): bước 3 đến hết (ai được xin URL folder nào, hook trình duyệt, avatar, câu hỏi).

---

## Phần 1 – Lý thuyết

### 1.1. File không đi qua Nest

Đưa file từ trình duyệt lên Nest rồi Nest chuyển tiếp lên R2 nghĩa là mỗi video đi qua process API hai lần: một lần nhận, một lần gửi. Ảnh bài nộp và bản ghi hình hàng trăm megabyte sẽ nằm trong RAM hoặc đĩa của API. Process đó còn đang giữ Socket.io và request lớp học.

Cách làm của dự án: trình duyệt xin một **presigned URL**. Đó là URL đã ký, cho phép **một** hành động (PUT đúng bucket, đúng key, đúng content-type) cho đến khi hết hạn (600 giây). Hết hạn thì URL đó vô dụng, phải xin lại. Ai có URL trong 10 phút đó upload được đúng object đó, không upload được object khác.

R2 nói API tương thích S3. SDK là `@aws-sdk/client-s3` và `@aws-sdk/s3-request-presigner`. Endpoint trỏ host `*.r2.cloudflarestorage.com`, region để `'auto'` vì R2 bắt SDK có region dù không dùng region AWS.

### 1.2. Key có thư mục, ngày, và UUID

```
avatars/2026-11-24/<uuid>.jpg
```

| Phần | Việc |
| --- | --- |
| `folder` | Phân hệ: `avatars`, `assignments`, `submissions`, `boards`, `recordings`. Xóa và quyền khác nhau |
| ngày `YYYY-MM-DD` | Tìm file theo ngày buổi học, không phải để làm quyền |
| UUID | Hai người cùng gửi `bai-lam.jpg` không ghi đè nhau |
| đuôi file | Trình duyệt còn biết loại khi mở. Không có dấu chấm thì dùng `bin` |

Database lưu **key**, không lưu URL đầy đủ. Đổi domain công khai hoặc CDN thì chỉ đổi `R2_PUBLIC_BASE`, không `UPDATE` hàng loạt cột URL. `publicUrl` trả về lúc upload để UI hiển thị ngay; thứ ghi vào `users.avatar_key` là `key`.

### 1.3. Ký URL là cấp quyền, nên kiểm tra trước khi ký

Presigned URL không hỏi lại Nest lúc PUT. Học sinh nào xin được URL của folder `assignments` thì tải được đề lên bucket của bạn. Service kiểm tra trước khi ký:

| Folder | Role được xin |
| --- | --- |
| `avatars` | tutor hoặc student |
| `assignments`, `recordings` | tutor |
| `submissions` | student |
| `boards` | tutor hoặc student (cả lớp dùng bảng) |

Whitelist content-type: `avatars` chỉ `image/*`. `submissions` là `image/*` hoặc `application/pdf`. Các folder còn lại trong bài này: ảnh hoặc pdf, chưa mở `video/*` (bài ghi hình sẽ nới whitelist có chủ đích, không nới từ bây giờ).

R2 không chặn dung lượng qua chữ ký PUT của bài này. Ô input trên web có `accept` và một ngưỡng kích thước. Đó là tiện cho người dùng, không phải biên giới an toàn. Biên giới của bài này là role và content-type lúc ký.

### 1.4. Bí mật R2 chỉ ở `api/.env`

`R2_ACCESS_KEY_ID` và `R2_SECRET_ACCESS_KEY` không có tiền tố `NEXT_PUBLIC_`. Trình duyệt không ký URL. Nó chỉ nhận URL đã ký. `web/.env` không có các biến này.

---

## Phần 2 – Thực hành

---

### Bước 1: Bucket và biến môi trường

**Mục đích:** có một bucket dev và bốn giá trị để SDK nối đúng account, không commit secret.

1. Cloudflare dashboard → R2 → tạo bucket tên `tutorspace-dev`.
2. R2 → API Tokens → token quyền Object Read & Write. Ghi lại account id, access key, secret.
3. Bật domain public của bucket (dev) hoặc domain riêng. Bạn cần gốc URL để ghép link xem ảnh.

Thêm vào `api/.env` và `api/.env.example`. Example để giá trị giả, không dán secret thật vào example:

```bash
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET=tutorspace-dev
R2_PUBLIC_BASE=https://pub-xxxx.r2.dev
```

- **`R2_ACCOUNT_ID`**
  Nằm trong hostname endpoint. Sai id thì SDK ký URL trỏ vào account không tồn tại, PUT sau đó lỗi, và lỗi đó xảy ra trên trình duyệt chứ không phải lúc boot nếu bạn không gọi `getOrThrow` lúc tạo client. Bước 2 gọi `getOrThrow` trong constructor để API không boot khi thiếu biến.

- **`R2_ACCESS_KEY_ID` và `R2_SECRET_ACCESS_KEY`**
  Cặp khóa của token. Secret chỉ trong `api/.env`. `git check-ignore` phải khớp file này. Example giữ tên biến và để trống hoặc để chuỗi `thay-bang-secret`.

- **`R2_BUCKET`**
  Tên bucket, không phải URL. Lệnh PUT ký kèm tên này. Trỏ nhầm bucket production từ máy dev là ghi file thật. Vì vậy tên dev có hậu tố `-dev`.

- **`R2_PUBLIC_BASE`**
  Gốc URL xem file, không có dấu `/` cuối. Khóa học ghép `${R2_PUBLIC_BASE}/${key}`. Domain này chỉ mở được sau khi bạn bật public dev domain hoặc custom domain trên R2. Không bật thì upload vẫn nằm trong bucket nhưng thẻ `<img>` không tải được.

**Kết quả mong đợi:** bucket thấy trên dashboard. `api/.env` có năm dòng. `web/.env` không có. Example được commit, `.env` thì không.

**Ý nghĩa:** hạ tầng file là dịch vụ riêng, giống Postgres là dịch vụ riêng. API chỉ giữ chìa khóa ký.

```bash
git add api/.env.example
git commit -m "bai-07 buoc-1: bien moi truong r2 trong env example"
```

---

### Bước 2: Ký URL trong `StorageService`

**Mục đích:** một class duy nhất tạo client S3 và trả `uploadUrl`, `key`, `publicUrl`. Controller các bài sau không tự `new S3Client`.

```bash
cd api
npm i @aws-sdk/client-s3 @aws-sdk/s3-request-presigner
```

`@aws-sdk/client-s3` là client. `@aws-sdk/s3-request-presigner` có `getSignedUrl`. Không cài thêm SDK Cloudflare riêng: R2 dùng cùng lời gọi S3, khác endpoint.

`api/src/modules/storage/storage.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PutObjectCommand, S3Client } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';
import { randomUUID } from 'node:crypto';

export type UploadFolder = 'avatars' | 'assignments' | 'submissions' | 'boards' | 'recordings';

@Injectable()
export class StorageService {
  private readonly s3: S3Client;

  constructor(private readonly config: ConfigService) {
    this.s3 = new S3Client({
      region: 'auto',
      endpoint: `https://${config.getOrThrow<string>('R2_ACCOUNT_ID')}.r2.cloudflarestorage.com`,
      credentials: {
        accessKeyId: config.getOrThrow<string>('R2_ACCESS_KEY_ID'),
        secretAccessKey: config.getOrThrow<string>('R2_SECRET_ACCESS_KEY'),
      },
    });
  }

  async createUploadUrl(opts: { folder: UploadFolder; fileName: string; contentType: string }) {
    const ext = opts.fileName.split('.').pop()?.toLowerCase() ?? 'bin';
    const day = new Date().toISOString().slice(0, 10);
    const key = `${opts.folder}/${day}/${randomUUID()}.${ext}`;
    const url = await getSignedUrl(
      this.s3,
      new PutObjectCommand({
        Bucket: this.config.getOrThrow<string>('R2_BUCKET'),
        Key: key,
        ContentType: opts.contentType,
      }),
      { expiresIn: 600 },
    );
    const base = this.config.getOrThrow<string>('R2_PUBLIC_BASE').replace(/\/$/, '');
    return { uploadUrl: url, key, publicUrl: `${base}/${key}` };
  }
}
```

Giải thích:

- **`new S3Client` trong constructor**
  Một client cho cả process, không tạo lại mỗi request. `getOrThrow` làm app không boot khi thiếu khóa. Lỗi cấu hình lộ lúc deploy, không lộ lúc học sinh bấm tải ảnh.

- **`region: 'auto'`**
  R2 không dùng region kiểu `ap-southeast-1`. SDK vẫn đòi field region. `'auto'` là giá trị Cloudflare bảo dùng với endpoint riêng. Sai region mà endpoint đúng vẫn có thể ký URL bị từ chối.

- **`endpoint` ghép account id**
  Đây là chỗ SDK gửi lời ký, không phải URL public xem file. Nhầm với `R2_PUBLIC_BASE` thì bạn ký lên domain đọc và PUT thất bại.

- **`ext` từ tên file**
  Lấy đoạn sau dấu chấm cuối, viết thường. `a.b.JPG` thành `jpg`. Không có dấu chấm thì `bin`. Đuôi không phải chỗ tin để kiểm loại file: bước 3 mới nhìn `contentType`. Đuôi chỉ để URL dễ mở.

- **`key` gồm folder, ngày, UUID**
  Như mục 1.2. `randomUUID` của `node:crypto`, không lấy từ tên người dùng. Client không được gửi `key` sẵn: gửi được thì họ ghi đè object của người khác.

- **`PutObjectCommand` với `ContentType`**
  Chữ ký buộc PUT sau đó gửi cùng content-type. Ký `image/jpeg` mà PUT `text/html` thì R2 từ chối. Đó là một phần của "một hành động cụ thể".

- **`expiresIn: 600`**
  Giây, tức 10 phút. Không phải mili giây. URL quá hạn thì trình duyệt nhận 403 từ R2 và phải xin presign lại. Không kéo dài đến vài ngày: URL lộ trong log trình duyệt còn dùng được suốt hạn đó.

- **`publicUrl` cắt dấu `/` cuối của base**
  Example có người dán URL kèm `/`. Ghép thẳng sẽ thành `//avatars/...` hoặc host lạ. `replace` chỉ bỏ một dấu `/` cuối nếu có.

`storage.module.ts` khai báo provider `StorageService` và `exports: [StorageService]`. Import module này vào `AppModule`. Chưa cần controller ở bước này.

**Kết quả mong đợi:** API boot khi `.env` đủ biến. Thiếu `R2_ACCOUNT_ID` thì boot ném lỗi tên biến. Chưa có route HTTP nào ký URL.

**Ý nghĩa:** mọi bài sau xin URL qua một hàm. Đổi hạn 10 phút hay đổi cách đặt key thì sửa một file.

```bash
git add api/src api/package.json api/package-lock.json
git commit -m "bai-07 buoc-2: storage service ky presigned url"
```

---

**Tiếp theo:** route presign, hook tải file, và avatar hồ sơ nằm ở [bai-07-upload-file-r201.md](./bai-07-upload-file-r201.md).
