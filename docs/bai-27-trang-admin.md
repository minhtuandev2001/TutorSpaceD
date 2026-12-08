# Bài 27 – Trang quản trị

**Mục tiêu:** có vai trò thứ ba, `admin`. Người này xem số người dùng, số lớp, buổi trong tuần, dung lượng file, và khóa được tài khoản vi phạm. Khóa không xóa dữ liệu. Mọi hành động nhạy ghi một dòng `audit_logs`. Tutor và học sinh gọi `/api/admin` nhận 403.

```
 Cookie đăng nhập
       │
       ▼
 Layout /admin  ── GET /api/auth/me ── role khác admin thì rời trang
       │
       ▼
 Nest @Roles('admin')  ── đây mới là cửa thật
       │
       ├─ stats (COUNT)
       ├─ deactivate user  (deactivated_at, không DELETE)
       └─ audit_logs
```

---

## Phần 1 – Lý thuyết

### 1.1. Admin không đăng ký bằng form công khai

Form đăng ký bài 03 chỉ tạo `tutor` hoặc `student`. Nếu thêm lựa chọn "admin" trên form, bất kỳ ai cũng tự nâng quyền. Tài khoản admin được tạo bằng script trên máy chủ, email và mật khẩu lấy từ biến môi trường, chạy một lần. Script từ chối chạy khi biến trống.

### 1.2. Khóa tài khoản khác với xóa tài khoản

User đã có lớp, bài nộp, báo cáo, bản ghi. `DELETE` kèm cascade làm mất lịch sử của cả lớp. `deactivated_at` khác null thì đăng nhập trả 401 và mọi request sau đó cũng 401, vì strategy JWT đọc user từ DB mỗi lần (bài 03–04) và thấy cột này. Dữ liệu cũ còn nguyên. Mở khóa là đặt cột về null.

### 1.3. Giấu nút không phải là phân quyền

Menu học sinh không có chữ "Quản trị". Người gõ `https://app.tutorspace.app/admin` vẫn tới được layout. Layout gọi `/api/auth/me` và đẩy họ đi nếu role không phải admin. Việc đó chỉ để khỏi hiện số liệu rồi mới lỗi. Người gọi thẳng `GET /api/admin/stats` bằng cookie tutor phải nhận 403 từ `RolesGuard`. Bỏ guard, layout có giấu cũng vô nghĩa.

### 1.4. Audit là bảng append-only

`audit_logs` ghi: ai, hành động, lúc nào, metadata jsonb. Bài này ghi ba hành động: `user.deactivate`, `user.reactivate`, `user.role_change`. Không có API sửa hoặc xóa log cho admin thường. Sai thì ghi một dòng mới, không sửa dòng cũ.

---

## Phần 2 – Thực hành

---

### Bước 1: Role `admin` và cột khóa

**Mục đích:** database nhận vai trò mới, và có chỗ ghi thời điểm khóa.

Sửa union role bài 04 thành `'tutor' | 'student' | 'admin'`. Sửa `RolesGuard` để mảng role đọc được `'admin'` (kiểu generic đang là `'tutor' | 'student'` thì thêm `'admin'`).

Entity user thêm:

```typescript
@Column({ name: 'deactivated_at', type: 'timestamptz', nullable: true })
deactivatedAt: Date | null;
```

Giải thích từng dòng:

- `deactivated_at` — null là tài khoản đang dùng được. Có giá trị là lúc bị khóa.
- `timestamptz` — biết khi nào khóa, phục vụ audit đối chiếu. Một boolean `is_active` không nói được lúc nào.
- `Date | null` — khóa rồi mở lại thì ghi null.

Migration role viết tay, cùng lý do enum bài 25:

```typescript
import { MigrationInterface, QueryRunner } from 'typeorm';

export class AddAdminRole1736000000000 implements MigrationInterface {
  name = 'AddAdminRole1736000000000';
  transaction = false;

  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(
      `ALTER TYPE "users_role_enum" ADD VALUE IF NOT EXISTS 'admin'`,
    );
    await queryRunner.query(
      `ALTER TABLE "users" ADD COLUMN IF NOT EXISTS "deactivated_at" TIMESTAMPTZ`,
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`ALTER TABLE "users" DROP COLUMN IF EXISTS "deactivated_at"`);
  }
}
```

Giải thích từng dòng:

- `transaction = false` — `ADD VALUE` cho enum không chạy trong transaction.
- `users_role_enum` — kiểm tra tên thật bằng `\dT` trước khi gõ. TypeORM có thể đặt tên khác nếu cột role khai báo khác.
- `ADD VALUE IF NOT EXISTS 'admin'` — giá trị mới. User cũ vẫn là tutor hoặc student.
- `ADD COLUMN IF NOT EXISTS "deactivated_at"` — cột khóa. `IF NOT EXISTS` để lần chạy lại không gãy giữa chừng sau khi enum đã thêm mà cột chưa thêm (vì transaction đã tắt, hai lệnh không còn nguyên tử).
- `down` chỉ xóa cột. Không gỡ giá trị enum, cùng lý do bài 25.

Trong `JwtStrategy.validate` và trong login mật khẩu, sau khi tìm thấy user:

```typescript
if (user.deactivatedAt) {
  throw new UnauthorizedException('Tài khoản đã bị khóa');
}
```

Giải thích từng dòng:

- Kiểm tra trên bản ghi DB, không kiểm tra claim trong JWT. Token cũ của người vừa bị khóa hết hiệu lực ở request kế tiếp, không cần đợi token hết hạn.
- `UnauthorizedException` — 401. Họ không còn là phiên hợp lệ. 403 dành cho "đúng là bạn, nhưng việc này cấm".

Chạy migration.

**Kết quả mong đợi:** `\d users` có `deactivated_at`. Một user đặt `deactivated_at = now()` bằng SQL thì đăng nhập nhận 401. Đặt lại null thì đăng nhập được. Đăng ký thường không tạo được role admin (DTO `@IsIn(['tutor', 'student'])`).

**Ý nghĩa:** khóa là một cột thời gian. Quyền admin là một giá trị enum không có trên form.

```bash
git add api/src api/src/database/migrations
git commit -m "bai-27 buoc-1: role admin va cot deactivated_at"
```

---

### Bước 2: Script seed một admin

**Mục đích:** tạo đúng một tài khoản admin từ biến môi trường, không mở route HTTP.

Thêm vào `api/.env.example`:

```bash
ADMIN_EMAIL=
ADMIN_PASSWORD=
```

`api/src/database/seed-admin.ts`:

```typescript
import 'reflect-metadata';
import bcrypt from 'bcryptjs';
import { DataSource } from 'typeorm';
import { AppDataSource } from './data-source.js';

async function main() {
  const email = process.env.ADMIN_EMAIL?.trim().toLowerCase();
  const password = process.env.ADMIN_PASSWORD;
  if (!email || !password || password.length < 12) {
    throw new Error('Cần ADMIN_EMAIL và ADMIN_PASSWORD (ít nhất 12 ký tự)');
  }
  const ds: DataSource = await AppDataSource.initialize();
  const existing = await ds.query(`SELECT id, role FROM users WHERE email = $1`, [email]);
  if (existing.length > 0) {
    console.log(`Đã có user ${email}, role=${existing[0].role}. Không đổi.`);
    await ds.destroy();
    return;
  }
  const passwordHash = await bcrypt.hash(password, 10);
  await ds.query(
    `INSERT INTO users (email, full_name, password_hash, role) VALUES ($1, $2, $3, 'admin')`,
    [email, 'Quản trị', passwordHash],
  );
  console.log(`Đã tạo admin ${email}`);
  await ds.destroy();
}

main().catch((err) => {
  console.error(err);
  process.exit(1);
});
```

Đối chiếu tên cột `password_hash`, `full_name` với entity bài 02–03. Sửa câu INSERT cho khớp cột thật (có thể thêm `created_at` nếu cột đó không có default).

Giải thích từng dòng:

- `import 'reflect-metadata'` — DataSource của TypeORM cần reflect khi khởi tạo entity. Đặt dòng đầu.
- `bcrypt.hash(password, 10)` — cùng thư viện và cùng cost với đăng ký bài 03. Hash lệch thuật toán thì đăng nhập không khớp.
- `ADMIN_EMAIL` trim và lower case — trùng cách chuẩn hóa email lúc đăng nhập, nếu bài 03 đã lower case. Nếu bài 03 chưa lower case, làm cùng một cách ở cả hai nơi trong bước này.
- `password.length < 12` — mật khẩu admin ngắn bị từ chối ngay trong script. Không có form để hiện lỗi này cho "người dùng".
- `AppDataSource.initialize()` — cùng cửa với migration, không boot Nest, không mở cổng.
- `SELECT` trước — script chạy lần hai không tạo user thứ hai và không ghi đè mật khẩu. Đổi mật khẩu admin là việc có chủ đích, làm bằng lệnh riêng sau này, không phải bằng cách chạy lại seed.
- `Không đổi` — in ra rồi thoát 0. CI có thể gọi seed mỗi lần deploy mà không reset tài khoản.
- `INSERT ... 'admin'` — role viết trong SQL của script, không nhận từ argv. Không có cách gọi `node seed-admin.js tutor` để tạo nhầm.
- `$1, $2, $3` — tham số. Email không được nối vào chuỗi SQL.
- `process.exit(1)` — thiếu biến thì process lỗi. Deploy phải thấy đỏ, không được im lặng bỏ qua admin.

Thêm script `package.json` của api: `"seed:admin": "node --experimental-strip-types src/database/seed-admin.ts"` hoặc, nếu dự án chỉ chạy file đã build, `"seed:admin": "node dist/database/seed-admin.js"` sau `npm run build`. Chọn đúng cách `api` đang chạy migration.

Local:

```bash
cd api
export ADMIN_EMAIL=admin@example.com
export ADMIN_PASSWORD='mot-cau-dai-hon-muoi-hai'
npm run seed:admin
```

Trên Windows bash, `export` vẫn dùng được. Không ghi mật khẩu vào file được commit.

**Kết quả mong đợi:** lần một in `Đã tạo admin`. Đăng nhập bằng email đó, `GET /api/auth/me` trả `role: "admin"`. Lần hai in `Đã có user`, vẫn một dòng trong `users`. Chạy thiếu `ADMIN_PASSWORD` thì process thoát mã 1.

**Ý nghĩa:** admin là dữ liệu vận hành, sinh ra trên máy chủ, không phải một lựa chọn của form đăng ký.

```bash
git add api/src/database/seed-admin.ts api/package.json api/.env.example
git commit -m "bai-27 buoc-2: script seed tai khoan admin"
```

---

Phần tiếp (số liệu, trang, audit, chặn 403): [bai-27-trang-admin01.md](./bai-27-trang-admin01.md).
