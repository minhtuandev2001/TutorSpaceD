# Bài 10 – UI lịch (tiếp)

> Phần này nối [Bài 10 – phần 1](./bai-10-ui-lich.md). Component lịch đã tải event. Phần này thêm bộ lọc, ngăn chi tiết, và hai trang dùng chung component.

---

## Phần 2 – Thực hành (tiếp)

### Bước 4: Lọc lớp trên chính mảng event

**Mục đích:** Tắt một lớp thì buổi của lớp đó biến khỏi lưới, không gọi API lần nữa.

Tạo `web/src/components/schedule/class-filters.tsx`:

```tsx
'use client';

import type { SessionOnCalendar } from './map-sessions';

export function ClassFilters({
  sessions,
  hidden,
  onToggle,
}: {
  sessions: SessionOnCalendar[];
  hidden: string[];
  onToggle: (token: string) => void;
}) {
  const classes = new Map<string, { token: string; name: string }>();
  for (const session of sessions) {
    classes.set(session.class.color, { token: session.class.color, name: session.class.name });
  }
  return (
    <div>
      {[...classes.values()].map((item) => (
        <button key={item.token} type="button" onClick={() => onToggle(item.token)} aria-pressed={!hidden.includes(item.token)}>
          {item.name}
        </button>
      ))}
    </div>
  );
}
```

Giải thích từng dòng:

- `'use client';` — nút bấm.
- `sessions` — buổi của khung đang xem, chưa lọc.
- `hidden` — token đang tắt.
- `onToggle` — cha (`ScheduleCalendar`) sửa state `hidden`. Component này không tự giữ danh sách tắt, để một nguồn sự thật.
- `new Map` — một lớp một nút. Nhiều buổi cùng màu (cùng lớp) không sinh nhiều nút. Khóa map là token màu. Hai lớp cùng token màu sẽ đè nhau trên map: palette cố ý cho mỗi lớp một token khác nhau lúc tạo lớp. Nếu hai lớp cùng token, hãy khóa map bằng `class.id` và truyền id vào filter — bài này khóa bằng màu vì màu chính là `calendarId`.
- `classes.set(session.class.color, ...)` — lần sau cùng màu thì ghi đè, vẫn một nút.
- `aria-pressed={!hidden.includes(item.token)}` — nút đang "bật" khi token không nằm trong `hidden`. Người dùng trợ năng biết lớp đang hiện.
- `onClick={() => onToggle(item.token)}` — cha thêm hoặc bỏ token.

**Kết quả mong đợi:** Tuần có hai lớp thì hai nút. Tắt một nút, event màu đó mất, network không có request mới (lọc trong `useMemo` của phần 1).

**Ý nghĩa:** Lọc hiển thị là việc của máy người dùng. API vẫn trả đủ buổi người đó được xem; ẩn lớp không phải là phân quyền.

```bash
git add web/src/components/schedule/class-filters.tsx
git commit -m "bai-10 buoc-4: loc lop tren lich"
```

### Bước 5: Ngăn chi tiết, sửa và nghỉ

**Mục đích:** Bấm buổi thì sửa giờ hoặc nghỉ ngay tại lịch, gọi API bài 08 và 09, rồi làm mới cache.

Tạo `web/src/components/schedule/session-sheet.tsx`. Dùng `Sheet` của shadcn (`web/src/components/ui/sheet.tsx`) nếu bài 05 đã thêm; chưa có thì `npx shadcn@latest add sheet` trong `web/`.

```tsx
'use client';

import { useMutation, useQueryClient } from '@tanstack/react-query';
import { useState } from 'react';
import { Sheet, SheetContent, SheetHeader, SheetTitle } from '@/components/ui/sheet';
import type { SessionOnCalendar } from './map-sessions';

const LABEL = { upcoming: 'Sắp diễn ra', live: 'Đang diễn ra', done: 'Đã xong', rested: 'Nghỉ' } as const;

export function SessionSheet({ session, onClose }: { session: SessionOnCalendar | null; onClose: () => void }) {
  const queryClient = useQueryClient();
  const [note, setNote] = useState('');
  const [message, setMessage] = useState<string | null>(null);

  const refresh = async () => {
    setMessage(null);
    await queryClient.invalidateQueries({ queryKey: ['sessions'] });
    onClose();
  };

  const rest = useMutation({
    mutationFn: async () => {
      const res = await fetch(`/api/sessions/${session!.id}/rest`, {
        method: 'PATCH',
        credentials: 'include',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ note }),
      });
      const body = await res.json();
      if (!res.ok) throw new Error(body.error?.message ?? 'Không nghỉ được buổi');
    },
    onSuccess: refresh,
    onError: (error: Error) => setMessage(error.message),
  });

  if (!session) return null;

  return (
    <Sheet open onOpenChange={(open) => { if (!open) onClose(); }}>
      <SheetContent>
        <SheetHeader>
          <SheetTitle>{session.class.name}</SheetTitle>
        </SheetHeader>
        <p>{LABEL[session.status]}</p>
        <p>{new Date(session.startsAt).toLocaleString('vi-VN', { timeZone: 'Asia/Ho_Chi_Minh' })}</p>
        <p>{session.topic ?? 'Chưa có chủ đề'}</p>
        {session.note ? <p>{session.note}</p> : null}
        {session.status === 'live' ? <span>Đang diễn ra</span> : null}
        <label>
          Lý do nghỉ
          <textarea value={note} onChange={(event) => setNote(event.target.value)} />
        </label>
        {message ? <p>{message}</p> : null}
        <button type="button" disabled={note.trim().length < 3 || rest.isPending} onClick={() => rest.mutate()}>
          Nghỉ buổi
        </button>
        <button type="button" disabled>
          Vào phòng học
        </button>
      </SheetContent>
    </Sheet>
  );
}
```

Giải thích từng dòng:

- `LABEL` — chữ trên badge. Màu nền event vẫn là màu lớp; chữ trạng thái nằm riêng để khỏi lấy mất màu lớp.
- `session === null` thì `return null` — không mở Sheet. Cha truyền `null` khi chưa chọn.
- `Sheet open` — mở khi component được render với một buổi. Đóng thì `onOpenChange` gọi `onClose`, cha xóa id đang chọn.
- `toLocaleString` với `timeZone: 'Asia/Ho_Chi_Minh'` — dòng chữ giờ không phụ thuộc múi giờ máy. Cùng một quy ước với lưới Schedule-X.
- `useMutation` gọi `PATCH /api/sessions/:id/rest` — đúng route bài 09, body chỉ có `note`. Không gửi `status` cho client tự đặt.
- `note.trim().length < 3` — khóa nút cho khớp `@MinLength(3)`. Server vẫn từ chối nếu ai đó gọi thẳng API.
- `invalidateQueries({ queryKey: ['sessions'] })` — mọi khung tuần/tháng đang cache tải lại. Badge `live` sau job cũng hiện khi query refetch (mở lại tuần, hoặc `refetchOnWindowFocus` mặc định của TanStack Query).
- Nút "Vào phòng học" `disabled` — bài 17 mới gắn LiveKit. Để nút đây để chỗ đó không phải thiết kế lại Sheet.
- Buổi `rested` hiện `note` — tooltip riêng không cần nếu Sheet đã hiện lý do. Trên event, thêm class CSS mờ khi `status === 'rested'` trong `toCalendarEvents` bằng field `_options` nếu bản Schedule-X của bạn hỗ trợ; không hỗ trợ thì chữ "Nghỉ" trong Sheet là đủ cho bài này. Buổi `done` đọc là "Đã xong". Buổi `live` có dòng "Đang diễn ra".

Sửa giờ: một form nhỏ cùng Sheet, hai input `datetime-local`, gửi `PATCH /api/sessions/:id/reschedule` với `startsAt` và `endsAt` đã `toISOString()` như bài 08, kèm `note` bắt buộc. Dùng lại `assert` lỗi từ `body.error.message`. Sau thành công, cùng hàm `refresh`.

**Kết quả mong đợi:** Bấm buổi, thấy tên lớp và 19:00 theo giờ Việt Nam. Nghỉ với lý do ngắn hơn 3 ký tự thì nút tắt. Nghỉ đủ lý do: buổi thành `rested` trên API, Sheet đóng, lưới tải lại và buổi vẫn nằm ở đó (GET không ẩn buổi nghỉ) với chữ trạng thái nghỉ. Sửa giờ 30 phút: buổi nhảy sang ô mới.

**Ý nghĩa:** Nghỉ và dời là việc nhìn lịch mà làm, không phải việc mở một mục menu khác. Cache theo khung nên tuần bên cạnh không bị kéo về vô cớ, nhưng invalidate prefix `sessions` làm mới tuần đang mở.

```bash
git add web/src/components/schedule/session-sheet.tsx
git commit -m "bai-10 buoc-5: ngan chi tiet nghi va doi"
```

### Bước 6: Trang lịch tổng và tab lớp

**Mục đích:** Hai nơi, một component.

`web/src/app/tutor/calendar/page.tsx`:

```tsx
import { ScheduleCalendar } from '@/components/schedule/schedule-calendar';

export default function TutorCalendarPage() {
  return (
    <main>
      <h1>Lịch</h1>
      <ScheduleCalendar />
    </main>
  );
}
```

Giải thích từng dòng:

- `import { ScheduleCalendar }` — component client. Trang này là Server Component chỉ để đặt tiêu đề; lịch tự fetch vì nó là client.
- `<ScheduleCalendar />` — không truyền `classId`. API trả mọi lớp gia sư này dạy, trong khung tuần.
- `<h1>Lịch</h1>` — tiêu đề trang lịch tổng.

Trong tab Lịch của `web/src/app/tutor/classes/[id]/page.tsx`, thay placeholder bài 05 bằng `<ScheduleCalendar classId={Number(id)} />`. Thêm nút dẫn tới dialog tạo buổi bài 08 và, nếu muốn tạo chuỗi, một form gọi `POST /api/sessions/rules` với các field bài 09 (thứ, giờ, số buổi, timezone mặc định `Asia/Ho_Chi_Minh`). Form chuỗi nằm trong tab lớp vì chuỗi luôn thuộc một lớp, không thuộc lịch tổng.

**Kết quả mong đợi:** `/tutor/calendar` hiện tuần hiện tại, buổi 19:00 đúng hàng 19, màu đúng token lớp. Tắt một lớp trên chip thì màu đó mất. `/tutor/classes/1` tab Lịch chỉ buổi của lớp 1. Cookie học sinh mở `/tutor/calendar` bị layout bài 04 đẩy về khu học sinh; nếu bạn thêm trang `/student/calendar` thì cùng component, API tự lọc theo role.

Đổi giờ máy sang UTC rồi tải lại: buổi vẫn ở 19:00 trên lưới, vì cả `timezone` của Schedule-X và `toZonedDateTimeISO('Asia/Ho_Chi_Minh')` không đọc múi giờ máy.

**Ý nghĩa:** Lịch tổng là lịch lớp cộng thêm "mọi lớp của tôi". Không viết hai bộ vẽ.

```bash
git add web/src/app/tutor/calendar web/src/app/tutor/classes
git commit -m "bai-10 buoc-6: trang lich va tab lop"
```

`git tag bai-10` khi trạm giai đoạn B đúng: tạo chuỗi T3–T5 19:00, dời một buổi, nghỉ một buổi, lịch tổng đúng chỗ và đúng màu.

## Tiêu chí hoàn thành

- [ ] Tuần và tháng hiện đúng buổi, 19:00 ICT nằm ở hàng 19 kể cả khi máy đặt UTC.
- [ ] Màu event là màu lớp. Tắt một lớp thì chỉ mất buổi lớp đó, không refetch.
- [ ] Bấm buổi mở Sheet, nghỉ và dời gọi đúng API, lưới cập nhật.
- [ ] Tab lịch của lớp dùng `ScheduleCalendar` với `classId`.
- [ ] Buổi `live` sau job hiện chữ "Đang diễn ra" khi query tải lại.

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-10.md`](./tra-loi/bai-10.md).

```bash
git add docs/tra-loi/bai-10.md
git commit -m "bai-10 buoc-7: tra loi cau hoi"
```

1. Tự vẽ lưới tuần tốn công ở những việc nào mà Schedule-X đã làm? Việc nào của TutorSpaceD vẫn phải tự viết?
2. Token màu đi từ cột nào tới `calendarId`? Vì sao trạng thái buổi không được sơn thành màu nền?
3. Query key lịch gồm những phần nào? Vì sao `invalidateQueries({ queryKey: ['sessions'] })` làm mới tuần đang xem mà không cần biết `from`/`to`?
4. Sheet hơn một trang `/sessions/[id]` ở điểm nào khi gia sư đang nhìn cả tuần?
