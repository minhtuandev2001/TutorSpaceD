# Bài 09 – Lịch lặp định kỳ

**Mục tiêu:** Gia sư khai báo một lần "thứ Ba và thứ Năm, 19:00–20:30, trong 8 tuần". Hệ thống sinh đủ buổi. Nghỉ một buổi hoặc dời một buổi không kéo theo các buổi còn lại. Bấm sinh lại không nhân đôi buổi.

```
recurring_rules.pattern  (T3, T5, 19:00, 90 phút, Asia/Ho_Chi_Minh)
        │
        ▼
   expandRule()  →  các mốc UTC
        │
        ▼
   sessions  (mỗi buổi một dòng, rule_id + occurrence_at)
        │
        ├── nghỉ buổi #12   status = rested, note bắt buộc
        └── dời buổi #13    starts_at đổi, occurrence_at giữ nguyên
```

Bài khó của giai đoạn lịch. Làm chậm. Phần lớn app lịch sai ở chỗ sinh giờ và ở chỗ "sửa một buổi làm hỏng cả chuỗi".

---

## Phần 1 – Lý thuyết

### 1.1. Chuỗi là máy sinh, buổi là dòng thật

Có hai cách giữ lịch lặp:

| Cách | Lúc vẽ lịch | Sửa một buổi |
| --- | --- | --- |
| Tính lúc đọc từ luật RRULE | Không có dòng buổi cho đến khi ai đó mở lịch | Phải có bảng ngoại lệ "bỏ mốc này, dời mốc kia" và mọi query phải biết bảng đó |
| Sinh dòng `sessions` (cách này) | Query bài 08 giữ nguyên | Sửa đúng dòng đó |

Dự án chọn cách thứ hai. `GET /api/sessions` không cần biết RRULE. Luật chỉ là máy tạo dòng, chạy lúc gia sư bấm tạo và lúc bấm sinh lại.

### 1.2. `occurrence_at` là danh tính của slot, không phải giờ đang dạy

Nếu khóa chống trùng là `starts_at`, thì dời buổi khỏi 19:00 làm mất dấu "slot 19:00 thứ Năm này đã được xử lý". Lần sinh lại thấy slot trống và tạo thêm buổi 19:00. Nghỉ buổi thì `starts_at` không đổi nên tình cờ không bị nhân đôi. Dời buổi thì hỏng.

`occurrence_at` lưu mốc UTC lúc máy sinh ra. Dời buổi chỉ sửa `starts_at` và `ends_at`. Sinh lại bỏ qua mọi dòng đã có cùng `rule_id` + `occurrence_at`, kể cả buổi đã nghỉ hoặc đã dời.

Buổi tạo tay ở bài 08 để cả `rule_id` và `occurrence_at` là null.

### 1.3. Giờ địa phương trước, UTC sau

"19:00" là giờ trên đồng hồ lớp, không phải 19:00 UTC. Việt Nam quanh năm UTC+7, nên 19:00 thành 12:00 UTC. Nước có giờ mùa (Mỹ chuyển vào tháng ba) thì cùng "19:00 địa phương" lại ra hai offset UTC khác nhau. Cộng `7 * 24` giờ lên một `Date` UTC sẽ lệch một tiếng sau ngày chuyển.

Cách làm:

1. RRULE chỉ chọn **ngày lịch** (thứ Ba, thứ Năm).
2. Ghép ngày đó với `19:00` thành chuỗi giờ tường `2026-11-03T19:00:00`.
3. `fromZonedTime(chuỗi, 'Asia/Ho_Chi_Minh')` đổi giờ tường đó sang `Date` UTC, có tính ngày chuyển múi giờ.

`rrule` làm việc bằng `Date` UTC nội bộ. Đừng bảo nó "19:00 máy chủ" rồi hy vọng máy chủ đang ở giờ Việt Nam. Máy chủ production có thể là UTC.

### 1.4. Sinh tám tuần, và sinh lại phải vô hại

Một luật "cả năm" không được insert hàng trăm dòng ngay. Cửa sổ vật chất hóa là tám tuần kể từ `starts_from`. Bài 15 sẽ có job kéo đuôi khi chuỗi sắp cạn. Trong cửa sổ đó, chạy hàm hai lần ra cùng các dòng: đó là tính **idempotent**. Unique `(rule_id, occurrence_at)` trên Postgres là lưới cuối, phòng khi hai request cùng lúc.

### 1.5. Nghỉ và dời là sửa dòng, không phải sửa luật

Nghỉ: `status = rested`, `note` bắt buộc (lý do cho phụ huynh). Các buổi khác của luật giữ nguyên.

Dời: đổi `starts_at` / `ends_at`, ghi `note`, giữ `occurrence_at`. Vẫn kiểm tra chồng giờ như bài 08.

Sửa luật cho phần còn lại: xóa các buổi **tương lai**, còn `upcoming`, chưa bị sửa (`starts_at` vẫn bằng `occurrence_at`, `note` trống), rồi sinh lại. Buổi đã nghỉ hoặc đã dời không bị xóa.

---

## Phần 2 – Thực hành

### Bước 1: Bảng luật và cột `occurrence_at`

**Mục đích:** Có chỗ lưu luật, và có danh tính slot trên từng buổi.

Tạo `api/src/modules/sessions/entities/recurring-rule.entity.ts`:

```typescript
import { Column, Entity, PrimaryGeneratedColumn } from 'typeorm';

export type RecurrencePattern = {
  weekdays: number[];
  startTime: string;
  durationMin: number;
  timezone: string;
};

@Entity({ name: 'recurring_rules' })
export class RecurringRuleEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'class_id' })
  classId: number;

  @Column({ type: 'jsonb' })
  pattern: RecurrencePattern;

  @Column({ name: 'starts_from', type: 'timestamptz' })
  startsFrom: Date;

  @Column({ name: 'ends_at', type: 'timestamptz', nullable: true })
  endsAt: Date | null;

  @Column({ type: 'integer', nullable: true })
  occurrences: number | null;

  @Column({ name: 'is_active', type: 'boolean', default: true })
  isActive: boolean;
}
```

Giải thích từng dòng:

- `import { Column, Entity, PrimaryGeneratedColumn } from 'typeorm';` — decorator bảng. Luật không cần quan hệ ngược tới từng buổi; buổi giữ `rule_id`.
- `export type RecurrencePattern = {` — kiểu JSON trong cột, để service và hàm sinh dùng chung, không đọc `unknown`.
- `weekdays: number[];` — 0 là Chủ nhật, 6 là thứ Bảy. `[2, 4]` là thứ Ba và thứ Năm. Cùng quy ước `Date.getUTCDay`, đỡ một bảng quy đổi trong đầu.
- `startTime: string;` — `"19:00"`, giờ tường theo `timezone`, không phải UTC.
- `durationMin: number;` — số phút. 90 là một buổi tối điển hình. Kết thúc tính lúc sinh dòng, không lưu trong luật dưới dạng timestamp.
- `timezone: string;` — tên IANA, ví dụ `Asia/Ho_Chi_Minh`.
- `};` — đóng kiểu.
- `@Entity({ name: 'recurring_rules' })` — bảng số nhiều.
- `export class RecurringRuleEntity {` — một luật.
- `@PrimaryGeneratedColumn()` — id tự tăng.
- `id: number;` — khóa chính, buổi sẽ trỏ tới đây.
- `@Column({ name: 'class_id' })` — lớp nhận chuỗi. Không gắn `@ManyToOne` cũng được vì mình chỉ cần số; gắn thì migration có khóa ngoại. Hãy gắn khóa ngoại để xóa lớp thì luật đi theo.
- `classId: number;` — id lớp.
- `@Column({ type: 'jsonb' })` — Postgres JSONB. Thêm "cách tuần" sau này là thêm field trong object, không thêm cột.
- `pattern: RecurrencePattern;` — nội dung luật.
- `@Column({ name: 'starts_from', type: 'timestamptz' })` — mốc luật bắt đầu có hiệu lực, UTC.
- `startsFrom: Date;` — ngày đầu. Hàm sinh không tạo buổi trước mốc này.
- `@Column({ name: 'ends_at', type: 'timestamptz', nullable: true })` — cách dừng theo ngày. Null nếu dừng theo số buổi.
- `endsAt: Date | null;` — mốc dừng.
- `@Column({ type: 'integer', nullable: true })` — cách dừng theo số lần. Cột tên `occurrences`.
- `occurrences: number | null;` — ví dụ 16 cho tám tuần × hai buổi. Service cấm điền cả `endsAt` lẫn `occurrences`: hai cách dừng cùng lúc dễ ra số buổi khó giải thích.
- `@Column({ name: 'is_active', type: 'boolean', default: true })` — tắt luật thì job đuôi sau này không sinh thêm. Dòng buổi đã có không tự mất.
- `isActive: boolean;` — cờ.
- `}` — đóng class.

Thêm vào `SessionEntity`, cạnh `ruleId`:

```typescript
@Column({ name: 'occurrence_at', type: 'timestamptz', nullable: true })
occurrenceAt: Date | null;
```

Và trên class, dưới `@Index(['classId', 'startsAt'])`:

```typescript
@Index('sessions_rule_occurrence_uq', ['ruleId', 'occurrenceAt'], {
  unique: true,
  where: '"rule_id" IS NOT NULL AND "occurrence_at" IS NOT NULL',
})
```

Giải thích từng dòng:

- `@Column({ name: 'occurrence_at', type: 'timestamptz', nullable: true })` — mốc gốc của slot. Null với buổi bài 08.
- `occurrenceAt: Date | null;` — không đổi khi dời giờ.
- `@Index('sessions_rule_occurrence_uq', ['ruleId', 'occurrenceAt'], {` — tên index cố định để migration không đặt tên ngẫu nhiên mỗi lần generate.
- `unique: true,` — cùng luật không có hai dòng cùng slot.
- `where: '"rule_id" IS NOT NULL AND "occurrence_at" IS NOT NULL',` — index một phần. Nhiều buổi tay cùng null không vi phạm unique. Postgres coi các null là khác nhau trong unique thường, nhưng index một phần nói rõ ý: chỉ ràng các buổi thuộc chuỗi.
- `})` — đóng index.

Trong `data-source.ts`, thêm `RecurringRuleEntity` vào `entities`. `SessionsModule` thêm entity này vào `forFeature`.

Sinh và chạy migration:

```bash
cd api
npx typeorm migration:generate -d src/database/data-source.ts src/database/migrations/RecurringRules
npx typeorm migration:run -d src/database/data-source.ts
```

Giải thích từng tham số:

- `cd` / `api` — lệnh chạy ở backend, nơi có `data-source.ts`.
- `npx typeorm migration:generate` — so entity với DB.
- `-d src/database/data-source.ts` — cửa CLI.
- `src/database/migrations/RecurringRules` — tên file mới, không sửa migration `CreateSessions` đã chạy.
- `migration:run` — áp file mới: tạo `recurring_rules`, thêm cột `occurrence_at`, thêm unique index.

**Kết quả mong đợi:** `\d sessions` có `occurrence_at`. `\d recurring_rules` có `pattern` kiểu `jsonb`. Unique index tên `sessions_rule_occurrence_uq`.

**Ý nghĩa:** Khóa chống trùng đặt ở database, không chỉ trong `if` của JavaScript. Hai request song song không tạo hai buổi cùng slot.

```bash
git add api/src/modules/sessions api/src/database
git commit -m "bai-09 buoc-1: bang luat lap va occurrence_at"
```

### Bước 2: Cài thư viện ngày giờ

**Mục đích:** Có RRULE để chọn ngày, và `date-fns-tz` để đổi giờ tường sang UTC.

```bash
cd api && npm i rrule date-fns date-fns-tz
npm i -D vitest
```

Giải thích từng tham số:

- `cd api &&` — cài vào backend. Hàm sinh chạy trên server, không cài ở `web` để khỏi hai bản luật.
- `npm i` — dependency chạy thật.
- `rrule` — thư viện đọc luật lặp theo RFC 5545.
- `date-fns` — `addMinutes` khi tính `endsAt`. Thuần hàm, không đổi `Date` gốc.
- `date-fns-tz` — `fromZonedTime` và `formatInTimeZone`. Bản 3 đổi tên cũ `zonedTimeToUtc` thành `fromZonedTime`.
- `npm i -D vitest` — test chạy trong `api`, dev dependency.

Trong `api/package.json`, thêm script `"test": "vitest run"`.

**Kết quả mong đợi:** `node_modules/rrule` và `date-fns-tz` có mặt. Chưa có buổi mới.

**Ý nghĩa:** Chọn ngày và đổi múi giờ là hai việc. Nhét cả hai vào một vòng `setDate(+7)` trên `Date` của máy chủ là nguồn lệch giờ.

```bash
git add api/package.json api/package-lock.json
git commit -m "bai-09 buoc-2: cai rrule va date-fns-tz"
```

### Bước 3: Hàm `expandRule`

**Mục đích:** Một hàm thuần: đưa luật và một khung thời gian, nhận về các `Date` UTC. Không đụng database, nên test được không cần Postgres.

Tạo `api/src/modules/sessions/expand-rule.ts`:

```typescript
import { RRule, type Weekday } from 'rrule';
import { formatInTimeZone, fromZonedTime } from 'date-fns-tz';
import type { RecurringRuleEntity } from './entities/recurring-rule.entity.js';

const WEEKDAY: Weekday[] = [RRule.SU, RRule.MO, RRule.TU, RRule.WE, RRule.TH, RRule.FR, RRule.SA];

function pad(n: number) {
  return String(n).padStart(2, '0');
}

function dayToken(date: Date, timeZone: string) {
  const ymd = formatInTimeZone(date, timeZone, 'yyyy-MM-dd');
  const [year, month, day] = ymd.split('-').map((part) => Number(part));
  return new Date(Date.UTC(year, month - 1, day));
}

export function expandRule(rule: RecurringRuleEntity, from: Date, to: Date): Date[] {
  const { weekdays, startTime, timezone } = rule.pattern;
  const [hour, minute] = startTime.split(':').map((part) => Number(part));
  const byweekday = weekdays.map((day) => WEEKDAY[day]).filter((day) => day !== undefined);
  if (!byweekday.length || Number.isNaN(hour) || Number.isNaN(minute)) return [];

  const dayRule = new RRule({
    freq: RRule.WEEKLY,
    byweekday,
    dtstart: dayToken(rule.startsFrom, timezone),
    until: rule.endsAt ? dayToken(rule.endsAt, timezone) : undefined,
    count: rule.occurrences ?? undefined,
  });

  const days = dayRule.between(dayToken(from, timezone), dayToken(to, timezone), true);
  const marks: Date[] = [];
  for (const day of days) {
    const wall = `${day.getUTCFullYear()}-${pad(day.getUTCMonth() + 1)}-${pad(day.getUTCDate())}T${pad(hour)}:${pad(minute)}:00`;
    const utc = fromZonedTime(wall, timezone);
    if (utc >= from && utc <= to && utc >= rule.startsFrom && (!rule.endsAt || utc <= rule.endsAt)) {
      marks.push(utc);
    }
  }
  return marks;
}
```

Giải thích từng dòng:

- `import { RRule, type Weekday } from 'rrule';` — class luật và kiểu thứ. `RRule.TU` là một `Weekday`, không phải số 2.
- `import { formatInTimeZone, fromZonedTime } from 'date-fns-tz';` — một hàm lấy ngày lịch trong một múi giờ, một hàm đổi giờ tường của múi giờ đó sang UTC.
- `import type { RecurringRuleEntity } from './entities/recurring-rule.entity.js';` — tham số là luật đã lưu. Hàm không save.
- `const WEEKDAY: Weekday[] = [RRule.SU, RRule.MO, RRule.TU, RRule.WE, RRule.TH, RRule.FR, RRule.SA];` — index 0 là Chủ nhật, khớp `weekdays` của pattern. `RRule.MO` trong thư viện không phải số 1 theo cách bạn nghĩ nếu bạn đọc source: nó là object. Tra bằng mảng này cho khỏi nhớ nhầm.
- `function pad(n: number) {` — thêm số 0 cho tháng, ngày, giờ.
- `return String(n).padStart(2, '0');` — `3` thành `"03"`, để chuỗi `2026-11-03T19:00:00` đúng chuẩn. `fromZonedTime` đọc chuỗi này.
- `}` — đóng `pad`.
- `function dayToken(date: Date, timeZone: string) {` — đổi một mốc UTC thành "nửa đêm UTC của ngày lịch địa phương". RRULE chỉ cần một mốc đại diện cho ngày, không cần giờ học.
- `const ymd = formatInTimeZone(date, timeZone, 'yyyy-MM-dd');` — ngày theo lịch của lớp. `2026-11-02T17:00:00.000Z` ở giờ Việt Nam là `2026-11-03`, không phải 2.
- `const [year, month, day] = ymd.split('-').map((part) => Number(part));` — tách số.
- `return new Date(Date.UTC(year, month - 1, day));` — nửa đêm UTC của đúng ngày lịch đó. Tháng của `Date.UTC` bắt đầu từ 0. Dùng UTC để `getUTCDate` sau này trả lại đúng ngày đã chọn, không phụ thuộc múi giờ máy đang chạy test.
- `}` — đóng `dayToken`.
- `export function expandRule(rule: RecurringRuleEntity, from: Date, to: Date): Date[] {` — hàm thuần. `from` và `to` là khung cần vật chất hóa.
- `const { weekdays, startTime, timezone } = rule.pattern;` — ba thứ cần để chọn ngày và gắn giờ. `durationMin` không thuộc hàm này; service cộng phút lúc tạo dòng.
- `const [hour, minute] = startTime.split(':').map((part) => Number(part));` — `"19:00"` thành 19 và 0.
- `const byweekday = weekdays.map((day) => WEEKDAY[day]).filter((day) => day !== undefined);` — số thứ thành object của rrule. Số 9 bị loại, không đưa `undefined` vào luật.
- `if (!byweekday.length || Number.isNaN(hour) || Number.isNaN(minute)) return [];` — luật rỗng thì không sinh. Service vẫn 400 trước đó; hàm không ném, để test dễ thấy "không ra buổi".
- `const dayRule = new RRule({` — luật theo tuần, trên các **ngày token**.
- `freq: RRule.WEEKLY,` — lặp tuần. Cách tuần là `interval: 2`, chưa làm trong bài này.
- `byweekday,` — các thứ đã chọn.
- `dtstart: dayToken(rule.startsFrom, timezone),` — ngày lịch đầu tiên, theo múi giờ lớp chứ không theo ngày UTC của timestamp.
- `until: rule.endsAt ? dayToken(rule.endsAt, timezone) : undefined,` — dừng theo ngày nếu có. Không có thì để `count` quyết định.
- `count: rule.occurrences ?? undefined,` — dừng theo số buổi. `null` thành `undefined` để rrule không hiểu là đếm 0.
- `});` — đóng options.
- `const days = dayRule.between(dayToken(from, timezone), dayToken(to, timezone), true);` — các ngày token nằm trong khung. `true` nghĩa là inclusive: ngày đúng biên vẫn lấy. Sau đó mình còn lọc lại bằng giờ UTC thật.
- `const marks: Date[] = [];` — kết quả.
- `for (const day of days) {` — từng ngày lịch.
- `const wall = ...` — ghép năm-tháng-ngày UTC của token (chính là ngày lịch) với giờ tường. Không có `Z` ở cuối. Có `Z` thì `fromZonedTime` hiểu nhầm đó đã là UTC.
- `const utc = fromZonedTime(wall, timezone);` — 19:00 giờ Việt Nam thành `Date` 12:00 UTC. Với `America/New_York`, hàm này tự đổi offset sau ngày giờ mùa. Đừng tự cộng `7 * 3600 * 1000`.
- `if (utc >= from && utc <= to && utc >= rule.startsFrom && (!rule.endsAt || utc <= rule.endsAt)) {` — buổi phải nằm trong khung gọi, không trước ngày luật bắt đầu, không sau ngày luật kết thúc. So sánh `Date` bằng toán tử là so mili-giây.
- `marks.push(utc);` — giữ mốc.
- `}` — đóng if và vòng for theo cấu trúc khối.
- `return marks;` — mảng có thể rỗng, không phải lỗi.
- `}` — đóng hàm.

**Kết quả mong đợi:** Chưa gắn API. Gọi tay trong một file test ở bước sau: luật T3–T5, 19:00, `Asia/Ho_Chi_Minh`, 16 lần, ra 16 mốc, tất cả `getUTCHours() === 12`.

**Ý nghĩa:** Hàm không biết HTTP và không biết bảng. Mọi lỗi lệch giờ sửa ở đây, một chỗ.

```bash
git add api/src/modules/sessions/expand-rule.ts
git commit -m "bai-09 buoc-3: ham expandRule"
```

### Bước 4: Test `expandRule`

**Mục đích:** Khóa ba ca dễ sai: giờ Việt Nam, qua tháng, và giờ mùa.

Tạo `api/src/modules/sessions/expand-rule.spec.ts`:

```typescript
import { describe, expect, it } from 'vitest';
import { formatInTimeZone } from 'date-fns-tz';
import { expandRule } from './expand-rule.js';
import type { RecurringRuleEntity } from './entities/recurring-rule.entity.js';

function rule(partial: Partial<RecurringRuleEntity> & Pick<RecurringRuleEntity, 'pattern' | 'startsFrom'>): RecurringRuleEntity {
  return {
    id: 1,
    classId: 1,
    endsAt: null,
    occurrences: null,
    isActive: true,
    ...partial,
  };
}

describe('expandRule', () => {
  it('T3 T5 19:00 Việt Nam, 16 buổi, đều 12:00 UTC', () => {
    const marks = expandRule(
      rule({
        pattern: { weekdays: [2, 4], startTime: '19:00', durationMin: 90, timezone: 'Asia/Ho_Chi_Minh' },
        startsFrom: new Date('2026-11-03T00:00:00+07:00'),
        occurrences: 16,
      }),
      new Date('2026-11-03T00:00:00+07:00'),
      new Date('2027-01-31T00:00:00+07:00'),
    );
    expect(marks).toHaveLength(16);
    for (const mark of marks) {
      expect(mark.toISOString().slice(11, 16)).toBe('12:00');
      expect(formatInTimeZone(mark, 'Asia/Ho_Chi_Minh', 'HH:mm')).toBe('19:00');
    }
  });

  it('từ 30/11 hàng tuần vẫn là thứ Hai tuần sau, không phải ngày 30 tháng sau', () => {
    const marks = expandRule(
      rule({
        pattern: { weekdays: [1], startTime: '19:00', durationMin: 60, timezone: 'Asia/Ho_Chi_Minh' },
        startsFrom: new Date('2026-11-30T00:00:00+07:00'),
        occurrences: 6,
      }),
      new Date('2026-11-30T00:00:00+07:00'),
      new Date('2027-02-01T00:00:00+07:00'),
    );
    const days = marks.map((mark) => formatInTimeZone(mark, 'Asia/Ho_Chi_Minh', 'yyyy-MM-dd'));
    expect(days).toEqual(['2026-11-30', '2026-12-07', '2026-12-14', '2026-12-21', '2026-12-28', '2027-01-04']);
  });

  it('19:00 New York giữ giờ địa phương khi qua ngày giờ mùa', () => {
    const marks = expandRule(
      rule({
        pattern: { weekdays: [1], startTime: '19:00', durationMin: 60, timezone: 'America/New_York' },
        startsFrom: new Date('2026-03-02T00:00:00-05:00'),
        occurrences: 2,
      }),
      new Date('2026-03-01T00:00:00Z'),
      new Date('2026-03-20T00:00:00Z'),
    );
    expect(marks.map((mark) => formatInTimeZone(mark, 'America/New_York', 'yyyy-MM-dd HH:mm'))).toEqual([
      '2026-03-02 19:00',
      '2026-03-09 19:00',
    ]);
    expect(marks[0].toISOString()).toBe('2026-03-03T00:00:00.000Z');
    expect(marks[1].toISOString()).toBe('2026-03-09T23:00:00.000Z');
  });
});
```

Giải thích từng dòng:

- `import { describe, expect, it } from 'vitest';` — nhóm test và khẳng định. Chạy bằng `npx vitest run`, không cần bật Nest.
- `import { formatInTimeZone } from 'date-fns-tz';` — đọc lại giờ địa phương của mốc UTC để khẳng định, không khẳng định bằng cách cộng 7.
- `import { expandRule } from './expand-rule.js';` — hàm vừa viết. Đuôi `.js` trong spec vì project ESM; Vitest đọc TypeScript qua đuôi đó.
- `import type { RecurringRuleEntity } from './entities/recurring-rule.entity.js';` — dựng object luật giả, không insert.
- `function rule(...)` — điền các field bắt buộc để khỏi lặp `id`, `classId` trong mỗi ca.
- `partial: Partial<RecurringRuleEntity> & Pick<...>` — caller phải đưa `pattern` và `startsFrom`, phần còn lại có mặc định.
- `return { id: 1, classId: 1, endsAt: null, occurrences: null, isActive: true, ...partial };` — giá trị nền, field trong `partial` ghi đè.
- `describe('expandRule', () => {` — một nhóm.
- `it('T3 T5 19:00 Việt Nam, 16 buổi, đều 12:00 UTC', () => {` — ca sản phẩm: tám tuần, hai buổi một tuần.
- `startsFrom: new Date('2026-11-03T00:00:00+07:00')` — 3/11/2026 là thứ Ba. Offset `+07:00` ghi rõ, không phụ thuộc máy chạy test.
- `occurrences: 16` — đủ 16 lần thì dừng, dù `to` để xa hơn.
- `to: new Date('2027-01-31T00:00:00+07:00')` — khung rộng hơn 16 buổi, `count` mới là thứ cắt.
- `expect(marks).toHaveLength(16);` — đúng số.
- `expect(mark.toISOString().slice(11, 16)).toBe('12:00');` — 19:00 ICT là 12:00 UTC quanh năm.
- `expect(formatInTimeZone(...)).toBe('19:00');` — nhìn lại bằng lịch Việt Nam, vẫn 19:00.
- `it('từ 30/11 ...')` — 30/11/2026 là thứ Hai. Lặp thứ Hai phải là 7, 14, 21, 28/12 rồi 4/1, không phải "ngày 30 mỗi tháng" và không nhảy cóc vì tháng 11 có 30 ngày.
- `expect(days).toEqual([...])` — cả danh sách, sai một ngày là fail.
- `it('19:00 New York ...')` — năm 2026, giờ mùa Mỹ bắt đầu 8/3. Thứ Hai 2/3 còn EST (UTC−5), thứ Hai 9/3 đã EDT (UTC−4).
- `expect(...).toEqual(['2026-03-02 19:00', '2026-03-09 19:00'])` — giờ tường giữ 19:00.
- `expect(marks[0].toISOString()).toBe('2026-03-03T00:00:00.000Z');` — 19:00 EST là 00:00 UTC hôm sau.
- `expect(marks[1].toISOString()).toBe('2026-03-09T23:00:00.000Z');` — 19:00 EDT là 23:00 UTC cùng ngày. Cộng đúng 7×24 giờ vào mốc đầu sẽ ra 00:00 UTC ngày 10, tức 20:00 giờ New York, sai một tiếng.
- `});` — đóng describe.

```bash
cd api && npx vitest run src/modules/sessions/expand-rule.spec.ts
```

**Kết quả mong đợi:** Ba ca xanh. Nếu ca New York ra cùng một offset UTC cho cả hai buổi, `fromZonedTime` đang không được dùng hoặc chuỗi `wall` đã bị gắn `Z`.

**Ý nghĩa:** Hàm này là chỗ duy nhất được phép "biết lịch". Test xanh rồi hãy nối database. UI không cứu được một mốc lệch một tiếng.

```bash
git add api/src/modules/sessions/expand-rule.spec.ts api/package.json
git commit -m "bai-09 buoc-4: test expandRule"
```

Phần tiếp: [Bài 09 – phần 2](./bai-09-lich-lap-dinh-ky01.md) (ghi chuỗi trong transaction, nghỉ, dời, sửa phần còn lại).
