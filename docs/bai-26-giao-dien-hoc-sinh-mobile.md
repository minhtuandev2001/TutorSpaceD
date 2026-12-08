# Bài 26 – Giao diện học sinh trên điện thoại

**Mục tiêu:** học sinh làm việc chính trên điện thoại. Mở app là thấy việc cần làm ngay. Nộp ảnh bài tối đa ba lần chạm. Lịch, phòng học, video và bảng trắng dùng được khi màn hình dọc, trên Chrome Android và Safari iOS.

```
 ┌─────────────────────────┐
 │ Buổi hôm nay    [Vào]   │  ← việc gấp nhất
 │ Bài đến hạn     [Nộp]   │
 │ Có gì mới               │
 │ Lịch tuần (thu gọn)     │
 ├─────────────────────────┤
 │ Chủ │ Bài │ Lịch │ Tôi  │  ← bottom tab
 └─────────────────────────┘
```

Gia sư vẫn dùng layout bàn phím và sidebar đã có. Bài này không thu sidebar của tutor thành bottom tab. Hai vai trò, hai nhịp tay.

Tailwind của dự án viết **mobile trước**: class không hậu tố là điện thoại. `md:` mới là màn rộng.

---

## Phần 1 – Lý thuyết

### 1.1. Học sinh mở app bằng một tay, trên 4G

Ba quy tắc dùng cho mọi màn học sinh:

| Quy tắc | Con số |
| --- | --- |
| Chữ đọc được khi cầm xa | cỡ chữ gốc 16px (`text-base`) |
| Nút bấm trúng bằng ngón cái | chiều cao tối thiểu 44px (`min-h-11`) |
| Một màn trả lời một câu | "Bây giờ tôi làm gì?" |

Bottom tab nằm ở vùng ngón cái với tới khi cầm máy một tay: Trang chủ, Bài tập, Lịch, Tài khoản. Sidebar thu vào nút hamburger giấu mất đường đi. Học sinh không đào menu để tìm "Nộp bài".

### 1.2. Trang chủ xếp theo việc sắp xảy ra

Thứ tự từ trên xuống:

1. Buổi học hôm nay, nếu có. Thẻ lớn, giờ bắt đầu, nút "Vào phòng". Nút chỉ bật từ 5 phút trước `startsAt` đến `endsAt`.
2. Bài đến hạn trong 24 giờ, viền đỏ. Nút "Nộp bài" ngay trên thẻ.
3. Thông báo chưa đọc, gộp một dòng: điểm mới, báo cáo mới.
4. Lịch bảy ngày, thu gọn, không phải calendar tháng của gia sư.

Buổi học đứng trên bài tập vì 19h phải vào phòng. Bài tập đứng trên lịch vì đó là việc còn làm được trước giờ học.

### 1.3. Ảnh vở phải nhỏ trước khi rời điện thoại

Ảnh camera 12 megapixel thường 5–15 MB. Trên 4G, upload chừng đó dễ quá thời gian chờ của request ký URL và của PUT lên R2. Trước khi xin presigned PUT (bài 07), trình duyệt vẽ lại ảnh lên canvas: cạnh dài tối đa 1600px, JPEG chất lượng 0.8. Bản chụp vở còn đọc được chữ, file còn khoảng vài trăm KB.

`browser-image-compression` làm việc đó. Nén trên server thì điện thoại vẫn phải đẩy 12 MB lên trước.

### 1.4. Safari và chiều cao thật

`100vh` trên iOS là chiều cao lúc thanh địa chỉ thu lại. Khi thanh hiện, đáy trang bị che, nút nộp nằm dưới vùng bấm. `100dvh` (dynamic viewport height) theo chiều cao đang thấy. Phòng học dùng `h-dvh`, không dùng `h-screen` cho khung chính.

Tab bị chuyển app thì trình duyệt tạm dừng JavaScript và có thể cắt WebRTC. LiveKit ở bài 17 đã reconnect. Trang phòng hiện một dòng: "Giữ màn hình mở trong lúc học".

---

## Phần 2 – Thực hành

---

### Bước 1: Khung bottom tab cho học sinh

**Mục đích:** mọi trang trong `/student` có cùng thanh dưới, và không kéo sidebar tutor sang.

`web/src/app/student/layout.tsx` giữ nguyên phần kiểm tra role (bài 04). Bọc children bằng một khung:

```tsx
export default function StudentLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="min-h-dvh bg-background pb-16 md:pb-0">
      {children}
      <StudentTabBar />
    </div>
  );
}
```

`web/src/components/student-tab-bar.tsx`:

```tsx
'use client';

import Link from 'next/link';
import { usePathname } from 'next/navigation';

const TABS = [
  { href: '/student', label: 'Trang chủ' },
  { href: '/student/assignments', label: 'Bài tập' },
  { href: '/student/calendar', label: 'Lịch' },
  { href: '/student/account', label: 'Tài khoản' },
] as const;

export function StudentTabBar() {
  const path = usePathname();
  return (
    <nav className="fixed inset-x-0 bottom-0 z-40 grid grid-cols-4 border-t bg-background md:hidden">
      {TABS.map((tab) => {
        const active = tab.href === '/student' ? path === '/student' : path.startsWith(tab.href);
        return (
          <Link
            key={tab.href}
            href={tab.href}
            className={`flex min-h-11 items-center justify-center text-sm ${active ? 'text-foreground' : 'text-muted-foreground'}`}
          >
            {tab.label}
          </Link>
        );
      })}
    </nav>
  );
}
```

Giải thích từng dòng:

- `min-h-dvh` — khung ít nhất bằng chiều cao đang thấy, kể cả khi Safari hiện thanh.
- `pb-16` — chừa đáy cho tab cố định, kẻo nội dung cuối bị tab đè. `md:pb-0` khi tab ẩn.
- `'use client'` — `usePathname` cần client. Layout server vẫn bọc được component client này.
- `TABS` — bốn đích, đúng mục 1.1. `as const` để `href` là literal, không phải `string` rộng.
- `fixed inset-x-0 bottom-0` — dính đáy viewport, không cuộn theo trang.
- `z-40` — trên nội dung, dưới dialog (`z-50` của shadcn) để hộp thoại không bị tab đè.
- `grid grid-cols-4` — bốn ô bằng nhau. Không cần đo chữ.
- `md:hidden` — từ breakpoint `md` trở lên thì ẩn tab. Màn rộng của học sinh (máy tính) dùng một hàng link trong header nếu bạn đã có; nếu chưa, thêm hàng đó ở `hidden md:flex` trong cùng layout. Điện thoại là mặc định của bài này.
- `tab.href === '/student' ? path === '/student'` — trang chủ chỉ sáng khi đúng `/student`. `startsWith('/student')` sẽ sáng tab chủ trên mọi trang con.
- `min-h-11` — 2.75rem = 44px, đúng cỡ ngón tay.
- `text-foreground` khi active — tab đang đứng khác màu tab còn lại. Không dựa vào mỗi icon.

**Kết quả mong đợi:** mở `/student` ở cửa sổ rộng 390px (DevTools). Thấy bốn mục dính đáy. Cuộn trang, tab không trôi. Mở dialog, tab nằm dưới lớp tối. Kéo rộng quá `md`, tab biến mất. Tài khoản tutor vào `/student` vẫn bị layout redirect như bài 04.

**Ý nghĩa:** điều hướng học sinh là một thành phần, không phải mỗi trang tự vẽ một menu.

```bash
git add web/src/app/student/layout.tsx web/src/components/student-tab-bar.tsx
git commit -m "bai-26 buoc-1: bottom tab cho hoc sinh"
```

---

### Bước 2: Trang chủ "hôm nay"

**Mục đích:** hai giây đầu nhìn trang là biết việc kế tiếp.

API gộp, để điện thoại không gọi bốn request lúc mở app. `GET /api/student/home`, `@Roles('student')`.

Repository (query trong repository, service chỉ ghép):

```typescript
async home(studentId: number, now: Date) {
  const sessions = await this.sessions.todayForStudent(studentId, now);
  const dueSoon = await this.assignments.dueWithinHours(studentId, now, 24);
  const unread = await this.notifications.countUnread(studentId);
  return { sessions, dueSoon, unread };
}
```

`todayForStudent` trả buổi `upcoming` hoặc `live` có `startsAt` rơi vào ngày local của `now` (cửa sổ từ 00:00 đến 24:00 theo `Asia/Ho_Chi_Minh`). Làm cửa sổ đó trong SQL bằng `timezone('Asia/Ho_Chi_Minh', starts_at)::date = timezone('Asia/Ho_Chi_Minh', :now)::date`. Đừng so sánh `toDateString()` của server UTC với ngày Việt Nam.

`dueWithinHours` trả bài học sinh được giao, chưa nộp (không có submission và không có quiz attempt đã nộp), `due_at` nằm giữa `now` và `now + 24 giờ`.

Trang `web/src/app/student/page.tsx` fetch home phía server, chuyển cookie.

Thẻ buổi:

```tsx
function SessionCard({ session, now }: { session: HomeSession; now: number }) {
  const openAt = new Date(session.startsAt).getTime() - 5 * 60_000;
  const closeAt = new Date(session.endsAt).getTime();
  const canJoin = now >= openAt && now <= closeAt;
  return (
    <article className="rounded-lg border p-4">
      <p className="text-sm text-muted-foreground">{session.className}</p>
      <h2 className="text-xl">{session.topic ?? 'Buổi học'}</h2>
      <p>{new Date(session.startsAt).toLocaleTimeString('vi-VN', { hour: '2-digit', minute: '2-digit' })}</p>
      {canJoin ? (
        <Link href={`/sessions/${session.id}/room`} className="mt-3 flex min-h-11 items-center justify-center rounded-md bg-foreground text-background">
          Vào phòng học
        </Link>
      ) : (
        <p className="mt-3 text-sm text-muted-foreground">Phòng mở trước giờ học 5 phút</p>
      )}
    </article>
  );
}
```

Giải thích từng dòng:

- `openAt` — trừ 5 phút, đơn vị milli giây. Cùng luật với nút vào phòng nếu bài 17 đã có; dùng chung một hằng `JOIN_EARLY_MS` nếu bạn đã đặt, đừng nhân đôi số magic ở hai file lâu dài. Bài này ghi số tại chỗ kèm giải thích để thấy rõ.
- `canJoin` — ngoài cửa sổ thì không render `Link`. Ẩn nút trên UI chưa đủ: API join phòng bài 17 phải từ chối cùng cửa sổ, kẻo học sinh sửa giờ client. Nếu bài 17 chưa kiểm, thêm điều kiện đó trong service cấp token.
- `text-xl` trên chủ đề — dòng cần đọc trước.
- `min-h-11` trên Link — cả thẻ chữ là vùng bấm, không chỉ dòng text cao 20px.
- Nhánh không `canJoin` — nói rõ vì sao chưa vào được. Một nút disabled không chữ thì học sinh bấm lại nhiều lần.

Thẻ bài đến hạn: viền `border-red-700` khi còn dưới 24 giờ (query đã lọc đúng nhóm này, nên thẻ nào cũng viền đỏ). Nút "Nộp bài" trỏ `/student/assignments/${id}/submit`.

Khối "Có gì mới": nếu `unread > 0`, một dòng `{unread} thông báo chưa đọc` trỏ trang thông báo bài 14.

Dưới cùng, bảy ngày: mỗi ngày một dòng, tên buổi hoặc "Trống". Không nhúng calendar gia sư.

**Kết quả mong đợi:** học sinh có buổi lúc 19:00. Lúc 18:50 thấy nút "Vào phòng học". Lúc 18:00 thấy câu "Phòng mở trước giờ học 5 phút" và không có link. Bài hạn trong 24 giờ đứng ngay dưới. Không có buổi, không có bài gấp: trang vẫn có lịch tuần, không một màn trắng.

**Ý nghĩa:** trang chủ là hàng đợi việc, sắp theo thời điểm, không phải bảng điều khiển đủ widget.

```bash
git add api/src web/src/app/student/page.tsx
git commit -m "bai-26 buoc-2: trang chu hoc sinh hom nay"
```

---

Phần tiếp (nộp ảnh ba lần chạm, phòng học dọc, kiểm thử máy thật): [bai-26-giao-dien-hoc-sinh-mobile01.md](./bai-26-giao-dien-hoc-sinh-mobile01.md).
