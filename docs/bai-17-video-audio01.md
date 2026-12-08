# Bài 17 (tiếp) – Tile, reconnect, nút trên lịch

Phần trước: [bai-17-video-audio.md](./bai-17-video-audio.md).

---

### Bước 3: Store Zustand

**Mục đích:** một nguồn cho toolbar và tile. Bài 18 và 21 ghi thêm vào đúng store này.

```bash
cd web
npm i zustand
```

Bỏ qua lệnh nếu bước 1 đã cài.

`web/src/stores/room-store.ts`:

```typescript
import { create } from 'zustand';

export type HandRow = { userId: number; name: string; at: number };

export type ParticipantView = {
  userId: number;
  name: string;
  role: 'tutor' | 'student' | 'unknown';
  micOn: boolean;
  camOn: boolean;
};

type RoomState = {
  micOn: boolean;
  camOn: boolean;
  sharing: boolean;
  locked: boolean;
  raisedHands: HandRow[];
  participants: ParticipantView[];
  setLocalMedia: (patch: Partial<Pick<RoomState, 'micOn' | 'camOn' | 'sharing'>>) => void;
  setLocked: (locked: boolean) => void;
  setRaisedHands: (raisedHands: HandRow[]) => void;
  setParticipants: (participants: ParticipantView[]) => void;
  reset: () => void;
};

const empty = {
  micOn: false,
  camOn: false,
  sharing: false,
  locked: false,
  raisedHands: [] as HandRow[],
  participants: [] as ParticipantView[],
};

export const useRoomStore = create<RoomState>((set) => ({
  ...empty,
  setLocalMedia: (patch) => set(patch),
  setLocked: (locked) => set({ locked }),
  setRaisedHands: (raisedHands) => set({ raisedHands }),
  setParticipants: (participants) => set({ participants }),
  reset: () => set(empty),
}));
```

Giải thích từng dòng:

- **`HandRow`**
  Hàng đợi giơ tay dùng ở bài 21. Khai báo sẵn để không thêm store thứ hai. `at` là `Date.now()` lúc giơ, để xếp thứ tự.

- **`ParticipantView`**
  Hình chiếu cho UI, không phải object LiveKit. `userId` tách từ identity `user-<id>`. Object LiveKit không đưa vào store: nó không serialize gọn và đổi tham chiếu liên tục.

- **`setLocalMedia`**
  Gộp mic/cam/share. Mỗi sự kiện track gọi một patch nhỏ.

- **`reset`**
  Khi rời trang phòng, xóa tay giơ và danh sách. Store Zustand sống ngoài route; quên `reset` thì vào buổi khác vẫn thấy tay của buổi trước.

**Kết quả mong đợi:** file không bị lỗi kiểu. Chưa có UI đọc store cũng được — bước 4 đọc.

**Ý nghĩa:** state phòng là client state, không nhét vào React Query (React Query dành cho dữ liệu API: lịch, bài tập).

```bash
git add web/src/stores/room-store.ts web/package.json web/package-lock.json
git commit -m "bai-17 buoc-3: zustand store phong hoc"
```

---

### Bước 4: Lưới tile tự vẽ

**Mục đích:** bỏ layout mặc định của `VideoConference` để tile khớp nền tối, và trạng thái mic/cam đi vào store.

`web/src/components/room/video-grid.tsx`:

```tsx
'use client';

import { useTracks, VideoTrack } from '@livekit/components-react';
import { Track } from 'livekit-client';
import { useEffect } from 'react';
import { useRoomStore, type ParticipantView } from '@/stores/room-store';

function userIdFromIdentity(identity: string): number {
  const n = Number(identity.replace('user-', ''));
  return Number.isInteger(n) ? n : 0;
}

export function VideoGrid() {
  const tracks = useTracks(
    [
      { source: Track.Source.Camera, withPlaceholder: true },
      { source: Track.Source.Microphone, withPlaceholder: true },
    ],
    { onlySubscribed: false },
  );
  const setParticipants = useRoomStore((s) => s.setParticipants);

  useEffect(() => {
    const byId = new Map<string, ParticipantView>();
    for (const t of tracks) {
      const p = t.participant;
      const prev = byId.get(p.identity) ?? {
        userId: userIdFromIdentity(p.identity),
        name: p.name || p.identity,
        role: 'unknown' as const,
        micOn: false,
        camOn: false,
      };
      if (t.source === Track.Source.Camera) {
        prev.camOn = !t.publication?.isMuted && t.publication != null;
      }
      if (t.source === Track.Source.Microphone) {
        prev.micOn = !t.publication?.isMuted && t.publication != null;
      }
      byId.set(p.identity, prev);
    }
    setParticipants([...byId.values()]);
  }, [tracks, setParticipants]);

  const people = useRoomStore((s) => s.participants);

  return (
    <ul className="grid grid-cols-2 gap-2 p-2 md:grid-cols-3">
      {people.map((person) => {
        const cam = tracks.find(
          (t) =>
            t.participant.identity === `user-${person.userId}` &&
            t.source === Track.Source.Camera &&
            t.publication?.track,
        );
        const initials = person.name.slice(0, 2).toUpperCase();
        return (
          <li key={person.userId} className="relative aspect-video bg-neutral-900">
            {person.camOn && cam?.publication?.track ? (
              <VideoTrack trackRef={cam} />
            ) : (
              <span className="absolute inset-0 grid place-items-center text-lg">{initials}</span>
            )}
            <span className="absolute bottom-1 left-1 text-xs">
              {person.name} {person.micOn ? 'mic' : 'mic tắt'}
            </span>
          </li>
        );
      })}
    </ul>
  );
}
```

Giải thích từng dòng:

- **`useTracks` với `withPlaceholder: true`**
  Người tắt cam vẫn có một ref để tile không biến mất. `onlySubscribed: false` để thấy chính mình (track local không đi vòng subscribe).

- **`useEffect` ghi store**
  LiveKit là nguồn. Store là bản sao cho UI. Không `setParticipants` trong render.

- **`isMuted`**
  Cam tắt và chưa publish đều không vẽ `<VideoTrack>`. Vẽ track muted thì ô đen, khó phân biệt với "chưa có cam".

- **Initials**
  Hai ký tự tên khi không có hình. Đủ để lớp nhìn danh sách khi mọi học sinh tắt cam.

- **Nhãn `mic` / `mic tắt`**
  Chữ, không icon lạ. Bài 21 thêm viền khi giơ tay, đọc `raisedHands` từ cùng store.

Trong `RoomClient`, thay `<VideoConference />` bằng `<VideoGrid />`. Thêm thanh nút cho gia sư, gọi API local participant:

```tsx
import { useLocalParticipant } from '@livekit/components-react';
import { useRoomStore } from '@/stores/room-store';

function TutorToggles() {
  const { localParticipant } = useLocalParticipant();
  const micOn = useRoomStore((s) => s.micOn);
  const camOn = useRoomStore((s) => s.camOn);
  const setLocalMedia = useRoomStore((s) => s.setLocalMedia);

  return (
    <div className="flex gap-2 p-2">
      <button
        type="button"
        onClick={() => {
          const next = !micOn;
          void localParticipant.setMicrophoneEnabled(next);
          setLocalMedia({ micOn: next });
        }}
      >
        {micOn ? 'Tắt mic' : 'Bật mic'}
      </button>
      <button
        type="button"
        onClick={() => {
          const next = !camOn;
          void localParticipant.setCameraEnabled(next);
          setLocalMedia({ camOn: next });
        }}
      >
        {camOn ? 'Tắt cam' : 'Bật cam'}
      </button>
    </div>
  );
}
```

Học sinh không render `TutorToggles` (`role === 'tutor'`). Đồng bộ ngược: nếu LiveKit tắt track (bài 18 mute từ server), `VideoGrid` cập nhật `participants`, nhưng `micOn` local có thể lệch. Trong `VideoGrid`, nếu identity là local, gọi thêm `setLocalMedia`. Lấy identity local bằng `useLocalParticipant` trong cùng effect hoặc một effect nhỏ trong `TutorToggles`:

```tsx
useEffect(() => {
  const sync = () => {
    setLocalMedia({
      micOn: localParticipant.isMicrophoneEnabled,
      camOn: localParticipant.isCameraEnabled,
    });
  };
  localParticipant.on('trackMuted', sync);
  localParticipant.on('trackUnmuted', sync);
  sync();
  return () => {
    localParticipant.off('trackMuted', sync);
    localParticipant.off('trackUnmuted', sync);
  };
}, [localParticipant, setLocalMedia]);
```

Giải thích ngắn: nút không được là nguồn duy nhất. Sự kiện track của chính mình ghi đè store, nên mute từ server (bài 18) đổi chữ trên nút.

**Kết quả mong đợi:** hai máy, gia sư bật/tắt cam, tile học sinh đổi giữa video và initials trong khoảng một giây. Nút gia sư đổi chữ cùng lúc. Học sinh không có nút bật cam.

**Ý nghĩa:** UI đọc store; store bám sự kiện LiveKit. Không có hai sự thật.

```bash
git add web/src/components/room web/src/stores/room-store.ts
git commit -m "bai-17 buoc-4: luoi video va nut mic cam"
```

---

### Bước 5: Banner reconnect

**Mục đích:** mất mạng khoảng 10 giây, không reload, rồi thấy hình lại.

`web/src/components/room/reconnect-banner.tsx`:

```tsx
'use client';

import { useRoomContext } from '@livekit/components-react';
import { RoomEvent } from 'livekit-client';
import { useEffect, useState } from 'react';

export function ReconnectBanner() {
  const room = useRoomContext();
  const [reconnecting, setReconnecting] = useState(false);

  useEffect(() => {
    const onIng = () => setReconnecting(true);
    const onEd = () => setReconnecting(false);
    room.on(RoomEvent.Reconnecting, onIng);
    room.on(RoomEvent.Reconnected, onEd);
    return () => {
      room.off(RoomEvent.Reconnecting, onIng);
      room.off(RoomEvent.Reconnected, onEd);
    };
  }, [room]);

  if (!reconnecting) return null;
  return (
    <p className="bg-amber-900 px-3 py-2 text-sm" role="status">
      Đang kết nối lại...
    </p>
  );
}
```

Giải thích từng dòng:

- **`useRoomContext`**
  Chỉ gọi được **bên trong** `<LiveKitRoom>`. Đặt banner ngoài thì không có room.

- **`RoomEvent.Reconnecting` / `Reconnected`**
  Đúng cặp sự kiện signaling của SDK. Không tự bịa tên event.

- **`room.off` trong cleanup**
  Strict mode của React gắn effect hai lần. Thiếu `off` thì một lần đứt mạng cộng dồn handler, banner kẹt.

- **`role="status"`**
  Trình đọc màn hình nhận câu trạng thái. Không cần icon.

Cách thử: DevTools → Network → Offline 10 giây → Online. Banner hiện rồi mất. Tile gia sư còn. Không cả trang trắng.

Nếu Offline quá lâu, SDK `Disconnected`. `onDisconnected` ở `RoomClient` xin token mới. Vẫn không reload.

**Kết quả mong đợi:** offline ~10s rồi online: banner, sau đó hình lại, URL không đổi.

**Ý nghĩa:** reconnect signaling là việc của SDK. Việc của bạn là nói cho người học biết, và xin lại token khi phiên chết hẳn.

```bash
git add web/src/components/room/reconnect-banner.tsx web/src/components/room/room-client.tsx
git commit -m "bai-17 buoc-5: banner khi livekit dang noi lai"
```

---

### Bước 6: Nút trên lịch

**Mục đích:** đường vào phòng là lịch bài 10, không phải gõ URL.

Trong drawer buổi (bài 10), nếu `status` là `upcoming` hoặc `live`, hiện link:

- gia sư: `/tutor/room/${session.id}`
- học sinh: `/student/room/${session.id}`

Dùng `<Link>` của Next. Không `POST` token ở drawer. Trang phòng tự xin. Một chỗ xử lý 403 (khóa phòng, bài 18) và 404.

Buổi `done` và `rested`: không có link. Xem lại chat và ảnh bảng là bài 19–20, không phải vào LiveKit.

**Kết quả mong đợi:** bấm từ lịch ra đúng trang phòng, token lấy một lần ở server của trang đó. Buổi đã `done` không có nút.

**Ý nghĩa:** lịch là điều hướng. Phòng là phiên media. Token không nằm trong state của lịch.

```bash
git add web/src
git commit -m "bai-17 buoc-6: nut vao phong tu lich"
```

---

### Bước 7: Câu trả lời

Xóa hẳn route `room-test` nếu còn. Viết `docs/tra-loi/bai-17.md`.

```bash
git add docs/tra-loi/bai-17.md web/src
git commit -m "bai-17 buoc-7: tra loi cau hoi video audio"
git tag bai-17
```

---

## Tiêu chí hoàn thành

- [ ] Vào phòng từ lịch; chưa đăng nhập thì về `/login`; ngoài lớp thì không render SDK.
- [ ] Gia sư bật/tắt mic và cam, tile đổi theo. Học sinh không publish lúc vào.
- [ ] Offline khoảng 10 giây rồi online: banner, rồi hình lại, không reload.
- [ ] Mất phiên hẳn thì `fetchRoomToken` chạy lại, cookie đi kèm.

## Câu hỏi kiểm tra

Trả lời trong [docs/tra-loi/bai-17.md](./tra-loi/bai-17.md).

1. Vì sao học sinh `audio={false}` và `video={false}` trên `<LiveKitRoom>`, dù các em cần nghe giảng? Đổi thành `true` khi token vẫn `canPublish: false` thì connect gặp chuyện gì?

2. Tile và nút mic cùng đọc Zustand, không mỗi nơi một `useState`. Kể một tình huống (có ở bài 18) mà hai `useState` lệch nhau.

3. `RoomEvent.Reconnecting` khác lần `onDisconnected` gọi `fetchRoomToken` thế nào? Sau `Reconnected` bạn có cần xin token mới không?

4. Token hết hạn giữa buổi 4 giờ. Ai phát hiện, hàm nào xin lại, cookie có đi theo không?

5. Vì sao drawer lịch không gọi `POST room-token` rồi mới `redirect`?
