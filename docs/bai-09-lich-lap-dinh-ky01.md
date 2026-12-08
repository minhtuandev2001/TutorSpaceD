# Bài 09 – Lịch lặp định kỳ (tiếp)

> Phần này nối [Bài 09 – phần 1](./bai-09-lich-lap-dinh-ky.md). Hàm `expandRule` đã xanh test. Phần này ghi buổi, nghỉ, dời, và sửa phần chuỗi còn lại.

---

## Phần 2 – Thực hành (tiếp)

### Bước 5: Repository nhận `EntityManager` của transaction

**Mục đích:** Mọi ghi trong một lần "tạo luật + sinh buổi" cùng commit hoặc cùng rollback. Repository không được `save` bằng connection riêng trong lúc service đang mở transaction.

Thêm vào `session.repository.ts`:

```typescript
import { EntityManager } from 'typeorm';

findByRule(em: EntityManager, ruleId: number) {
  return em.find(SessionEntity, { where: { ruleId } });
}

insertMany(em: EntityManager, rows: Partial<SessionEntity>[]) {
  if (!rows.length) return Promise.resolve();
  return em.insert(SessionEntity, rows);
}
```

Giải thích từng dòng:

- `import { EntityManager } from 'typeorm';` — người quản lý một transaction. `em.insert` đi chung commit với `em.save` của luật.
- `findByRule(em: EntityManager, ruleId: number) {` — các buổi đã sinh của một luật, đọc trong cùng transaction để thấy cả dòng vừa insert ở request trước chưa commit... Trong một transaction mới, nó thấy dữ liệu đã commit và dữ liệu mình vừa ghi trong transaction đó.
- `return em.find(SessionEntity, { where: { ruleId } });` — lọc theo `rule_id`. Không dùng `this.repo.find`: repo đó dùng connection khác, không thấy dòng chưa commit của `em`, và lần sinh sau trong cùng transaction sẽ tưởng slot còn trống.
- `insertMany(em: EntityManager, rows: Partial<SessionEntity>[]) {` — insert một loạt.
- `if (!rows.length) return Promise.resolve();` — `insert` mảng rỗng của TypeORM ném lỗi. Lần sinh lại khi không có slot mới phải là no-op.
- `return em.insert(SessionEntity, rows);` — một câu INSERT nhiều dòng, vẫn trong transaction.
- `}` — đóng method.

Thêm `RecurringRuleRepository` ngắn trong `api/src/modules/sessions/recurring-rule.repository.ts` với `save(em, row)` gọi `em.save(RecurringRuleEntity, row)` và `findOne(id)` trên repo thường. Đăng ký provider. Luật đọc ngoài transaction được; luật ghi lúc sinh buổi thì đi qua `em`.

**Kết quả mong đợi:** Build qua. Chưa có route.

**Ý nghĩa:** Transaction không có tác dụng nếu một nửa chữ ghi chui ra connection khác. `EntityManager` là cánh cửa duy nhất trong khối `transaction`.

```bash
git add api/src/modules/sessions/session.repository.ts api/src/modules/sessions/recurring-rule.repository.ts api/src/modules/sessions/sessions.module.ts
git commit -m "bai-09 buoc-5: repository trong transaction"
```

### Bước 6: Tạo luật và sinh buổi

**Mục đích:** Một request tạo luật và các dòng buổi tám tuần đầu. Chạy lần hai không thêm buổi.

DTO `api/src/modules/sessions/dto/create-rule.dto.ts`:

```typescript
import { Type } from 'class-transformer';
import { ArrayUnique, IsArray, IsIn, IsInt, IsOptional, IsString, Matches, Max, Min } from 'class-validator';

export class CreateRuleDto {
  @IsInt()
  @Min(1)
  classId: number;

  @IsArray()
  @ArrayUnique()
  @IsIn([0, 1, 2, 3, 4, 5, 6], { each: true })
  weekdays: number[];

  @Matches(/^\d{2}:\d{2}$/)
  startTime: string;

  @IsInt()
  @Min(15)
  @Max(360)
  durationMin: number;

  @IsString()
  timezone: string;

  @IsString()
  startsFrom: string;

  @IsOptional()
  @IsString()
  endsAt?: string;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(200)
  occurrences?: number;
}
```

Giải thích từng dòng:

- Các decorator `class-validator` — pipe 400 trước service. `each: true` trên `@IsIn` kiểm từng phần tử mảng.
- `weekdays` — chỉ 0..6, không trùng. Mảng rỗng bị chặn thêm ở service vì `@IsArray` cho phép rỗng.
- `startTime` — đúng `HH:mm`. Chưa kiểm 19:99; service kiểm giờ và phút.
- `durationMin` — từ 15 đến 360, khớp trần 6 giờ của bài 08.
- `timezone` — chuỗi IANA, service kiểm bằng `Intl`.
- `startsFrom` — ISO ngày bắt đầu.
- `endsAt` và `occurrences` — optional, nhưng đúng một trong hai.

Trong `sessions.service.ts` (hoặc `recurring-rules.service.ts` nếu bạn tách file — tách thì đỡ một file quá dài), inject `DataSource`:

```typescript
import { DataSource } from 'typeorm';
import { addMinutes } from 'date-fns';
import { expandRule } from './expand-rule.js';

const HORIZON_MS = 8 * 7 * 24 * 60 * 60 * 1000;

async createRule(dto: CreateRuleDto, user: AuthUser) {
  this.assertPattern(dto);
  await this.assertTutorOwns(dto.classId, user);
  const startsFrom = new Date(dto.startsFrom);
  const endsAt = dto.endsAt ? new Date(dto.endsAt) : null;
  return this.dataSource.transaction(async (em) => {
    const rule = await em.save(RecurringRuleEntity, {
      classId: dto.classId,
      pattern: {
        weekdays: dto.weekdays,
        startTime: dto.startTime,
        durationMin: dto.durationMin,
        timezone: dto.timezone,
      },
      startsFrom,
      endsAt,
      occurrences: dto.occurrences ?? null,
      isActive: true,
    });
    await this.materialize(em, rule);
    return rule;
  });
}

private async materialize(em: EntityManager, rule: RecurringRuleEntity) {
  const horizonEnd = new Date(rule.startsFrom.getTime() + HORIZON_MS);
  const to = rule.endsAt && rule.endsAt < horizonEnd ? rule.endsAt : horizonEnd;
  const marks = expandRule(rule, rule.startsFrom, to);
  const existing = await this.sessions.findByRule(em, rule.id);
  const taken = new Set(existing.map((row) => row.occurrenceAt?.toISOString()).filter((key) => key));
  const rows = marks
    .filter((mark) => !taken.has(mark.toISOString()))
    .map((mark) => ({
      classId: rule.classId,
      ruleId: rule.id,
      occurrenceAt: mark,
      startsAt: mark,
      endsAt: addMinutes(mark, rule.pattern.durationMin),
      status: 'upcoming' as const,
      topic: null,
      note: null,
    }));
  await this.sessions.insertMany(em, rows);
}
```

Giải thích từng dòng:

- `import { DataSource } from 'typeorm';` — `transaction` nằm trên DataSource. Đây không phải `dataSource.query`: không có SQL trần trong service.
- `import { addMinutes } from 'date-fns';` — cộng phút lên `Date`, trả `Date` mới. Không gọi `setMinutes` trên mốc gốc kẻo làm hỏng `occurrenceAt` và `startsAt` đang trỏ cùng object.
- `import { expandRule } from './expand-rule.js';` — hàm đã test.
- `const HORIZON_MS = 8 * 7 * 24 * 60 * 60 * 1000;` — tám tuần, mili-giây.
- `async createRule(dto: CreateRuleDto, user: AuthUser) {` — một request của gia sư chủ lớp.
- `this.assertPattern(dto);` — viết method private: `weekdays.length > 0`; giờ 0–23 và phút 0–59; đúng một trong `endsAt` / `occurrences`; `Intl.DateTimeFormat(undefined, { timeZone: dto.timezone })` không ném. IANA sai thì `Intl` ném `RangeError`, đổi thành 400 "Múi giờ không hợp lệ".
- `await this.assertTutorOwns(dto.classId, user);` — cùng luật bài 08.
- `const startsFrom = new Date(dto.startsFrom);` — mốc đầu.
- `const endsAt = dto.endsAt ? new Date(dto.endsAt) : null;` — cách dừng theo ngày, nếu có.
- `return this.dataSource.transaction(async (em) => {` — cả khối. Ném lỗi thì Postgres rollback luật lẫn buổi.
- `const rule = await em.save(RecurringRuleEntity, { ... });` — insert luật, có `id` để gắn vào buổi. Object trong `save` chưa đi qua repo ngoài transaction.
- `pattern: { weekdays, startTime, durationMin, timezone }` — đúng bốn field. Field lạ từ client đã bị pipe cắt.
- `await this.materialize(em, rule);` — sinh buổi bằng cùng `em`.
- `return rule;` — interceptor bọc `{ data: rule }`. Buổi nằm trong bảng, client tải lịch bằng `GET /api/sessions`.
- `});` — đóng transaction.
- `private async materialize(em: EntityManager, rule: RecurringRuleEntity) {` — dùng lúc tạo và lúc sinh lại.
- `const horizonEnd = new Date(rule.startsFrom.getTime() + HORIZON_MS);` — không sinh quá tám tuần kể từ ngày bắt đầu chuỗi.
- `const to = rule.endsAt && rule.endsAt < horizonEnd ? rule.endsAt : horizonEnd;` — nếu luật kết thúc sớm hơn tám tuần thì cắt theo luật.
- `const marks = expandRule(rule, rule.startsFrom, to);` — các mốc UTC.
- `const existing = await this.sessions.findByRule(em, rule.id);` — buổi đã có, kể cả đã nghỉ và đã dời.
- `const taken = new Set(existing.map((row) => row.occurrenceAt?.toISOString()).filter((key) => key));` — tập chuỗi ISO của slot. `filter` bỏ `undefined` của buổi tay nhỡ lẫn (không có trong query này vì đã lọc `ruleId`).
- `.filter((mark) => !taken.has(mark.toISOString()))` — slot đã có thì bỏ. Đây là idempotent.
- `.map((mark) => ({ ... occurrenceAt: mark, startsAt: mark, endsAt: addMinutes(mark, rule.pattern.durationMin) }))` — buổi mới: slot và giờ dạy trùng nhau. `addMinutes` tạo `Date` kết thúc riêng.
- `status: 'upcoming' as const` — khớp union, không phải chuỗi rộng.
- `await this.sessions.insertMany(em, rows);` — không insert nếu mảng rỗng.
- `}` — đóng method.

`assertPattern` là private, khoảng 20 dòng, ném `BadRequestException` tiếng Việt. Viết hết các nhánh trước `transaction`, để khỏi mở transaction rồi mới phát hiện timezone sai.

Controller:

```typescript
@Post('rules')
@Roles('tutor')
createRule(@Body() dto: CreateRuleDto, @CurrentUser() user: AuthUser) {
  return this.sessions.createRule(dto, user);
}
```

Đặt trên `SessionsController` thì URL là `POST /api/sessions/rules`. Khai báo route tĩnh `rules` **trước** route `:id` nếu bạn thêm `:id` sau này, kẻo `rules` bị hiểu là id.

**Kết quả mong đợi:** `POST /api/sessions/rules` với `weekdays: [2, 4]`, `startTime: "19:00"`, `durationMin: 90`, `timezone: "Asia/Ho_Chi_Minh"`, `startsFrom` là 3/11/2026 theo `+07:00`, `occurrences: 16`. Bảng `sessions` có 16 dòng, `starts_at` lúc `12:00:00.000Z`, `occurrence_at` bằng `starts_at`, `rule_id` cùng một số. Gọi lại cùng body là luật thứ hai (request tạo mới không phải sinh lại). Endpoint sinh lại ở bước 8 mới idempotent trên cùng luật. Đếm 16 bằng SQL `select count(*) from sessions where rule_id = ...`.

**Ý nghĩa:** Tám tuần là trần số dòng, không phải trần ý nghĩa của luật. `count: 16` vẫn nằm trong luật để lần kéo đuôi biết khi nào dừng.

```bash
git add api/src/modules/sessions
git commit -m "bai-09 buoc-6: tao luat va sinh buoi"
```

### Bước 7: Nghỉ một buổi và dời một buổi

**Mục đích:** Sửa một dòng. Chuỗi không bị tính lại.

DTO nghỉ: `{ note: string }` với `@IsString()` `@MinLength(3)` `@MaxLength(2000)`.

DTO dời: `startsAt`, `endsAt` ISO, `note` cùng trần.

```typescript
async rest(id: number, note: string, user: AuthUser) {
  const row = await this.mustGet(id);
  await this.assertTutorOwns(row.classId, user);
  row.status = 'rested';
  row.note = note.trim();
  return this.sessions.save(row);
}

async reschedule(id: number, dto: { startsAt: string; endsAt: string; note: string }, user: AuthUser) {
  const row = await this.mustGet(id);
  await this.assertTutorOwns(row.classId, user);
  const startsAt = new Date(dto.startsAt);
  const endsAt = new Date(dto.endsAt);
  this.assertRange(startsAt, endsAt);
  await this.assertNoOverlap(row.classId, startsAt, endsAt, row.id);
  row.startsAt = startsAt;
  row.endsAt = endsAt;
  row.note = dto.note.trim();
  return this.sessions.save(row);
}
```

Giải thích từng dòng:

- `async rest(id: number, note: string, user: AuthUser) {` — nghỉ đúng một buổi. Không nhận `status` tự do từ client, để khỏi đặt `done` bằng tay cho buổi chưa diễn ra.
- `const row = await this.mustGet(id);` — 404 nếu không có.
- `await this.assertTutorOwns(row.classId, user);` — chủ lớp.
- `row.status = 'rested';` — job bài 08 không kéo buổi này thành `live`.
- `row.note = note.trim();` — lý do. Pipe đã chặn chuỗi ngắn hơn 3 ký tự. Không có nhánh "nghỉ mà không nói vì sao".
- `return this.sessions.save(row);` — `occurrence_at` và `rule_id` không nằm trong lệnh gán, nên giữ nguyên.
- `async reschedule(...)` — dời giờ, vẫn là cùng buổi.
- `this.assertRange(startsAt, endsAt);` — hàm bài 08, tối đa 6 giờ.
- `await this.assertNoOverlap(..., row.id);` — khoảng mới không đè buổi khác. Buổi `rested` không chiếm chỗ, repository đã loại.
- `row.startsAt = startsAt;` — giờ dạy mới.
- `row.endsAt = endsAt;` — giờ kết thúc mới.
- `row.note = dto.note.trim();` — ghi chú kiểu "bù sang 20:00 vì học sinh thi". Không ghi đè `occurrenceAt`.
- `return this.sessions.save(row);` — một dòng được cập nhật.

Route:

```typescript
@Patch(':id/rest')
@Roles('tutor')
rest(@Param('id', ParseIntPipe) id: number, @Body() dto: RestSessionDto, @CurrentUser() user: AuthUser) {
  return this.sessions.rest(id, dto.note, user);
}

@Patch(':id/reschedule')
@Roles('tutor')
reschedule(@Param('id', ParseIntPipe) id: number, @Body() dto: RescheduleSessionDto, @CurrentUser() user: AuthUser) {
  return this.sessions.reschedule(id, dto, user);
}
```

Khai báo hai route này trước `@Patch(':id')` của bài 08 không bắt buộc vì path dài hơn (`:id/rest`) không trùng `@Patch(':id')`. Nest phân biệt theo số đoạn path.

**Kết quả mong đợi:** Nghỉ buổi thứ hai của chuỗi, note "Học sinh thi giữa kỳ". 15 buổi kia vẫn `upcoming`, cùng giờ. `GET` lịch vẫn trả buổi nghỉ (để UI gạch), và tạo buổi tay đúng giờ buổi nghỉ thì được, vì chồng giờ bỏ qua `rested`. Dời buổi khác thêm 30 phút: chỉ dòng đó đổi `starts_at`, `occurrence_at` cũ còn. Buổi 18:30–20:00 sau khi dời hiện đúng chỗ mới trên `GET`.

**Ý nghĩa:** Lý do nghỉ là dữ liệu nghiệp vụ, không phải ghi chú tùy thích. Báo cáo chuyên cần sau này đọc `note` và `status`, không hỏi lại gia sư.

```bash
git add api/src/modules/sessions
git commit -m "bai-09 buoc-7: nghi va doi mot buoi"
```

### Bước 8: Sinh lại và sửa phần chuỗi còn lại

**Mục đích:** Bấm lại không nhân đôi. Đổi giờ luật chỉ ảnh hưởng buổi tương lai chưa bị sửa tay.

```typescript
async expandAgain(ruleId: number, user: AuthUser) {
  const rule = await this.rules.findOne(ruleId);
  if (!rule) throw new NotFoundException('Không thấy luật');
  await this.assertTutorOwns(rule.classId, user);
  await this.dataSource.transaction(async (em) => {
    await this.materialize(em, rule);
  });
  return rule;
}

async updateRule(ruleId: number, dto: CreateRuleDto, user: AuthUser) {
  const rule = await this.rules.findOne(ruleId);
  if (!rule) throw new NotFoundException('Không thấy luật');
  await this.assertTutorOwns(rule.classId, user);
  this.assertPattern(dto);
  return this.dataSource.transaction(async (em) => {
    rule.pattern = {
      weekdays: dto.weekdays,
      startTime: dto.startTime,
      durationMin: dto.durationMin,
      timezone: dto.timezone,
    };
    rule.startsFrom = new Date(dto.startsFrom);
    rule.endsAt = dto.endsAt ? new Date(dto.endsAt) : null;
    rule.occurrences = dto.occurrences ?? null;
    await em.save(rule);
    await this.sessions.deleteUntouchedFuture(em, rule.id, new Date());
    await this.materialize(em, rule);
    return rule;
  });
}
```

`deleteUntouchedFuture` nằm trong `SessionRepository`:

```typescript
deleteUntouchedFuture(em: EntityManager, ruleId: number, now: Date) {
  return em
    .createQueryBuilder()
    .delete()
    .from(SessionEntity)
    .where('rule_id = :ruleId', { ruleId })
    .andWhere('status = :upcoming', { upcoming: 'upcoming' })
    .andWhere('occurrence_at > :now', { now })
    .andWhere('starts_at = occurrence_at')
    .andWhere('note IS NULL')
    .execute();
}
```

Giải thích từng dòng của luật xóa:

- `rule_id = :ruleId` — chỉ buổi của luật đang sửa.
- `status = upcoming` — không xóa buổi đã học, đang học, hoặc đã nghỉ.
- `occurrence_at > now` — buổi đã qua giữ làm lịch sử, dù chưa ai sửa.
- `starts_at = occurrence_at` — buổi đã dời có `starts_at` khác slot gốc, giữ lại.
- `note IS NULL` — buổi đã có ghi chú là đã bị người sửa, giữ lại.

`materialize` sau đó chỉ insert slot còn thiếu. Slot của buổi đã nghỉ vẫn nằm trong `taken`, nên không đẻ buổi mới đè lên buổi nghỉ.

Route `POST /api/sessions/rules/:id/expand` gọi `expandAgain`. Route `PATCH /api/sessions/rules/:id` gọi `updateRule`.

**Kết quả mong đợi:** Sau bước 6, `POST .../expand` hai lần, `count(*)` không tăng. Nghỉ một buổi, dời một buổi, rồi expand: vẫn không thêm đúng hai slot đó. `PATCH` luật sang 20:00: buổi tương lai chưa đụng chuyển sang 13:00 UTC (20:00 ICT); buổi đã nghỉ và buổi đã dời giữ giờ cũ.

**Ý nghĩa:** "Sinh lại" là thao tác người dùng sẽ bấm khi họ nghi ngờ thiếu buổi. Nó phải nhàm chán: bấm lần hai không đổi dữ liệu. Sửa luật không được phép hồi sinh một buổi đã nghỉ.

```bash
git add api/src/modules/sessions
git commit -m "bai-09 buoc-8: sinh lai va sua chuoi con lai"
```

`git tag bai-09` khi các mục dưới đây đúng.

## Tiêu chí hoàn thành

- [ ] Luật T3–T5 19:00, 16 lần, ra 16 buổi lúc 12:00 UTC.
- [ ] Nghỉ một buổi kèm note: các buổi kia giữ giờ và `upcoming`.
- [ ] Dời một buổi 30 phút: lịch `GET` đúng giờ mới, `occurrence_at` cũ còn.
- [ ] Sinh lại không tăng số dòng. Unique index chặn trùng nếu hai request đua nhau.
- [ ] `npx vitest run` của `expand-rule.spec.ts` xanh, gồm ca giờ mùa New York.

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-09.md`](./tra-loi/bai-09.md).

```bash
git add docs/tra-loi/bai-09.md
git commit -m "bai-09 buoc-9: tra loi cau hoi"
```

1. "Chuỗi là máy sinh, buổi là dòng thật" khác cách "chỉ lưu RRULE và một bảng ngoại lệ" ở chỗ nào? Query lịch bài 08 phải đổi gì nếu chọn cách kia?
2. Vì sao khóa chống trùng là `occurrence_at` chứ không phải `starts_at`? Kể một thao tác làm sinh lại đẻ buổi thừa nếu dùng nhầm `starts_at`.
3. Vì sao chỉ vật chất hóa tám tuần? Idempotent nghĩa là gì với nút "Sinh lại"?
4. Cộng `7 * 24` giờ trên `Date` UTC sai ở ca New York nào trong test? `fromZonedTime` nhận chuỗi có `Z` thì hỏng thế nào?
