# Bài 23 (tiếp) – Làm bài, chấm, và bảng theo dõi

Phần trước (đề jsonb và bảng `quiz_attempts`): [bai-23-trac-nghiem-tu-cham.md](./bai-23-trac-nghiem-tu-cham.md).

---

### Bước 3: GET đề, không kèm đáp án, trộn có seed

**Mục đích:** học sinh mở bài thì nhận câu hỏi đã bỏ `correctIndex`, thứ tự ổn định theo từng người, và server ghi `started_at` đúng một lần.

`api/src/modules/quizzes/shuffle.ts`:

```typescript
export function hashSeed(input: string): number {
  let h = 2166136261;
  for (let i = 0; i < input.length; i++) {
    h ^= input.charCodeAt(i);
    h = Math.imul(h, 16777619);
  }
  return h >>> 0;
}

export function mulberry32(seed: number): () => number {
  let a = seed;
  return () => {
    a |= 0;
    a = (a + 0x6d2b79f5) | 0;
    let t = Math.imul(a ^ (a >>> 15), 1 | a);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

export function shuffleWithSeed<T>(items: readonly T[], seedKey: string): T[] {
  const out = items.slice();
  const rand = mulberry32(hashSeed(seedKey));
  for (let i = out.length - 1; i > 0; i--) {
    const j = Math.floor(rand() * (i + 1));
    const tmp = out[i];
    out[i] = out[j];
    out[j] = tmp;
  }
  return out;
}
```

Giải thích từng dòng:

- `hashSeed` — đổi chuỗi `studentId:assignmentId` thành một số 32-bit. Cùng chuỗi luôn ra cùng số.
- `let h = 2166136261` — offset của FNV-1a 32-bit. Hằng này là phần của thuật toán, không phải "số ngẫu nhiên cho vui". Đổi hằng là đổi mọi thứ tự đã phát cho học sinh.
- `h ^= input.charCodeAt(i)` — trộn mã ký tự thứ `i` vào hash. `charCodeAt` đủ cho chuỗi seed chỉ gồm số và dấu `:`.
- `h = Math.imul(h, 16777619)` — nhân với prime FNV. `Math.imul` nhân 32-bit, không tràn thành float mất độ chính xác.
- `return h >>> 0` — ép về số không dấu 32-bit. `>>` có dấu sẽ ra số âm và làm seed lệch giữa các lần gọi.
- `mulberry32(seed)` — bộ sinh số giả ngẫu nhiên. Cùng `seed` thì chuỗi số sinh ra giống hệt nhau. Đó là điều `Math.random()` không cho.
- `a |= 0` và các phép `| 0` — giữ `a` trong miền int32, đúng như thuật toán gốc.
- `return ((t ^ (t >>> 14)) >>> 0) / 4294967296` — một số thực trong khoảng `[0, 1)`. `4294967296` là `2^32`.
- `shuffleWithSeed` — Fisher–Yates. `items.slice()` để không sửa mảng đề gốc đang nằm trong object entity.
- Vòng `for` từ cuối mảng — hoán đổi phần tử `i` với một phần tử ngẫu nhiên ở vị trí `0..i`.
- `Math.floor(rand() * (i + 1))` — index `j` nằm trong `0..i` gồm cả hai đầu.
- Ba dòng `tmp` — hoán đổi. Không dùng destructuring nếu bạn muốn từng dòng một khi mới học; destructuring `[out[i], out[j]] = [out[j], out[i]]` là cùng một việc.

`api/src/modules/quizzes/quiz.service.ts`, method lấy đề:

```typescript
async getForStudent(assignmentId: number, studentId: number) {
  const assignment = await this.assignments.findById(assignmentId);
  if (!assignment || assignment.kind !== 'quiz' || !assignment.quizData) {
    throw new NotFoundException('Không có bài trắc nghiệm');
  }
  const allowed = await this.assignments.isAssignee(assignment, studentId);
  if (!allowed) throw new ForbiddenException();

  let attempt = await this.attempts.findByAssignmentAndStudent(assignmentId, studentId);
  if (attempt?.submittedAt) throw new ConflictException('Bạn đã nộp bài này');
  if (!attempt) {
    attempt = await this.attempts.insertStart(assignmentId, studentId, new Date());
  }

  const questions = assignment.quizData.shuffleQuestions
    ? shuffleWithSeed(assignment.quizData.questions, `${studentId}:${assignmentId}`)
    : assignment.quizData.questions;

  return {
    assignmentId,
    title: assignment.title,
    timeLimitMin: assignment.quizData.timeLimitMin,
    startedAt: attempt.startedAt,
    questions: questions.map((q) => ({
      id: q.id,
      text: q.text,
      options: q.options,
      points: q.points,
    })),
  };
}
```

Giải thích từng dòng:

- `kind !== 'quiz'` — gọi nhầm lên bài upload thì 404, không trả mô tả bài file qua route này.
- `isAssignee` — hàm bài 11. Học sinh không được giao thì 403, kể cả khi họ biết id.
- `findByAssignmentAndStudent` — unique nên có tối đa một dòng.
- `attempt?.submittedAt` — đã nộp thì không lấy đề nữa. Đáp án đúng sẽ được trả ở response lúc nộp và ở API kết quả, không qua lần GET này.
- `insertStart(..., new Date())` — `started_at` là giờ server lúc tạo dòng. Client không gửi mốc này.
- Nhánh `if (!attempt)` — lần GET thứ hai (học sinh tải lại) không tạo dòng mới, không đổi `started_at`. Đồng hồ không được reset bằng F5.
- `shuffleWithSeed(..., \`${studentId}:${assignmentId}\`)` — seed gồm cả hai id. Đổi một trong hai là đổi thứ tự. Cùng học sinh, cùng bài, mọi lần GET ra cùng thứ tự.
- `questions.map` — object mới, chỉ bốn field. `correctIndex` không được copy. Thêm field vào object trả về là lỗi bảo mật, không chỉ lỗi style.
- `points` vẫn trả — học sinh được biết câu mấy điểm. Điều bị giấu là phương án nào đúng.

Route `GET /api/assignments/:id/quiz`, `@Roles('student')`. Gia sư xem đề gốc qua `GET /api/assignments/:id` đã có từ bài 11 (response đầy đủ, kể cả `correctIndex`), và route đó đã kiểm tra chủ lớp.

**Kết quả mong đợi:** lần GET đầu tạo dòng `quiz_attempts` với `started_at` và `submitted_at` null. Body không có chuỗi `correctIndex`. Tải lại: `started_at` giữ nguyên, thứ tự câu giữ nguyên. Một học sinh khác thấy thứ tự khác nếu `shuffleQuestions` là true. Học sinh không thuộc danh sách giao nhận 403.

**Ý nghĩa:** thứ tự trên màn hình là cách trình bày. Danh tính câu là `id`. Chấm dùng `id`, nên trộn không làm sai điểm.

```bash
git add api/src/modules/quizzes
git commit -m "bai-23 buoc-3: lay de quiz khong kem dap an"
```

---

### Bước 4: Nộp và chấm

**Mục đích:** tính điểm trên server, từ chối bài nộp quá giờ, trả đáp án đúng chỉ trong response của lần nộp thành công.

DTO:

```typescript
export class QuizSubmitDto {
  @IsArray()
  @ValidateNested({ each: true })
  @Type(() => QuizAnswerDto)
  answers: QuizAnswerDto[];
}

export class QuizAnswerDto {
  @IsString()
  questionId: string;

  @IsInt()
  @Min(0)
  selectedIndex: number;
}
```

Service:

```typescript
async submit(assignmentId: number, studentId: number, answers: QuizAnswer[]) {
  const assignment = await this.assignments.findById(assignmentId);
  if (!assignment?.quizData || assignment.kind !== 'quiz') {
    throw new NotFoundException('Không có bài trắc nghiệm');
  }
  const attempt = await this.attempts.findByAssignmentAndStudent(assignmentId, studentId);
  if (!attempt) throw new ConflictException('Hãy mở đề trước khi nộp');
  if (attempt.submittedAt) throw new ConflictException('Bạn đã nộp bài này');

  const limit = assignment.quizData.timeLimitMin;
  if (limit !== null) {
    const elapsedMs = Date.now() - attempt.startedAt.getTime();
    const allowedMs = limit * 60_000 + 5_000;
    if (elapsedMs > allowedMs) throw new ConflictException('Đã hết giờ làm bài');
  }

  const questions = assignment.quizData.questions;
  const total = questions.reduce((sum, q) => sum + q.points, 0);
  if (total <= 0) throw new BadRequestException('Đề chưa có điểm');

  const got = questions.reduce((sum, q) => {
    const chosen = answers.find((a) => a.questionId === q.id);
    const hit = chosen !== undefined && chosen.selectedIndex === q.correctIndex;
    return sum + (hit ? q.points : 0);
  }, 0);

  const score = Math.round((got / total) * 100) / 10;
  const saved = await this.attempts.saveResult(attempt.id, answers, score.toFixed(1));

  return {
    score: saved.score,
    totalPoints: total,
    earnedPoints: got,
    questions: questions.map((q) => ({
      id: q.id,
      correctIndex: q.correctIndex,
      selectedIndex: answers.find((a) => a.questionId === q.id)?.selectedIndex ?? null,
    })),
  };
}
```

`saveResult` trong repository:

```typescript
async saveResult(id: number, answers: QuizAnswer[], score: string): Promise<QuizAttemptEntity> {
  await this.repo.update(
    { id, submittedAt: IsNull() },
    { answers, score, submittedAt: new Date() },
  );
  const row = await this.repo.findOneByOrFail({ id });
  if (!row.submittedAt) throw new ConflictException('Bạn đã nộp bài này');
  return row;
}
```

Giải thích từng dòng của `submit` và `saveResult`:

- `if (!attempt)` — không có `started_at` thì không có mốc để tính giờ. Bắt học sinh đi qua GET.
- `attempt.submittedAt` — nộp lần hai trả 409 trước khi tính điểm. Không cho nộp lại để sửa thành 10 sau khi đã thấy đáp án.
- `Date.now() - attempt.startedAt.getTime()` — cả hai là epoch millisecond của server. Không đọc field `startedAt` từ body.
- `limit * 60_000 + 5_000` — phút đổi ra milli giây, cộng 5 giây. `60_000` là dấu gạch ngăn cách số, giá trị vẫn là 60000.
- `elapsedMs > allowedMs` — quá hạn thì 409 và không ghi điểm. Dòng attempt vẫn chưa nộp, nên học sinh không "cưỡng" được điểm một phần bằng cách nộp muộn. Quy ước này nghiêm. Nếu bạn muốn tính điểm phần đã làm khi quá giờ, đó là quyết định sản phẩm khác; bài này không làm.
- `reduce((sum, q) => sum + q.points, 0)` — `total`. Giá trị khởi tạo `0` là số, nên `sum` là số.
- `total <= 0` — chặn chia cho 0. Đề toàn câu 0 điểm là đề hỏng, 400.
- `answers.find((a) => a.questionId === q.id)` — tìm theo mã câu, không theo thứ tự mảng client gửi. Client có thể sắp xếp lại.
- `chosen !== undefined && chosen.selectedIndex === q.correctIndex` — câu bỏ trống (không có trong mảng) thì 0 điểm, không ném 400. Học sinh được nộp khi chưa khoanh hết.
- `hit ? q.points : 0` — sai không trừ điểm.
- `Math.round((got / total) * 100) / 10` — quy đổi mục 1.4. `Math.round` làm tròn phần trăm về số nguyên rồi chia 10, ra một chữ số lẻ. 17/20 → 8.5. 1/3 → `Math.round(33.333) / 10` = 3.3.
- `score.toFixed(1)` — `"8.5"`, khớp cột numeric và kiểu `string` của entity.
- `saveResult` cập nhật có điều kiện `submittedAt IS NULL` — hai request song song chỉ một lần ghi được. Lần kia `findOne` thấy `submittedAt` đã có thì 409.
- Response sau khi lưu — lúc này mới có `correctIndex`. `selectedIndex` null nếu câu không được khoanh.

`POST /api/assignments/:id/quiz-submit`, `@Roles('student')`, body `QuizSubmitDto`.

**Kết quả mong đợi:** đề 2 câu, mỗi câu `points: 1`, đúng một câu → `score` là `"5.0"`. Response có `correctIndex`. GET đề sau đó 409. POST lần hai 409. Chờ quá `timeLimitMin` cộng 5 giây rồi POST → 409, `score` vẫn null. Trong payload GET (bước 3) tìm `correctIndex` không thấy.

**Ý nghĩa:** điểm là kết quả so sánh trên server. Trình duyệt không được quyền tự khai điểm.

```bash
git add api/src/modules/quizzes
git commit -m "bai-23 buoc-4: cham trac nghiem tren server"
```

---

### Bước 5: UI làm bài

**Mục đích:** học sinh làm từng câu, thấy đồng hồ đếm ngược, và hết giờ thì trình duyệt tự nộp. Server vẫn là nơi từ chối bài muộn.

Trang `web/src/app/student/assignments/[id]/quiz/page.tsx` (client, vì có đồng hồ và lựa chọn):

- Khi mount, `GET /api/assignments/:id/quiz`. Lưu `startedAt`, `timeLimitMin`, `questions` vào state.
- Một câu trên một màn. Nút câu tiếp theo không gọi API.
- `selected` là `Record<string, number>` map `questionId → selectedIndex`.
- Nếu `timeLimitMin` khác null, tính `deadline = new Date(startedAt).getTime() + timeLimitMin * 60_000`. `setInterval` 1 giây cập nhật số giây còn lại. Tới 0 thì gọi đúng hàm nộp, một lần (`useRef` cờ `submitted` để interval không POST hai lần).
- Nút "Nộp bài" POST `{ answers: Object.entries(selected).map(([questionId, selectedIndex]) => ({ questionId, selectedIndex })) }`.
- Sau 200, hiện điểm và từng câu: phương án học sinh chọn, phương án đúng lấy từ response. Không còn nút nộp.

Đồng hồ lệch vài giây so với server là bình thường. Cửa sổ +5 giây ở bước 4 hấp thụ độ lệch đó. Đồng hồ client chỉnh bằng cách sửa giờ máy không kéo dài được cửa sổ, vì `started_at` không đổi.

**Kết quả mong đợi:** làm bài 10 câu trên điện thoại hoặc cửa sổ hẹp vẫn bấm được phương án (nút cao khoảng 44px, `min-h-11`). Hết giờ, network tab có đúng một POST. DevTools, response của GET, không có `correctIndex`. Response của POST có.

**Ý nghĩa:** UI nhắc giờ. API quyết định có nhận bài hay không.

```bash
git add web/src/app/student/assignments
git commit -m "bai-23 buoc-5: trang lam trac nghiem"
```

---

### Bước 6: Bảng theo dõi gộp quiz

**Mục đích:** màn hình bài 12 của gia sư hiện "Chưa làm" hoặc "Đã làm 8.5" cho bài `kind = quiz`, không đòi một dòng trong `submissions`.

Sửa query board trong repository bài 12. Thêm left join và một nhánh điểm. Giữ nguyên các cột đã có; dưới đây là phần thêm.

```typescript
.leftJoin(
  QuizAttemptEntity,
  'qa',
  'qa.assignment_id = a.id AND qa.student_id = cs.student_id AND qa.submitted_at IS NOT NULL',
)
.addSelect(
  `CASE
     WHEN a.kind = 'quiz' AND qa.id IS NULL THEN 'not_started'
     WHEN a.kind = 'quiz' THEN 'submitted'
     WHEN sub.id IS NULL THEN 'not_submitted'
     WHEN sub.submitted_at > a.due_at THEN 'late'
     ELSE 'submitted'
   END`,
  'status',
)
.addSelect(
  `CASE WHEN a.kind = 'quiz' THEN qa.score ELSE sub.score END`,
  'score',
)
```

Giải thích từng dòng:

- `leftJoin(QuizAttemptEntity, 'qa', ...)` — học sinh chưa làm vẫn còn dòng trên bảng, vì join từ `class_students` (bài 12). Left join không loại họ.
- `qa.submitted_at IS NOT NULL` — lần mới mở đề, chưa nộp, không tính là đã có điểm. Họ vẫn `not_started`.
- `WHEN a.kind = 'quiz' AND qa.id IS NULL THEN 'not_started'` — nhánh quiz đứng trước nhánh submission. Bài quiz không có dòng `submissions`, nếu kiểm tra `sub.id IS NULL` trước thì mọi quiz thành "chưa nộp file", sai nghĩa.
- `WHEN a.kind = 'quiz' THEN 'submitted'` — đã có attempt đã nộp.
- Ba nhánh sau — giữ luật bài 12 cho upload/text.
- `CASE WHEN a.kind = 'quiz' THEN qa.score ELSE sub.score END` — điểm hiển thị lấy đúng nguồn. Không dùng `COALESCE(sub.score, qa.score)`: nếu dữ liệu bẩn có cả hai, COALESCE lấy submission và che mất điểm máy. CASE theo `kind` nói rõ nguồn nào có thẩm quyền.

UI board: `not_started` hiện "Chưa làm". `submitted` với quiz hiện `Đã làm ${score}`.

**Kết quả mong đợi:** lớp có một học sinh đã nộp quiz điểm 8.5 và một học sinh chưa mở đề. Bảng hiện đúng hai trạng thái. Bài upload ở hàng khác vẫn hiện muộn/đúng hạn như bài 12.

**Ý nghĩa:** gia sư có một bảng cho mọi loại bài. Loại bài quyết định cột điểm, không quyết định việc học sinh có mặt trên bảng hay không.

```bash
git add api/src/modules/assignments web/src
git commit -m "bai-23 buoc-6: bang theo doi hien diem quiz"
```

Điền [`docs/tra-loi/bai-23.md`](./tra-loi/bai-23.md) rồi:

```bash
git add docs/tra-loi/bai-23.md
git commit -m "bai-23 buoc-7: tra loi cau hoi kiem tra"
git tag bai-23
```

---

## Câu hỏi kiểm tra

1. Vì sao đề trắc nghiệm nằm trong jsonb của `assignments`, trong khi bài upload lại lưu file bằng danh sách key R2?
2. Tấn công "xem đáp án bằng DevTools" bị chặn ở đâu trong chuỗi request? Kể request nào chưa có `correctIndex`, request nào có.
3. Seed `studentId:assignmentId` chống điều gì mà `Math.random()` mỗi lần GET không chống được?
4. `quiz_attempts` tách khỏi `submissions`. Query bảng theo dõi gộp hai bên bằng cách nào, và vì sao nhánh `kind = 'quiz'` phải đứng trước nhánh `sub.id IS NULL`?
5. Vì sao `started_at` do server ghi lúc GET, và cộng thêm 5 giây để làm gì?
6. `Math.round((got / total) * 100) / 10` với `got = 17`, `total = 20` ra số nào? `numeric(4,1)` chứa số đó thế nào?

## Checklist

- [ ] Quiz 10 câu, điểm tự tính đúng thang 10
- [ ] GET đề không có `correctIndex`
- [ ] Quá hạn hơn 5 giây thì POST bị 409
- [ ] Hai học sinh thấy hai thứ tự; một học sinh tải lại vẫn thấy thứ tự cũ
- [ ] Bảng bài 12 hiện "Chưa làm" / "Đã làm 8.5"
- [ ] Tag `bai-23`
