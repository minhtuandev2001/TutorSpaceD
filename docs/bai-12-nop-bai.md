# Bài 12 – Học sinh nộp bài

**Mục tiêu:** Học sinh được giao thì nộp chữ hoặc file, nộp lại trước hạn thì ghi đè một dòng. Quá hạn thì server từ chối. Gia sư thấy mọi học sinh trong diện giao, kể cả người chưa nộp, với trạng thái tính tại lúc đọc.

```
class_students  ──LEFT JOIN──  submissions
       │                            │
       │                     không có dòng → not_submitted
       │                     submitted_at > due_at → late
       └─────────────────────────── còn lại → submitted
```

Bảng theo dõi mà `INNER JOIN` sang `submissions` sẽ chỉ còn người đã nộp. Đúng người cần nhắc thì biến mất.

---

## Phần 1 – Lý thuyết

### 1.1. Một học sinh, một dòng hiện tại

Nộp lại trước hạn ghi đè cùng dòng `(assignment_id, student_id)`. Unique trên cặp đó. Không giữ lịch sử từng lần nộp: màn gia sư cần bản mới nhất, và mọi query khỏi phải hỏi "dòng nào đang là hiện tại".

Khi cần lịch sử, thêm bảng `submission_history` và ghi một bản sao trước lúc đè. Đừng đổi unique hôm nay cho một màn hình chưa có.

`submitted_at` do server gán lúc chấp nhận nộp. Không dùng `@CreateDateColumn`: nộp lại thì thời điểm nộp phải đổi, trong khi `created_at` không đổi. Cũng không nhận `submittedAt` từ client: đồng hồ máy học sinh không được quyết định sớm hay trễ.

### 1.2. Trễ tính lúc đọc

`late` là `submitted_at > due_at` (và từ bài 13, hạn có thể là hạn riêng của học sinh đó). Lưu cột `status` lúc nộp thì gia hạn sau đó làm cột cũ sai. `CASE` trong câu đọc luôn nhìn hạn hiện tại.

Ba giá trị bài này:

| Giá trị | Điều kiện |
| --- | --- |
| `not_submitted` | Không có dòng `submissions` |
| `late` | Có dòng và `submitted_at` sau hạn |
| `submitted` | Có dòng và nộp đúng hoặc trước hạn |

`graded` thêm ở bài 13, khi có `graded_at`.

### 1.3. Server là đồng hồ

Nút nộp ẩn trên UI khi quá hạn là tiện. Luật là `new Date() > dueAt` trong service, 400 "Đã quá hạn chót". Bài đã có `graded_at` thì không nộp lại (cột đó chưa có ở bài này; bài 13 thêm nhánh).

---

## Phần 2 – Thực hành

### Bước 1: Entity `submissions`

**Mục đích:** Một dòng bài làm hiện tại cho mỗi cặp bài–học sinh.

`api/src/modules/assignments/entities/submission.entity.ts`:

```typescript
import { Column, Entity, JoinColumn, ManyToOne, PrimaryGeneratedColumn, Unique } from 'typeorm';
import { AssignmentEntity } from './assignment.entity.js';
import type { Attachment } from './assignment.entity.js';

export type SubmissionKind = 'file' | 'text';

@Entity({ name: 'submissions' })
@Unique(['assignmentId', 'studentId'])
export class SubmissionEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'assignment_id' })
  assignmentId: number;

  @ManyToOne(() => AssignmentEntity, { nullable: false, onDelete: 'CASCADE' })
  @JoinColumn({ name: 'assignment_id' })
  assignment: AssignmentEntity;

  @Column({ name: 'student_id' })
  studentId: number;

  @Column({ type: 'enum', enum: ['file', 'text'], enumName: 'submission_kind' })
  kind: SubmissionKind;

  @Column({ name: 'text_answer', type: 'text', nullable: true })
  textAnswer: string | null;

  @Column({ type: 'jsonb', default: [] })
  files: Attachment[];

  @Column({ name: 'submitted_at', type: 'timestamptz' })
  submittedAt: Date;
}
```

Giải thích từng dòng:

- `@Unique(['assignmentId', 'studentId'])` — Postgres từ chối hai dòng cùng học sinh cùng bài, và tự có index cho cặp đó. `upsert` ở bước sau dựa vào ràng buộc này. Không thêm `@Index` trùng cặp, kẻo migration sinh hai index cùng việc.
- `kind` — `file` hoặc `text`. Không nhận cả hai cùng lúc trong một lần nộp: service xóa phía không dùng.
- `textAnswer` null khi nộp file. `files` mảng rỗng khi nộp chữ.
- `submittedAt` không có default của TypeORM. Service gán `new Date()` lúc ghi. Thiếu giá trị thì NOT NULL của Postgres từ chối, đúng ý.
- `onDelete: 'CASCADE'` — xóa đề thì bài làm đi theo.
- Chưa có `score`, `feedback`, `graded_at`. Bài 13 là migration riêng, để commit bài này không trộn với màn chấm.

Xóa dòng `@Index` trùng như đã nói, rồi thêm entity vào `forFeature` và `data-source.ts`. Generate migration `CreateSubmissions`, run.

**Kết quả mong đợi:** Bảng `submissions`, unique `(assignment_id, student_id)`, `submitted_at` là `timestamptz` không default.

**Ý nghĩa:** Unique là chỗ database giữ lời "một bản hiện tại", kể cả khi hai tab cùng bấm nộp.

```bash
git add api/src/modules/assignments api/src/database
git commit -m "bai-12 buoc-1: entity submissions"
```

### Bước 2: Nộp và nộp lại

**Mục đích:** Học sinh được giao, còn hạn, nội dung không rỗng. Có dòng thì cập nhật, chưa có thì insert. `submitted_at` luôn là giờ server của lần này.

DTO:

```typescript
export class SubmitDto {
  @IsIn(['file', 'text'])
  kind: 'file' | 'text';

  @IsOptional()
  @IsString()
  @MaxLength(20000)
  textAnswer?: string;

  @IsOptional()
  @IsArray()
  @ArrayMaxSize(10)
  @ValidateNested({ each: true })
  @Type(() => AttachmentDto)
  files?: AttachmentDto[];
}
```

`AttachmentDto` dùng lại kiểu bài 11 (key, name, contentType).

Service `submit(assignmentId, studentId, dto)`:

```typescript
async submit(assignmentId: number, studentId: number, dto: SubmitDto) {
  const assignment = await this.assignments.findOneById(assignmentId);
  if (!assignment) throw new NotFoundException('Không thấy bài tập');
  if (!(await this.assignments.isAssignee(assignment, studentId))) {
    throw new ForbiddenException('Bạn không được giao bài này');
  }
  if (new Date() > assignment.dueAt) {
    throw new BadRequestException('Đã quá hạn chót');
  }
  if (dto.kind === 'text' && !dto.textAnswer?.trim()) {
    throw new BadRequestException('Nội dung trống');
  }
  if (dto.kind === 'file') {
    if (!dto.files?.length) throw new BadRequestException('Chưa đính kèm file');
    for (const file of dto.files) {
      if (!file.key.startsWith(`submissions/${studentId}/`)) {
        throw new BadRequestException('File nộp không thuộc thư mục của bạn');
      }
    }
  }
  await this.submissions.upsertCurrent({
    assignmentId,
    studentId,
    kind: dto.kind,
    textAnswer: dto.kind === 'text' ? dto.textAnswer!.trim() : null,
    files: dto.kind === 'file' ? dto.files! : [],
    submittedAt: new Date(),
  });
}
```

Repository:

```typescript
upsertCurrent(row: {
  assignmentId: number;
  studentId: number;
  kind: 'file' | 'text';
  textAnswer: string | null;
  files: Attachment[];
  submittedAt: Date;
}) {
  return this.repo.upsert(row, { conflictPaths: ['assignmentId', 'studentId'] });
}
```

Giải thích từng dòng của service và `upsert`:

- `findOneById` — không có đề thì 404, trước khi nói về quyền.
- `isAssignee` — hàm bài 11. Học sinh mode `selected` không có tên thì 403, dù họ biết id bài.
- `new Date() > assignment.dueAt` — đồng hồ process API. Quá hạn đúng một mili-giây cũng 400. Không đọc giờ trong body.
- Chữ toàn khoảng trắng — `trim` rỗng thì 400. Nộp file thì không đòi `textAnswer`.
- Key file phải bắt đầu `submissions/${studentId}/`. Bài 07 presign theo folder và vai trò; prefix kèm id học sinh chặn việc dán key bài của bạn khác. Nếu presign hiện tại chỉ có folder `submissions` không kèm id, sửa presign để key là `submissions/<userId>/<ngày>/<uuid>-tên`. Làm trong `StorageService` khi `folder === 'submissions'`: gắn `userId` vào key. Nhánh kiểm ở đây khớp key đó.
- `textAnswer` null khi kind là file, `files` rỗng khi kind là text — lần nộp lại không để sót chữ cũ trên một bài nộp file.
- `submittedAt: new Date()` — mỗi lần nộp, kể cả ghi đè, đều cập nhật mốc. Đó là lý do không dùng `CreateDateColumn`.
- `upsert(..., { conflictPaths: ['assignmentId', 'studentId'] })` — TypeORM sinh `INSERT ... ON CONFLICT ("assignment_id", "student_id") DO UPDATE`. `save()` thường không làm việc này: không có id thì nó INSERT và đụng unique thì ném 500. `conflictPaths` phải trùng cột của `@Unique`.
- Các cột không có trong `row` (điểm, sau bài 13) không bị upsert đụng nếu chúng không nằm trong object. Bài này chưa có cột điểm. Bài 13 khi nộp lại trước lúc chấm thì vẫn ổn; sau khi đã chấm, bài 13 thêm nhánh cấm nộp.

Controller: `POST /api/assignments/:id/submit`, `@Roles('student')`, body `SubmitDto`, `studentId` lấy từ `@CurrentUser()`.

**Kết quả mong đợi:** Nộp text "lời giải" → một dòng, `submitted_at` là UTC lúc gọi. Nộp lại text khác trước hạn → vẫn một dòng, `text_answer` mới, `submitted_at` mới. Nộp khi `due_at` đã qua → 400, dòng cũ không đổi. Học sinh không được giao → 403. Hai dòng cùng cặp id thì Postgres từ chối nếu upsert bị viết sai thành insert thường.

**Ý nghĩa:** Ghi đè là quyết định sản phẩm: gia sư không xem bản nháp cũ. Unique biến quyết định đó thành ràng buộc, không chỉ là thói quen của hàm `submit`.

```bash
git add api/src/modules/assignments
git commit -m "bai-12 buoc-2: nop bai upsert"
```

Phần tiếp: [Bài 12 – phần 2](./bai-12-nop-bai01.md) (bảng theo dõi, danh sách của học sinh, UI).
