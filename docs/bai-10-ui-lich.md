# Bài 10 – UI lịch

**Mục tiêu:** Gia sư xem lịch tuần và lịch tháng, màu từng buổi là màu lớp, lọc được lớp, bấm buổi thì mở ngăn chi tiết để sửa hoặc nghỉ. Tab Lịch trong trang lớp dùng cùng một component, chỉ khác filter `classId`.

```
GET /api/sessions?from&to        TanStack Query (key có from, to)
        │
        ▼
sessions → events (Temporal, múi Asia/Ho_Chi_Minh, calendarId = class.color)
        │
        ▼
Schedule-X week / month
        │
        └── bấm buổi → Sheet: sửa, nghỉ, (vào phòng ở bài 17)
```

API buổi và chuỗi đã có ở bài 08 và 09. Bài này không sinh buổi mới trên trình duyệt.

---

## Phần 1 – Lý thuyết

### 1.1. Không tự vẽ lưới tuần

Lưới tuần phải xử lý buổi chồng giờ, cuộn đúng giờ, đổi tuần qua tháng, và ngày giờ mùa. Đó là vài tuần làm việc trước khi đụng nghiệp vụ TutorSpaceD. Thư viện lịch nhận event và vẽ. Mình giữ công cho màu lớp, quyền, nghỉ và dời.

| | Schedule-X | FullCalendar |
| --- | --- | --- |
| Kiểu tích hợp | Component React, hook | Cấu hình object, bọc adapter React |
| Ngày giờ | `Temporal.ZonedDateTime` (bản 3) | Chuỗi hoặc `Date`, tùy bản |
| Phần miễn phí | Tuần, tháng dạng lưới | Tuần, tháng; một số view trả phí |
| Dung lượng | Nhẹ hơn | Nặng hơn |

Dự án dùng `@schedule-x/calendar` và `@schedule-x/react`, chỉ view tuần và tháng lưới. Không cài gói premium.

> Màu trên lịch không phải màu tự chọn của từng buổi. `calendarId` của event là token `color` của lớp (bài 05): `blue`, `cyan`, `amber`, `red`, `green`, `purple`, `pink`, `gray`.

### 1.2. Giờ trên lưới là giờ Việt Nam

Database giữ UTC. Schedule-X bản 3 không nhận chuỗi `YYYY-MM-DD HH:mm` nữa. `start` và `end` là `Temporal.ZonedDateTime`. Polyfill `temporal-polyfill` vì không phải trình duyệt nào cũng có `Temporal` sẵn.

Đổi một ISO UTC sang giờ tường Việt Nam:

```typescript
Temporal.Instant.from(isoUtc).toZonedDateTimeISO('Asia/Ho_Chi_Minh')
```

19:00 ICT đã lưu `12:00Z` sẽ đứng ở hàng 19:00 trên lưới, dù máy gia sư đang đặt múi giờ khác. Lịch dạy theo giờ lớp, không theo giờ laptop đang du lịch.

### 1.3. Cache theo khung đang xem

TanStack Query không refetch cả đời lịch sau mỗi lần nghỉ một buổi. Key gồm `from`, `to`, và `classId` hoặc `'all'`. Hết một thao tác thì `invalidateQueries({ queryKey: ['sessions'] })` làm mới mọi khung đang mở, vì key bắt đầu bằng `sessions`. Không nhét toàn bộ lịch nhiều năm vào một key.

Schedule-X không tự đọc lại mảng React. Khi query đổi, gọi `eventsService.set(events)` để lưới vẽ bộ event mới.

### 1.4. Ngăn chi tiết, không mở trang khác

Sửa và nghỉ xảy ra trong `Sheet` đè lên lịch. Gia sư vẫn thấy buổi nằm ở tuần nào. Trang riêng cắt mất ngữ cảnh "tuần này còn buổi nào". Nút vào phòng học để trống hoặc disabled đến bài 17.

---

## Phần 2 – Thực hành

### Bước 1: Cài Schedule-X

**Mục đích:** Có lịch tuần/tháng và polyfill Temporal trong `web/`, nơi chỉ vẽ.

```bash
cd web && npm i @schedule-x/react @schedule-x/calendar @schedule-x/theme-default @schedule-x/events-service temporal-polyfill
```

Giải thích từng tham số:

- `cd web &&` — UI không nằm trong `api`.
- `npm i` — dependency của frontend.
- `@schedule-x/react` — `useCalendarApp`, `ScheduleXCalendar`.
- `@schedule-x/calendar` — `createViewWeek`, `createViewMonthGrid`.
- `@schedule-x/theme-default` — CSS mặc định, chỉnh màu lớp bằng `lightColors` / `darkColors`.
- `@schedule-x/events-service` — `set` để thay event sau khi query về.
- `temporal-polyfill` — `Temporal` trên trình duyệt chưa có API này.

**Kết quả mong đợi:** `package.json` của `web` có các gói trên. Chưa có trang mới.

**Ý nghĩa:** Lịch là thư viện vẽ. Luật sinh buổi vẫn chỉ ở API.

```bash
git add web/package.json web/package-lock.json
git commit -m "bai-10 buoc-1: cai schedule-x"
```

### Bước 2: Đổi buổi thành event

**Mục đích:** Một hàm thuần map JSON API sang event Schedule-X, kèm bảng màu tám token.

Tạo `web/src/components/schedule/map-sessions.ts`:

```typescript
import { Temporal } from 'temporal-polyfill';

export const CLASS_ZONE = 'Asia/Ho_Chi_Minh';

export type SessionOnCalendar = {
  id: number;
  topic: string | null;
  startsAt: string;
  endsAt: string;
  status: 'upcoming' | 'live' | 'done' | 'rested';
  note: string | null;
  class: { id: number; name: string; color: string };
};

const PALETTE: Record<string, { main: string; container: string; onContainer: string }> = {
  blue: { main: '#2563eb', container: '#dbeafe', onContainer: '#1e3a8a' },
  cyan: { main: '#0891b2', container: '#cffafe', onContainer: '#164e63' },
  amber: { main: '#d97706', container: '#fef3c7', onContainer: '#78350f' },
  red: { main: '#dc2626', container: '#fee2e2', onContainer: '#7f1d1d' },
  green: { main: '#16a34a', container: '#dcfce7', onContainer: '#14532d' },
  purple: { main: '#7c3aed', container: '#ede9fe', onContainer: '#4c1d95' },
  pink: { main: '#db2777', container: '#fce7f3', onContainer: '#831843' },
  gray: { main: '#4b5563', container: '#f3f4f6', onContainer: '#1f2937' },
};

export function classCalendars() {
  return Object.fromEntries(
    Object.entries(PALETTE).map(([token, colors]) => [
      token,
      { colorName: token, lightColors: colors, darkColors: colors },
    ]),
  );
}

export function toCalendarEvents(sessions: SessionOnCalendar[]) {
  return sessions.map((session) => ({
    id: String(session.id),
    title: session.topic ? `${session.class.name} · ${session.topic}` : session.class.name,
    start: Temporal.Instant.from(session.startsAt).toZonedDateTimeISO(CLASS_ZONE),
    end: Temporal.Instant.from(session.endsAt).toZonedDateTimeISO(CLASS_ZONE),
    calendarId: PALETTE[session.class.color] ? session.class.color : 'gray',
    status: session.status,
    note: session.note,
    classId: session.class.id,
  }));
}
```

Giải thích từng dòng:

- `import { Temporal } from 'temporal-polyfill';` — dùng bản polyfill ngay cả khi một trình duyệt đã có `Temporal`, để hành vi giống nhau trên máy học viên.
- `export const CLASS_ZONE = 'Asia/Ho_Chi_Minh';` — một hằng cho mọi chỗ đổi giờ của lịch. Sản phẩm giai đoạn này dạy theo giờ Việt Nam.
- `export type SessionOnCalendar = {` — phần JSON mình thực sự đọc. Không cần cả entity.
- `id: number;` — id buổi, sẽ thành chuỗi vì Schedule-X nhận `string` hoặc `number`, và mình dùng chuỗi cho `Sheet`.
- `topic: string | null;` — chủ đề, có thể trống.
- `startsAt: string;` — ISO UTC từ API.
- `endsAt: string;` — ISO UTC.
- `status: ...` — bốn trạng thái bài 08, để vẽ badge.
- `note: string | null;` — lý do nghỉ, hiện trong Sheet.
- `class: { id: number; name: string; color: string };` — join bài 08 đã trả lớp. Token màu là `color`, không phải `colorToken`.
- `const PALETTE` — tám màu cố định, cùng tập `@IsIn` của bài 05. `main` là viên màu, `container` là nền event, `onContainer` là chữ.
- `export function classCalendars() {` — object `calendars` của Schedule-X. Khóa object là `calendarId`.
- `return Object.fromEntries(` — đổi mảng cặp thành object.
- `Object.entries(PALETTE).map(...)` — mỗi token một lịch con.
- `colorName: token` — Schedule-X dùng tên này trong biến CSS. Token của mình đã là chữ thường, đúng yêu cầu của thư viện.
- `lightColors` và `darkColors` — cùng bộ, để đổi theme không mất màu lớp. Có thể tinh chỉnh `darkColors` sau; bài này ưu tiên đúng token.
- `export function toCalendarEvents(sessions: SessionOnCalendar[]) {` — hàm thuần, gọi trong `useMemo`.
- `return sessions.map((session) => ({` — một buổi, một event.
- `id: String(session.id),` — chuỗi ổn định.
- `title: ...` — tên lớp, thêm chủ đề khi có. Dấu `·` ngăn hai phần, không phải logic.
- `start: Temporal.Instant.from(session.startsAt).toZonedDateTimeISO(CLASS_ZONE),` — parse UTC rồi chiếu sang lịch Việt Nam. `12:00Z` thành 19:00 cùng ngày ở ICT.
- `end: ...` — cùng cách cho giờ kết thúc. Không dùng `Temporal.PlainDate`: buổi có giờ, không phải cả ngày.
- `calendarId: PALETTE[session.class.color] ? session.class.color : 'gray',` — token lạ (dữ liệu cũ) rơi về xám, khỏi event không màu vì thiếu lịch con.
- `status`, `note`, `classId` — field thêm. Schedule-X giữ field lạ trên event để `onEventClick` đọc, không cần bảng tra riêng.
- `}));` — đóng map.

**Kết quả mong đợi:** Chưa vẽ. Trong đầu: buổi `startsAt` = `2026-11-24T12:00:00.000Z`, `color` = `blue`, thì `start` là 19:00 ngày 24/11 tại `Asia/Ho_Chi_Minh` và `calendarId` là `blue`.

**Ý nghĩa:** Màu đi một đường: cột `classes.color` → JSON → `calendarId` → `lightColors`. Không có chỗ thứ hai tự chọn màu theo trạng thái. Trạng thái là badge, không phải màu nền, để màu lớp vẫn là cách nhận lớp.

```bash
git add web/src/components/schedule/map-sessions.ts
git commit -m "bai-10 buoc-2: map buoi sang event"
```

### Bước 3: Component lịch dùng chung

**Mục đích:** Một component cho trang lịch tổng và cho tab của một lớp.

Tạo `web/src/components/schedule/schedule-calendar.tsx`:

```tsx
'use client';

import { useEffect, useMemo, useState } from 'react';
import { useQuery } from '@tanstack/react-query';
import { ScheduleXCalendar, useCalendarApp } from '@schedule-x/react';
import { createViewMonthGrid, createViewWeek } from '@schedule-x/calendar';
import { createEventsServicePlugin } from '@schedule-x/events-service';
import 'temporal-polyfill/global';
import '@schedule-x/theme-default/dist/index.css';
import { Temporal } from 'temporal-polyfill';
import { CLASS_ZONE, classCalendars, toCalendarEvents, type SessionOnCalendar } from './map-sessions';

export function ScheduleCalendar({ classId }: { classId?: number }) {
  const [range, setRange] = useState(() => currentWeekRange());
  const [hidden, setHidden] = useState<string[]>([]);
  const [selected, setSelected] = useState<string | null>(null);
  const eventsService = useState(() => createEventsServicePlugin())[0];

  const query = useQuery({
    queryKey: ['sessions', range.from, range.to, classId ?? 'all'],
    queryFn: async () => {
      const params = new URLSearchParams({ from: range.from, to: range.to });
      if (classId !== undefined) params.set('classId', String(classId));
      const res = await fetch(`/api/sessions?${params}`, { credentials: 'include' });
      const body = await res.json();
      if (!res.ok) throw new Error(body.error?.message ?? 'Không tải được lịch');
      return body.data as SessionOnCalendar[];
    },
  });

  const events = useMemo(() => {
    const all = toCalendarEvents(query.data ?? []);
    return all.filter((event) => !hidden.includes(event.calendarId));
  }, [query.data, hidden]);

  const calendar = useCalendarApp({
    views: [createViewWeek(), createViewMonthGrid()],
    defaultView: 'week',
    timezone: CLASS_ZONE,
    calendars: classCalendars(),
    events,
    plugins: [eventsService],
    callbacks: {
      onRangeUpdate(next) {
        setRange({
          from: next.start.toInstant().toString(),
          to: next.end.toInstant().toString(),
        });
      },
      onEventClick(event) {
        setSelected(String(event.id));
      },
    },
  });

  useEffect(() => {
    eventsService.set(events);
  }, [events, eventsService]);

  const selectedSession = (query.data ?? []).find((session) => String(session.id) === selected) ?? null;

  return (
    <div>
      <ClassFilters sessions={query.data ?? []} hidden={hidden} onToggle={(token) => {
        setHidden((current) => current.includes(token) ? current.filter((item) => item !== token) : [...current, token]);
      }} />
      {query.isError ? <p>Không tải được lịch</p> : null}
      <ScheduleXCalendar calendarApp={calendar} />
      <SessionSheet session={selectedSession} onClose={() => setSelected(null)} />
    </div>
  );
}

function currentWeekRange() {
  const now = Temporal.Now.zonedDateTimeISO(CLASS_ZONE);
  const start = now.subtract({ days: now.dayOfWeek - 1 }).startOfDay();
  const end = start.add({ days: 7 });
  return { from: start.toInstant().toString(), to: end.toInstant().toString() };
}
```

`ClassFilters` và `SessionSheet` viết ở phần 2. Để file này typecheck trước khi có hai component đó, hãy tạo hai file stub trả `null`.

Giải thích từng dòng:

- `'use client';` — hook, click, state.
- `import { Temporal } from 'temporal-polyfill';` — `currentWeekRange` dùng `Temporal.Now`. Import từ polyfill, không trông chờ `Temporal` global dù file cũng import `temporal-polyfill/global` cho Schedule-X.
- `useQuery` — tải đúng khung. `queryKey` có `from`, `to`, và `classId` hoặc `'all'`. Đổi tuần là key mới, không dùng cache của tuần trước cho tuần sau.
- `credentials: 'include'` — cookie phiên. Quên thì 401.
- `body.data as SessionOnCalendar[]` — interceptor bọc `{ data }`.
- `hidden` — token màu đang tắt, lọc trên mảng đã tải. Không gọi lại API khi tắt một lớp: dữ liệu của tuần đã ở máy.
- `toCalendarEvents` rồi `filter` — event của lớp bị ẩn không đưa vào lưới.
- `useCalendarApp` — tạo app lịch một lần. `views` chỉ tuần và tháng lưới.
- `timezone: CLASS_ZONE` — trục giờ của lưới là Việt Nam. Nếu bản thư viện bạn cài đặt tên option khác, đối chiếu trang cấu hình Schedule-X của đúng version và giữ ý: trục giờ là `Asia/Ho_Chi_Minh`.
- `calendars: classCalendars()` — tám token.
- `plugins: [eventsService]` — để `set` có hiệu lực.
- `onRangeUpdate` — người dùng bấm tuần sau. `start` và `end` là `ZonedDateTime`. `toInstant().toString()` ra ISO UTC cho query `from`/`to` của API, đúng overlap bài 08.
- `onEventClick` — nhớ id buổi, không điều hướng.
- `useEffect` + `eventsService.set(events)` — lần query đầu và mỗi lần invalidate đều đẩy event mới vào lưới. Mảng `events` lúc tạo `useCalendarApp` chỉ là lần đầu; thư viện không theo React state nếu không `set`.
- `currentWeekRange` — thứ Hai đến thứ Hai theo lịch Việt Nam. `dayOfWeek` của Temporal: thứ Hai là 1. `startOfDay` rồi `add({ days: 7 })` là khung nửa mở, khớp `startsAt < to`.
- `ClassFilters` / `SessionSheet` — component cùng thư mục, phần tiếp.

**Kết quả mong đợi:** Trang chưa gắn component thì chưa thấy gì. Typecheck: nếu `onRangeUpdate` báo `start` không có `toInstant`, bạn đang ở view cả-ngày; tuần có giờ thì `start` là `ZonedDateTime`. Đọc kiểu trong `node_modules` nếu cần và lấy instant từ đúng field tài liệu của bản đã cài.

**Ý nghĩa:** Một component, hai chỗ dùng. Lịch tổng không truyền `classId`. Tab lớp truyền `classId`. Sửa UI một file.

```bash
git add web/src/components/schedule/schedule-calendar.tsx
git commit -m "bai-10 buoc-3: component lich dung chung"
```

Phần tiếp: [Bài 10 – phần 2](./bai-10-ui-lich01.md) (trang, bộ lọc, ngăn chi tiết, nghỉ và sửa).
