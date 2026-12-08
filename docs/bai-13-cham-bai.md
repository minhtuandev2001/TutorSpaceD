# Bài 13 – Chấm bài

**Mục tiêu:** Gia sư chấm điểm và nhận xét, có thể trả file đã chấm, rồi bấm "Lưu và chấm tiếp" sang bài kế mà không quay lại danh sách. Gia hạn riêng một học sinh đổi cách tính trễ của đúng học sinh đó.

Điểm là `numeric(4,1)`: tối đa 10.0, một chữ số lẻ, ví dụ 8.5. Không dùng `float`. `0.1 + 0.2` với số thực nhị phân không phải `0.3`; điểm thì so sánh và cộng phải đúng.

---

## Phần 1 – Lý thuyết

### 1.1. Chưa chấm là `graded_at` còn trống

`submitted_at` có và `graded_at` null nghĩa là đang chờ chấm. Đếm "5 bài chưa chấm" là câu đó, không cần cờ boolean thứ hai dễ lệch. `graded_by` là id gia sư đã chấm, để biết ai sửa điểm khi sau này có trợ giảng.

### 1.2. Hạn riêng nằm trên đề, không sửa `submitted_at`

`due_at` là hạn cả lớp. `individual_deadlines` là JSONB object: khóa là id học sinh dạng chuỗi (khóa JSON không phải số), giá trị là ISO UTC. Bảng theo dõi tính hạn hiệu lực:

```
COALESCE( (individual_deadlines ->> student_id)::timestamptz , due_at )
```

Một học sinh được gia hạn thì chỉ dòng của học sinh đó hết `late`. Các bạn khác vẫn so với `due_at`.

### 1.3. Sửa điểm là một hành động riêng

Lần chấm đầu ghi `graded_at` và `graded_by`. Lần sau, nếu `graded_by` là chính người đang gọi, cho sửa. Nếu là người khác, body phải có `confirmEdit: true`. Thiếu cờ thì 409. UI đặt nút "Sửa điểm" gửi cờ đó, còn nút "Lưu" thường không gửi. Ghi đè lặng lẽ làm mất điểm đã có.

### 1.4. Hàng đợi chấm là state trên máy gia sư

Danh sách id chưa chấm và chỉ số đang đứng sống trên trang, không phải trên server. "Lưu và chấm tiếp" tăng chỉ số, reset form theo bài kế. Tiến độ "7/12" đọc từ cache TanStack Query sau khi cập nhật dòng vừa chấm thành `graded`, khỏi chờ refetch mới đổi số. Nếu PATCH lỗi, trả cache về snapshot cũ (`onError` + context của `onMutate`).

---

## Phần 2 – Thực hành

### Bước 1: Cột chấm và hạn riêng

**Mục đích:** Thêm cột bằng migration mới, không sửa migration `CreateSubmissions` đã chạy.

Trên `SubmissionEntity`:

```typescript
@Column({
  type: 'numeric',
  precision: 4,
  scale: 1,
  nullable: true,
  transformer: {
    to: (value: number | null) => value,
    from: (value: string | null) => (value == null ? null : Number(value)),
  },
})
score: number | null;

@Column({ type: 'text', nullable: true })
feedback: string | null;

@Column({ name: 'graded_at', type: 'timestamptz', nullable: true })
gradedAt: Date | null;

@Column({ name: 'graded_by', type: 'integer', nullable: true })
gradedBy: number | null;

@Column({ name: 'returned_files', type: 'jsonb', default: [] })
returnedFiles: { key: string; name: string }[];
```

Giải thích từng dòng:

- `numeric(4,1)` — bốn chữ số tất cả, một chữ số sau dấu phẩy: từ `-999.9` đến `999.9` về mặt kiểu, service vẫn chặn 0 đến 10. Postgres giữ đúng 8.5, không đổi thành 8.499999.
- `transformer.from` — driver `pg` trả `numeric` thành chuỗi `"8.5"`. Không đổi thì JSON API ra chuỗi, form số sẽ rối. `to` gửi số xuống driver, driver đưa vào cột numeric.
- `score` và `feedback` null — chưa chấm.
- `gradedAt` null — điều kiện "chưa chấm". Có giá trị thì đã chấm, kể cả khi điểm là 0. Điểm 0 vẫn là đã chấm, nên không dùng `score IS NULL` làm điều kiện chưa chấm: điểm 0 hợp lệ.
- `gradedBy` — id gia sư, không bắt khóa ngoại cũng được; nên có khóa ngoại tới `users` để khỏi id mồ côi. Thêm `@ManyToOne` nullable nếu muốn generate ra FK.
- `returnedFiles` — file trả lại, cùng kiểu metadata như đề, không chứa byte.

Trên `AssignmentEntity`:

```typescript
@Column({ name: 'individual_deadlines', type: 'jsonb', default: {} })
individualDeadlines: Record<string, string>;
```

Giải thích:

- Object rỗng là mặc định, không null, để `->>` trên JSON luôn có object.
- Khóa chuỗi: học sinh 12 lưu là `"12"`. JSON không có khóa số nguyên.

Generate migration `GradeSubmissions`, đọc file: cột `score` là `numeric(4,1)`, không phải `float`. Run.

**Kết quả mong đợi:** `\d submissions` có năm cột mới. Insert tay `score = 8.5` rồi select ra đúng 8.5.

**Ý nghĩa:** `graded_at` tách khỏi điểm để điểm 0 không bị hiểu là "chưa chấm".

```bash
git add api/src/modules/assignments api/src/database/migrations
git commit -m "bai-13 buoc-1: cot cham diem va han rieng"
```

### Bước 2: Sửa `CASE` của bảng theo dõi

**Mục đích:** Trễ dùng hạn hiệu lực. Có `graded_at` thì trạng thái là `graded`, không còn `late`.

Trong `getBoard`, thay biểu thức `CASE` của cột `status` và biểu thức sắp xếp:

```typescript
.addSelect(
  `CASE
     WHEN sub.id IS NULL THEN 'not_submitted'
     WHEN sub.graded_at IS NOT NULL THEN 'graded'
     WHEN sub.submitted_at > COALESCE((a.individual_deadlines ->> cs.student_id::text)::timestamptz, a.due_at)
       THEN 'late'
     ELSE 'submitted'
   END`,
  'status',
)
```

Và `orderBy`: chưa nộp 0, trễ 1, đã nộp chưa chấm 2, đã chấm 3.

Giải thích từng dòng của `CASE`:

- `sub.id IS NULL` — chưa nộp, đứng trước. Không nhìn `graded_at` của null.
- `sub.graded_at IS NOT NULL` — đã chấm, kể cả nộp muộn rồi vẫn được chấm. Trạng thái chấm thắng trạng thái trễ trên bảng việc: việc còn lại của gia sư là những dòng chưa `graded`.
- `COALESCE( (a.individual_deadlines ->> cs.student_id::text)::timestamptz , a.due_at )` — `->>` lấy text theo khóa. `student_id::text` vì khóa JSON là chữ. Cast sang `timestamptz`. Không có khóa thì `->>` ra null, `COALESCE` về `due_at` của cả lớp.
- `submitted_at > hạn hiệu lực` — trễ theo hạn đang có hiệu lực hôm nay, không theo hạn lúc nộp.
- `ELSE 'submitted'` — đã nộp, chưa chấm, trong hạn.

Cùng biểu thức hạn đó phải dùng trong `orderBy`, đừng sắp theo `due_at` trần.

**Kết quả mong đợi:** Học sinh nộp sau `due_at` nhưng trước hạn riêng: dòng đó `submitted` hoặc `graded`, không `late`. Học sinh khác cùng bài, không có khóa trong JSON, vẫn `late` nếu nộp sau `due_at`.

**Ý nghĩa:** Một chỗ tính hạn. API gia hạn chỉ việc ghi JSON; bảng không cần code nhánh thứ hai.

```bash
git add api/src/modules/assignments/submission.repository.ts
git commit -m "bai-13 buoc-2: trang thai theo han rieng"
```

### Bước 3: API chấm và gia hạn riêng

**Mục đích:** Ghi điểm có kiểm tra người chấm, và ghi hạn riêng của một học sinh.

DTO chấm:

```typescript
export class GradeDto {
  @IsNumber({ maxDecimalPlaces: 1 })
  @Min(0)
  @Max(10)
  score: number;

  @IsString()
  @MaxLength(5000)
  feedback: string;

  @IsOptional()
  @IsArray()
  @ArrayMaxSize(5)
  @ValidateNested({ each: true })
  @Type(() => ReturnedFileDto)
  returnedFiles?: ReturnedFileDto[];

  @IsOptional()
  @IsBoolean()
  confirmEdit?: boolean;
}
```

`ReturnedFileDto` có `key` và `name`. `key` phải bắt đầu bằng `grades/`. Thêm folder `grades` vào whitelist presign bài 07 cho role tutor (cùng chỗ đã whitelist `assignments`).

```typescript
async grade(submissionId: number, dto: GradeDto, user: AuthUser) {
  const row = await this.submissions.findOneById(submissionId);
  if (!row) throw new NotFoundException('Không thấy bài nộp');
  const assignment = await this.assignments.findOneById(row.assignmentId);
  if (!assignment) throw new NotFoundException('Không thấy bài tập');
  await this.assertTutorOwns(assignment.classId, user);
  if (row.gradedAt && row.gradedBy !== user.id && !dto.confirmEdit) {
    throw new ConflictException('Bài đã được chấm. Xác nhận sửa điểm trước khi ghi đè.');
  }
  row.score = dto.score;
  row.feedback = dto.feedback.trim();
  row.returnedFiles = dto.returnedFiles ?? [];
  row.gradedAt = new Date();
  row.gradedBy = user.id;
  return this.submissions.save(row);
}
```

Giải thích từng dòng:

- Tải bài nộp rồi tải đề — điểm không gắn vào một submission mồ côi khỏi lớp.
- `assertTutorOwns` — chỉ chủ lớp. Học sinh gọi `PATCH grade` thì 403 từ `@Roles('tutor')` và thêm lớp này.
- `gradedAt` đã có, `gradedBy` khác mình, không có `confirmEdit` — 409. Sửa bài của chính mình thì không cần cờ: vẫn là một người.
- Gán điểm, nhận xét đã `trim`, file trả. Mảng thiếu thì `[]`, lần sửa xóa được file trả cũ bằng cách gửi mảng rỗng.
- `gradedAt = new Date()` — mỗi lần lưu là một lần chấm mới, kể cả sửa. Muốn giữ lần chấm đầu thì thêm `graded_at` chỉ gán khi null; bài này cập nhật mốc lần cuối vì đối soát cần "sửa lúc nào".
- `gradedBy = user.id` — người vừa lưu.

Gia hạn riêng, trên `AssignmentsService`:

```typescript
async extendOne(assignmentId: number, studentId: number, dueAtIso: string, user: AuthUser) {
  const assignment = await this.mustGet(assignmentId);
  await this.assertTutorOwns(assignment.classId, user);
  if (!(await this.isAssignee(assignment, studentId))) {
    throw new BadRequestException('Học sinh không được giao bài này');
  }
  const dueAt = new Date(dueAtIso);
  if (Number.isNaN(dueAt.getTime()) || dueAt <= assignment.dueAt) {
    throw new BadRequestException('Hạn riêng phải sau hạn cả lớp');
  }
  assignment.individualDeadlines = {
    ...assignment.individualDeadlines,
    [String(studentId)]: dueAt.toISOString(),
  };
  return this.repo.save(assignment);
}
```

Giải thích từng dòng:

- Học sinh không thuộc diện giao thì không có hạn riêng. 400, không phải 404: bài có thật, người thì không được giao.
- Hạn riêng phải sau hạn chung. Gia hạn thành sớm hơn hạn lớp là siết, không phải gia hạn; muốn siết thì sửa hạn cả lớp.
- Spread object cũ rồi ghi một khóa — không làm mất hạn riêng của học sinh khác.
- `String(studentId)` — khớp `->>` với text trong `CASE`.

Route: `PATCH /api/submissions/:id/grade` và `PATCH /api/assignments/:id/deadline` body `{ studentId, dueAt }`. Cả hai `@Roles('tutor')`.

**Kết quả mong đợi:** Chấm 8.5, GET bài nộp trả `score` là số `8.5`, không phải `"8.5"`. Chấm lại không `confirmEdit` bởi cùng user thì được. Giả lập `graded_by` khác (sửa SQL) rồi PATCH không cờ → 409. Gia hạn một học sinh: board của bạn đó hết `late`, bạn bên cạnh vẫn `late`.

**Ý nghĩa:** 409 tách "sửa có chủ ý" khỏi "PATCH nhầm đè điểm". Hạn riêng là ngoại lệ ghi trên đề, bảng đọc lúc tính.

```bash
git add api/src/modules/assignments api/src/modules/storage
git commit -m "bai-13 buoc-3: api cham va gia han rieng"
```

Phần tiếp: [Bài 13 – phần 2](./bai-13-cham-bai01.md) (trang chấm liên tục).
