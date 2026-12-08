# Bài 17 – Video và audio trong phòng học

**Mục tiêu:** từ lịch, gia sư và học sinh mở một trang phòng theo buổi. Gia sư có hình và tiếng. Học sinh **nghe và thấy** gia sư, không publish cam/mic. Mất mạng vài giây thì phòng tự nối lại.

```
  Lịch (bài 10) ──link──► /tutor/room/[sessionId]   (Server Component)
                              │ fetch nội bộ, chuyển cookie
                              ▼
                         POST /api/sessions/:id/room-token   (Nest, bài 16)
                              │ { data: { token, url } }
                              ▼
                         RoomClient ('use client')
                              │
                              ▼
                         LiveKit SFU  wss://live...
```

Trang test `web/src/app/room-test` của bài 16 không còn là đường vào. Quyền vẫn là token ở `api/`. UI ở `web/`.

**Mục tài liệu:** [LiveKit](./glossary/05-realtime-webrtc.md#7-livekit), [Zustand](./glossary/02-frontend.md).

---

## Phần 1 – Lý thuyết

### 1.1. Subscribe và publish là hai việc

Vào phòng, client làm hai hướng:

- **Publish:** gửi track từ mic, cam, hoặc màn hình lên SFU. Cần `canPublish: true` trong JWT.
- **Subscribe:** nhận track người khác. Cần `canSubscribe: true`.

Học sinh học được khi subscribe thành công. Publish không phải điều kiện để nghe giảng. Prop `audio={true}` của `<LiveKitRoom>` nghĩa là **bật mic và publish ngay khi nối**, không phải "được phép nghe". Token học sinh `canPublish: false` mà vẫn `audio={true}` thì lúc connect xin publish, LiveKit từ chối, cả phòng có thể fail. Bài này để học sinh `audio={false}` và `video={false}`.

Gia sư thì cả hai `true`: lớp cần thấy mặt và nghe tiếng ngay, không thêm một cú click.

### 1.2. Server Component và client component

| Việc | Chỗ chạy | Vì sao |
| --- | --- | --- |
| Biết user đã đăng nhập, buổi có tồn tại không | Server Component, `fetch` tới Nest kèm cookie | Không có `getUserMedia` ở đây. 401 thì redirect `/login` trước khi tải SDK media |
| Giữ WebRTC, vẽ tile, nghe `RoomEvent` | Client Component `'use client'` | `RTCPeerConnection` chỉ có trên trình duyệt |

Token có thể lấy ở server (một lần đầu) rồi đưa xuống prop. Lần xin lại khi rớt mạng làm ở client, cùng endpoint, `credentials: 'include'`. Một hàm `fetchRoomToken`, hai nơi gọi.

### 1.3. Một store cho nút và tile

Nút mic và icon trên tile không mỗi nơi một `useState`. Lệch một nhịp là "nút đang tắt nhưng tile vẫn có vạch sóng". Zustand giữ trạng thái **của giao diện phòng** (mic, cam, share, khóa, giơ tay, danh sách người). LiveKit vẫn là sự thật của track. Store được **ghi lại** khi LiveKit báo track đổi, rồi UI chỉ đọc store.

`useState` trong `RoomClient` đủ cho một nút. Không đủ khi tile, toolbar, và (bài 21) hàng đợi giơ tay cùng đọc. Đó là lý do chọn Zustand từ plan, không phải vì Zustand "mới hơn".

### 1.4. Reconnect không phải reload

`RoomEvent.Reconnecting` bắn khi WebSocket signaling đứt và SDK đang thử lại (đổi wifi, 4G chớp). `RoomEvent.Reconnected` bắn khi signaling trở lại. Trong khoảng đó đừng `location.reload()`: reload xin lại quyền cam và xóa state bảng trắng sau này.

Token hết hạn là chuyện khác: server từ chối JWT. SDK không tự gọi API Nest của bạn. Client phải `POST room-token` lần nữa và đưa chuỗi mới vào `LiveKitRoom`.

### 1.5. Simulcast

Gia sư gửi vài lớp chất lượng (thấp / trung / cao). SFU chuyển lớp thấp cho học sinh mạng yếu. Bật ở `publishDefaults.simulcast` trên phòng của người **publish** (gia sư). Học sinh không publish thì cờ này không tốn băng thông của các em.

---

## Phần 2 – Thực hành

`livekit-client` và `@livekit/components-react` đã cài trong `web/` ở bài 16. Zustand:

```bash
cd web
npm i zustand
```

---

### Bước 1: Tên trên token và hàm xin token ở web

**Mục đích:** tile có tên người, không hiện `user-12`. Mọi lần xin token đi qua một hàm.

Sửa options của `AccessToken` trong `RoomTokenService` (bài 16): thêm `name`. Repository lấy `users.full_name` của `user.id`.

```typescript
identity: `user-${user.id}`,
name: fullName,
ttl: 60 * 60 * 4,
```

`fullName` là chuỗi từ cột `full_name`. LiveKit đưa `name` vào participant; UI đọc `participant.name`.

`web/src/lib/room-token.ts`:

```typescript
export type RoomToken = { token: string; url: string };

export async function fetchRoomToken(sessionId: number): Promise<RoomToken> {
  const res = await fetch(`/api/sessions/${sessionId}/room-token`, {
    method: 'POST',
    credentials: 'include',
  });
  const body: unknown = await res.json();
  if (!res.ok) {
    const message =
      body && typeof body === 'object' && 'error' in body
        ? String((body as { error?: { message?: string } }).error?.message ?? 'Không vào được phòng')
        : 'Không vào được phòng';
    throw new Error(message);
  }
  const data = (body as { data?: RoomToken }).data;
  if (!data?.token || !data.url) throw new Error('Token không đúng dạng');
  return data;
}
```

Giải thích từng dòng:

- **`/api/sessions/...`**
  Cùng origin với trang Next. Rewrite bài 01 chuyển sang Nest. Không gọi `wss` ở hàm này.

- **`credentials: 'include'`**
  Gửi cookie httpOnly. Thiếu thì Nest 401 dù bạn đang xem UI đã đăng nhập.

- **Đọc `body.data`**
  Interceptor bọc `{ data }`. Đọc `body.token` sẽ luôn thiếu.

- **`throw new Error(message)`**
  UI bắt và hiện câu tiếng Việt từ API (`Bạn không thuộc lớp`, `Buổi học đã kết thúc`). Không nuốt 403 thành phòng trống.

**Kết quả mong đợi:** từ console trình duyệt trên trang đã đăng nhập, `fetchRoomToken(id)` trả `{ token, url }`. Payload JWT (phần giữa, base64url) có `"name":"..."` .

**Ý nghĩa:** web không ký token. Web chỉ biết URL của API mình.

```bash
git add api/src/modules/room web/src/lib/room-token.ts web/package.json web/package-lock.json
git commit -m "bai-17 buoc-1: ham xin token va ten participant"
```

---

### Bước 2: Trang phòng

**Mục đích:** `/tutor/room/[sessionId]` và `/student/room/[sessionId]`. Server chặn người chưa đăng nhập. Client nối LiveKit.

`web/src/app/tutor/room/[sessionId]/page.tsx`:

```tsx
import { cookies } from 'next/headers';
import { notFound, redirect } from 'next/navigation';
import { RoomClient } from '@/components/room/room-client';

export default async function TutorRoomPage({
  params,
}: {
  params: Promise<{ sessionId: string }>;
}) {
  const { sessionId } = await params;
  const id = Number(sessionId);
  if (!Number.isInteger(id)) notFound();

  const jar = await cookies();
  if (!jar.get('access_token')) redirect('/login');

  const res = await fetch(`${process.env.API_INTERNAL_URL}/api/sessions/${id}/room-token`, {
    method: 'POST',
    headers: { cookie: jar.toString() },
    cache: 'no-store',
  });
  if (res.status === 401) redirect('/login');
  if (res.status === 403 || res.status === 404) notFound();
  if (!res.ok) throw new Error('Không xin được token phòng');

  const body = (await res.json()) as { data: { token: string; url: string } };
  return <RoomClient sessionId={id} role="tutor" initialToken={body.data.token} initialUrl={body.data.url} />;
}
```

Giải thích từng dòng:

- **`params` là `Promise`**
  Next 15: `params` bất đồng bộ. `await` trước khi đọc `sessionId`.

- **`cookies()` và `access_token`**
  Tên cookie đúng với bài 03. Server Component không thấy cookie nếu bạn chỉ kiểm tra trên client.

- **`API_INTERNAL_URL`**
  URL Nest mà process Next gọi được (bài 01, ví dụ `http://localhost:3001`). Không dùng URL công khai trong lúc SSR nếu hai process nói chuyện nội bộ. Biến này ở `web/.env`, không phải `NEXT_PUBLIC_` — trình duyệt không cần.

- **`headers: { cookie: jar.toString() }`**
  Nest nhận đúng cookie như trình duyệt. `fetch` phía server **không** tự gửi cookie của user.

- **`cache: 'no-store'`**
  Token không được cache ở tầng Next. Buổi sau sẽ nhận JWT cũ.

- **403/404 → `notFound()`**
  Không render phòng rồi mới hiện lỗi SDK. Trang 404 của Next là đủ cho "không thuộc lớp".

- **`role="tutor"`**
  Cùng `RoomClient` cho học sinh, khác prop. Trang student nằm ở `web/src/app/student/room/[sessionId]/page.tsx`, copy file này, đổi `role="student"`.

`web/src/components/room/room-client.tsx`:

```tsx
'use client';

import { LiveKitRoom, VideoConference } from '@livekit/components-react';
import '@livekit/components-styles';
import { useState } from 'react';
import { fetchRoomToken } from '@/lib/room-token';
import { ReconnectBanner } from './reconnect-banner';

type Props = {
  sessionId: number;
  role: 'tutor' | 'student';
  initialToken: string;
  initialUrl: string;
};

export function RoomClient({ sessionId, role, initialToken, initialUrl }: Props) {
  const [token, setToken] = useState(initialToken);
  const [url] = useState(initialUrl);
  const [error, setError] = useState<string | null>(null);
  const publish = role === 'tutor';

  async function refreshToken() {
    try {
      const next = await fetchRoomToken(sessionId);
      setToken(next.token);
      setError(null);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Mất quyền vào phòng');
    }
  }

  if (error) {
    return (
      <div className="p-6">
        <p>{error}</p>
        <button type="button" onClick={() => void refreshToken()}>
          Xin vào lại
        </button>
      </div>
    );
  }

  return (
    <LiveKitRoom
      token={token}
      serverUrl={url}
      connect
      audio={publish}
      video={publish}
      options={{
        publishDefaults: { simulcast: publish },
        dynacast: publish,
      }}
      onDisconnected={() => {
        void refreshToken();
      }}
      onError={(err) => setError(err.message)}
      data-lk-theme="default"
      style={{ height: '100dvh' }}
    >
      <ReconnectBanner />
      <VideoConference />
    </LiveKitRoom>
  );
}
```

Giải thích từng dòng:

- **`'use client'`**
  File này và mọi thứ nó import theo kiểu hook đều chạy trên trình duyệt. `page.tsx` không có dòng này.

- **`audio={publish}` và `video={publish}`**
  Chỉ gia sư publish lúc vào. Học sinh `false` / `false` dù các em vẫn subscribe track của gia sư qua `<VideoConference />`.

- **`simulcast: publish`**
  Bật khi có track để gửi. `dynacast` tạm dừng lớp chất lượng không ai xem, đỡ uplink của gia sư.

- **`onDisconnected` → `refreshToken`**
  Rớt hẳn (không chỉ reconnect nội bộ) thì xin JWT mới và đổi state `token`. `LiveKitRoom` nhận token mới và connect lại. Đừng `window.location.reload()`.

- **`onError`**
  Hiện message. Vòng lặp vô hạn bị chặn vì khi `error` khác null, component **không** render `LiveKitRoom` nữa, chỉ còn nút "Xin vào lại".

- **`<VideoConference />`**
  UI có sẵn để bạn có hình ngay bước này. Bước 4 thay bằng lưới tự vẽ. Giữ import style `@livekit/components-styles` kẻo control bar mất CSS.

`ReconnectBanner` viết ở bước 5; tạm tạo file trả `null` để bước này biên dịch, rồi thay ở bước 5.

Xóa hoặc ngừng link tới `app/room-test`.

**Kết quả mong đợi:** gia sư mở `/tutor/room/<id>` thấy `<VideoConference />` và hình của mình (trình duyệt hỏi quyền mic/cam). Học sinh mở `/student/room/<id>` thấy hình gia sư, trình duyệt **không** bắt buộc xin cam. Tài khoản ngoài lớp thấy 404. Chưa đăng nhập thì về `/login`.

**Ý nghĩa:** trang server từ chối sớm; SDK chỉ chạy khi đã có token hợp lệ.

```bash
git add web/src/app/tutor/room web/src/app/student/room web/src/components/room
git commit -m "bai-17 buoc-2: trang phong tutor va hoc sinh"
```

---

**Tiếp theo:** store, lưới tile, reconnect, nút trên lịch — [bai-17-video-audio01.md](./bai-17-video-audio01.md).
