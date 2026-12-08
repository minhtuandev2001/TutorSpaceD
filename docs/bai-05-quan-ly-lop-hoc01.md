# Bài 05 (tiếp) – Quản lý lớp học

Phần trước (lý thuyết, bước 1 và bước 2): [bai-05-quan-ly-lop-hoc.md](./bai-05-quan-ly-lop-hoc.md). Các chỗ ghi "mục 1.2", "mục 1.3" đều nằm ở file đó.

---

### Bước 3: Service

**Mục đích:** tạo lớp gắn `teacher` là người đang đăng nhập, và chặn gia sư khác khi sửa hoặc đổi trạng thái.

`api/src/modules/classes/dto/create-class.dto.ts`:

```typescript
import { IsIn, IsOptional, IsString, MaxLength, MinLength } from 'class-validator';
import { CLASS_COLORS, type ClassColor } from '../../../database/entities/class.entity.js';

export class CreateClassDto {
  @IsString()
  @MinLength(2)
  @MaxLength(120)
  name: string;

  @IsOptional()
  @IsString()
  @MaxLength(80)
  subject?: string;

  @IsOptional()
  @IsString()
  @MaxLength(40)
  grade?: string;

  @IsOptional()
  @IsString()
  @MaxLength(500)
  description?: string;

  @IsOptional()
  @IsIn(CLASS_COLORS as unknown as string[])
  color?: ClassColor;
}
```

`UpdateClassDto` cùng các field, tất cả `@IsOptional()`, vì PATCH không bắt gửi lại tên nếu chỉ đổi màu. `UpdateStatusDto` chỉ một field `status` với `@IsIn(['active', 'paused', 'ended'])`.

`api/src/modules/classes/classes.service.ts`:

```typescript
import { ForbiddenException, Injectable, NotFoundException } from '@nestjs/common';
import type { AuthUser } from '../auth/auth-user.js';
import { ClassRepository } from './class.repository.js';
import { CreateClassDto } from './dto/create-class.dto.js';
import { UpdateClassDto } from './dto/update-class.dto.js';
import type { ClassStatus } from '../../database/entities/class.entity.js';

@Injectable()
export class ClassesService {
  constructor(private readonly repo: ClassRepository) {}

  async create(dto: CreateClassDto, teacherId: number) {
    const cls = this.repo.create({
      name: dto.name,
      subject: dto.subject,
      grade: dto.grade,
      description: dto.description,
      color: dto.color ?? 'blue',
      status: 'active',
      teacher: { id: teacherId },
    });
    return this.repo.save(cls);
  }

  async list(user: AuthUser) {
    if (user.role === 'tutor') {
      const { entities, raw } = await this.repo.findTutorClasses(user.id);
      return entities.map((cls, i) => ({
        ...cls,
        studentCount: Number(raw[i]?.studentCount ?? 0),
      }));
    }
    return this.repo.findStudentClasses(user.id);
  }

  async getOne(id: number, user: AuthUser) {
    const cls = await this.requireClass(id);
    if (user.role === 'tutor' && cls.teacher.id === user.id) {
      return cls;
    }
    if (user.role === 'student' && (await this.repo.isMember(id, user.id))) {
      return cls;
    }
    throw new ForbiddenException();
  }

  async update(id: number, dto: UpdateClassDto, user: AuthUser) {
    const cls = await this.requireOwner(id, user);
    Object.assign(cls, dto);
    return this.repo.save(cls);
  }

  async setStatus(id: number, status: ClassStatus, user: AuthUser) {
    const cls = await this.requireOwner(id, user);
    cls.status = status;
    return this.repo.save(cls);
  }

  private async requireClass(id: number) {
    const cls = await this.repo.findById(id);
    if (!cls) {
      throw new NotFoundException();
    }
    return cls;
  }

  private async requireOwner(id: number, user: AuthUser) {
    const cls = await this.requireClass(id);
    if (cls.teacher.id !== user.id) {
      throw new ForbiddenException();
    }
    return cls;
  }
}
```

Giải thích:

- **`teacher: { id: teacherId }` trong `create`**
  Không nhận `teacherId` từ DTO. Id lấy từ `@CurrentUser()`, tức người mà JWT vừa tải từ database. Client gửi kèm `"teacherId": 1` thì `forbidNonWhitelisted` trả 400 vì DTO không có field đó. Gán quan hệ bằng object chỉ có `id` là cách TypeORM ghi khóa ngoại `teacher_id` mà không cần tải cả `UserEntity`.

- **`list` rẽ theo `user.role`**
  Một method, hai repository. Học sinh không đi qua nhánh `COUNT`. Gia sư không nhận danh sách lớp của học sinh. Role đến từ `AuthUser`, không đến từ query `?role=`.

- **`Number(raw[i]?.studentCount ?? 0)`**
  Postgres trả `COUNT` dạng chuỗi trong driver `pg`. `Number` đổi thành số cho JSON. `?? 0` khi alias thiếu. Thứ tự `raw` khớp thứ tự `entities` của cùng một câu `getRawAndEntities`.

- **`getOne`**
  Chủ lớp hoặc thành viên. Người còn lại 403, kể cả gia sư khác. Không 404: 404 tiết lộ "không có lớp này" khác với "có nhưng bạn không ở trong đó" thì cũng được che nếu bạn muốn, nhưng bài này dùng 404 khi id không tồn tại và 403 khi tồn tại mà không đủ quyền, để bạn phân biệt lúc debug. Đừng trả entity có `passwordHash` của teacher; nếu `relations.teacher` hydrate cả user, hãy chọn field trước khi return hoặc bỏ `select` password ở entity bằng `@Column({ select: false })` trên `passwordHash`. Làm bước này luôn: mở `user.entity.ts`, thêm `select: false` vào cột `password_hash`. Mặc định `find` sẽ không lấy hash. Khi nào cần hash để `bcrypt.compare`, repository user gọi thêm `.addSelect('user.passwordHash')`.

- **`requireOwner`**
  So `cls.teacher.id` với `user.id`. Đây là 403 của "gia sư sửa lớp người khác", không phải 403 của `RolesGuard`. Học sinh không tới được `update` nếu controller gắn `@Roles('tutor')`. Hai lớp chặn hai câu hỏi khác nhau (mục 1.3).

- **`Object.assign(cls, dto)`**
  DTO đã qua pipe, chỉ còn field được khai báo. `assign` không copy `teacherId` vì DTO không có. Đừng `assign` cả `req.body`.

**Kết quả mong đợi:** `npm run build` trong `api/` qua, sau khi DTO update và status đã có và `passwordHash` có `select: false`. Nếu login gãy vì strategy không còn thấy hash, đó là lúc `findByEmail` phải `addSelect` cột hash. Sửa `UsersRepository.findByEmail`:

```typescript
  findByEmail(email: string) {
    return this.repo
      .createQueryBuilder('user')
      .addSelect('user.passwordHash')
      .where('user.email = :email', { email })
      .getOne();
  }
```

`addSelect` đưa lại cột `select: false`. `findById` dùng cho `/me` **không** `addSelect`, nên hồ sơ không kèm hash.

**Ý nghĩa:** service là chỗ duy nhất biết "chủ lớp". Guard không được nhét id lớp vào metadata role.

```bash
git add api/src
git commit -m "bai-05 buoc-3: service lop hoc va an password hash"
```

---

### Bước 4: Controller

**Mục đích:** năm route, pipe đổi `:id` thành số, tạo lớp chỉ dành cho gia sư.

```
POST   /api/classes                 @Roles('tutor')
GET    /api/classes                 ai đã đăng nhập, service chọn tập
PATCH  /api/classes/:id             tutor chủ lớp (service)
PATCH  /api/classes/:id/status      tutor chủ lớp (service)
GET    /api/classes/:id             chủ lớp hoặc thành viên
```

`api/src/modules/classes/classes.controller.ts`:

```typescript
import { Body, Controller, Get, Param, ParseIntPipe, Patch, Post } from '@nestjs/common';
import { ClassesService } from './classes.service.js';
import { CreateClassDto } from './dto/create-class.dto.js';
import { UpdateClassDto } from './dto/update-class.dto.js';
import { UpdateStatusDto } from './dto/update-status.dto.js';
import { CurrentUser } from '../../common/decorators/current-user.decorator.js';
import { Roles } from '../../common/decorators/roles.decorator.js';
import type { AuthUser } from '../auth/auth-user.js';

@Controller('classes')
export class ClassesController {
  constructor(private readonly classes: ClassesService) {}

  @Post()
  @Roles('tutor')
  create(@Body() dto: CreateClassDto, @CurrentUser() user: AuthUser) {
    return this.classes.create(dto, user.id);
  }

  @Get()
  list(@CurrentUser() user: AuthUser) {
    return this.classes.list(user);
  }

  @Get(':id')
  getOne(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
    return this.classes.getOne(id, user);
  }

  @Patch(':id')
  @Roles('tutor')
  update(
    @Param('id', ParseIntPipe) id: number,
    @Body() dto: UpdateClassDto,
    @CurrentUser() user: AuthUser,
  ) {
    return this.classes.update(id, dto, user);
  }

  @Patch(':id/status')
  @Roles('tutor')
  setStatus(
    @Param('id', ParseIntPipe) id: number,
    @Body() dto: UpdateStatusDto,
    @CurrentUser() user: AuthUser,
  ) {
    return this.classes.setStatus(id, dto.status, user);
  }
}
```

Đặt `@Patch(':id/status')` **khai báo trước** `@Patch(':id')` nếu bản Nest của bạn khớp `:id` nuốt cả `status`. Trên Nest 11, path tĩnh nhiều đoạn thường được ưu tiên hơn một tham số; vẫn nên viết route dài hơn ở trên trong file để người đọc thấy.

- **`@Controller('classes')`**
  URL đầy đủ `/api/classes` vì prefix toàn cục. Không `@Public()`. Không cookie thì 401 từ guard bài 04, trước cả `@Roles`.

- **`@Roles('tutor')` trên `POST`**
  Học sinh 403 ở `RolesGuard`, service không chạy, không có `INSERT`. Gia sư khác không liên quan vì lớp chưa tồn tại; chủ lớp chính là `user.id` lúc tạo.

- **`ParseIntPipe`**
  `"12"` trên URL thành số `12`. `"abc"` thành 400, không thành `NaN` chui vào `where`. Pipe này có sẵn của Nest, không tự viết.

- **`@Get()` không `@Roles`**
  Cả hai role đều gọi một URL. Service phân nhánh. Gắn `@Roles('tutor')` lên GET này thì học sinh không xem được lớp của mình.

`classes.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { ClassEntity } from '../../database/entities/class.entity.js';
import { ClassStudentEntity } from '../../database/entities/class-student.entity.js';
import { ClassesController } from './classes.controller.js';
import { ClassesService } from './classes.service.js';
import { ClassRepository } from './class.repository.js';

@Module({
  imports: [TypeOrmModule.forFeature([ClassEntity, ClassStudentEntity])],
  controllers: [ClassesController],
  providers: [ClassesService, ClassRepository],
  exports: [ClassesService],
})
export class ClassesModule {}
```

Import `ClassesModule` trong `AppModule`. `forFeature` hai entity của module này, không `forFeature` cả mảng `entities` (bài 02). Mảng `entities` vẫn phải chứa hai class này cho CLI.

**Kết quả mong đợi:** cookie gia sư,

```bash
curl -s -b cookies.txt -X POST http://localhost:3001/api/classes \
  -H 'Content-Type: application/json' \
  -d '{"name":"Toan 9","subject":"Toan","grade":"9","color":"amber"}'
```

201 và body `{ "data": { "id": ..., "name": "Toan 9", ... } }`. Cookie học sinh cùng body → 403, `error.code` là `FORBIDDEN`. Gia sư khác `PATCH /api/classes/1` → 403 từ service. `GET /api/classes` của gia sư chủ lớp có lớp vừa tạo, `studentCount` là 0.

**Ý nghĩa:** HTTP đã đi qua guard, pipe, service, repository. Interceptor bọc `{ data }`. Chưa có học sinh trong lớp. Bài 06 thêm người vào `class_students`, `studentCount` tăng mà không sửa câu `COUNT`.

```bash
git add api/src
git commit -m "bai-05 buoc-4: controller crud lop hoc"
```

---

### Bước 5: Trang danh sách và ba tab

**Mục đích:** gia sư thấy thẻ lớp và tạo lớp được; học sinh thấy lưới lớp của mình; trang chi tiết có ba tab, hai tab chờ bài sau.

Trong `web/`:

```bash
npm i @tanstack/react-query
```

Bọc app bằng `QueryClientProvider` trong một client component, rồi dùng nó trong `web/src/app/layout.tsx`. Provider là client; layout gốc có thể là server và render `<Providers>{children}</Providers>`.

`web/src/app/tutor/classes/page.tsx` là client component. `useQuery` khóa `['classes']` gọi `fetch('/api/classes', { credentials: 'include' })` rồi đọc `body.data`. Mỗi phần tử vẽ một `Card`: chấm màu theo token, tên, môn, `studentCount`, `Badge` trạng thái. Nút "Tạo lớp" mở `Dialog` với `Input` tên và một `select` tám màu. Submit `POST /api/classes`, xong thì `queryClient.invalidateQueries({ queryKey: ['classes'] })`.

Map màu một object trong `web/src/lib/class-color.ts`:

```typescript
export const classColorClass: Record<string, string> = {
  blue: 'bg-blue-500',
  cyan: 'bg-cyan-500',
  teal: 'bg-teal-500',
  green: 'bg-green-500',
  amber: 'bg-amber-500',
  orange: 'bg-orange-500',
  rose: 'bg-rose-500',
  violet: 'bg-violet-500',
};
```

Không đọc mã hex từ API. Token lạ thì không có class, chấm không hiện, và đó là dấu hiệu dữ liệu cũ lệch danh sách tám màu.

`web/src/app/tutor/classes/[id]/page.tsx`: ba tab (cài `npx shadcn@latest add tabs` nếu chưa có). Tab Học sinh là bảng, có thể trống. Tab Lịch ghi một câu "Lịch ở bài 10". Tab Bài tập ghi "Bài tập ở bài 11". `GET /api/classes/:id` với `credentials: 'include'`.

`web/src/app/student/page.tsx`: cùng `useQuery` khóa `['classes']`. API trả tập khác vì cookie là học sinh. Chưa join lớp nào thì mảng rỗng, hiện câu "Bạn chưa vào lớp nào".

- **`credentials: 'include'`**
  Cookie httpOnly phải được gửi kèm. Thiếu cờ, request như không đăng nhập, guard trả 401, query coi là lỗi.

- **`invalidateQueries(['classes'])`**
  Sau POST, danh sách trên màn hình cũ đến khi refetch. Invalidate bảo TanStack Query gọi lại đúng khóa đó. Đừng tự `setState` nối thêm phần tử nếu response và query không cùng hình (response tạo lớp không có `studentCount`).

- **Hai tab placeholder**
  Điều hướng có mặt trước nội dung. Bài 10 và 11 thay phần thân tab, không thêm cấp route mới, không đổi layout chi tiết.

**Kết quả mong đợi:** gia sư tạo lớp trên UI, thẻ hiện màu và "0 học sinh". Học sinh mở `/tutor/classes` bị layout bài 04 đẩy về `/student`. Học sinh gọi POST bằng curl vẫn 403. Trang chi tiết có ba tab bấm được.

**Ý nghĩa:** UI đọc một endpoint và vẽ. Nó không quyết định ai được sửa. Số trên thẻ đến từ `GROUP BY` của repository, không phải từ một vòng lặp fetch.

```bash
git add web/src api/src
git commit -m "bai-05 buoc-5: trang danh sach lop va ba tab"
```

---

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-05.md`](./tra-loi/bai-05.md), rồi:

```bash
git add docs/tra-loi/bai-05.md
git commit -m "bai-05 buoc-6: tra loi cau hoi kiem tra"
git tag bai-05
```

1. Vì sao cần bảng `class_students`? Nếu chỉ lưu một cột danh sách id trên `classes` thì hỏng việc gì khi bài sau cần ngày vào lớp?
2. N+1 là gì trong dashboard gia sư? Câu `findTutorClasses` tránh nó bằng những mệnh đề nào? Vì sao `COUNT(*)` đếm sai lớp chưa có học sinh?
3. Học sinh `POST /api/classes` nhận 403 từ đâu? Gia sư sửa lớp của gia sư khác nhận 403 từ đâu? Hai 403 đó có cùng `error.code` không, và chúng khác nhau ở tầng nào?
4. Lớp `ended` còn trong database không? Gia sư có thấy trên dashboard không? Học sinh có thấy không? Vì sao không `DELETE` hàng?
5. `teacherId` trên `ClassEntity` có phải một cột thứ hai cạnh `teacher_id` không? `@RelationId` đang làm gì?
6. Vì sao `passwordHash` chuyển thành `select: false` ở bài này, và `findByEmail` phải đổi thế nào để đăng nhập vẫn so được bcrypt?

## Checklist

- [ ] Gia sư tạo, sửa, tạm dừng, kết thúc lớp
- [ ] Thẻ lớp có `studentCount` từ một câu có `GROUP BY`
- [ ] Học sinh tạo hoặc sửa lớp → 403
- [ ] Unique `(class_id, student_id)` có trong migration
- [ ] Trang chi tiết có ba tab
- [ ] Câu trả lời nằm trong `docs/tra-loi/bai-05.md`

Xong thì nhắn **"xong bài 05"**. Bài 06: mã tham gia, học sinh tự vào lớp, không insert trùng.
