# Bài 05 – Quản lý lớp học

**Mục tiêu:** gia sư tạo, sửa, tạm dừng và kết thúc lớp. Học sinh thấy các lớp mình đã vào. Trang chi tiết có ba tab (Học sinh, Lịch, Bài tập). Hai tab sau còn trống đến bài 10 và bài 11.

```
  Gia sư  ──POST /api/classes──► ClassesController
                                      │  @Roles('tutor')
                                      ▼
                                 ClassesService     luật "có phải chủ lớp không"
                                      │
                                      ▼
                                 ClassRepository    mọi QueryBuilder
                                      │
                    ┌─────────────────┴──────────────────┐
                    ▼                                    ▼
              bảng classes                        bảng class_students
              teacher_id                          (class_id, student_id) UNIQUE
```

Quan hệ lớp và học sinh là nhiều-nhiều. Một lớp nhiều học sinh, một học sinh nhiều lớp. SQL cần bảng nối. Bài 06 mới cho học sinh tự vào bằng mã; bài này tạo bảng nối và chỗ để dòng đó nằm.

Bài này chia hai file:

- File này: lý thuyết, bước 1 và bước 2 (entity, migration, repository).
- [bai-05-quan-ly-lop-hoc01.md](./bai-05-quan-ly-lop-hoc01.md): bước 3 đến hết (service, controller, UI, câu hỏi).

---

## Phần 1 – Lý thuyết

### 1.1. Bảng nối, không nhét mảng id vào cột

Một cột `student_ids text` trên bảng `classes` nhìn gọn và hỏng ngay: không gắn được ngày vào lớp, không unique từng cặp, không join sang bài nộp. Bảng `class_students` một dòng là một lần tham gia, có `joined_at`. Sau này thêm trạng thái hay nhóm thì thêm cột, không phá `classes`.

`@Unique(['classId', 'studentId'])` là unique index của Postgres. Hai request cùng insert một cặp thì một cái bị database từ chối. Kiểm tra trong service không thay được index đó.

Khóa chính của dòng nối là `id` tự tăng, không phải cặp `(class_id, student_id)`. Cặp đó unique, nhưng không làm khóa chính, để các bảng sau trỏ vào một dòng tham gia bằng một số nếu cần.

### 1.2. QueryBuilder chỉ ở repository

Luồng của một request lớp:

```
Controller  →  Service  →  ClassRepository  →  Postgres
HTTP, DTO      luật            QueryBuilder
```

Controller không gọi `createQueryBuilder`. Service cũng không. Repository là `@Injectable()` bọc `Repository<ClassEntity>` lấy từ `forFeature`. Không `extends Repository`, không `@EntityRepository` (API cũ đã bỏ).

Dashboard gia sư cần "12 học sinh" trên từng thẻ. Hỏi từng lớp một câu `COUNT` là **N+1**: một câu lấy N lớp, rồi N câu đếm. `LEFT JOIN` sang `class_students`, `COUNT`, `GROUP BY c.id` là một câu. `LEFT JOIN` giữ lớp chưa có học sinh (đếm 0). `INNER JOIN` sẽ làm lớp mới biến mất khỏi dashboard.

### 1.3. Role và chủ lớp là hai câu hỏi

`@Roles('tutor')` trên `POST /classes` chặn học sinh. Hai gia sư đều qua cửa đó. `update` trong service tải lớp, so `teacher.id` với `user.id`. Không khớp thì `ForbiddenException` (403). Đó là luật nghiệp vụ, không phải luật "có phải gia sư hay không".

`GET /classes` một URL. Service nhìn `user.role` rồi gọi `findTutorClasses` hoặc `findStudentClasses`. Client không cần biết endpoint riêng cho từng role. Học sinh không thấy lớp `ended` và không thấy lớp `paused` trong danh sách (chỉ `active`). Gia sư không thấy lớp `ended` trên dashboard, nhưng dòng trong database còn, vì điểm và bài nộp các bài sau còn trỏ vào. Xóa vật lý một lớp đã có dữ liệu là mất lịch sử.

### 1.4. Màu là token

Tám token: `blue`, `cyan`, `teal`, `green`, `amber`, `orange`, `rose`, `violet`. Cột `color` là `varchar`, mặc định `blue`. Không lưu mã hex. DTO `@IsIn` đúng tám chuỗi. Giao diện map token sang class Tailwind một chỗ. Đổi theme thì không sửa từng dòng trong bảng.

### 1.5. Entity vẫn phải vào cả hai cửa

Như bài 02: thêm class vào mảng `entities` để CLI thấy, và `forFeature` trong `ClassesModule` để Nest có repository. `synchronize` vẫn `false`. Đổi schema bằng `migration:generate` rồi `migration:run`.

---

## Phần 2 – Thực hành

---

### Bước 1: Hai entity và migration

**Mục đích:** có bảng `classes` và `class_students` đúng tên cột snake_case, unique từng cặp lớp–học sinh.

`api/src/database/entities/class.entity.ts`:

```typescript
import { Column, CreateDateColumn, Entity, JoinColumn, ManyToOne, PrimaryGeneratedColumn, RelationId } from 'typeorm';
import { UserEntity } from './user.entity.js';

export const CLASS_COLORS = ['blue', 'cyan', 'teal', 'green', 'amber', 'orange', 'rose', 'violet'] as const;
export type ClassColor = (typeof CLASS_COLORS)[number];
export type ClassStatus = 'active' | 'paused' | 'ended';

@Entity({ name: 'classes' })
export class ClassEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'varchar', length: 120 })
  name: string;

  @Column({ type: 'varchar', length: 80, nullable: true })
  subject?: string;

  @Column({ type: 'varchar', length: 40, nullable: true })
  grade?: string;

  @Column({ type: 'varchar', length: 500, nullable: true })
  description?: string;

  @Column({ type: 'varchar', length: 20, default: 'blue' })
  color: ClassColor;

  @Column({ type: 'varchar', length: 20, default: 'active' })
  status: ClassStatus;

  @ManyToOne(() => UserEntity, { nullable: false })
  @JoinColumn({ name: 'teacher_id' })
  teacher: UserEntity;

  @RelationId((cls: ClassEntity) => cls.teacher)
  teacherId: number;

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;
}
```

`api/src/database/entities/class-student.entity.ts`:

```typescript
import { Column, CreateDateColumn, Entity, PrimaryGeneratedColumn, Unique } from 'typeorm';

@Entity({ name: 'class_students' })
@Unique(['classId', 'studentId'])
export class ClassStudentEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'class_id', type: 'int' })
  classId: number;

  @Column({ name: 'student_id', type: 'int' })
  studentId: number;

  @CreateDateColumn({ name: 'joined_at' })
  joinedAt: Date;
}
```

Thêm hai class vào mảng `entities` trong `api/src/database/entities/index.ts`. Đuôi import vẫn là `.js`.

Giải thích những lựa chọn không hiển nhiên:

- **`@Entity({ name: 'classes' })`**
  Bảng số nhiều. `class` là từ khóa dễ vướng trong một số công cụ; tên `classes` cũng đúng quy ước "bảng số nhiều" của dự án. Không để TypeORM suy tên từ `ClassEntity`.

- **`CLASS_COLORS`**
  Một mảng, một kiểu `ClassColor`. DTO import cùng mảng cho `@IsIn`, khỏi gõ lại tám chữ và lệch một chữ giữa form và cột.

- **`status` là `varchar`, không phải enum Postgres**
  Ba giá trị vẫn bị DTO khóa. `varchar` đổi thêm trạng thái sau này bằng một migration sửa check hoặc chỉ sửa DTO, không phải `ALTER TYPE` của enum Postgres. Default `'active'` nằm trong schema.

- **`@ManyToOne` + `@JoinColumn({ name: 'teacher_id' })`**
  Khóa ngoại nằm trên bảng `classes`, tên cột `teacher_id`. Phía "nhiều" giữ khóa ngoại. `nullable: false`: không có lớp mồ côi không gia sư. Hàm `() => UserEntity` là cách TypeORM tránh import vòng khi hai file entity trỏ nhau.

- **`@RelationId`**
  `teacherId` không phải cột thứ hai. Nó là cách đọc giá trị `teacher_id` mà không bắt buộc `relations: { teacher: true }` trong mọi câu `find`. `create` vẫn gán `teacher: { id }`. QueryBuilder dùng `c.teacherId` trong `where`.

- **`@Unique(['classId', 'studentId'])`**
  Tên thuộc tính của class, không phải tên cột SQL. TypeORM dịch ra unique trên `(class_id, student_id)`. Một học sinh không có hai dòng trong cùng một lớp. Bài 06 dựa vào index này khi hai request join cùng lúc.

- **Cột `class_id` và `student_id` là số, chưa khai báo `@ManyToOne`**
  Đủ cho insert và cho join trong QueryBuilder (`cs.classId = c.id`). Thêm quan hệ hai chiều khi bạn thật sự cần `cls.students` được hydrate. Bài này chưa cần.

Trong `api/`:

```bash
npx typeorm migration:generate -d src/database/data-source.ts src/database/migrations/CreateClasses
npx typeorm migration:run -d src/database/data-source.ts
```

Mở file migration. Phải thấy `teacher_id`, `created_at`, `joined_at`, và unique trên cặp học sinh. Thấy cột `teacherId` kiểu camelCase thì entity sai `name`, revert rồi generate lại như bài 02. Đừng sửa tay cho qua.

**Kết quả mong đợi:** `\dt` có `classes` và `class_students`. Chưa có dòng dữ liệu. API boot được, không log `CREATE TABLE` (synchronize vẫn tắt).

**Ý nghĩa:** schema của lớp nằm trong Git. Bảng nối là chỗ bài 06 sẽ insert khi mã đúng. Chưa có HTTP.

```bash
git add api/src/database
git commit -m "bai-05 buoc-1: entity classes va class_students"
```

---

### Bước 2: Repository, nơi duy nhất có QueryBuilder

**Mục đích:** hai câu danh sách (gia sư có đếm học sinh, học sinh chỉ thấy lớp đang hoạt động) và một câu tải lớp để service kiểm tra chủ sở hữu.

`api/src/modules/classes/class.repository.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { ClassEntity } from '../../database/entities/class.entity.js';
import { ClassStudentEntity } from '../../database/entities/class-student.entity.js';

@Injectable()
export class ClassRepository {
  constructor(
    @InjectRepository(ClassEntity)
    private readonly classes: Repository<ClassEntity>,
    @InjectRepository(ClassStudentEntity)
    private readonly members: Repository<ClassStudentEntity>,
  ) {}

  findTutorClasses(teacherId: number) {
    return this.classes
      .createQueryBuilder('c')
      .leftJoin(ClassStudentEntity, 'cs', 'cs.classId = c.id')
      .where('c.teacherId = :tid', { tid: teacherId })
      .andWhere('c.status != :ended', { ended: 'ended' })
      .select(['c.id', 'c.name', 'c.color', 'c.subject', 'c.status'])
      .addSelect('COUNT(cs.id)', 'studentCount')
      .groupBy('c.id')
      .orderBy('c.createdAt', 'DESC')
      .getRawAndEntities();
  }

  findStudentClasses(studentId: number) {
    return this.classes
      .createQueryBuilder('c')
      .innerJoin(ClassStudentEntity, 'cs', 'cs.classId = c.id')
      .where('cs.studentId = :sid', { sid: studentId })
      .andWhere('c.status = :active', { active: 'active' })
      .orderBy('c.createdAt', 'DESC')
      .getMany();
  }

  findById(id: number) {
    return this.classes.findOne({ where: { id }, relations: { teacher: true } });
  }

  save(cls: ClassEntity) {
    return this.classes.save(cls);
  }

  create(input: Partial<ClassEntity>) {
    return this.classes.create(input);
  }

  isMember(classId: number, studentId: number) {
    return this.members.exist({ where: { classId, studentId } });
  }
}
```

Giải thích câu của gia sư, từng mắt xích:

- **`createQueryBuilder('c')`**
  Bắt đầu từ bảng `classes`, alias `c`. Mọi cột phía sau viết `c.tênThuộcTính`, TypeORM đổi thành tên cột SQL. Không viết SQL trần trong service.

- **`leftJoin(ClassStudentEntity, 'cs', 'cs.classId = c.id')`**
  Nối bảng thành viên. `LEFT` giữ lớp chưa có ai. Điều kiện nối là thuộc tính `classId`, map sang cột `class_id`. Alias `cs` để `COUNT` và `WHERE` không nhầm với `c`.

- **`where('c.teacherId = :tid', { tid: teacherId })`**
  Chỉ lớp của gia sư đang đăng nhập. `:tid` là tham số, giá trị nằm trong object thứ hai. Đừng nối chuỗi `where('c.teacherId = ' + teacherId)`: đó là cửa SQL injection và TypeORM cũng không cần. `teacherId` là `@RelationId` ở entity, trỏ cột `teacher_id`.

- **`andWhere('c.status != :ended', { ended: 'ended' })`**
  Dashboard ẩn lớp đã kết thúc. Dòng vẫn còn trong bảng. Tham số tên `ended` có giá trị chuỗi `'ended'`, không phải boolean.

- **`select([...])` rồi `addSelect('COUNT(cs.id)', 'studentCount')`**
  `select` danh sách cột entity cần để vẽ thẻ. `COUNT` không phải cột entity nên `addSelect` với alias `studentCount`. Đếm `cs.id` chứ không đếm `*`: dòng lớp không có học sinh từ `LEFT JOIN` vẫn ra một dòng `cs.id` null, và `COUNT(cs.id)` bỏ null, ra 0. `COUNT(*)` đếm cả dòng null đó, lớp trống hiện "1 học sinh".

- **`groupBy('c.id')`**
  Mỗi lớp một nhóm. Thiếu `GROUP BY` thì Postgres từ chối câu vừa chọn cột vừa `COUNT`. Khóa chính đủ nhóm vì các cột khác của `c` phụ thuộc `id`.

- **`getRawAndEntities()`**
  `getMany()` bỏ cột đếm vì `studentCount` không nằm trên entity. `getRawAndEntities` trả `{ entities, raw }`. Service đọc `raw[i].studentCount`. Đừng `getRawMany()` một mình rồi mất kiểu entity, trừ khi bạn cố ý chỉ cần các cột thô.

Câu của học sinh dùng `innerJoin` và `status = active`: không có dòng trong `class_students` thì lớp không xuất hiện, và lớp tạm dừng hoặc đã kết thúc không hiện. `getMany()` vì không cần đếm.

`findById` kèm `relations: { teacher: true }` để service so `teacher.id`. `isMember` dùng `exist`, không kéo cả danh sách học sinh chỉ để biết một người có trong lớp hay không.

**Kết quả mong đợi:** file repository. Chưa có module thì chưa gọi được. Bước 3 mới gắn vào HTTP. Bạn có thể để `npm run build` trong `api/` để TypeScript bắt import sai đuôi `.js`.

**Ý nghĩa:** một câu SQL cho cả thẻ lẫn số học sinh. N+1 không có chỗ để lọt vào controller vì controller không có QueryBuilder.

```bash
git add api/src/modules/classes/class.repository.ts
git commit -m "bai-05 buoc-2: repository lop hoc va dem hoc sinh"
```

---

**Tiếp theo:** service, controller, và trang danh sách nằm ở [bai-05-quan-ly-lop-hoc01.md](./bai-05-quan-ly-lop-hoc01.md).
