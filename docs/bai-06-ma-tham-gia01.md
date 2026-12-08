# Bài 06 (tiếp) – Mã tham gia lớp

Phần trước (lý thuyết, bước 1 và bước 2): [bai-06-ma-tham-gia.md](./bai-06-ma-tham-gia.md). Các chỗ ghi "mục 1.3" đều nằm ở file đó.

---

### Bước 3: Học sinh vào lớp

**Mục đích:** `POST /api/join` nhận mã, kiểm tra hạn và lượt trong một transaction có khóa dòng, rồi thêm đúng một dòng `class_students`.

DTO `api/src/modules/classes/dto/join.dto.ts`. Đừng dùng `@Length(6, 6)` trên field này: pipe chạy trước service, nên `" X7K2PQ "` (có dấu cách khi dán) bị 400 trước khi kịp `trim`. Cho phép một ít ký tự thừa, service mới là nơi chuẩn hóa và kiểm đúng 6 ký tự trong bộ chữ.

```typescript
import { IsString, Length } from 'class-validator';

export class JoinDto {
  @IsString()
  @Length(6, 12)
  code: string;
}
```

Service:

```typescript
  async joinWithCode(rawCode: string, studentId: number) {
    const code = rawCode.trim().toUpperCase();
    if (!/^[ABCDEFGHJKLMNPQRSTUVWXYZ23456789]{6}$/.test(code)) {
      throw new BadRequestException('Mã không hợp lệ');
    }
    return this.dataSource.transaction(async (em) => {
      const jc = await em.findOne(JoinCodeEntity, {
        where: { code, isActive: true },
        lock: { mode: 'pessimistic_write' },
      });
      if (!jc) {
        throw new NotFoundException('Mã không hợp lệ');
      }
      if (jc.expiresAt && jc.expiresAt < new Date()) {
        throw new BadRequestException('Mã đã hết hạn');
      }
      if (jc.maxUses != null && jc.usedCount >= jc.maxUses) {
        throw new BadRequestException('Mã đã hết lượt');
      }
      const already = await em.findOne(ClassStudentEntity, {
        where: { classId: jc.classId, studentId },
      });
      if (already) {
        return { classId: jc.classId, already: true };
      }
      await em.insert(ClassStudentEntity, { classId: jc.classId, studentId });
      await em.update(JoinCodeEntity, jc.id, { usedCount: jc.usedCount + 1 });
      return { classId: jc.classId, already: false };
    });
  }
```

Controller riêng, không nằm dưới `@Controller('classes')` nếu bạn muốn URL đúng `POST /api/join` (học sinh không biết id lớp trước khi mã đúng):

```typescript
@Controller('join')
export class JoinController {
  constructor(private readonly classes: ClassesService) {}

  @Post()
  @Roles('student')
  join(@Body() dto: JoinDto, @CurrentUser() user: AuthUser) {
    return this.classes.joinWithCode(dto.code, user.id);
  }
}
```

Đăng ký controller trong `ClassesModule`. `POST /api/join` vì prefix toàn cục cộng `@Controller('join')` và `@Post()`.

Giải thích từng quyết định:

- **`trim().toUpperCase()`**
  Chuẩn hóa trên server (mục 1.4). Regex sau đó chỉ chấp nhận bộ chữ đã chọn, đúng 6 ký tự. Chữ thường còn sót, hoặc ký tự `O`, đều 400 trước khi đụng bảng.

- **`lock: { mode: 'pessimistic_write' }`**
  `SELECT ... FOR UPDATE` trên dòng mã. Transaction thứ hai cùng mã phải chờ. Hết lượt nhìn thấy `usedCount` đã tăng. Không có khóa này, hai transaction `READ COMMITTED` cùng đọc số cũ và cùng insert (mục 1.3).

- **`expiresAt < new Date()`**
  Chỉ so khi cột không null. Null là không hết hạn. So trên object `Date` do driver trả từ `timestamptz`, không so chuỗi ISO bằng tay.

- **`maxUses != null`**
  Đừng viết `if (jc.maxUses && ...)`. Số trần hợp lệ có thể được hiểu nhầm; null mới là "không trần". `0` không dùng làm "vô hạn".

- **`already` trả về, không throw**
  Học sinh đã trong lớp thì `{ classId, already: true }`. Không insert, không tăng `usedCount`. Unique index vẫn chặn nếu hai request lần đầu của cùng một người lọt qua cùng lúc: request sau lỗi unique. Bạn có thể bắt lỗi unique và trả `already: true`. Bài này kiểm tra trước là đường chính.

- **`em.insert` và `em.update` cùng `em`**
  Cùng transaction với `findOne` đã khóa. Dùng `this.dataSource.getRepository` bên trong callback là một kết nối khác, **không** nằm trong transaction, và khóa dòng mất tác dụng với câu ghi đó.

- **`@Roles('student')`**
  Gia sư không tự thêm mình vào lớp qua API này. Muốn học sinh phải có tài khoản role student. 403 nếu cookie là tutor.

Ném exception bên trong callback thì TypeORM rollback. Không có dòng `class_students` mới, `usedCount` không tăng.

**Kết quả mong đợi:**

1. Học sinh `POST /api/join` body `{ "code": "x7k2pq" }` (đúng mã, chữ thường) → `{ "data": { "classId": 1, "already": false } }`. Một dòng trong `class_students`. `used_count` là 1.
2. Gọi lại → `already: true`, vẫn một dòng, `used_count` vẫn 1.
3. Gia sư tạo mã mới, học sinh gửi mã cũ → 404, `Mã không hợp lệ`.
4. Đặt `expires_at` trong quá khứ bằng SQL rồi join → 400, `Mã đã hết hạn`.
5. `max_uses = 1` và đã có một học sinh khác vào rồi → học sinh thứ ba nhận 400 hết lượt.

**Ý nghĩa:** vào lớp không phải là sửa cột trên `classes`. Đếm lượt và dòng thành viên cùng commit hoặc cùng biến mất. Mã là chìa tìm `class_id`, học sinh không gửi id lớp.

```bash
git add api/src
git commit -m "bai-06 buoc-3: hoc sinh vao lop bang ma"
```

---

### Bước 4: Giao diện mời và nhập mã

**Mục đích:** gia sư thấy mã và copy được link. Học sinh nhập mã hoặc mở link có `?code=`.

Trong trang chi tiết lớp của gia sư (`/tutor/classes/[id]`), một khối "Mời học sinh":

- `GET /api/classes/:id/join-code` khi mở trang. Chưa có mã thì hiện nút tạo, không coi 404 là sự cố đỏ của cả trang.
- Mã hiện cỡ chữ lớn, `tracking-widest`, font mono.
- Nút "Tạo mã mới" gọi `POST` rồi invalidate query.
- Nút copy link: `${window.location.origin}/join?code=${code}`.

`web/src/app/join/page.tsx` là client component. Đọc `useSearchParams().get('code')` để điền sẵn ô input khi mở link. Khi gõ, `onChange` gán `value.trim().toUpperCase()`. Nút "Vào lớp" `POST /api/join` với `credentials: 'include'` và `{ code }`. Thành công thì `router.push(`/student/classes/${body.data.classId}`)` hoặc, nếu bạn chưa có route đó, `router.push('/student')`. `already: true` vẫn là thành công: cùng một lần chuyển trang, có thể hiện câu "Bạn đã ở trong lớp".

Ô input và API cùng một quy tắc chữ hoa. Người dùng không cần biết mã trong database đang viết hoa.

**Kết quả mong đợi:** tạo lớp xong, tạo mã, mở cửa sổ ẩn danh, đăng nhập học sinh, dán link `/join?code=...`, vào được. Dashboard gia sư, `studentCount` của lớp đó thành 1 sau khi refetch. Tạo mã mới, link cũ báo mã không hợp lệ.

**Ý nghĩa:** link chỉ là cách mang mã. Quyền vào lớp vẫn là `POST /api/join` và transaction ở API. Sửa query trên URL không làm ai thành thành viên nếu mã sai.

```bash
git add web/src
git commit -m "bai-06 buoc-4: ui moi hoc sinh va trang join"
```

---

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-06.md`](./tra-loi/bai-06.md), rồi:

```bash
git add docs/tra-loi/bai-06.md
git commit -m "bai-06 buoc-5: tra loi cau hoi kiem tra"
git tag bai-06
```

1. Vì sao mã nằm ở bảng `join_codes` thay vì một cột trên `classes`? Tạo mã mới làm gì với mã cũ, và bảng `classes` có bị sửa không?
2. Race "hai học sinh cùng lấy suất cuối" xảy ra thế nào nếu chỉ có transaction mà không `FOR UPDATE`? `pessimistic_write` đổi thứ tự hai request ra sao?
3. Vì sao bộ chữ bỏ `I`, `O`, `0`, `1`? `randomBytes` khác `Math.random` ở việc gì mà mã tham gia cần?
4. "Vào lần hai không lỗi" cứu tình huống nào trên điện thoại thật? `used_count` lần đó có tăng không? Unique `(class_id, student_id)` còn vai trò gì?
5. Vì sao chuẩn hóa hoa/thường nằm ở service, không chỉ ở `onChange` của ô input?

## Checklist

- [ ] Lớp mới tạo được mã và dùng ngay
- [ ] Học sinh vào bằng mã và bằng link
- [ ] Vào lần hai: `already: true`, không thêm dòng
- [ ] Mã mới làm mã cũ thất bại
- [ ] Hết hạn hoặc hết lượt → 400 và `error.code` là `BAD_REQUEST`
- [ ] Câu trả lời nằm trong `docs/tra-loi/bai-06.md`

Xong thì nhắn **"xong bài 06"**. Bài 07: trình duyệt xin URL ký sẵn và tải file thẳng lên Cloudflare R2.
