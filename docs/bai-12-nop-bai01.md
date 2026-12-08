# Bài 12 – Học sinh nộp bài (tiếp)

> Phần này nối [Bài 12 – phần 1](./bai-12-nop-bai.md). Học sinh đã nộp được một dòng. Phần này là bảng cả lớp và hai màn hình.

---

## Phần 2 – Thực hành (tiếp)

### Bước 3: Bảng theo dõi

**Mục đích:** Mỗi học sinh trong diện giao có đúng một dòng trạng thái, kể cả khi chưa nộp.

Trong `submission.repository.ts`:

```typescript
getBoard(assignmentId: number) {
  return this.repo
    .createQueryBuilder()
    .select('u.id', 'studentId')
    .addSelect('u.full_name', 'studentName')
    .addSelect('sub.id', 'submissionId')
    .addSelect('sub.submitted_at', 'submittedAt')
    .addSelect(
      `CASE
         WHEN sub.id IS NULL THEN 'not_submitted'
         WHEN sub.submitted_at > a.due_at THEN 'late'
         ELSE 'submitted'
       END`,
      'status',
    )
    .from(ClassStudentEntity, 'cs')
    .innerJoin(UserEntity, 'u', 'u.id = cs.studentId')
    .innerJoin(AssignmentEntity, 'a', 'a.id = :assignmentId AND a.classId = cs.classId', { assignmentId })
    .leftJoin(
      SubmissionEntity,
      'sub',
      'sub.assignmentId = a.id AND sub.studentId = cs.studentId',
    )
    .where('cs.classId = a.classId')
    .andWhere(
      `(a.assigneeMode = 'all' OR a.selectedStudentIds @> jsonb_build_array(cs.studentId))`,
    )
    .orderBy(
      `CASE
         WHEN sub.id IS NULL THEN 0
         WHEN sub.submitted_at > a.due_at THEN 1
         ELSE 2
       END`,
      'ASC',
    )
    .addOrderBy('u.fullName', 'ASC')
    .getRawMany();
}
```

Giải thích từng dòng:

- `createQueryBuilder()` không gắn sẵn entity gốc — câu này bắt đầu từ `class_students`, không từ `submissions`. Bắt đầu từ bài nộp thì người chưa nộp không có mặt để mà join.
- `select u.id` đặt alias `studentId` — `getRawMany` trả đúng tên này, không trả tên cột Postgres.
- `u.full_name` — tên cột SQL. Alias `studentName` cho UI. Trong `where`/`join` của TypeORM, property `cs.studentId` được viết theo thuộc tính entity; trong chuỗi SQL thuần của `select` thì dùng tên cột. Giữ đúng sự phân biệt đó, đừng viết `u.fullName` trong `select` chuỗi nếu cột thật là `full_name`.
- `sub.id` và `sub.submitted_at` — null khi chưa nộp, vì left join.
- `CASE` — ba nhánh đúng bảng ở phần lý thuyết. `sub.id IS NULL` phải đứng trước so sánh `submitted_at`, vì so `NULL > due_at` trong SQL không ra true và sẽ rơi nhầm xuống `ELSE` nếu bạn đảo thứ tự.
- `from(ClassStudentEntity, 'cs')` — mỗi thành viên một dòng tiềm năng.
- `innerJoin` user — thành viên không có user là dữ liệu hỏng, không hiện.
- `innerJoin` assignment với cả `a.id = :assignmentId` và cùng `classId` — bài không thuộc lớp của dòng `cs` thì dòng biến mất. Tham số `:assignmentId` truyền ở đây, một lần.
- `leftJoin` submission theo đúng bài và đúng học sinh — không có bài làm thì `sub.*` null, dòng `cs` vẫn còn. Đây là chỗ `INNER JOIN` sẽ làm hỏng bảng.
- `where cs.classId = a.classId` — nhắc lại cùng lớp. Join đã có điều kiện này; where không hại, và đọc câu SQL vẫn thấy ý "chỉ lớp của bài".
- `assigneeMode = 'all' OR selectedStudentIds @> jsonb_build_array(cs.studentId)` — mode cả lớp thì giữ mọi thành viên. Mode nhóm thì JSONB mảng số phải chứa đúng id của dòng đó. `jsonb_build_array` xây `[id]` theo từng dòng, không truyền một mảng id từ Node cho cả câu. Toán tử `@>` là "bên trái chứa bên phải". Một tham số `:ids` duy nhất không diễn tả được "dòng này có nằm trong mảng không" nếu bạn quên gắn nó với `cs.student_id`.
- `orderBy` bằng `CASE` số — chưa nộp là 0, trễ là 1, đúng hạn là 2. Sắp theo chữ `status` sẽ ra thứ tự alphabet (`late` trước `not_submitted`), không phải thứ tự người cần nhắc đứng trước.
- `addOrderBy('u.fullName', 'ASC')` — trong cùng nhóm trạng thái thì theo tên.

- `getRawMany()` — các alias không phải entity. Đừng `getMany()` vì câu không select một entity gốc.

Service `board(assignmentId, user)` chỉ cho chủ lớp. Gọi repository. Không tính trạng thái bằng vòng `for` trong Node: hạn và chỗ trống phải cùng một câu, để khỏi lệch.

**Kết quả mong đợi:** Lớp 3 học sinh, 1 nộp đúng hạn, 1 nộp sau hạn (tạm thời sửa `due_at` trong SQL cho ca này, hoặc nộp rồi cập nhật `due_at` về trước `submitted_at`), 1 chưa nộp. `GET` trả 3 dòng: `not_submitted`, `late`, `submitted`. Không thiếu người chưa nộp. Học sinh mode `selected` không được giao không có dòng.

**Ý nghĩa:** `LEFT JOIN` từ danh sách thành viên là cấu trúc của mọi bảng "ai chưa làm". Bắt đầu từ bảng sự kiện (bài nộp) thì sự vắng mặt không tồn tại để mà đếm.

```bash
git add api/src/modules/assignments/submission.repository.ts
git commit -m "bai-12 buoc-3: bang theo doi nop bai"
```

### Bước 4: Bài của tôi

**Mục đích:** Một danh sách cho học sinh, gộp mọi lớp, sắp bài sắp hết hạn lên trước.

`GET /api/assignments/mine`, `@Roles('student')`.

Repository `findMine(studentId)`: từ `assignments` join `classes`, left join `submissions` theo `assignment_id` và `student_id = :studentId`, where học sinh là thành viên (`EXISTS` như lịch bài 08) và (`assignee_mode = 'all'` hoặc JSONB chứa id). Select id, title, `due_at`, tên lớp, `submitted_at`. Sắp `due_at ASC`.

Service thêm cờ cho UI, tính trong bộ nhớ trên vài chục dòng:

- có `submittedAt` → nhóm "Đã nộp" (bài 13 tách "Đã chấm" khi có `gradedAt`).
- chưa nộp và `dueAt - now < 24 giờ` và `dueAt` còn phía trước → "Sắp đến hạn".
- chưa nộp và `dueAt` đã qua → vẫn hiện, nút nộp tắt, vì quá hạn là trạng thái cần thấy chứ không phải bài cần giấu.

**Kết quả mong đợi:** Học sinh hai lớp thấy bài của cả hai, không thấy bài `selected` không có mình. Bài hạn trong 24 giờ đứng ở nhóm sắp đến hạn.

**Ý nghĩa:** Danh sách học sinh không đi từ trang lớp. Các em quên lớp nào giao bài; một URL gộp là màn hình việc cần làm.

```bash
git add api/src/modules/assignments
git commit -m "bai-12 buoc-4: danh sach bai cua hoc sinh"
```

### Bước 5: Hai giao diện

**Mục đích:** Học sinh nộp được từ danh sách của mình. Gia sư thấy bảng.

`web/src/app/student/assignments/page.tsx`: query `['assignments', 'mine']`. Ba nhóm tiêu đề: Sắp đến hạn, Đã nộp, Quá hạn chưa nộp. Dòng sắp đến hạn thêm class màu đỏ khi còn dưới 24 giờ. Bấm vào `/student/assignments/[id]`.

Trang chi tiết: hiện đề, link file từ `R2_PUBLIC_BASE + key` hoặc field URL mà API đã ghép (nên ghép ở API từ `ConfigService`, client không giữ secret; public base không phải secret nhưng một chỗ ghép thì đổi domain một lần). Nút "Nộp bài" mở dialog:

- Chụp ảnh: `<input type="file" accept="image/*" capture="environment" />` trên điện thoại mở camera sau. Bài 26 siết luồng ba chạm; bài này có sẵn input.
- Tải ảnh hoặc PDF: input không `capture`.
- Viết chữ: `textarea`.

Mỗi file gọi `uploadFile(file, 'submissions')`. POST `/api/assignments/:id/submit`. Còn hạn và đã có dòng thì nhãn nút là "Nộp lại". Quá hạn thì không render nút; gọi tay vẫn 400.

Trang gia sư `/tutor/assignments/[id]`: query board. Mỗi dòng một badge: chưa nộp, trễ, đã nộp, kèm `submittedAt` địa phương `Asia/Ho_Chi_Minh`. Bấm học sinh đã nộp sẽ sang màn chấm bài 13; chưa có route thì nút disabled với chữ "Chấm ở bài sau".

**Kết quả mong đợi:** Nộp một ảnh, bảng gia sư đổi dòng đó từ chưa nộp sang đã nộp mà không reload tay nếu bạn `invalidateQueries({ queryKey: ['assignments'] })` sau mutation. Nộp sau hạn: câu "Đã quá hạn chót". Nộp lại trước hạn: một dòng, giờ nộp mới.

**Ý nghĩa:** `capture="environment"` là đường chụp vở, đúng thói quen nộp bài bằng ảnh. Server không phân biệt ảnh chụp và ảnh tải; nó chỉ nhận key.

```bash
git add web/src/app/student/assignments web/src/app/tutor/assignments
git commit -m "bai-12 buoc-5: ui nop bai va bang theo doi"
```

`git tag bai-12` khi các mục dưới đúng.

## Tiêu chí hoàn thành

- [ ] Nộp chữ và nộp nhiều file.
- [ ] Sau hạn → 400, dòng cũ không đổi. Trước hạn nộp lại → một dòng, `submitted_at` mới.
- [ ] Bảng đủ học sinh trong diện giao, trạng thái đúng kể cả trễ và chưa nộp.
- [ ] Học sinh không được giao không thấy bài ở `/mine` và không nộp được.

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-12.md`](./tra-loi/bai-12.md).

```bash
git add docs/tra-loi/bai-12.md
git commit -m "bai-12 buoc-6: tra loi cau hoi"
```

1. Vì sao bảng theo dõi bắt đầu từ `class_students` và `LEFT JOIN` sang `submissions`? `INNER JOIN` làm mất ai?
2. Gia sư gia hạn `due_at` sau khi có bài nộp trễ. Vì sao trạng thái phải tính trong `CASE` lúc đọc, không lưu cột `late` lúc nộp?
3. Ghi đè một dòng đánh đổi mất cái gì? Muốn giữ lịch sử sau này thì thêm bảng nào, và unique hiện tại có phải gỡ không?
4. UI đã ẩn nút khi quá hạn. Request vẫn cần nhánh 400 trong service vì điều gì?
