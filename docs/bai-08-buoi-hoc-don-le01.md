# Bài 08 – Buổi học đơn lẻ (tiếp)

> Phần này nối [Bài 08 – phần 1](./bai-08-buoi-hoc-don-le.md). Entity, migration, DTO và repository đã có. Phần này gắn luật, HTTP, job và form.

---

## Phần 2 – Thực hành (tiếp)

### Bước 5: Service — luật giờ và quyền chủ lớp

**Mục đích:** Chỉ gia sư chủ lớp ghi được buổi. Giờ kết thúc phải sau giờ bắt đầu, buổi không dài quá 6 giờ, và không đè buổi khác của cùng lớp.

Tạo `api/src/modules/sessions/sessions.service.ts`:

```typescript
import {
  BadRequestException,
  ConflictException,
  ForbiddenException,
  Injectable,
  NotFoundException,
} from '@nestjs/common';
import type { AuthUser } from '../auth/auth-user.js';
import { ClassRepository } from '../classes/class.repository.js';
import { CreateSessionDto } from './dto/create-session.dto.js';
import { ScheduleQueryDto } from './dto/schedule-query.dto.js';
import { UpdateSessionDto } from './dto/update-session.dto.js';
import { SessionRepository } from './session.repository.js';

const MAX_MS = 6 * 60 * 60 * 1000;

@Injectable()
export class SessionsService {
  constructor(
    private readonly sessions: SessionRepository,
    private readonly classRepo: ClassRepository,
  ) {}

  async create(dto: CreateSessionDto, user: AuthUser) {
    const startsAt = new Date(dto.startsAt);
    const endsAt = new Date(dto.endsAt);
    this.assertRange(startsAt, endsAt);
    await this.assertTutorOwns(dto.classId, user);
    await this.assertNoOverlap(dto.classId, startsAt, endsAt);
    return this.sessions.save({
      classId: dto.classId,
      startsAt,
      endsAt,
      topic: dto.topic?.trim() || null,
      status: 'upcoming',
      note: null,
      ruleId: null,
    });
  }

  async update(id: number, dto: UpdateSessionDto, user: AuthUser) {
    const row = await this.mustGet(id);
    await this.assertTutorOwns(row.classId, user);
    const startsAt = dto.startsAt ? new Date(dto.startsAt) : row.startsAt;
    const endsAt = dto.endsAt ? new Date(dto.endsAt) : row.endsAt;
    this.assertRange(startsAt, endsAt);
    await this.assertNoOverlap(row.classId, startsAt, endsAt, row.id);
    row.startsAt = startsAt;
    row.endsAt = endsAt;
    if (dto.topic !== undefined) row.topic = dto.topic.trim() || null;
    if (dto.note !== undefined) row.note = dto.note.trim() || null;
    return this.sessions.save(row);
  }

  async remove(id: number, user: AuthUser) {
    const row = await this.mustGet(id);
    await this.assertTutorOwns(row.classId, user);
    if (row.ruleId !== null) {
      throw new BadRequestException('Buổi thuộc chuỗi lặp. Hãy nghỉ buổi, đừng xóa.');
    }
    await this.sessions.remove(row);
  }

  async schedule(query: ScheduleQueryDto, user: AuthUser) {
    const from = new Date(query.from);
    const to = new Date(query.to);
    if (Number.isNaN(from.getTime()) || Number.isNaN(to.getTime()) || to <= from) {
      throw new BadRequestException('Khung thời gian không hợp lệ');
    }
    if (to.getTime() - from.getTime() > 100 * 24 * 60 * 60 * 1000) {
      throw new BadRequestException('Khung xem tối đa 100 ngày');
    }
    if (query.classId !== undefined) {
      await this.assertCanSeeClass(query.classId, user);
    }
    return this.sessions.findSchedule({
      userId: user.id,
      role: user.role,
      from,
      to,
      classId: query.classId,
    });
  }

  private assertRange(startsAt: Date, endsAt: Date) {
    if (Number.isNaN(startsAt.getTime()) || Number.isNaN(endsAt.getTime())) {
      throw new BadRequestException('Giờ không đọc được');
    }
    if (endsAt <= startsAt) {
      throw new BadRequestException('Giờ kết thúc phải sau giờ bắt đầu');
    }
    if (endsAt.getTime() - startsAt.getTime() > MAX_MS) {
      throw new BadRequestException('Buổi học tối đa 6 giờ');
    }
  }

  private async assertNoOverlap(classId: number, startsAt: Date, endsAt: Date, exceptId?: number) {
    const other = await this.sessions.findOverlap(classId, startsAt, endsAt, exceptId);
    if (other) {
      throw new ConflictException('Lớp đã có buổi chồng giờ');
    }
  }

  private async assertTutorOwns(classId: number, user: AuthUser) {
    if (user.role !== 'tutor') {
      throw new ForbiddenException('Chỉ gia sư chủ lớp tạo hoặc sửa buổi');
    }
    const ownerId = await this.classRepo.findOwnerId(classId);
    if (ownerId === null) throw new NotFoundException('Không thấy lớp');
    if (ownerId !== user.id) {
      throw new ForbiddenException('Bạn không phải gia sư của lớp này');
    }
  }

  private async assertCanSeeClass(classId: number, user: AuthUser) {
    if (user.role === 'tutor') {
      await this.assertTutorOwns(classId, user);
      return;
    }
    const member = await this.classRepo.studentIsMember(classId, user.id);
    if (!member) throw new ForbiddenException('Bạn không học lớp này');
  }

  private async mustGet(id: number) {
    const row = await this.sessions.findOneById(id);
    if (!row) throw new NotFoundException('Không thấy buổi học');
    return row;
  }
}
```

Giải thích từng dòng:

- `import {` — các exception Nest. Filter bài 04 đã map chúng sang `{ error: { message, code } }`.
- `BadRequestException,` — 400, dữ liệu sai luật giờ.
- `ConflictException,` — 409, dữ liệu hợp lệ nhưng đụng buổi đã có. Không dùng 400 cho trường hợp này: body không "sai kiểu", nó xung đột trạng thái.
- `ForbiddenException,` — 403, đã đăng nhập nhưng không phải chủ lớp hoặc không phải thành viên.
- `Injectable,` — service là provider.
- `NotFoundException,` — 404 khi id không có.
- `} from '@nestjs/common';` — đóng import Nest.
- `import { ClassRepository } from '../classes/class.repository.js';` — repository lớp bài 05. Service buổi không mở QueryBuilder sang bảng lớp.
- `import type { AuthUser } from '../auth/auth-user.js';` — người đang đăng nhập: `{ id, role }`, cùng kiểu `@CurrentUser()` từ bài 04. Nếu file bạn đặt tên khác, import đúng file đó. `import type` vì chỉ dùng làm kiểu.
- `import { CreateSessionDto } from './dto/create-session.dto.js';` — body tạo.
- `import { ScheduleQueryDto } from './dto/schedule-query.dto.js';` — query xem lịch.
- `import { UpdateSessionDto } from './dto/update-session.dto.js';` — body sửa.
- `import { SessionRepository } from './session.repository.js';` — nơi chứa SQL của buổi.
- `const MAX_MS = 6 * 60 * 60 * 1000;` — sáu giờ tính bằng mili-giây. Hằng số có tên, không để `21600000` trần trong nhánh if.
- `@Injectable()` — Nest quản lý class.
- `export class SessionsService {` — luật buổi.
- `constructor(` — hai repository.
- `private readonly sessions: SessionRepository,` — SQL buổi.
- `private readonly classRepo: ClassRepository,` — hỏi chủ lớp và tư cách thành viên. `ClassesModule` phải export `ClassRepository`, `SessionsModule` import `ClassesModule`.
- `) {}` — hết constructor.
- `async create(dto: CreateSessionDto, user: AuthUser) {` — tạo buổi. `user` đến từ controller, không từ body.
- `const startsAt = new Date(dto.startsAt);` — parse ISO đã qua `@IsISO8601`.
- `const endsAt = new Date(dto.endsAt);` — cùng cách.
- `this.assertRange(startsAt, endsAt);` — thứ tự và trần 6 giờ, trước khi đụng database.
- `await this.assertTutorOwns(dto.classId, user);` — role tutor chưa đủ. Phải là gia sư của lớp này.
- `await this.assertNoOverlap(dto.classId, startsAt, endsAt);` — chưa có `exceptId` vì buổi chưa có id.
- `return this.sessions.save({` — ghi dòng mới.
- `classId: dto.classId,` — lớp đã kiểm tra.
- `startsAt,` — `Date` UTC.
- `endsAt,` — `Date` UTC.
- `topic: dto.topic?.trim() || null,` — chuỗi toàn dấu cách thành `null`, khỏi lưu chủ đề rỗng.
- `status: 'upcoming',` — job sẽ đổi sau, người tạo không chọn `live`.
- `note: null,` — tạo mới chưa có lý do nghỉ.
- `ruleId: null,` — buổi tay. Bài 09 mới điền số.
- `});` — đóng object và `save`.
- `}` — đóng `create`.
- `async update(id: number, dto: UpdateSessionDto, user: AuthUser) {` — sửa chủ đề hoặc giờ.
- `const row = await this.mustGet(id);` — 404 nếu không có.
- `await this.assertTutorOwns(row.classId, user);` — chủ lớp của buổi, không phải chủ lớp gửi trong body.
- `const startsAt = dto.startsAt ? new Date(dto.startsAt) : row.startsAt;` — thiếu field thì giữ giờ cũ.
- `const endsAt = dto.endsAt ? new Date(dto.endsAt) : row.endsAt;` — cùng cách, để sửa mỗi chủ đề không bắt gửi lại giờ.
- `this.assertRange(startsAt, endsAt);` — cặp giờ sau khi ghép vẫn phải hợp lệ.
- `await this.assertNoOverlap(row.classId, startsAt, endsAt, row.id);` — loại chính buổi này khỏi phép kiểm.
- `row.startsAt = startsAt;` — gán giờ mới.
- `row.endsAt = endsAt;` — gán giờ kết thúc.
- `if (dto.topic !== undefined) row.topic = dto.topic.trim() || null;` — chỉ đổi chủ đề khi client gửi field. Không gửi thì giữ nguyên, kể cả chủ đề cũ.
- `if (dto.note !== undefined) row.note = dto.note.trim() || null;` — cùng luật cho ghi chú.
- `return this.sessions.save(row);` — update vì `row` đã có id.
- `}` — đóng `update`.
- `async remove(id: number, user: AuthUser) {` — xóa buổi tay.
- `const row = await this.mustGet(id);` — tải trước khi xóa.
- `await this.assertTutorOwns(row.classId, user);` — học sinh không xóa.
- `if (row.ruleId !== null) {` — buổi sinh từ chuỗi. Xóa mất dấu "slot này đã có", bài 09 sinh lại sẽ đẻ buổi trùng. Nghỉ buổi giữ dòng.
- `throw new BadRequestException('Buổi thuộc chuỗi lặp. Hãy nghỉ buổi, đừng xóa.');` — câu tiếng Việt, filter đưa vào `error.message`.
- `}` — đóng if.
- `await this.sessions.remove(row);` — xóa.
- `}` — đóng `remove`.
- `async schedule(query: ScheduleQueryDto, user: AuthUser) {` — một URL cho cả hai vai. Service nhìn `user.role`. Hàm này không gọi `assertRange`: trần 6 giờ là của một buổi, khung xem một tháng dài hơn thế.
- `const from = new Date(query.from);` — parse đầu khung.
- `const to = new Date(query.to);` — parse cuối khung.
- `if (Number.isNaN(from.getTime()) || Number.isNaN(to.getTime()) || to <= from) {` — ISO lạ hoặc khoảng ngược. `@IsISO8601` chặn chuỗi rác; nhánh này chặn `to` đứng trước `from`.
- `throw new BadRequestException('Khung thời gian không hợp lệ');` — 400.
- `}` — đóng if.
- `if (to.getTime() - from.getTime() > 100 * 24 * 60 * 60 * 1000) {` — trần khoảng 100 ngày. Lịch tháng vẫn nằm trong trần. Kéo nhiều năm một lần chỉ vì client không cắt khung.
- `throw new BadRequestException('Khung xem tối đa 100 ngày');` — 400.
- `}` — đóng if trần.
- `if (query.classId !== undefined) {` — có lọc một lớp thì kiểm tra quyền trước query.
- `await this.assertCanSeeClass(query.classId, user);` — tutor phải là chủ lớp, student phải có dòng `class_students`.
- `}` — đóng if.
- `return this.sessions.findSchedule({` — SQL nằm ở repository.
- `userId: user.id,` — từ JWT.
- `role: user.role,` — chọn nhánh tutor hoặc student.
- `from,` — đầu khung.
- `to,` — cuối khung.
- `classId: query.classId,` — có thể undefined.
- `});` — đóng lời gọi.
- `}` — đóng method.
- `private assertRange(startsAt: Date, endsAt: Date) {` — chỉ dùng khi tạo hoặc sửa một buổi, không dùng cho khung xem tháng.
- `if (Number.isNaN(startsAt.getTime()) || Number.isNaN(endsAt.getTime())) {` — `new Date('không phải ngày')` không ném lỗi, nó tạo Invalid Date. Phải hỏi `getTime`.
- `throw new BadRequestException('Giờ không đọc được');` — 400.
- `}` — đóng if.
- `if (endsAt <= startsAt) {` — kết thúc không được đứng trước hoặc trùng bắt đầu. Buổi dài 0 phút không có trên lịch.
- `throw new BadRequestException('Giờ kết thúc phải sau giờ bắt đầu');` — câu học viên và gia sư đọc được.
- `}` — đóng if.
- `if (endsAt.getTime() - startsAt.getTime() > MAX_MS) {` — hiệu mili-giây. So sánh object `Date` bằng trừ sẽ ra số, nhưng `getTime` nói rõ đơn vị.
- `throw new BadRequestException('Buổi học tối đa 6 giờ');` — trần sản phẩm, tránh buổi "cả tuần" do chọn nhầm ngày.
- `}` — đóng if.
- `}` — đóng `assertRange`.
- `private async assertNoOverlap(classId: number, startsAt: Date, endsAt: Date, exceptId?: number) {` — bọc repository thành lỗi HTTP.
- `const other = await this.sessions.findOverlap(classId, startsAt, endsAt, exceptId);` — `null` nghĩa là khoảng trống.
- `if (other) {` — có buổi đè.
- `throw new ConflictException('Lớp đã có buổi chồng giờ');` — 409, `error.code` là `CONFLICT`.
- `}` — đóng if.
- `}` — đóng method.
- `private async assertTutorOwns(classId: number, user: AuthUser) {` — luật "gia sư của lớp này".
- `if (user.role !== 'tutor') {` — học sinh không ghi buổi. Guard `@Roles('tutor')` trên route ghi cũng chặn, lớp này là lưới thứ hai nếu một route quên decorator.
- `throw new ForbiddenException('Chỉ gia sư chủ lớp tạo hoặc sửa buổi');` — 403.
- `}` — đóng if role.
- `const ownerId = await this.classRepo.findOwnerId(classId);` — id gia sư chủ lớp, hoặc `null` nếu không có lớp. Method này thêm ở `class.repository.ts` ngay bên dưới.
- `if (ownerId === null) throw new NotFoundException('Không thấy lớp');` — id lớp bịa.
- `if (ownerId !== user.id) {` — gia sư khác. Role vẫn là tutor, guard không biết việc này.
- `throw new ForbiddenException('Bạn không phải gia sư của lớp này');` — 403.
- `}` — đóng if chủ lớp.
- `}` — đóng method.
- `private async assertCanSeeClass(classId: number, user: AuthUser) {` — dùng khi xem lịch một lớp.
- `if (user.role === 'tutor') {` — nhánh gia sư.
- `await this.assertTutorOwns(classId, user);` — cùng luật chủ lớp.
- `return;` — xong, không rơi xuống nhánh học sinh.
- `}` — đóng if.
- `const member = await this.classRepo.studentIsMember(classId, user.id);` — học sinh phải có dòng trong `class_students`.
- `if (!member) throw new ForbiddenException('Bạn không học lớp này');` — biết id lớp của người khác không đủ để xem lịch.
- `}` — đóng method.

Hai method thêm vào `class.repository.ts` (bài 05), vì QueryBuilder không được nằm trong service:

```typescript
findOwnerId(classId: number) {
  return this.repo.findOne({ where: { id: classId } }).then((row) => row?.teacherId ?? null);
}

studentIsMember(classId: number, studentId: number) {
  return this.repo.manager
    .createQueryBuilder()
    .select('1')
    .from('class_students', 'cs')
    .where('cs.class_id = :classId AND cs.student_id = :studentId', { classId, studentId })
    .getRawOne();
}
```

Giải thích từng dòng:

- `findOwnerId(classId: number) {` — trả `teacherId` hoặc `null`. Nếu entity lớp chưa có property `teacherId` cạnh relation `teacher`, thêm `@Column({ name: 'teacher_id' }) teacherId: number` — bài 05 đã lọc `c.teacherId` trong QueryBuilder.
- `return this.repo.findOne({ where: { id: classId } }).then((row) => row?.teacherId ?? null);` — một dòng theo khóa chính. `??` đổi `undefined` thành `null` cho service dễ so.
- `studentIsMember(classId: number, studentId: number) {` — có dòng thành viên hay không. Bài 11 và 12 dùng lại.
- `return this.repo.manager` — manager biết mọi bảng đã nạp, nên đọc được `class_students` từ repository lớp.
- `.createQueryBuilder()` — không gắn entity gốc, vì mình chỉ cần biết dòng có tồn tại.
- `.select('1')` — hằng, không kéo cột thừa.
- `.from('class_students', 'cs')` — tên bảng nối bài 05.
- `.where('cs.class_id = :classId AND cs.student_id = :studentId', { classId, studentId })` — đúng cặp. Tham số, không nối chuỗi id.
- `.getRawOne();` — một dòng thô hoặc `undefined`.
- `}` — đóng method.

- `private async mustGet(id: number) {` — tải hoặc 404.
- `const row = await this.sessions.findOneById(id);` — kèm quan hệ lớp.
- `if (!row) throw new NotFoundException('Không thấy buổi học');` — id không có.
- `return row;` — entity để sửa hoặc xóa.
- `}` — đóng method.
- `}` — đóng service.

Đăng ký `SessionsService` trong `providers`. `SessionsModule` import `ClassesModule`. `ClassesModule` export `ClassRepository`.

**Kết quả mong đợi:** Chưa có route. Đọc lại: buổi 6 giờ 1 phút thì 400; hai buổi cùng lớp giao nhau thì 409; gia sư lớp khác thì 403.

**Ý nghĩa:** Guard trả lời "có phải gia sư không". Service trả lời "có phải gia sư của lớp này không" và "giờ này còn trống không". Khung xem tháng không đi qua trần 6 giờ của một buổi.

```bash
git add api/src/modules/sessions/sessions.service.ts api/src/modules/sessions/sessions.module.ts api/src/modules/classes/class.repository.ts api/src/modules/classes/classes.module.ts
git commit -m "bai-08 buoc-5: service gio va chu lop"
```

### Bước 6: Controller

**Mục đích:** Gắn URL. Controller không thêm luật mới.

Tạo `api/src/modules/sessions/sessions.controller.ts`:

```typescript
import { Body, Controller, Delete, Get, Param, ParseIntPipe, Patch, Post, Query } from '@nestjs/common';
import { Roles } from '../../common/decorators/roles.decorator.js';
import { CurrentUser } from '../../common/decorators/current-user.decorator.js';
import type { AuthUser } from '../auth/auth-user.js';
import { CreateSessionDto } from './dto/create-session.dto.js';
import { ScheduleQueryDto } from './dto/schedule-query.dto.js';
import { UpdateSessionDto } from './dto/update-session.dto.js';
import { SessionsService } from './sessions.service.js';

@Controller('sessions')
export class SessionsController {
  constructor(private readonly sessions: SessionsService) {}

  @Post()
  @Roles('tutor')
  create(@Body() dto: CreateSessionDto, @CurrentUser() user: AuthUser) {
    return this.sessions.create(dto, user);
  }

  @Get()
  schedule(@Query() query: ScheduleQueryDto, @CurrentUser() user: AuthUser) {
    return this.sessions.schedule(query, user);
  }

  @Patch(':id')
  @Roles('tutor')
  update(
    @Param('id', ParseIntPipe) id: number,
    @Body() dto: UpdateSessionDto,
    @CurrentUser() user: AuthUser,
  ) {
    return this.sessions.update(id, dto, user);
  }

  @Delete(':id')
  @Roles('tutor')
  remove(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
    return this.sessions.remove(id, user);
  }
}
```

Giải thích từng dòng:

- `import { Body, Controller, Delete, Get, Param, ParseIntPipe, Patch, Post, Query } from '@nestjs/common';` — decorator HTTP. Prefix toàn cục `api` đã có trong `main.ts`, nên route dưới đây là `/api/sessions`.
- `import { Roles } from '../../common/decorators/roles.decorator.js';` — decorator bài 04. Sửa đường dẫn nếu file bạn nằm chỗ khác.
- `import { CurrentUser } from '../../common/decorators/current-user.decorator.js';` — lấy user từ request, không tin body.
- `import type { AuthUser } from '../auth/auth-user.js';` — kiểu tham số.
- `import { CreateSessionDto } from './dto/create-session.dto.js';` — body tạo.
- `import { ScheduleQueryDto } from './dto/schedule-query.dto.js';` — query.
- `import { UpdateSessionDto } from './dto/update-session.dto.js';` — body sửa.
- `import { SessionsService } from './sessions.service.js';` — luật.
- `@Controller('sessions')` — cụm URL `sessions`.
- `export class SessionsController {` — không chứa SQL.
- `constructor(private readonly sessions: SessionsService) {}` — inject service.
- `@Post()` — `POST /api/sessions`.
- `@Roles('tutor')` — học sinh gọi thì 403 từ guard, trước service.
- `create(@Body() dto: CreateSessionDto, @CurrentUser() user: AuthUser) {` — pipe đã kiểm DTO. `user` từ JWT trong cookie.
- `return this.sessions.create(dto, user);` — interceptor bọc thành `{ data: buổi }`.
- `}` — đóng handler.
- `@Get()` — `GET /api/sessions?from&to`.
- `schedule(@Query() query: ScheduleQueryDto, @CurrentUser() user: AuthUser) {` — không `@Roles`, cả hai vai đều xem lịch của mình. Service lọc.
- `return this.sessions.schedule(query, user);` — `{ data: Session[] }`.
- `}` — đóng handler.
- `@Patch(':id')` — sửa một buổi. `:id` là đoạn path.
- `@Roles('tutor')` — học sinh không sửa.
- `update(` — chữ ký dài, tách dòng cho dễ đọc.
- `@Param('id', ParseIntPipe) id: number,` — `"12"` thành `12`. `abc` thì 400, không đưa chuỗi vào SQL.
- `@Body() dto: UpdateSessionDto,` — field gửi lên.
- `@CurrentUser() user: AuthUser,` — người sửa.
- `) {` — mở thân.
- `return this.sessions.update(id, dto, user);` — 200 và buổi đã sửa.
- `}` — đóng handler.
- `@Delete(':id')` — xóa.
- `@Roles('tutor')` — chỉ gia sư, rồi service còn kiểm chủ lớp.
- `remove(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {` — id và người gọi.
- `return this.sessions.remove(id, user);` — service trả `undefined`, interceptor thành `{ data: null }`.
- `}` — đóng handler.
- `}` — đóng controller.

Thêm `SessionsController` vào `controllers` của `SessionsModule`.

**Kết quả mong đợi:** API đang chạy (`npm run start:dev` trong `api`). Cookie gia sư chủ lớp:

`POST /api/sessions` body `{"classId":1,"startsAt":"2026-11-24T12:00:00.000Z","endsAt":"2026-11-24T13:30:00.000Z","topic":"Hàm số"}` → 201, `{ data: { status: "upcoming", startsAt: "2026-11-24T12:00:00.000Z", ... } }`. 19:00 giờ Việt Nam là 12:00 UTC.

Gửi `endsAt` trước `startsAt` → 400, `error.code` là `BAD_REQUEST`. Tạo buổi thứ hai 12:30–13:00 cùng lớp → 409, `CONFLICT`. Cookie học sinh trên `POST` → 403. `GET /api/sessions?from=2026-11-24T00:00:00.000Z&to=2026-11-25T00:00:00.000Z` của gia sư thấy buổi; học sinh chưa vào lớp thì mảng rỗng.

**Ý nghĩa:** URL mỏng. Quyền và giờ đã nằm ở service, nên controller chỉ việc chuyển tham số.

```bash
git add api/src/modules/sessions/sessions.controller.ts api/src/modules/sessions/sessions.module.ts
git commit -m "bai-08 buoc-6: controller sessions"
```

### Bước 7: Job trạng thái trên BullMQ

**Mục đích:** Buổi tới giờ thì `live`, hết giờ thì `done`, không cần gia sư bấm.

Redis đã chạy từ bài 02. Thêm vào `api/.env` và `api/.env.example`:

```bash
REDIS_URL=redis://localhost:6379
```

Giải thích từng tham số:

- `REDIS_URL` — một chuỗi cho BullMQ. Không rải host và port ở nhiều file.
- `redis://localhost:6379` — Redis Docker bài 02, không mật khẩu, chỉ máy dev.

```bash
cd api && npm i @nestjs/bullmq bullmq
```

Giải thích từng tham số:

- `cd` — đổi thư mục.
- `api` — dependency nằm ở backend.
- `&&` — chỉ cài khi đã vào đúng thư mục.
- `npm` — trình quản lý gói.
- `i` — ghi vào `package.json`.
- `@nestjs/bullmq` — `BullModule`, `@Processor`, `@InjectQueue` cho Nest.
- `bullmq` — thư viện hàng đợi. Bài 15 thêm `resend`, không cài lại BullMQ.

Trong `AppModule`, thêm `BullModule.forRootAsync` vào `imports`:

```typescript
BullModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService) => ({
    connection: { url: config.getOrThrow<string>('REDIS_URL') },
  }),
}),
```

Giải thích từng dòng:

- `BullModule.forRootAsync({` — kết nối Redis một lần cho cả app. Các module sau chỉ `registerQueue`.
- `inject: [ConfigService],` — factory nhận config, không đọc `process.env` rải rác.
- `useFactory: (config: ConfigService) => ({` — trả options BullMQ.
- `connection: { url: config.getOrThrow<string>('REDIS_URL') },` — thiếu biến thì process dừng lúc boot, không chờ tới job đầu tiên mới vỡ.
- `}),` — đóng object options và lời gọi.
- `}),` — đóng `forRootAsync`.

`SessionsModule` thêm:

```typescript
imports: [
  TypeOrmModule.forFeature([SessionEntity]),
  ClassesModule,
  BullModule.registerQueue({ name: 'session-status' }),
],
```

Giải thích từng dòng:

- `TypeOrmModule.forFeature([SessionEntity]),` — repository buổi trong module này. Chủ lớp đi qua `ClassesModule`, không đăng ký `ClassEntity` lần thứ hai.
- `ClassesModule,` — để inject `ClassRepository` đã export ở bước 5.
- `BullModule.registerQueue({ name: 'session-status' }),` — hàng tên `session-status`. Processor và scheduler phải dùng đúng chuỗi này.

Tạo `api/src/modules/sessions/session-status.processor.ts`:

```typescript
import { Processor, WorkerHost } from '@nestjs/bullmq';
import { Job } from 'bullmq';
import { SessionRepository } from './session.repository.js';

@Processor('session-status')
export class SessionStatusProcessor extends WorkerHost {
  constructor(private readonly sessions: SessionRepository) {
    super();
  }

  async process(_job: Job) {
    const now = new Date();
    await this.sessions.markLive(now);
    await this.sessions.markDone(now);
  }
}
```

Giải thích từng dòng:

- `import { Processor, WorkerHost } from '@nestjs/bullmq';` — `@Processor` gắn class vào một hàng. `WorkerHost` là lớp Nest 11 bắt buộc cho worker BullMQ: mình viết `process`.
- `import { Job } from 'bullmq';` — kiểu job. Tick này không cần `data`.
- `import { SessionRepository } from './session.repository.js';` — hai câu update đã viết ở bước 4.
- `@Processor('session-status')` — nghe đúng hàng đã `registerQueue`. Sai tên thì job nằm trong Redis, không ai chạy, trạng thái đứng im.
- `export class SessionStatusProcessor extends WorkerHost {` — worker. Phải `extends WorkerHost` thì Nest mới đăng ký hàm xử lý.
- `constructor(private readonly sessions: SessionRepository) {` — inject repository. Worker là provider, nên constructor dùng được DI.
- `super();` — `WorkerHost` cần gọi cha.
- `}` — đóng constructor.
- `async process(_job: Job) {` — BullMQ gọi mỗi lần có job. Dấu `_` nói rõ không đọc nội dung job: mọi tick làm cùng một việc.
- `const now = new Date();` — giờ server, UTC bên trong. Không lấy giờ từ payload client.
- `await this.sessions.markLive(now);` — `upcoming` đã tới giờ thành `live` trước.
- `await this.sessions.markDone(now);` — sau đó `live` đã qua giờ thành `done`. Cùng một tick, buổi đã kết thúc từ lâu vẫn đi `upcoming` → `live` rồi `live` → `done` nếu `endsAt` cũng đã qua, vì `markDone` chạy sau khi `markLive` đã cập nhật.
- `}` — đóng `process`.
- `}` — đóng class.

Tạo `api/src/modules/sessions/session-status.scheduler.ts`:

```typescript
import { InjectQueue } from '@nestjs/bullmq';
import { Injectable, OnModuleInit } from '@nestjs/common';
import { Queue } from 'bullmq';

@Injectable()
export class SessionStatusScheduler implements OnModuleInit {
  constructor(@InjectQueue('session-status') private readonly queue: Queue) {}

  async onModuleInit() {
    await this.queue.upsertJobScheduler(
      'session-status-every-minute',
      { every: 60_000 },
      { name: 'tick' },
    );
  }
}
```

Giải thích từng dòng:

- `import { InjectQueue } from '@nestjs/bullmq';` — lấy đúng hàng đã đăng ký.
- `import { Injectable, OnModuleInit } from '@nestjs/common';` — `onModuleInit` chạy một lần lúc module lên.
- `import { Queue } from 'bullmq';` — kiểu hàng.
- `@Injectable()` — provider.
- `export class SessionStatusScheduler implements OnModuleInit {` — chỗ đăng lịch, tách khỏi processor để file xử lý không tự xếp việc cho chính nó.
- `constructor(@InjectQueue('session-status') private readonly queue: Queue) {}` — hàng `session-status`.
- `async onModuleInit() {` — mỗi lần API khởi động thì đảm bảo scheduler còn đó.
- `await this.queue.upsertJobScheduler(` — tạo hoặc cập nhật lịch. `upsert` không nhân đôi khi bạn restart server. API `queue.add(..., { repeat })` là dạng cũ, BullMQ 5 bỏ dần.
- `'session-status-every-minute',` — id ổn định của scheduler. Đổi id là tạo lịch thứ hai.
- `{ every: 60_000 },` — mỗi 60 giây. `every` tính bằng mili-giây. Không dùng cùng lúc với `pattern` cron.
- `{ name: 'tick' },` — tên job sinh ra. Processor không phân nhánh theo tên vì chỉ có một việc.
- `);` — hết lời gọi.
- `}` — đóng hook.
- `}` — đóng class.

Thêm `SessionStatusProcessor` và `SessionStatusScheduler` vào `providers`.

**Kết quả mong đợi:** Restart API, không có lỗi thiếu `REDIS_URL`. Tạo buổi có `startsAt` trong quá khứ một phút và `endsAt` trong tương lai. Sau tối đa một phút, `GET` thấy `status` là `live`. Đưa `endsAt` về quá khứ (PATCH) rồi đợi tick: `done`. Buổi `rested` không bị job đụng.

**Ý nghĩa:** Trạng thái trong bảng là nguồn chung. Tính "đang live" mỗi lần đọc thì báo cáo và banner dễ lệch đồng hồ. Scheduler trong Redis sống qua lần restart và không chạy hai bản khi bạn lỡ bật hai terminal.

```bash
git add api/package.json api/package-lock.json api/.env.example api/src/app.module.ts api/src/modules/sessions
git commit -m "bai-08 buoc-7: job trang thai buoi"
```

Không commit `api/.env`.

### Bước 8: Form tạo buổi trong tab Lịch

**Mục đích:** Gia sư tạo buổi từ trang lớp, gửi ISO có múi giờ, thấy buổi vừa tạo trong danh sách đơn giản. Lịch tuần/tháng là bài 10.

Tạo `web/src/components/sessions/create-session-dialog.tsx` (`'use client'`):

```tsx
'use client';

import { useState } from 'react';
import { useMutation, useQueryClient } from '@tanstack/react-query';

export function CreateSessionDialog({ classId }: { classId: number }) {
  const [open, setOpen] = useState(false);
  const [starts, setStarts] = useState('');
  const [ends, setEnds] = useState('');
  const [topic, setTopic] = useState('');
  const [message, setMessage] = useState<string | null>(null);
  const queryClient = useQueryClient();

  const create = useMutation({
    mutationFn: async () => {
      const res = await fetch('/api/sessions', {
        method: 'POST',
        credentials: 'include',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          classId,
          startsAt: new Date(starts).toISOString(),
          endsAt: new Date(ends).toISOString(),
          topic: topic.trim() || undefined,
        }),
      });
      const body = await res.json();
      if (!res.ok) throw new Error(body.error?.message ?? 'Không tạo được buổi');
      return body.data;
    },
    onSuccess: async () => {
      setOpen(false);
      setMessage(null);
      await queryClient.invalidateQueries({ queryKey: ['sessions'] });
    },
    onError: (error: Error) => setMessage(error.message),
  });

  if (!open) {
    return <button onClick={() => setOpen(true)}>Tạo buổi</button>;
  }

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        create.mutate();
      }}
    >
      <input type="datetime-local" value={starts} onChange={(e) => setStarts(e.target.value)} required />
      <input type="datetime-local" value={ends} onChange={(e) => setEnds(e.target.value)} required />
      <input value={topic} onChange={(e) => setTopic(e.target.value)} maxLength={200} placeholder="Chủ đề" />
      {message ? <p>{message}</p> : null}
      <button type="submit" disabled={create.isPending}>Lưu</button>
      <button type="button" onClick={() => setOpen(false)}>Đóng</button>
    </form>
  );
}
```

Giải thích từng dòng:

- `'use client';` — form có state và sự kiện. Server Component không gắn `onChange`.
- `import { useState } from 'react';` — giữ giá trị ô nhập.
- `import { useMutation, useQueryClient } from '@tanstack/react-query';` — gửi POST và bảo các query lịch tải lại. Provider query đã có từ bài 05.
- `export function CreateSessionDialog({ classId }: { classId: number }) {` — nhận id lớp từ trang chi tiết, không để người dùng gõ id.
- `const [open, setOpen] = useState(false);` — dialog đóng lúc đầu, tab Lịch không bị form chiếm chỗ.
- `const [starts, setStarts] = useState('');` — chuỗi `datetime-local`, dạng `2026-11-24T19:00`, chưa có múi giờ.
- `const [ends, setEnds] = useState('');` — giờ kết thúc cùng kiểu.
- `const [topic, setTopic] = useState('');` — chủ đề.
- `const [message, setMessage] = useState<string | null>(null);` — câu lỗi từ `error.message` của API.
- `const queryClient = useQueryClient();` — để invalidate.
- `const create = useMutation({` — một lần bấm Lưu là một mutation.
- `mutationFn: async () => {` — hàm gọi API.
- `const res = await fetch('/api/sessions', {` — cùng origin. Next rewrite sang Nest, cookie đi theo.
- `method: 'POST',` — tạo.
- `credentials: 'include',` — gửi cookie httpOnly. Thiếu dòng này, request không kèm phiên và bị 401.
- `headers: { 'Content-Type': 'application/json' },` — để pipe đọc body.
- `body: JSON.stringify({` — object thành chữ.
- `classId,` — lớp của trang đang đứng.
- `startsAt: new Date(starts).toISOString(),` — `datetime-local` được hiểu theo múi giờ máy, rồi đổi sang UTC. Máy đặt giờ Việt Nam: 19:00 thành `12:00:00.000Z`. Không cộng 7 bằng tay.
- `endsAt: new Date(ends).toISOString(),` — cùng cách.
- `topic: topic.trim() || undefined,` — rỗng thì bỏ field, khớp `@IsOptional`.
- `}),` — đóng JSON.
- `});` — đóng fetch.
- `const body = await res.json();` — cả lỗi và thành công đều là JSON nhờ filter và interceptor.
- `if (!res.ok) throw new Error(body.error?.message ?? 'Không tạo được buổi');` — 400/409 hiện câu tiếng Việt của service.
- `return body.data;` — buổi trong `data`.
- `},` — đóng `mutationFn`.
- `onSuccess: async () => {` — đã lưu.
- `setOpen(false);` — đóng form.
- `setMessage(null);` — xóa lỗi cũ.
- `await queryClient.invalidateQueries({ queryKey: ['sessions'] });` — mọi danh sách đang cache với key bắt đầu bằng `sessions` tải lại. Danh sách không tự biết POST đã chạy.
- `},` — đóng success.
- `onError: (error: Error) => setMessage(error.message),` — hiện lỗi dưới form.
- `});` — đóng mutation.
- `if (!open) {` — trạng thái đóng.
- `return <button onClick={() => setOpen(true)}>Tạo buổi</button>;` — nút mở form.
- `}` — đóng if.
- `return (` — form đang mở.
- `<form` — gửi bằng sự kiện, không dùng action HTML tới một trang khác.
- `onSubmit={(event) => {` — bấm Lưu.
- `event.preventDefault();` — trình duyệt không tải lại cả trang.
- `create.mutate();` — chạy mutation.
- `}}` — đóng handler.
- `>` — hết thẻ mở.
- `<input type="datetime-local" value={starts} onChange={(e) => setStarts(e.target.value)} required />` — chọn ngày giờ bắt đầu. `required` là tiện cho người dùng; server vẫn kiểm lại.
- `<input type="datetime-local" value={ends} onChange={(e) => setEnds(e.target.value)} required />` — giờ kết thúc.
- `<input value={topic} onChange={(e) => setTopic(e.target.value)} maxLength={200} placeholder="Chủ đề" />` — chủ đề, trần khớp cột.
- `{message ? <p>{message}</p> : null}` — chỉ hiện khi có lỗi.
- `<button type="submit" disabled={create.isPending}>Lưu</button>` — khóa nút lúc request đang đi, tránh tạo hai buổi vì bấm đúp.
- `<button type="button" onClick={() => setOpen(false)}>Đóng</button>` — `type="button"` để không submit.
- `</form>` — đóng form.
- `);` — đóng return.
- `}` — đóng component.

Trong tab Lịch của `web/src/app/tutor/classes/[id]/page.tsx` (placeholder bài 05), đặt `CreateSessionDialog` và một danh sách `useQuery` gọi `GET /api/sessions` với `from` là đầu tuần hiện tại, `to` là cuối tuần, `classId` của trang. Hiện `topic`, giờ địa phương bằng `new Date(startsAt).toLocaleString('vi-VN')`, và `status`.

**Kết quả mong đợi:** Trên máy đặt múi giờ Việt Nam, tạo buổi 19:00–20:30. Danh sách hiện 19:00. Database giữ `12:00:00.000Z`. Tạo buổi đè lên buổi vừa tạo: dòng chữ "Lớp đã có buổi chồng giờ" ngay dưới form, trang không reload. Đợi qua giờ bắt đầu: refetch thấy `live`.

**Ý nghĩa:** Client đổi giờ địa phương sang UTC một lần, tại lúc gửi. Server không đoán múi giờ của máy gia sư. Danh sách tuần này chỉ để thấy dữ liệu; bài 10 mới vẽ lưới lịch.

```bash
git add web/src/components/sessions web/src/app/tutor/classes
git commit -m "bai-08 buoc-8: form tao buoi"
```

Khi cả bài chạy đúng các mục dưới, `git tag bai-08`.

## Tiêu chí hoàn thành

- [ ] Tạo, sửa, xóa buổi tay. Giờ ngược hoặc dài hơn 6 giờ → 400, câu tiếng Việt.
- [ ] Buổi chồng giờ cùng lớp → 409. Buổi `rested` không chặn khoảng đó.
- [ ] `GET /api/sessions` của gia sư chỉ có lớp mình dạy; của học sinh chỉ có lớp mình học. Buổi 18:30–20:00 hiện khi hỏi khung 19:00–19:30.
- [ ] Job đổi `upcoming` → `live` → `done`.
- [ ] Form gửi ISO. 19:00 giờ Việt Nam lưu `12:00Z`.

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-08.md`](./tra-loi/bai-08.md), rồi commit cùng bước cuối:

```bash
git add docs/tra-loi/bai-08.md
git commit -m "bai-08 buoc-9: tra loi cau hoi"
```

1. Vì sao `rule_id` có trong bảng ngay bài này dù chưa có luật lặp? Xóa một buổi có `rule_id` thì bài 09 sẽ vỡ thế nào?
2. Viết điều kiện hai khoảng chồng nhau. `BETWEEN` trên `startsAt` bỏ sót buổi nào? Lấy buổi 18:30–20:00 và khung xem 19:00–19:30 làm ví dụ số.
3. Khung xem một tháng có được đi qua hàm "tối đa 6 giờ" không? Vì sao hàm đó chỉ dành cho một buổi?
4. Nếu bỏ job và để mỗi API tự tính `live` lúc đọc, màn nào sẽ lệch nhau? Job BullMQ hơn `@Cron` trong process ở điểm nào khi bạn chạy hai bản API?
