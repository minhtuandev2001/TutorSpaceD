# Bài 24 – Sổ điểm, xuất Excel và ghi chú học sinh

**Mục tiêu:** trong một lớp, gia sư thấy ma trận học sinh × bài tập. Ô điểm lấy từ bài đã chấm (bài 13) hoặc từ trắc nghiệm (bài 23). Cùng ma trận đó xuất thành file `.xlsx`. Trang học sinh có biểu đồ điểm theo thời gian. Chủ lớp ghi một ghi chú riêng cho từng học sinh trong lớp đó.

```
 class_students ─┬─ assignments của lớp
                 ├─ submissions.score     (kind upload/text)
                 └─ quiz_attempts.score   (kind quiz)
                          │
                          ▼
                   ma trận trong RAM
                     │            │
                     ▼            ▼
                 JSON sổ điểm    ExcelJS buffer
```

QueryBuilder của ma trận nằm trong repository. Service chỉ xếp hàng và cột. File Excel đi ra bằng `@RawResponse()` đã chuẩn bị từ bài 04, vì bọc `{ data }` sẽ làm hỏng byte của `.xlsx`.

---

## Phần 1 – Lý thuyết

### 1.1. Ma trận không phải là một bảng

Sổ điểm là cách nhìn: mỗi hàng một học sinh, mỗi cột một bài, ô là điểm hoặc trống. Lưu sẵn ma trận trong DB sẽ lệch ngay khi có bài mới. Ta truy vấn các cạnh (thành viên, bài, điểm) rồi xếp trong service.

Một học sinh chưa nộp vẫn phải có hàng. Một bài chưa ai làm vẫn phải có cột. Đó là lý do các join xuất phát từ `class_students` và `assignments`, và dùng left join sang điểm.

### 1.2. Điểm lấy theo `kind`, không theo COALESCE

`COALESCE(sub.score, qa.score)` lấy giá trị khác null đầu tiên. Nếu một dòng bẩn có cả điểm tay và điểm máy, COALESCE im lặng chọn điểm tay.

Luật của TutorSpaceD rõ hơn:

| `assignments.kind` | Ô điểm |
| --- | --- |
| `quiz` | `quiz_attempts.score` của lần đã nộp |
| `upload` hoặc `text` | `submissions.score` sau khi đã chấm |

Bài chưa có điểm thì ô là `null`. UI hiện ô trống, không hiện số 0. Số 0 là một điểm thật.

### 1.3. Excel là một response không phải JSON

Trình duyệt cần hai header:

| Header | Việc của nó |
| --- | --- |
| `Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` | Bảo đây là xlsx, không phải HTML hay JSON |
| `Content-Disposition: attachment; filename="so-diem-toan-9a.xlsx"` | Bảo trình duyệt tải file, và gợi ý tên |

`filename` trong bài này chỉ dùng ASCII (`so-diem-` + slug tên lớp) để khỏi phải mã hóa RFC 5987. Tên hiển thị tiếng Việt nằm ở dòng tiêu đề trong sheet.

Interceptor bài 04 thấy `@RawResponse()` thì trả buffer nguyên. Controller đặt header rồi `return buffer`.

### 1.4. Ghi chú thuộc về cặp (lớp, học sinh)

Cột `tutor_notes` nằm trên `class_students`, không nằm trên `users`. Cùng một học sinh trong lớp Toán và lớp Anh có hai ghi chú. Chỉ chủ lớp đọc và sửa. API thành viên dành cho học sinh không select cột này.

---

## Phần 2 – Thực hành

---

### Bước 1: Repository sổ điểm

**Mục đích:** một query trả các ô phẳng `(studentId, assignmentId, score, gradedAt)`. Service sẽ nhóm chúng thành hàng.

`api/src/modules/gradebook/gradebook.repository.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { DataSource } from 'typeorm';

export type GradeCell = {
  studentId: number;
  studentName: string;
  assignmentId: number;
  title: string;
  kind: 'upload' | 'text' | 'quiz';
  dueAt: Date;
  score: string | null;
  gradedAt: Date | null;
};

@Injectable()
export class GradebookRepository {
  constructor(private readonly dataSource: DataSource) {}

  cellsByClass(classId: number): Promise<GradeCell[]> {
    return this.dataSource
      .createQueryBuilder()
      .select('cs.student_id', 'studentId')
      .addSelect('u.full_name', 'studentName')
      .addSelect('a.id', 'assignmentId')
      .addSelect('a.title', 'title')
      .addSelect('a.kind', 'kind')
      .addSelect('a.due_at', 'dueAt')
      .addSelect(
        `CASE WHEN a.kind = 'quiz' THEN qa.score ELSE sub.score END`,
        'score',
      )
      .addSelect(
        `CASE WHEN a.kind = 'quiz' THEN qa.submitted_at ELSE sub.graded_at END`,
        'gradedAt',
      )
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
      .where('cs.class_id = :classId', { classId })
      .orderBy('u.full_name', 'ASC')
      .addOrderBy('a.due_at', 'ASC')
      .getRawMany<GradeCell>();
  }
}
```

Giải thích từng dòng:

- `export type GradeCell` — một ô phẳng, đúng những gì `getRawMany` trả. Không map thành entity vì không có bảng "ô điểm".
- `score: string | null` — `numeric` từ `pg` là chuỗi. `null` khi chưa có điểm.
- `constructor(private readonly dataSource: DataSource)` — repository được phép dùng `DataSource`. Service của sổ điểm không được gọi `createQueryBuilder`.
- `.select('cs.student_id', 'studentId')` — tham số hai là tên field trong object raw. Nhờ đó `row.studentId` tồn tại, không phải `row.student_id` tùy driver.
- `.addSelect('u.full_name', 'studentName')` — tên để ghi cột đầu của Excel mà không query users lần nữa.
- `.addSelect('a.id', 'assignmentId')`, `title`, `kind`, `dueAt` — đủ để dựng danh sách cột, kể cả bài chưa ai có điểm.
- `CASE WHEN a.kind = 'quiz' THEN qa.score ELSE sub.score END` — luật mục 1.2. Quiz không đọc `sub.score`.
- `gradedAt` — quiz dùng `submitted_at` (máy chấm lúc nộp). Bài thường dùng `graded_at` bài 13 (lúc gia sư bấm lưu). Biểu đồ bài này dùng mốc đó làm trục thời gian.
- `.from('class_students', 'cs')` — mỗi thành viên là gốc của hàng. Học sinh đã rời lớp (không còn dòng) không xuất hiện. Bài này không làm "đã nghỉ nhưng giữ điểm"; muốn giữ thì sau này dùng cờ `left_at` thay vì xóa dòng.
- `.innerJoin('users', 'u', ...)` — tên là bắt buộc. Inner join vì mọi `student_id` đều phải có user. Nếu lệch khóa ngoại, mất hàng và bạn thấy sổ thiếu người — đó là tín hiệu dữ liệu hỏng, không che bằng left join.
- `.innerJoin('assignments', 'a', 'a.class_id = cs.class_id')` — mỗi bài của lớp nhân với mỗi học sinh. Lớp chưa có bài thì query ra mảng rỗng; service trả cột rỗng, UI hiện "Chưa giao bài".
- `leftJoin submissions` kèm `a.kind <> 'quiz'` — không gắn nhầm một submission cũ vào bài quiz.
- `leftJoin quiz_attempts` kèm `submitted_at IS NOT NULL` và `kind = 'quiz'` — lần mới mở đề, chưa nộp, không tạo ô điểm.
- `.where('cs.class_id = :classId', { classId })` — tham số, không nối số vào chuỗi SQL.
- `.orderBy('u.full_name').addOrderBy('a.due_at')` — thứ tự ổn định cho Excel. Không sort lại bằng `Math.random`.
- `.getRawMany<GradeCell>()` — generic chỉ giúp TypeScript. Runtime không kiểm tra. Tên alias trong `select` phải khớp field.

Index nên có, nếu migration cũ chưa tạo: `assignments(class_id)`, `submissions(assignment_id, student_id)` (unique bài 12 đã là index), `quiz_attempts(assignment_id, student_id)`, `class_students(class_id)`. Lớp 30 học sinh × 40 bài = 1200 ô, query này là một join nhỏ. Nguy cơ thật là thiếu index trên `assignments.class_id` khi bảng assignments của cả hệ thống đã lớn: Postgres có thể quét cả bảng rồi mới lọc lớp.

Service xếp ma trận, `api/src/modules/gradebook/gradebook.service.ts`:

```typescript
import { ForbiddenException, Injectable, NotFoundException } from '@nestjs/common';
import { GradebookRepository, GradeCell } from './gradebook.repository.js';
import { ClassesRepository } from '../classes/classes.repository.js';

export type GradebookMatrix = {
  assignments: { id: number; title: string; kind: GradeCell['kind']; dueAt: Date }[];
  rows: {
    studentId: number;
    studentName: string;
    scores: Record<number, { score: string | null; gradedAt: Date | null }>;
  }[];
};

@Injectable()
export class GradebookService {
  constructor(
    private readonly gradebook: GradebookRepository,
    private readonly classes: ClassesRepository,
  ) {}

  async forClass(classId: number, userId: number): Promise<GradebookMatrix> {
    const ok = await this.classes.isTutorOwner(classId, userId);
    if (!ok) throw new ForbiddenException();
    const cells = await this.gradebook.cellsByClass(classId);
    return this.toMatrix(cells);
  }

  private toMatrix(cells: GradeCell[]): GradebookMatrix {
    const assignments = new Map<number, GradebookMatrix['assignments'][number]>();
    const rows = new Map<number, GradebookMatrix['rows'][number]>();
    for (const cell of cells) {
      if (!assignments.has(cell.assignmentId)) {
        assignments.set(cell.assignmentId, {
          id: cell.assignmentId,
          title: cell.title,
          kind: cell.kind,
          dueAt: cell.dueAt,
        });
      }
      let row = rows.get(cell.studentId);
      if (!row) {
        row = { studentId: cell.studentId, studentName: cell.studentName, scores: {} };
        rows.set(cell.studentId, row);
      }
      row.scores[cell.assignmentId] = { score: cell.score, gradedAt: cell.gradedAt };
    }
    return { assignments: [...assignments.values()], rows: [...rows.values()] };
  }
}
```

Giải thích từng dòng:

- `isTutorOwner` — sổ điểm cả lớp là của gia sư. Học sinh dùng route khác, chỉ hàng của mình (bước 3). Tutor lớp khác nhận 403.
- `new Map` cho assignments — lần đầu gặp `assignmentId` thì thêm cột. Các ô sau của cùng bài không tạo cột mới.
- `scores: Record<number, ...>` — khóa là id bài. Ô thiếu trong object nghĩa là query không trả (không xảy ra với inner join đủ cặp). `score: null` nghĩa là có ô nhưng chưa điểm.
- `[...assignments.values()]` — giữ thứ tự chèn. Query đã `ORDER BY due_at`, và Map giữ thứ tự đó vì ta chỉ `set` khi chưa có.

`GET /api/classes/:id/gradebook`, `@Roles('tutor')`.

**Kết quả mong đợi:** lớp 2 học sinh, 1 bài quiz điểm `"8.5"`, 1 bài upload chưa chấm. JSON có 2 assignment, 2 rows. Ô quiz có `score: "8.5"`. Ô upload có `score: null`. Học sinh gọi route này nhận 403.

**Ý nghĩa:** một query phẳng, một vòng lặp nhóm. Không có bảng `gradebook` để lệch dữ liệu.

```bash
git add api/src/modules/gradebook
git commit -m "bai-24 buoc-1: query so diem theo lop"
```

---

### Bước 2: Xuất Excel

**Mục đích:** cùng ma trận bước 1 thành một file gia sư gửi cho phụ huynh.

```bash
cd api && npm i exceljs
```

Giải thích từng tham số:

- `cd api` — thư viện chạy trên server. Không cài vào `web/`.
- `npm i` — dependency thường, không phải devDependency, vì process production cũng ghi file.
- `exceljs` — tạo workbook xlsx trong Node, không cần Excel cài trên VPS.

Thêm method trong service (inject không thêm gì, chỉ gọi repository đã có). Dùng dynamic import hoặc import đầu file:

```typescript
import ExcelJS from 'exceljs';

async workbook(classId: number, userId: number): Promise<{ filename: string; buffer: Buffer }> {
  const matrix = await this.forClass(classId, userId);
  const klass = await this.classes.findById(classId);
  if (!klass) throw new NotFoundException();

  const wb = new ExcelJS.Workbook();
  const ws = wb.addWorksheet('Sổ điểm');
  ws.columns = [
    { header: 'Học sinh', key: 'name', width: 28 },
    ...matrix.assignments.map((a) => ({
      header: a.title,
      key: `a${a.id}`,
      width: 16,
    })),
  ];
  for (const row of matrix.rows) {
    const data: Record<string, string | number | null> = { name: row.studentName };
    for (const a of matrix.assignments) {
      const cell = row.scores[a.id];
      data[`a${a.id}`] = cell?.score === null || cell?.score === undefined ? null : Number(cell.score);
    }
    ws.addRow(data);
  }
  ws.getRow(1).font = { bold: true, color: { argb: 'FFFFFFFF' } };
  ws.getRow(1).fill = {
    type: 'pattern',
    pattern: 'solid',
    fgColor: { argb: 'FF111111' },
  };
  ws.eachRow((excelRow, rowNumber) => {
    if (rowNumber === 1) return;
    excelRow.eachCell((cell, col) => {
      if (col === 1 || typeof cell.value !== 'number') return;
      if (cell.value < 5) cell.font = { color: { argb: 'FFB91C1C' } };
    });
  });

  const raw = await wb.xlsx.writeBuffer();
  const slug = klass.name
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .replace(/[^a-zA-Z0-9]+/g, '-')
    .replace(/^-|-$/g, '')
    .toLowerCase();
  return { filename: `so-diem-${slug || 'lop'}.xlsx`, buffer: Buffer.from(raw) };
}
```

Giải thích từng dòng:

- `import ExcelJS from 'exceljs'` — default import. Nếu TypeScript báo thiếu `esModuleInterop`, dùng `import ExcelJS from 'exceljs'` với cấu hình sẵn của Nest, hoặc `import * as ExcelJS from 'exceljs'` rồi `new ExcelJS.Workbook()` vẫn đúng vì package có cả hai.
- `forClass` — tái sử dụng kiểm tra quyền. Không có đường xuất file nào bỏ qua `isTutorOwner`.
- `new ExcelJS.Workbook()` — file còn trống, chỉ trong RAM.
- `addWorksheet('Sổ điểm')` — tên tab tiếng Việt. Excel mở ra thấy đúng tên này.
- `ws.columns = [...]` — hàng 1 sẽ là `header`. `key` là tên field lúc `addRow`.
- `{ header: 'Học sinh', key: 'name', width: 28 }` — cột tên, rộng 28 ký tự.
- `...matrix.assignments.map` — mỗi bài một cột. `key: \`a${a.id}\`` tránh trùng `name` và tránh key chỉ là số.
- Vòng `for (const row of matrix.rows)` — một hàng Excel cho một học sinh.
- `Number(cell.score)` — `"8.5"` thành số 8.5 để Excel căn phải và so sánh `< 5` được. `null` giữ ô trống, không ghi 0.
- `ws.getRow(1).font` — hàng tiêu đề đậm, chữ trắng.
- `fill` `fgColor argb 'FF111111'` — nền gần đen, cùng hướng giao diện tối của dự án. `FF` đầu là alpha đặc.
- `eachRow` / `eachCell` — tô đỏ điểm nhỏ hơn 5. Bỏ qua hàng 1 và cột tên. `typeof cell.value !== 'number'` bỏ ô trống.
- `wb.xlsx.writeBuffer()` — buffer xlsx. Với 30×40 ô, buffer này nhỏ, không cần stream.
- `normalize('NFD')` rồi xóa dấu `\u0300-\u036f` — "Toán 9A" thành `Toan 9A` để đưa vào `filename` ASCII.
- `replace(/[^a-zA-Z0-9]+/g, '-')` — cụm ký tự lạ thành một gạch.
- `slug || 'lop'` — tên lớp toàn ký tự đặc biệt thì vẫn có tên file.

Controller:

```typescript
import { Get, Param, ParseIntPipe, Res } from '@nestjs/common';
import type { Response } from 'express';
import { RawResponse } from '../../common/decorators/raw-response.decorator.js';

@Get('classes/:id/gradebook.xlsx')
@Roles('tutor')
@RawResponse()
async download(
  @Param('id', ParseIntPipe) id: number,
  @CurrentUser() user: AuthUser,
  @Res() res: Response,
) {
  const file = await this.gradebook.workbook(id, user.id);
  res.setHeader(
    'Content-Type',
    'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
  );
  res.setHeader('Content-Disposition', `attachment; filename="${file.filename}"`);
  res.send(file.buffer);
}
```

`RawResponse` là decorator bài 04 (`SetMetadata('rawResponse', true)`). Tên file decorator của bạn nếu khác thì gọi đúng decorator đó.

Giải thích từng dòng:

- `@RawResponse()` — interceptor không bọc `{ data }`. Thiếu decorator, byte xlsx bị JSON hóa và Excel báo file hỏng.
- `@Res() res: Response` — tự ghi header và body. Khi đã tiêm `@Res()` không kèm `{ passthrough: true }`, Nest không tự gửi return value. Vì thế method `send` rồi không `return` buffer.
- `Content-Type` dài — đúng MIME của Office Open XML. `application/octet-stream` vẫn tải được nhưng hệ điều hành không gợi ý Excel.
- `Content-Disposition: attachment` — trình duyệt tải xuống thay vì cố hiển thị.
- `filename="${file.filename}"` — slug đã ASCII và không chứa dấu `"`.

**Kết quả mong đợi:** mở file bằng Excel hoặc LibreOffice. Hàng 1 nền tối, chữ trắng, đậm. Cột "Học sinh" và mỗi bài một cột. Điểm 4.5 màu đỏ. Ô chưa chấm để trống. Tên file dạng `so-diem-toan-9a.xlsx`. Gọi URL khi chưa đăng nhập thì 401, không phải một file.

**Ý nghĩa:** phụ huynh nhận file họ đã biết mở. Số trong file là cùng số trên web, vì cả hai đi từ `forClass`.

```bash
git add api/src/modules/gradebook api/package.json api/package-lock.json
git commit -m "bai-24 buoc-2: xuat so diem ra excel"
```

---

Phần tiếp (biểu đồ, ghi chú, tab trên trang lớp): [bai-24-so-diem-excel01.md](./bai-24-so-diem-excel01.md).
