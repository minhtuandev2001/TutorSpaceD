# Bài 24 (tiếp) – Biểu đồ tiến độ và ghi chú

Phần trước (ma trận và file Excel): [bai-24-so-diem-excel.md](./bai-24-so-diem-excel.md).

---

### Bước 3: Điểm của một học sinh và biểu đồ

**Mục đích:** học sinh xem điểm của chính họ theo thời gian. Gia sư, khi mở một học sinh trong lớp, thấy cùng một dãy điểm.

`GET /api/students/:id/grades` — `:id` là user id của học sinh.

Luật:

- Chính học sinh đó được gọi (`user.id === :id` và role `student`).
- Chủ lớp được gọi khi họ chủ ít nhất một lớp có học sinh này. Response chỉ gồm các lớp họ chủ, không gồm lớp của gia sư khác.

Repository, cùng file gradebook:

```typescript
cellsByStudent(studentId: number, classIds: number[]): Promise<GradeCell[]> {
  if (classIds.length === 0) return Promise.resolve([]);
  return this.dataSource
    .createQueryBuilder()
    .select('cs.student_id', 'studentId')
    .addSelect('u.full_name', 'studentName')
    .addSelect('a.id', 'assignmentId')
    .addSelect('a.title', 'title')
    .addSelect('a.kind', 'kind')
    .addSelect('a.due_at', 'dueAt')
    .addSelect(`CASE WHEN a.kind = 'quiz' THEN qa.score ELSE sub.score END`, 'score')
    .addSelect(
      `CASE WHEN a.kind = 'quiz' THEN qa.submitted_at ELSE sub.graded_at END`,
      'gradedAt',
    )
    .addSelect('cs.class_id', 'classId')
    .from('class_students', 'cs')
    .innerJoin('users', 'u', 'u.id = cs.student_id')
    .innerJoin('assignments', 'a', 'a.class_id = cs.class_id')
    .leftJoin(
      'submissions',
      'sub',
      `sub.assignment_id = a.id AND sub.student_id = cs.student_id AND a.kind <> 'quiz'`,
    )
    .leftJoin(
      'quiz_attempts',
      'qa',
      `qa.assignment_id = a.id AND qa.student_id = cs.student_id AND qa.submitted_at IS NOT NULL AND a.kind = 'quiz'`,
    )
    .where('cs.student_id = :studentId', { studentId })
    .andWhere('cs.class_id IN (:...classIds)', { classIds })
    .andWhere(`(a.kind = 'quiz' AND qa.score IS NOT NULL) OR (a.kind <> 'quiz' AND sub.score IS NOT NULL)`)
    .orderBy('gradedAt', 'ASC')
    .getRawMany();
}
```

Giải thích từng dòng khác với bước 1:

- `classIds` — danh sách lớp người gọi được phép xem. Service tính danh sách này trước. Repository không tự quyết định quyền.
- `if (classIds.length === 0) return Promise.resolve([])` — `IN ()` là SQL lỗi.
- `.addSelect('cs.class_id', 'classId')` — UI nhóm điểm theo lớp. Thêm field `classId` vào type `GradeCell` (optional hoặc một type `StudentGradeCell extends GradeCell`).
- `.andWhere(... score IS NOT NULL)` — biểu đồ chỉ các mốc đã có điểm. Sổ điểm cả lớp vẫn hiện ô trống; biểu đồ bỏ ô trống vì trục Y không có giá trị.
- `.orderBy('gradedAt', 'ASC')` — alias đã đặt trong `addSelect`. Trục thời gian đi từ trái sang phải.

Service học sinh:

```typescript
async forStudent(studentId: number, caller: AuthUser) {
  const classIds = await this.classes.classIdsVisibleTo(caller, studentId);
  if (caller.role === 'student' && caller.id !== studentId) throw new ForbiddenException();
  if (caller.role === 'tutor' && classIds.length === 0) throw new ForbiddenException();
  const cells = await this.gradebook.cellsByStudent(studentId, classIds);
  return cells.map((c) => ({
    assignmentId: c.assignmentId,
    title: c.title,
    classId: c.classId,
    score: c.score === null ? null : Number(c.score),
    gradedAt: c.gradedAt,
  }));
}
```

`classIdsVisibleTo`: nếu caller là chính học sinh, trả mọi lớp họ tham gia. Nếu caller là tutor, trả giao của "lớp caller chủ" và "lớp học sinh này học".

Trên `web/`, cài Recharts:

```bash
cd web && npm i recharts
```

Giải thích từng tham số:

- `cd web` — biểu đồ chạy trên trình duyệt. ExcelJS ở API, Recharts ở web. Hai việc không trộn package.
- `recharts` — component React cho biểu đồ đường. Đủ cho một đường điểm, không cần kéo D3 vào trang.

`web/src/components/grade-chart.tsx` (`'use client'`):

```tsx
'use client';

import { Line, LineChart, ResponsiveContainer, Tooltip, XAxis, YAxis } from 'recharts';

type Point = { gradedAt: string; score: number; title: string };

export function GradeChart({ points }: { points: Point[] }) {
  const data = points.map((p) => ({
    ...p,
    label: new Date(p.gradedAt).toLocaleDateString('vi-VN'),
  }));
  return (
    <div className="h-64 w-full">
      <ResponsiveContainer width="100%" height="100%">
        <LineChart data={data}>
          <XAxis dataKey="label" />
          <YAxis domain={[0, 10]} />
          <Tooltip />
          <Line dataKey="score" stroke="var(--blue)" dot />
        </LineChart>
      </ResponsiveContainer>
    </div>
  );
}
```

Giải thích từng dòng:

- `'use client'` — Recharts dùng state và đo kích thước DOM. Server Component không chạy được các hook đó.
- `type Point` — `gradedAt` là chuỗi ISO từ JSON. `score` đã là number ở service.
- `toLocaleDateString('vi-VN')` — nhãn trục dạng ngày Việt. Chỉ để hiển thị. Sort đã làm ở SQL.
- `div` cao `h-64` — `ResponsiveContainer` cần cha có chiều cao thật. Cha cao 0 thì biểu đồ biến mất và không báo lỗi.
- `width="100%" height="100%"` — theo cha, nên hẹp lại trên điện thoại.
- `<LineChart data={data}>` — một chuỗi điểm.
- `<XAxis dataKey="label" />` — đọc field `label`.
- `<YAxis domain={[0, 10]} />` — thang điểm cố định. Để auto thì một học sinh toàn 8–9 sẽ thấy trục 8–9 và tưởng mình đang "dao động mạnh".
- `<Tooltip />` — rê chuột hiện `score` và các field còn lại, gồm `title` bài.
- `<Line dataKey="score" stroke="var(--blue)" dot />` — một đường. `var(--blue)` lấy biến màu đã có của giao diện. `dot` vẽ chấm từng bài để nhìn thấy mốc khi chỉ có hai điểm.

Trang học sinh gọi `GET /api/students/${me.id}/grades` và truyền các điểm có `score !== null` vào `GradeChart`. Danh sách bên dưới nhóm theo lớp.

**Kết quả mong đợi:** hai bài đã có điểm hiện hai chấm, chấm sau nằm bên phải. Trục dọc từ 0 đến 10. Học sinh A gọi `/api/students/{id của B}/grades` nhận 403.

**Ý nghĩa:** biểu đồ là cách đọc cùng dữ liệu sổ điểm, thu về một người và bỏ ô trống. Nó không có bảng riêng để "lệch sổ".

```bash
git add api/src/modules/gradebook web/src/components/grade-chart.tsx web/package.json web/package-lock.json
git commit -m "bai-24 buoc-3: bieu do diem theo thoi gian"
```

---

### Bước 4: Ghi chú riêng trên `class_students`

**Mục đích:** chủ lớp lưu một đoạn chữ về học sinh trong đúng lớp đó. Học sinh và gia sư lớp khác không đọc được.

Migration thêm cột (generate sau khi sửa entity `ClassStudentEntity` bài 05):

```typescript
@Column({ name: 'tutor_notes', type: 'text', nullable: true })
tutorNotes: string | null;
```

Giải thích từng dòng:

- `name: 'tutor_notes'` — `snake_case` trên SQL.
- `type: 'text'` — ghi chú dài hơn 255 ký tự vẫn vừa. Không dùng varchar cắt giữa câu.
- `nullable: true` — chưa viết thì null, không phải chuỗi rỗng bắt buộc.
- `tutorNotes: string | null` — field trên dòng thành viên, tức trên cặp (lớp, học sinh).

`PATCH /api/classes/:id/students/:studentId/notes`

```typescript
export class UpdateTutorNoteDto {
  @IsOptional()
  @IsString()
  @MaxLength(2000)
  tutorNotes: string | null;
}
```

Service:

```typescript
async setNote(classId: number, studentId: number, tutorId: number, tutorNotes: string | null) {
  const owner = await this.classes.isTutorOwner(classId, tutorId);
  if (!owner) throw new ForbiddenException();
  const updated = await this.members.updateNote(classId, studentId, tutorNotes);
  if (!updated) throw new NotFoundException('Học sinh không ở trong lớp');
  return { tutorNotes };
}
```

Repository:

```typescript
async updateNote(classId: number, studentId: number, tutorNotes: string | null): Promise<boolean> {
  const res = await this.repo.update({ classId, studentId }, { tutorNotes });
  return (res.affected ?? 0) > 0;
}
```

Giải thích từng dòng:

- `@MaxLength(2000)` — chặn đoạn văn dán nhầm cả bài luận vào cột text. 2000 ký tự đủ một nhận xét.
- `tutorNotes: string | null` — gửi `null` là xóa ghi chú.
- `isTutorOwner` — tutor cùng lớp nhưng không phải chủ (nếu sau này có trợ giảng) cũng không sửa. Học sinh không có route này trong UI và bị `@Roles('tutor')` chặn trước.
- `update({ classId, studentId }, { tutorNotes })` — điều kiện cả hai cột. Thiếu `classId` sẽ sửa nhầm mọi lớp của học sinh đó.
- `affected` — 0 dòng nghĩa là không có thành viên đúng cặp, 404. Không tạo dòng `class_students` từ API ghi chú.
- Mọi API liệt kê thành viên cho học sinh: `.select` bỏ `tutor_notes`. Cách chắc là một method `listPublic` không addSelect cột này. Đừng trả entity đầy đủ rồi tin UI giấu ô.

**Kết quả mong đợi:** chủ lớp PATCH `{ "tutorNotes": "Cần thêm bài về đổi dấu" }` thì GET sổ điểm hoặc GET thành viên **dành cho tutor** thấy câu đó. Học sinh gọi API thành viên lớp không thấy field. Tutor lớp khác PATCH nhận 403. Cùng học sinh ở lớp thứ hai có `tutor_notes` null.

**Ý nghĩa:** ghi chú là quan hệ trong một lớp. Để trên `users` thì lớp Anh đọc được nhận xét lớp Toán.

```bash
git add api/src/modules/classes api/src/database/migrations
git commit -m "bai-24 buoc-4: ghi chu gia su tren class_students"
```

---

### Bước 5: Tab trên trang lớp

**Mục đích:** gom ba việc vào chỗ gia sư đang đứng khi xem lớp.

Trên trang lớp của tutor:

- Tab "Sổ điểm": bảng HTML. Hàng là `rows`, cột là `assignments`. Ô `score` null để trống. Nút "Xuất Excel" là thẻ `<a href="/api/classes/${id}/gradebook.xlsx">`. Cookie same-origin gửi kèm, trình duyệt tải file. Không cần `fetch` rồi tự tạo blob, trừ khi bạn muốn hiện lỗi 403 trong trang; nếu dùng `<a>`, 403 hiện trang JSON. Cách rõ lỗi hơn: `fetch` với `credentials: 'include'`, nếu `res.ok` thì `blob()` và tạo object URL. Làm cách `fetch` để 401 đưa người dùng về trang đăng nhập thay vì tải một file JSON.
- Trang học sinh: `GradeChart` và danh sách điểm theo lớp.
- Trang thành viên (tutor): nút "Ghi chú" mở dialog, textarea, lưu bằng PATCH bước 4. Học sinh không thấy nút.

**Kết quả mong đợi:** bảng trên web khớp file Excel (cùng họ tên, cùng điểm, cùng ô trống). Dialog ghi chú lưu xong, tải lại trang vẫn còn câu chữ. Tài khoản học sinh không mở được tab sổ điểm cả lớp.

**Ý nghĩa:** sổ điểm, file, và biểu đồ là ba cách trình bày một query. Ghi chú là dữ liệu khác, nằm cạnh danh sách thành viên vì đó là lúc gia sư đang nghĩ về từng người.

```bash
git add web/src
git commit -m "bai-24 buoc-5: tab so diem va dialog ghi chu"
```

Điền [`docs/tra-loi/bai-24.md`](./tra-loi/bai-24.md):

```bash
git add docs/tra-loi/bai-24.md
git commit -m "bai-24 buoc-6: tra loi cau hoi kiem tra"
git tag bai-24
```

---

## Câu hỏi kiểm tra

1. `COALESCE(sub.score, qa.score)` chọn giá trị nào khi cả hai cùng khác null? CASE theo `kind` trong bài chọn gì, và vì sao dùng CASE cho sổ điểm?
2. `Content-Type` và `Content-Disposition` mỗi header bắt trình duyệt làm việc gì? Thiếu `@RawResponse()` thì file tải về hỏng theo cách nào?
3. Ghi chú nằm trên bảng nào? Vì sao không nằm trên `users`?
4. Lớp 30 học sinh × 40 bài tạo bao nhiêu ô trong kết quả query? Index nào quyết định query còn chịu được khi bảng `assignments` của cả hệ thống đã lớn?
5. Vì sao trục Y của biểu đồ cố định `[0, 10]`?
6. `filename` của Excel trong bài này vì sao là ASCII đã bỏ dấu?

## Checklist

- [ ] Sổ điểm đúng hàng học sinh, đúng cột bài, quiz và upload cùng một bảng
- [ ] File xlsx mở được, tiêu đề đậm nền tối, điểm dưới 5 màu đỏ, tên file đúng
- [ ] Biểu đồ theo thời gian, thang 0–10
- [ ] Ghi chú chỉ chủ lớp đọc và sửa được; API thành viên của học sinh không trả cột này
- [ ] Tag `bai-24`
