# Bài 06 – Mã tham gia lớp

**Mục tiêu:** gia sư lấy được mã 6 ký tự và một link. Học sinh nhập mã (hoặc mở link) thì vào lớp. Mã hết hạn, hết lượt, hoặc bị thay bằng mã mới thì không vào được. Vào lần thứ hai không tạo dòng trùng và không báo lỗi.

```
  Gia sư  POST /api/classes/:id/join-code
              │  tắt mã active cũ, sinh mã mới
              ▼
         bảng join_codes
              │
  Học sinh POST /api/join { code }
              │  một transaction
              ▼
         class_students  +  used_count
```

Bài này chia hai file:

- File này: lý thuyết, bước 1 và bước 2 (bảng mã, hàm sinh mã, API của gia sư).
- [bai-06-ma-tham-gia01.md](./bai-06-ma-tham-gia01.md): bước 3 đến hết (học sinh vào lớp, giao diện, câu hỏi).

---

## Phần 1 – Lý thuyết

### 1.1. Mã không nằm trên bảng `classes`

| Cách | Được | Mất |
| --- | --- | --- |
| Cột `classes.join_code` | Một cột, dễ đọc | Không hết hạn, không thu hồi riêng, không đếm lượt. "Tạo mã mới" nghĩa là ghi đè, không còn lịch sử |
| Bảng `join_codes` | Hạn, thu hồi, trần lượt, đếm đã dùng | Thêm một bảng và một transaction |

Sản phẩm cần "mã cũ chết khi lộ". Đó là một dòng `is_active = false`, không phải xóa lớp. Chọn bảng riêng.

`expires_at` null nghĩa là không hết hạn. `max_uses` null nghĩa là không trần lượt. Đừng dùng `0` cho "không giới hạn": `0` đọc như "hết lượt ngay từ đầu".

### 1.2. Bộ chữ đọc được qua điện thoại

Sáu ký tự, lấy từ:

```
ABCDEFGHJKLMNPQRSTUVWXYZ23456789
```

Bỏ `I`, `O`, `0`, `1`. Trên điện thoại những ký tự đó dính vào nhau. Bộ còn lại 32 ký tự. `randomBytes` của `node:crypto` lấy entropy của hệ điều hành. `Math.random` không phải bộ sinh cho mã mà người lạ không được đoán. Mỗi byte chọn một ký tự bằng `byte % 32`. Độ lệch modulo trên 32 (ước của 256) là 0, nên cách này đều.

Mã sinh trên **API**. `web/src/lib` không được là nơi tạo mã: trình duyệt sinh mã thì gia sư không cần server, và bạn không còn chỗ tắt mã cũ.

### 1.3. Vào lớp là một transaction có khóa dòng

Ba việc phải cùng sống hoặc cùng chết: đọc mã, insert `class_students`, tăng `used_count`. Transaction là khối đó.

Chỉ bọc transaction chưa đủ với mức cô lập mặc định của Postgres (`READ COMMITTED`). Hai request cùng đọc `used_count = 4` khi `max_uses = 5`, cả hai thấy còn lượt, cả hai insert. Khóa dòng mã bằng `pessimistic_write` (`SELECT ... FOR UPDATE`) trong transaction: request thứ hai chờ request thứ nhất commit, rồi đọc `used_count` mới. Hết lượt thì 400.

Unique `(class_id, student_id)` ở bài 05 là lưới thứ hai cho cùng một học sinh bấm hai lần thật sát. Service vẫn kiểm tra trước và trả `{ already: true }` thay vì để unique nổ thành 500. Vào lại không phải lỗi: học sinh mất link, mở lại, phải vào được lớp, và `used_count` không tăng lần nữa.

### 1.4. Chuẩn hóa chuỗi mã

Người dùng gõ `x7k2pq` hoặc ` X7K2PQ `. Server `trim` rồi `toUpperCase` trước khi tìm. Client làm cùng việc để ô nhập đỡ khó nhìn. Chỉ chuẩn hóa ở client thì một client khác (curl) vẫn gửi chữ thường và nhận 404 oan.

---

## Phần 2 – Thực hành

---

### Bước 1: Entity `join_codes`

**Mục đích:** một mã là một dòng, gắn một lớp, tắt được mà không sửa bảng `classes`.

`api/src/database/entities/join-code.entity.ts`:

```typescript
import { Column, CreateDateColumn, Entity, PrimaryGeneratedColumn } from 'typeorm';

@Entity({ name: 'join_codes' })
export class JoinCodeEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'class_id', type: 'int' })
  classId: number;

  @Column({ type: 'varchar', length: 6, unique: true })
  code: string;

  @Column({ name: 'expires_at', type: 'timestamptz', nullable: true })
  expiresAt?: Date;

  @Column({ name: 'is_active', type: 'boolean', default: true })
  isActive: boolean;

  @Column({ name: 'max_uses', type: 'integer', nullable: true })
  maxUses?: number;

  @Column({ name: 'used_count', type: 'integer', default: 0 })
  usedCount: number;

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;
}
```

Thêm `JoinCodeEntity` vào mảng `entities` và vào `forFeature` của `ClassesModule`.

Giải thích từng cột:

- **`classId`**
  Lớp mà mã này mở. Không unique: một lớp có nhiều mã theo thời gian, phần lớn `is_active = false`. Không nhét mã vào `ClassEntity`.

- **`code` dài 6, unique cả bảng**
  Unique trên toàn bảng, không chỉ trong một lớp. Hai lớp không được cùng một mã, nếu không `POST /api/join` không biết vào lớp nào. `varchar(6)` chặn chuỗi dài hơn ở database; hàm sinh mã cũng chỉ viết đúng 6 ký tự.

- **`expiresAt` kiểu `timestamptz`**
  Có múi giờ. So với `new Date()` trên server là so thời điểm, không so chuỗi. Null là không hết hạn. Tên cột `expires_at`.

- **`isActive`**
  Tắt mã khi gia sư tạo mã mới, hoặc khi bạn muốn thu hồi sớm. Tìm lúc join luôn kèm `isActive: true`. Đừng xóa dòng: đếm và lịch sử còn để xem.

- **`maxUses` và `usedCount`**
  Trần và số lần vào lớp **lần đầu** thành công. Vào lại không tăng. Null `maxUses` là không trần. Default `usedCount` là 0 trong schema, không chỉ trong code.

Generate và run migration tên `CreateJoinCodes`. Đọc file: unique trên `code`, `timestamptz` trên `expires_at`.

**Kết quả mong đợi:** `\dt` có `join_codes`. API boot, chưa có route mới cũng được nếu bạn chưa viết controller. Build phải thấy entity trong data-source, nếu không thì bạn quên mảng `entities`.

**Ý nghĩa:** thu hồi mã là `UPDATE` một cờ. Lớp và học sinh không bị đụng.

```bash
git add api/src/database api/src/modules/classes/classes.module.ts
git commit -m "bai-06 buoc-1: bang join_codes"
```

---

### Bước 2: Sinh mã và API cho gia sư

**Mục đích:** chủ lớp tạo mã mới (mã active cũ của lớp đó tắt) và đọc mã đang active.

`api/src/modules/classes/join-code.ts`:

```typescript
import { randomBytes } from 'node:crypto';

const ALPHABET = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';

export function generateJoinCode(): string {
  const bytes = randomBytes(6);
  let code = '';
  for (const byte of bytes) {
    code += ALPHABET[byte % ALPHABET.length];
  }
  return code;
}
```

- **`randomBytes(6)`**
  Sáu byte từ CSPRNG của Node. Không `Math.random`. Mỗi byte một vị trí trong mã. Hàm đồng bộ, đủ nhanh cho một mã, không cần `await`.

- **`byte % ALPHABET.length`**
  256 chia hết cho 32, nên không có độ lệch "ký tự đầu bảng hay ra hơn". Bộ chữ đã bỏ `I O 0 1` (mục 1.2).

- **Vòng `for` thay vì `map` một dòng**
  Dễ đặt breakpoint từng ký tự khi mã ra toàn một chữ. Kết quả vẫn là một chuỗi 6.

Trong `ClassesService`, inject `DataSource` (từ `typeorm`) cùng `ClassRepository`. Thêm:

```typescript
  async createJoinCode(classId: number, user: AuthUser) {
    await this.requireOwner(classId, user);
    return this.dataSource.transaction(async (em) => {
      await em.update(JoinCodeEntity, { classId, isActive: true }, { isActive: false });
      const row = em.create(JoinCodeEntity, {
        classId,
        code: generateJoinCode(),
        isActive: true,
        usedCount: 0,
      });
      return em.save(row);
    });
  }

  async currentJoinCode(classId: number, user: AuthUser) {
    await this.requireOwner(classId, user);
    const row = await this.dataSource.getRepository(JoinCodeEntity).findOne({
      where: { classId, isActive: true },
    });
    if (!row) {
      throw new NotFoundException('Lớp chưa có mã');
    }
    return row;
  }
```

Nếu `save` đụng unique (trùng mã, rất hiếm), để lỗi 500 ở bài này hoặc thử lại một lần trong service. Đừng nuốt lỗi unique rồi trả mã cũ.

Controller, cả hai đều `@Roles('tutor')`. Chủ lớp vẫn do `requireOwner` kiểm tra:

```typescript
  @Post(':id/join-code')
  @Roles('tutor')
  createJoinCode(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
    return this.classes.createJoinCode(id, user);
  }

  @Get(':id/join-code')
  @Roles('tutor')
  currentJoinCode(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
    return this.classes.currentJoinCode(id, user);
  }
```

Khai báo hai route này cạnh các route `:id` khác. Học sinh gọi POST này thì 403 từ `RolesGuard` trước khi sinh mã.

- **`em.update(..., { isActive: false })`**
  Mọi mã đang active của **lớp đó** tắt trong cùng transaction với insert mã mới. Transaction chưa commit mà process chết thì mã cũ không bị tắt một mình. `update` theo điều kiện, không tải từng dòng.

- **Không nhận `code` từ body**
  Gia sư không tự đặt mã. Client gửi `"code": "AAAAAA"` thì DTO của route này không có body, hoặc pipe từ chối field lạ nếu bạn khai báo một DTO rỗng với `forbidNonWhitelisted`. Route không `@Body()` thì field lạ không vào service. Mã chỉ ra từ `generateJoinCode`.

**Kết quả mong đợi:** gia sư `POST /api/classes/1/join-code` nhận `{ data: { code: "....", isActive: true, usedCount: 0 } }`. Gọi lần hai: mã mới khác mã cũ. `GET` trả mã mới. `SELECT code, is_active FROM join_codes` cho thấy mã đầu `is_active = false`. Gia sư khác POST vào lớp này → 403. Học sinh POST → 403.

**Ý nghĩa:** tạo lại mã là cách thu hồi. Mã không nằm trên bảng lớp, nên tắt mã không đụng tên lớp hay danh sách học sinh.

```bash
git add api/src
git commit -m "bai-06 buoc-2: gia su tao va doc ma tham gia"
```

---

**Tiếp theo:** học sinh nhập mã, transaction, và trang `/join` nằm ở [bai-06-ma-tham-gia01.md](./bai-06-ma-tham-gia01.md).
