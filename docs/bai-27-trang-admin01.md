# Bài 27 (tiếp) – Số liệu, trang quản trị, nhật ký

Phần trước (role và seed): [bai-27-trang-admin.md](./bai-27-trang-admin.md).

---

### Bước 3: API thống kê và danh sách

**Mục đích:** một request cho dashboard, một request cho bảng user, một request cho bảng lớp. Toàn bộ query nằm trong repository.

Nếu bài 07 chưa lưu metadata file, thêm bảng `storage_objects` ngay trong bài này: `key` varchar unique, `size_bytes` bigint, `folder` varchar, `created_at`. Chỗ `createUploadUrl` sau khi cấp key thì `INSERT` dòng size 0; khi client báo upload xong (hoặc khi submission/recording lưu key) thì `UPDATE` size. Bài 22 đã biết `sizeBytes` của recording: khi `markReady`, upsert một dòng `storage_objects`. Cộng dung lượng từ bảng này. Gọi API R2 để `ListObjects` mỗi lần mở dashboard thì chậm và tốn lượt gọi.

`api/src/modules/admin/admin.repository.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { DataSource } from 'typeorm';

@Injectable()
export class AdminRepository {
  constructor(private readonly dataSource: DataSource) {}

  async stats() {
    const row = await this.dataSource
      .createQueryBuilder()
      .select(`(SELECT COUNT(*) FROM users)`, 'users')
      .addSelect(`(SELECT COUNT(*) FROM users WHERE role = 'tutor')`, 'tutors')
      .addSelect(`(SELECT COUNT(*) FROM users WHERE role = 'student')`, 'students')
      .addSelect(`(SELECT COUNT(*) FROM users WHERE role = 'admin')`, 'admins')
      .addSelect(`(SELECT COUNT(*) FROM classes)`, 'classes')
      .addSelect(
        `(SELECT COUNT(*) FROM sessions WHERE starts_at >= date_trunc('week', NOW()))`,
        'sessionsThisWeek',
      )
      .addSelect(`(SELECT COALESCE(SUM(size_bytes), 0) FROM storage_objects)`, 'storageBytes')
      .getRawOne<Record<string, string>>();
    return {
      users: Number(row?.users ?? 0),
      tutors: Number(row?.tutors ?? 0),
      students: Number(row?.students ?? 0),
      admins: Number(row?.admins ?? 0),
      classes: Number(row?.classes ?? 0),
      sessionsThisWeek: Number(row?.sessionsThisWeek ?? 0),
      storageBytes: row?.storageBytes ?? '0',
    };
  }
}
```

Giải thích từng dòng:

- Subquery trong `select` — mỗi số là một `COUNT` độc lập. Với lượng dữ liệu của một sản phẩm gia sư mới, cách này dễ đọc. Khi bảng lớn, tách từng query hoặc dùng một snapshot định kỳ. Bài này chưa cần.
- `role = 'tutor'` — đếm theo giá trị enum, gồm cả tài khoản đã khóa. Dashboard cần biết có bao nhiêu hồ sơ, không chỉ bao nhiêu người đang đăng nhập được. Muốn tách "đang hoạt động", thêm một số `deactivated_at IS NULL` sau này.
- `date_trunc('week', NOW())` — đầu tuần theo giờ server. Đặt `TZ=Asia/Ho_Chi_Minh` trên process (bài 28) để tuần không cắt theo UTC.
- `COALESCE(SUM(size_bytes), 0)` — bảng rỗng thì `SUM` là null. Coalesce thành 0 để UI không hiện chữ null.
- `Number(...)` — `COUNT` về Node là chuỗi. `storageBytes` giữ chuỗi vì bigint có thể lớn hơn `Number.MAX_SAFE_INTEGER` khi bucket đã chứa nhiều video. UI chia cho `1024 * 1024 * 1024` bằng `Number` khi bạn chắc còn trong miền an toàn, và hiện GB với một chữ số lẻ.

`GET /api/admin/stats` trả object đó. `@Roles('admin')` đặt trên controller:

```typescript
@Controller('admin')
@Roles('admin')
export class AdminController {
  constructor(private readonly admin: AdminService) {}

  @Get('stats')
  stats() {
    return this.admin.stats();
  }
}
```

Giải thích từng dòng:

- `@Controller('admin')` và `@Roles('admin')` trên lớp — mọi method bên dưới đều đòi role admin. Quên gắn trên một method mới thì vẫn được lớp bảo vệ.
- Service `stats()` chỉ gọi repository. Không có kiểm tra role trong service: guard đã làm. Service vẫn không nhận `userId` từ query string để "xem hộ".

Thêm `GET /api/admin/users?q=` tìm theo email hoặc tên, phân trang `limit` 20. `GET /api/admin/classes` liệt kê lớp, tên gia sư chủ, số buổi. Cả hai trong `AdminRepository`, tham số tìm kiếm là tham số SQL, không nối chuỗi.

**Kết quả mong đợi:** cookie admin, `GET /api/admin/stats` trả các số khớp `SELECT COUNT(*)` bạn tự chạy. Cookie tutor gọi cùng URL trả 403, body `{ error: { code: "FORBIDDEN" } }`. Không có cookie thì 401.

**Ý nghĩa:** số trên dashboard là SQL đếm tại thời điểm request. Không có bảng "stats" để quên cập nhật.

```bash
git add api/src/modules/admin api/src/modules/storage
git commit -m "bai-27 buoc-3: api thong ke cho admin"
```

---

### Bước 4: Khóa tài khoản và audit log

**Mục đích:** khóa hoặc mở một user, và để lại dòng không sửa được.

Entity `api/src/modules/admin/audit-log.entity.ts`:

```typescript
import { Column, CreateDateColumn, Entity, PrimaryGeneratedColumn } from 'typeorm';

@Entity({ name: 'audit_logs' })
export class AuditLogEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'actor_id', type: 'int' })
  actorId: number;

  @Column({ type: 'varchar', length: 80 })
  action: string;

  @Column({ name: 'target_user_id', type: 'int', nullable: true })
  targetUserId: number | null;

  @Column({ type: 'jsonb', default: {} })
  metadata: Record<string, unknown>;

  @CreateDateColumn({ name: 'created_at', type: 'timestamptz' })
  createdAt: Date;
}
```

Giải thích từng dòng:

- `actorId` — admin đã bấm. Lấy từ `@CurrentUser()`, không lấy từ body.
- `action` varchar 80 — mã ổn định: `user.deactivate`, `user.reactivate`. Không ghi cả câu tiếng Việt vào cột này; câu tiếng Việt ở UI khi hiển thị mã.
- `targetUserId` nullable — một số hành động sau này không nhắm vào user (xóa lớp). Bài này luôn có target.
- `metadata` jsonb — vai trò cũ, email, lý do ngắn. Không ghi mật khẩu, không ghi JWT.
- `createdAt` — chỉ có create. Không có `@UpdateDateColumn`. Repository không có method `update` hay `delete` cho bảng này.

DTO:

```typescript
export class DeactivateUserDto {
  @IsBoolean()
  deactivated: boolean;

  @IsOptional()
  @IsString()
  @MaxLength(300)
  reason?: string;
}
```

Service:

```typescript
async setDeactivated(actorId: number, targetId: number, deactivated: boolean, reason?: string) {
  if (actorId === targetId) throw new BadRequestException('Không khóa chính tài khoản đang dùng');
  const target = await this.users.findById(targetId);
  if (!target) throw new NotFoundException();
  if (target.role === 'admin' && deactivated) {
    throw new BadRequestException('Không khóa admin bằng màn này');
  }
  await this.users.setDeactivatedAt(targetId, deactivated ? new Date() : null);
  await this.audit.insert({
    actorId,
    action: deactivated ? 'user.deactivate' : 'user.reactivate',
    targetUserId: targetId,
    metadata: { reason: reason ?? null, email: target.email },
  });
  return { id: targetId, deactivated };
}
```

Giải thích từng dòng:

- `actorId === targetId` — admin tự khóa sẽ mất phiên ngay request sau và không tự mở được nếu chỉ có một admin.
- `role === 'admin'` — bài này không cho khóa admin lẫn nhau từ UI. Việc đó làm bằng SQL trên VPS khi bạn đã chắc. Tránh hai admin khóa nhau rồi không còn ai vào.
- `setDeactivatedAt` — một `UPDATE`. Không `DELETE`.
- `audit.insert` ngay sau update — nếu insert log lỗi, user đã bị khóa mà không có dòng. Bọc hai lệnh trong `dataSource.transaction` nếu bạn muốn chúng cùng sống cùng chết. Nên làm vậy:

```typescript
await this.dataSource.transaction(async (manager) => {
  await manager.update(UserEntity, { id: targetId }, { deactivatedAt: deactivated ? new Date() : null });
  await manager.insert(AuditLogEntity, { actorId, action, targetUserId: targetId, metadata });
});
```

Transaction nằm trong repository (`AdminRepository.setDeactivatedAndLog`), không viết SQL trong controller.

`PATCH /api/admin/users/:id/activation`, `@Roles('admin')` thừa hưởng từ lớp.

Chưa có nút đổi role. Khi thêm `PATCH` role, cùng transaction phải `insert` action `user.role_change`, metadata `{ from, to }`. Không có đường đổi role nào bỏ qua log. Ba mã bài này dùng là `user.deactivate`, `user.reactivate`, `user.role_change`.

**Kết quả mong đợi:** PATCH `deactivated: true` rồi user đó đăng nhập bị 401. Lớp và bài nộp của họ còn. `SELECT * FROM audit_logs` có một dòng `user.deactivate`, `actor_id` là admin, metadata có email. PATCH lại `false` thêm một dòng `user.reactivate`, không sửa dòng cũ. Admin tự PATCH id của mình nhận 400.

**Ý nghĩa:** khóa là cập nhật một cột. Nhật ký là thêm một dòng. Hai việc đi cùng nhau trong một transaction.

```bash
git add api/src/modules/admin api/src/database/migrations
git commit -m "bai-27 buoc-4: khoa tai khoan va audit log"
```

---

### Bước 5: Trang `/admin` và lưới thứ hai trên web

**Mục đích:** admin có chỗ xem. Người khác gõ URL thì ra ngoài. API vẫn là nơi trả 403.

`web/src/app/admin/layout.tsx` (server): fetch `/api/auth/me`, nếu `role !== 'admin'` thì `redirect('/')`. Cùng kiểu layout tutor bài 04.

`web/src/app/admin/page.tsx`: bốn ô — user, lớp, buổi tuần này, dung lượng (đổi `storageBytes` ra GB). Một đường Recharts theo tuần là phần thêm nếu bạn đã có chuỗi số; bài này chưa bắt query theo tuần ngoài `sessionsThisWeek`. Có thể bỏ biểu đồ, bốn ô là đủ tiêu chí.

`web/src/app/admin/users/page.tsx`: ô tìm, bảng email / role / trạng thái, nút Khóa hoặc Mở. Không có nút Xóa.

`web/src/app/admin/classes/page.tsx`: tên lớp, gia sư, số buổi.

Không thêm link "Quản trị" vào bottom tab học sinh hay sidebar gia sư. Admin gõ `/admin` hoặc bạn giữ một bookmark.

**Kết quả mong đợi:** đăng nhập admin, `/admin` hiện số khớp API. Tutor gõ `/admin` bị redirect. Tutor gọi API vẫn 403 dù có sửa React để hiện nút. Khóa một học sinh thử, học sinh đó không vào được, dòng audit có mặt.

**Ý nghĩa:** layout là lối đi cho người. Guard là cửa cho request. Làm cả hai, và biết cái nào mới là an toàn.

```bash
git add web/src/app/admin
git commit -m "bai-27 buoc-5: trang admin"
```

Điền [`docs/tra-loi/bai-27.md`](./tra-loi/bai-27.md):

```bash
git add docs/tra-loi/bai-27.md
git commit -m "bai-27 buoc-6: tra loi cau hoi kiem tra"
git tag bai-27
```

---

## Câu hỏi kiểm tra

1. Vì sao tài khoản admin sinh từ script và biến môi trường, không sinh từ form đăng ký?
2. Khóa bằng `deactivated_at` giữ lại những gì mà `DELETE` user sẽ làm mất?
3. Ba action nào bài này bắt buộc ghi vào `audit_logs`? Vì sao không có API sửa dòng log?
4. Giấu link trên UI và `@Roles('admin')` mỗi lớp chặn ai? Lớp nào còn tác dụng khi người gọi là `curl`?
5. Vì sao admin không được tự khóa chính mình trên màn này?
6. Vì sao dung lượng lấy từ `storage_objects` thay vì gọi R2 mỗi lần mở dashboard?

## Checklist

- [ ] Đăng nhập admin, dashboard đúng số
- [ ] Khóa user: người đó không đăng nhập, dữ liệu lớp còn
- [ ] `audit_logs` có deactivate và reactivate
- [ ] Tutor hoặc student vào `/api/admin/stats` nhận 403
- [ ] Tag `bai-27`
