# Bài 23 – Trắc nghiệm tự chấm

**Mục tiêu:** gia sư tạo một bài tập dạng trắc nghiệm (câu hỏi, phương án, thời gian làm). Học sinh làm trên web. Server chấm ngay khi nộp và trả điểm trên thang 10. Đáp án đúng không bao giờ có trong response trước lúc nộp.

```
 Gia sư tạo assignment kind = quiz
        │  quiz_data (jsonb) giữ correctIndex
        ▼
 GET /api/assignments/:id/quiz
        │  trả đề đã trộn, đã bỏ correctIndex
        │  ghi started_at của lần làm
        ▼
 Học sinh chọn phương án (đồng hồ trên trình duyệt)
        │
 POST /api/assignments/:id/quiz-submit
        │  server so started_at, chấm bằng correctIndex
        ▼
 quiz_attempts.score  →  bảng theo dõi bài 12
```

Bài này mở rộng assignment bài 11 và bảng trạng thái bài 12. Điểm quiz đi vào sổ điểm ở bài 24.

---

## Phần 1 – Lý thuyết

### 1.1. Trắc nghiệm là một loại bài tập, không phải một sản phẩm khác

Cột `kind` trên `assignments` nhận `upload`, `text`, hoặc `quiz`. Danh sách bài của lớp, hạn chót, và "ai được giao" giữ nguyên từ bài 11. Chỉ phần làm bài và phần chấm đổi.

Đề nằm trong cột `quiz_data` kiểu jsonb:

```json
{
  "timeLimitMin": 15,
  "shuffleQuestions": true,
  "questions": [
    {
      "id": "q1",
      "text": "Giải hệ: 2x + 3y = 6 và x − y = 1. x bằng bao nhiêu?",
      "options": ["1/5", "9/5", "7/3", "4/3"],
      "correctIndex": 1,
      "points": 1
    }
  ]
}
```

`correctIndex: 1` trỏ vào `"9/5"`. Tổng `points` của mọi câu là mẫu số khi quy về thang 10. `timeLimitMin: null` nghĩa là không giới hạn giờ.

Jsonb đủ cho giai đoạn này vì đề được khai báo một lần và làm nhiều lần. Tách bảng `questions` / `options` khi nào bạn cần ngân hàng câu hỏi dùng lại giữa nhiều bài (để trong backlog, không làm trong bài này).

### 1.2. Lần làm là một bảng riêng

`quiz_attempts` không nhét vào `submissions`. Bài upload chờ gia sư chấm. Trắc nghiệm có điểm ngay lúc POST. Gộp hai vòng đời vào một bảng sẽ khiến `graded_at` khi thì do người, khi thì do máy, và bảng theo dõi phải đoán.

Mỗi học sinh một dòng cho một bài (`UNIQUE (assignment_id, student_id)`). Nộp lại, trong bài này, bị từ chối. Làm lại là một cờ để backlog, không phải mặc định: đề đã lộ đáp án sau lần nộp đầu.

Cột `started_at` ghi lúc `GET` đề thành công. Đồng hồ trên trình duyệt chỉ để học sinh nhìn. Luật nhận bài là `now - started_at <= timeLimitMin * 60 + 5` giây. Năm giây là độ trễ mạng, không phải thêm giờ.

### 1.3. Đáp án chỉ ở server

`GET` đề map từng câu và bỏ `correctIndex` trước khi trả JSON. Chấm nằm trong service, sau khi đã đọc `quiz_data` từ DB. Học sinh mở DevTools chỉ thấy đề và lựa chọn của chính họ.

Shuffle dùng seed `studentId:assignmentId`. Cùng một học sinh tải lại trang vẫn thấy thứ tự cũ, vì seed không đổi. Hai học sinh nhận hai thứ tự. Shuffle mỗi request bằng `Math.random()` khiến nút tải lại đổi đề giữa chừng.

### 1.4. Điểm thang 10, một chữ số lẻ

Gọi `got` là tổng `points` của câu chọn đúng, `total` là tổng `points` của đề.

```text
score = round(got / total * 100) / 10
```

Ví dụ 17/20 → 85% → làm tròn 85 → chia 10 → `8.5`. Cột `numeric(4,1)` chứa được `8.5`. Công thức có thêm `* 10 / 10` ở cuối không đổi giá trị; không đưa đoạn đó vào code.

`total = 0` (đề lỗi, mọi câu 0 điểm) thì từ chối chấm, trả 400, không chia cho 0.

---

## Phần 2 – Thực hành

---

### Bước 1: Cột `kind` và `quiz_data`

**Mục đích:** một bài tập biết mình là bài nộp file hay trắc nghiệm, và đề jsonb chỉ có ý nghĩa khi `kind = quiz`.

Sửa `AssignmentEntity` bài 11. Thêm:

```typescript
@Column({ type: 'enum', enum: ['upload', 'text', 'quiz'], default: 'upload' })
kind: 'upload' | 'text' | 'quiz';

@Column({ name: 'quiz_data', type: 'jsonb', nullable: true })
quizData: QuizData | null;
```

Đặt type cạnh entity (cùng file hoặc `quiz-data.ts` trong module assignments):

```typescript
export type QuizQuestion = {
  id: string;
  text: string;
  options: string[];
  correctIndex: number;
  points: number;
};

export type QuizData = {
  timeLimitMin: number | null;
  shuffleQuestions: boolean;
  questions: QuizQuestion[];
};
```

Giải thích từng dòng:

- `@Column({ type: 'enum', enum: ['upload', 'text', 'quiz'], default: 'upload' })`
  Ba giá trị. `default: 'upload'` để mọi bài đã tạo từ bài 11 vẫn hợp lệ sau migration: chúng là bài nộp file như cũ.
- `kind: 'upload' | 'text' | 'quiz';`
  Union TypeScript khớp enum DB. `text` là bài làm trên ô chữ bài 12, không phải trắc nghiệm.
- `@Column({ name: 'quiz_data', type: 'jsonb', nullable: true })`
  Cột `quiz_data`. Null với bài upload/text. Jsonb giữ cấu trúc lồng nhau mà không cần ba bảng.
- `quizData: QuizData | null;`
  `null` khi `kind` khác `quiz`. Service từ chối bài `quiz` mà `quizData` null.
- `export type QuizQuestion = {` — một câu. Không phải entity, vì nó nằm trong jsonb.
- `id: string;` — mã ổn định (`q1`, hoặc uuid lúc tạo đề). Đáp án nộp lên trỏ bằng mã này, không trỏ bằng vị trí trên màn hình. Sau khi trộn, vị trí đổi, mã không đổi.
- `text: string;` — câu học sinh đọc.
- `options: string[];` — các phương án, index 0 là phương án đầu trong dữ liệu gốc, trước khi trộn câu (bài này trộn câu, không trộn phương án).
- `correctIndex: number;` — index trong `options` của phương án đúng. Ở server. Không có trong JSON gửi cho học sinh.
- `points: number;` — điểm thô của câu. Tổng các câu là `total`.
- `timeLimitMin: number | null;` — số phút, hoặc `null` nếu không giới hạn.
- `shuffleQuestions: boolean;` — bật thì `GET` trộn bằng seed. Tắt thì giữ thứ tự gia sư đã soạn.
- `questions: QuizQuestion[];` — mảng đề. Ít nhất một câu; service kiểm tra lúc tạo.

DTO tạo bài, `CreateAssignmentDto`, thêm field tùy chọn. ValidationPipe đã `whitelist` từ bài 04.

```typescript
import { Type } from 'class-transformer';
import {
  ArrayMinSize,
  IsArray,
  IsBoolean,
  IsIn,
  IsInt,
  IsOptional,
  IsString,
  Max,
  Min,
  ValidateIf,
  ValidateNested,
} from 'class-validator';

export class QuizQuestionDto {
  @IsString()
  id: string;

  @IsString()
  text: string;

  @IsArray()
  @ArrayMinSize(2)
  @IsString({ each: true })
  options: string[];

  @IsInt()
  @Min(0)
  correctIndex: number;

  @IsInt()
  @Min(1)
  @Max(100)
  points: number;
}

export class QuizDataDto {
  @IsOptional()
  @IsInt()
  @Min(1)
  @Max(180)
  timeLimitMin: number | null;

  @IsBoolean()
  shuffleQuestions: boolean;

  @IsArray()
  @ArrayMinSize(1)
  @ValidateNested({ each: true })
  @Type(() => QuizQuestionDto)
  questions: QuizQuestionDto[];
}
```

Trên DTO assignment, thêm `kind` và:

```typescript
@ValidateIf((o: CreateAssignmentDto) => o.kind === 'quiz')
@ValidateNested()
@Type(() => QuizDataDto)
quizData?: QuizDataDto;
```

Giải thích từng dòng của DTO câu hỏi:

- `@IsString()` trên `id` và `text` — từ chối số hoặc object. Id rỗng vẫn là chuỗi; service kiểm tra thêm id không trùng trong cùng đề.
- `@IsArray()` và `@ArrayMinSize(2)` — một câu trắc nghiệm có từ hai phương án. Một phương án thì không còn là lựa chọn.
- `@IsString({ each: true })` — từng phần tử của `options` là chuỗi.
- `@IsInt()` và `@Min(0)` trên `correctIndex` — index không âm. Service còn kiểm tra `correctIndex < options.length`. Pipe không biết độ dài mảng kia nếu không viết validator riêng; kiểm tra chéo để ở service cho dễ đọc.
- `@Min(1)` `@Max(100)` trên `points` — mỗi câu ít nhất 1, không nhận điểm âm để "câu bẫy trừ điểm" trong bài này.
- `timeLimitMin` optional, từ 1 đến 180 phút — null nghĩa là không giới hạn, và `@IsOptional()` bỏ qua các decorator kia khi giá trị là `null` hoặc vắng. Với `class-transformer`, body gửi `null` cần `@ValidateIf` hoặc tự gán. Cách làm trong bài: client gửi số hoặc bỏ field; service coi field vắng là `null`.
- `@ValidateNested({ each: true })` và `@Type(() => QuizQuestionDto)` — không có `@Type` thì phần tử mảng vẫn là object thường, và các `@IsInt()` bên trong không chạy.
- `@ValidateIf((o) => o.kind === 'quiz')` — bài upload không bị bắt buộc `quizData`. Bài quiz thiếu `quizData` thì lỗi 400.

Trong service tạo assignment, sau khi pipe đã qua:

```typescript
if (dto.kind === 'quiz') {
  const data = dto.quizData;
  if (!data) throw new BadRequestException('Bài trắc nghiệm cần đề');
  const ids = new Set<string>();
  for (const q of data.questions) {
    if (ids.has(q.id)) throw new BadRequestException(`Trùng mã câu ${q.id}`);
    ids.add(q.id);
    if (q.correctIndex >= q.options.length) {
      throw new BadRequestException(`Đáp án câu ${q.id} nằm ngoài danh sách`);
    }
  }
}
```

Giải thích từng dòng:

- `if (dto.kind === 'quiz')` — nhánh chỉ chạy với trắc nghiệm. Bài upload không đọc `correctIndex`.
- `if (!data) throw new BadRequestException(...)` — 400, message tiếng Việt. Filter bài 04 bọc `{ error: { code: "BAD_REQUEST", message } }`.
- `new Set<string>()` — tập mã đã gặp. `Set` tra cứu trùng trong đề ngắn nhanh và rõ.
- `ids.has(q.id)` — trùng mã thì hai câu không phân biệt được lúc nộp.
- `q.correctIndex >= q.options.length` — index 4 trên mảng dài 4 là ngoài mảng (index hợp lệ 0..3). Câu đó không bao giờ chấm đúng được.

Sinh migration từ entity (`kind` có default `upload`, `quiz_data` nullable) rồi `migration:run`.

**Kết quả mong đợi:** bài cũ trong DB có `kind = upload` và `quiz_data` null. `POST /api/assignments` với `kind: "quiz"` và một câu có `correctIndex` vượt mảng thì 400. POST hợp lệ tạo dòng, `SELECT quiz_data FROM assignments` thấy `correctIndex`.

**Ý nghĩa:** đáp án nằm trong DB của API. Bước sau chỉ việc không chọn field đó khi serialize cho học sinh.

```bash
git add api/src/modules/assignments api/src/database/migrations
git commit -m "bai-23 buoc-1: assignment kind quiz va quiz_data"
```

---

### Bước 2: Bảng `quiz_attempts`

**Mục đích:** lưu thời điểm bắt đầu, đáp án đã chọn, và điểm. Mỗi cặp (bài, học sinh) một dòng.

`api/src/modules/quizzes/quiz-attempt.entity.ts`:

```typescript
import { Column, Entity, PrimaryGeneratedColumn, Unique } from 'typeorm';

export type QuizAnswer = { questionId: string; selectedIndex: number };

@Entity({ name: 'quiz_attempts' })
@Unique(['assignmentId', 'studentId'])
export class QuizAttemptEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'assignment_id', type: 'int' })
  assignmentId: number;

  @Column({ name: 'student_id', type: 'int' })
  studentId: number;

  @Column({ name: 'started_at', type: 'timestamptz' })
  startedAt: Date;

  @Column({ name: 'submitted_at', type: 'timestamptz', nullable: true })
  submittedAt: Date | null;

  @Column({ type: 'jsonb', default: [] })
  answers: QuizAnswer[];

  @Column({ type: 'numeric', precision: 4, scale: 1, nullable: true })
  score: string | null;
}
```

Giải thích từng dòng:

- `@Entity({ name: 'quiz_attempts' })` — bảng riêng, như mục 1.2.
- `@Unique(['assignmentId', 'studentId'])` — Postgres tạo unique constraint. Hai lần INSERT cùng cặp sẽ lỗi 23505. Service bắt và trả 409.
- `id` — khóa của lần làm, không dùng làm khóa của bài.
- `assignmentId` và `studentId` — hai đầu mối. Không lưu bản sao đề trong dòng này. Chấm luôn đọc đề từ `assignments.quiz_data` tại thời điểm nộp. Đổi đề sau khi đã có người làm là việc nguy hiểm; bài này coi đề là bất biến sau khi có attempt. Service từ chối `PATCH` đề khi đã tồn tại attempt.
- `startedAt` — lúc `GET` đề tạo dòng. Không nhận giá trị này từ client.
- `submittedAt` nullable — null nghĩa là đã mở đề, chưa nộp. Hết giờ mà chưa nộp thì lần POST bị 409, dòng vẫn chưa có điểm cho đến khi client tự nộp hoặc một job nộp hộ. Bài này chọn cách đơn giản: hết hạn thì POST vẫn được chấp nhận trong 5 giây, quá 5 giây thì 409 và dòng giữ `submittedAt` null. UI hết giờ phải POST ngay. Không làm job "nộp hộ" trong bài này.
- `answers` jsonb, default `[]` — mảng `{ questionId, selectedIndex }`. Chỉ ghi lúc nộp. Trong lúc làm, đáp án nằm trên state React, chưa lên server. Mất điện thì mất bài đang làm; với trắc nghiệm ngắn trong lớp, đánh đổi này chấp nhận được và tránh một API "lưu nháp" lộ nhịp khoanh.
- `score` kiểu `numeric(4,1)` — tối đa 4 chữ số, 1 sau dấu phẩy, tức từ `-999.9` đến `999.9`. Điểm bài này nằm trong `0.0`–`10.0`.
- `score: string | null` — driver `pg` trả `numeric` thành chuỗi (`"8.5"`), cùng lý do `bigint` ở bài 22. Tính toán dùng `Number` khi đọc ra cho UI. Ghi vào bằng chuỗi `"8.5"` hoặc số đều được TypeORM gửi xuống.

Generate và chạy migration.

**Kết quả mong đợi:** `\d quiz_attempts` có unique `(assignment_id, student_id)`, `started_at` NOT NULL, `submitted_at` và `score` nullable, `answers` jsonb.

**Ý nghĩa:** `started_at` là mốc server. Mọi kiểm tra giờ dựa vào cột này, không dựa vào đồng hồ học sinh gửi lên.

```bash
git add api/src/modules/quizzes api/src/database/migrations
git commit -m "bai-23 buoc-2: bang quiz_attempts"
```

---

Phần tiếp (trộn đề, chấm, UI, bảng theo dõi): [bai-23-trac-nghiem-tu-cham01.md](./bai-23-trac-nghiem-tu-cham01.md).
