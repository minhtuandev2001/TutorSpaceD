# Bài 11 – Giao bài tập

**Mục tiêu:** Gia sư tạo bài cho cả lớp hoặc cho một vài học sinh, đính file đề đã upload lên R2, đặt hạn chót trong tương lai. Học sinh không nằm trong danh sách giao thì không thấy bài.

```
Gia sư  →  uploadFile(file, 'assignments')  →  key R2
        →  POST /api/assignments
                assigneeMode = all | selected
                selectedStudentIds chỉ khi selected, và mọi id thuộc lớp
        →  bảng assignments
```

Phụ thuộc bài 05 (lớp, thành viên) và bài 07 (presign, `uploadFile`).

---

## Phần 1 – Lý thuyết

### 1.1. Bài giao và bài nộp là hai bảng

`assignments` là đề: tiêu đề, hạn, ai phải làm, file đề. `submissions` (bài 12) là bài làm của từng học sinh. Trộn hai thứ vào một bảng thì học sinh chưa nộp không có chỗ đứng, và sửa đề sẽ đụng bài làm.

### 1.2. Giao cả lớp hay giao một nhóm

| `assigneeMode` | Ai phải làm | Dữ liệu kèm |
| --- | --- | --- |
| `all` | Mọi dòng `class_students` của lớp tại lúc kiểm tra | `selectedStudentIds` bỏ qua |
| `selected` | Giao với các id đã chọn, và id đó vẫn còn là thành viên | Mảng số trong JSONB |

Mảng JSONB đủ cho bài này vì danh sách chọn gần như không đổi sau lúc giao, và CRUD chỉ đọc mảng đó. Bảng nối `assignment_assignees` hợp hơn khi câu hỏi thường xuyên là "học sinh này có những bài nào" trên hàng chục nghìn dòng và bạn cần index từng id. Bài 24 (sổ điểm) nếu phải query ngược nặng thì chuyển sang bảng nối bằng migration mới. Đừng chuyển trước khi có câu query đó.

Học sinh đã rời lớp không còn là assignee, kể cả khi id còn nằm trong mảng cũ. Hàm `isAssignee` kiểm tra thành viên trước, rồi mới xét mode.

### 1.3. File đề là metadata, không phải byte

Cột `attachments` là JSONB: `{ key, name, contentType }[]`. Byte nằm trên R2. `key` phải bắt đầu bằng `assignments/`, đúng folder presign của gia sư ở bài 07. Client gửi key tùy ý của folder `submissions` thì 400.

### 1.4. Hạn chót là UTC, và phải ở tương lai lúc tạo

`dueAt` là `timestamptz`. Form dùng `datetime-local` rồi `toISOString()` như buổi học. Service so với `new Date()` của server. Đồng hồ laptop sai không được dùng để ghi một hạn đã qua.

> Mọi id trong `selectedStudentIds` phải có dòng `class_students` của đúng lớp. Tin mảng client gửi là giao bài cho học sinh lớp khác, vừa sai dữ liệu vừa lộ đề.

---

## Phần 2 – Thực hành

### Bước 1: Entity và migration

**Mục đích:** Có bảng `assignments`.

Tạo `api/src/modules/assignments/entities/assignment.entity.ts`:

```typescript
import { Column, CreateDateColumn, Entity, JoinColumn, ManyToOne, PrimaryGeneratedColumn } from 'typeorm';
import { ClassEntity } from '../../classes/entities/class.entity.js';
import { UserEntity } from '../../users/entities/user.entity.js';

export type Attachment = { key: string; name: string; contentType: string };
export type AssigneeMode = 'all' | 'selected';

@Entity({ name: 'assignments' })
export class AssignmentEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'class_id' })
  classId: number;

  @ManyToOne(() => ClassEntity, { nullable: false, onDelete: 'CASCADE' })
  @JoinColumn({ name: 'class_id' })
  class: ClassEntity;

  @Column({ type: 'varchar', length: 200 })
  title: string;

  @Column({ type: 'text', nullable: true })
  description: string | null;

  @Column({ name: 'due_at', type: 'timestamptz' })
  dueAt: Date;

  @Column({ type: 'enum', enum: ['all', 'selected'], enumName: 'assignee_mode', default: 'all' })
  assigneeMode: AssigneeMode;

  @Column({ name: 'selected_student_ids', type: 'jsonb', nullable: true })
  selectedStudentIds: number[] | null;

  @Column({ type: 'jsonb', default: [] })
  attachments: Attachment[];

  @Column({ name: 'created_by' })
  createdById: number;

  @ManyToOne(() => UserEntity, { nullable: false })
  @JoinColumn({ name: 'created_by' })
  createdBy: UserEntity;

  @CreateDateColumn({ name: 'created_at', type: 'timestamptz' })
  createdAt: Date;
}
```

Giải thích từng dòng:

- `Attachment` — ba field đủ để hiện link và tên file. Không lưu `publicUrl`: domain R2 đổi thì ghép lại từ key và `R2_PUBLIC_BASE`.
- `assigneeMode` — enum Postgres tên `assignee_mode`, chỉ hai giá trị.
- `selectedStudentIds` — null khi giao cả lớp. Mảng khi giao nhóm. Cột nullable để khỏi lưu `[]` với mode `all` rồi ai đó đọc nhầm thành "không giao ai".
- `attachments` default `[]` — bài không file vẫn là một mảng, UI không phải coi `null` là rỗng.
- `createdById` và relation `createdBy` — cùng một cột `created_by`. Cột số để ghi id mà không cần load user; relation khi cần tên.
- `onDelete: 'CASCADE'` — xóa lớp thì đề của lớp đi theo. Bài nộp bài 12 cũng nên cascade theo bài, khi tới entity đó.
- Đường dẫn `UserEntity` sửa nếu bài 02 đặt file ở `database/entities`. Giữ một chỗ, đừng tạo entity user thứ hai.

`AssignmentsModule` khai báo `forFeature([AssignmentEntity])`. Thêm entity vào `data-source.ts`. Generate và run migration tên `CreateAssignments`.

**Kết quả mong đợi:** Bảng `assignments`, cột `due_at` là `timestamptz`, `attachments` là `jsonb`, enum `assignee_mode`.

**Ý nghĩa:** Đề và bài làm tách bảng từ đầu. Thêm cột điểm vào đề sẽ là sai chỗ; điểm thuộc bài nộp (bài 13).

```bash
git add api/src/modules/assignments api/src/database api/src/app.module.ts
git commit -m "bai-11 buoc-1: entity assignments"
```

### Bước 2: DTO

**Mục đích:** Pipe chặn field lạ và kiểu sai. "Hạn phải ở tương lai" và "id thuộc lớp" cần đồng hồ và database, nên để service.

`api/src/modules/assignments/dto/create-assignment.dto.ts`:

```typescript
import { Type } from 'class-transformer';
import {
  ArrayMaxSize,
  IsArray,
  IsIn,
  IsInt,
  IsISO8601,
  IsOptional,
  IsString,
  MaxLength,
  Min,
  ValidateNested,
} from 'class-validator';

class AttachmentDto {
  @IsString()
  @MaxLength(500)
  key: string;

  @IsString()
  @MaxLength(200)
  name: string;

  @IsString()
  @MaxLength(100)
  contentType: string;
}

export class CreateAssignmentDto {
  @IsInt()
  @Min(1)
  classId: number;

  @IsString()
  @MaxLength(200)
  title: string;

  @IsOptional()
  @IsString()
  @MaxLength(5000)
  description?: string;

  @IsISO8601()
  dueAt: string;

  @IsIn(['all', 'selected'])
  assigneeMode: 'all' | 'selected';

  @IsOptional()
  @IsArray()
  @IsInt({ each: true })
  selectedStudentIds?: number[];

  @IsArray()
  @ArrayMaxSize(10)
  @ValidateNested({ each: true })
  @Type(() => AttachmentDto)
  attachments: AttachmentDto[];
}
```

Giải thích từng dòng:

- `AttachmentDto` — từng phần tử mảng được validate, không nhận object tự do trong JSONB.
- `classId` — lớp nhận đề. Người tạo lấy từ JWT, không có field `createdBy` trong DTO.
- `title` — bắt buộc, trần 200 khớp cột.
- `description` — optional, trần 5000.
- `dueAt` — ISO. Service mới so với hiện tại.
- `assigneeMode` — chỉ hai chữ. Sai chính tả thì 400.
- `selectedStudentIds` — optional ở pipe. Service bắt buộc mảng không rỗng khi mode là `selected`, và bắt mảng phải bỏ trống khi mode là `all`.
- `attachments` — tối đa 10 file. `@Type(() => AttachmentDto)` để `ValidateNested` thực sự chạy. Quên `@Type` thì mảng object lọt qua như object thường.
- `@IsInt({ each: true })` — từng id là số. Query string không liên quan; đây là body JSON.

**Kết quả mong đợi:** Chưa có route. Body có `teacherId` sẽ 400 vì `forbidNonWhitelisted`.

**Ý nghĩa:** Zod trên form chỉ để báo khi đang gõ. Cổng thật là DTO này.

```bash
git add api/src/modules/assignments/dto
git commit -m "bai-11 buoc-2: dto giao bai"
```

### Bước 3: Ai được giao

**Mục đích:** Một hàm cho tạo bài, cho nộp bài (bài 12), và cho thông báo (bài 14).

Thêm `studentIdsOfClass(classId)` vào `ClassRepository` nếu chưa có: trả `number[]` mọi `student_id` của lớp. Viết bằng QueryBuilder, `select('cs.student_id', 'studentId')`, `getRawMany()`.

Trong `assignments.service.ts`:

```typescript
async isAssignee(assignment: AssignmentEntity, studentId: number) {
  const member = await this.classRepo.studentIsMember(assignment.classId, studentId);
  if (!member) return false;
  if (assignment.assigneeMode === 'all') return true;
  return (assignment.selectedStudentIds ?? []).includes(studentId);
}
```

Giải thích từng dòng:

- `async isAssignee(assignment: AssignmentEntity, studentId: number)` — trả boolean. Không ném lỗi. Chỗ gọi quyết định 403 hay chỉ lọc khỏi danh sách.
- `studentIsMember` — hàm bài 08. Rời lớp thì hết quyền, dù mode `all` hay id còn trong JSON.
- `assigneeMode === 'all'` — thành viên là đủ.
- `(assignment.selectedStudentIds ?? []).includes(studentId)` — mode `selected`. `??` đổi null thành mảng rỗng, `includes` false, không ném.

**Kết quả mong đợi:** Hàm chưa được HTTP gọi. Đọc lại ba nhánh: không phải thành viên → false; thành viên và `all` → true; thành viên nhưng không nằm trong mảng → false.

**Ý nghĩa:** Luật "ai được giao" mà copy ở ba service sẽ lệch sau một lần sửa. Một method.

```bash
git add api/src/modules/assignments/assignments.service.ts api/src/modules/classes/class.repository.ts
git commit -m "bai-11 buoc-3: ham isAssignee"
```

Phần tiếp: [Bài 11 – phần 2](./bai-11-giao-bai-tap01.md) (tạo bài, danh sách, form).
