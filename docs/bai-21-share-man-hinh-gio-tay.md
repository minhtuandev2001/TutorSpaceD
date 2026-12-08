# Bài 21 – Chia sẻ màn hình và giơ tay

**Mục tiêu:** gia sư chia sẻ màn hình (và tiếng máy nếu trình duyệt làm được). Học sinh giơ tay thành một hàng theo thời gian; gia sư mời nói hoặc bỏ qua. Giơ tay **không** ghi Postgres. Chat thì có.

```
  Nút share ──► localParticipant.setScreenShareEnabled
                    │ track ScreenShare
                    ▼
              VideoGrid nhường chỗ cho vùng share lớn

  Nút giơ tay ──emit hand:raise──► RoomGateway (RAM, có thứ tự)
                                      └── emit hands:update ──► Zustand raisedHands
```

**Mục tài liệu:** [LiveKit](./glossary/05-realtime-webrtc.md), Socket.io bài 18 và 20.

---

## Phần 1 – Lý thuyết

### 1.1. Share là một track, không phải một trang mới

LiveKit publish track nguồn `ScreenShare` (và có thể `ScreenShareAudio`). Người xem subscribe như cam. Layout đổi vì **nội dung** nhỏ (chữ, slide) cần diện tích, không phải vì có API layout riêng.

Quyền publish nguồn màn hình nằm trong JWT / `updateParticipant`:

| | `canPublishSources` |
| --- | --- |
| Gia sư | camera, mic, màn hình (bài 18, `tutorSources`) |
| Học sinh chưa được mời | mảng rỗng |
| Học sinh được mời nói | mic, và cam nếu bạn bật — **không** có màn hình, trừ khi bạn cố ý thêm `3` |

Học sinh gọi `setScreenShareEnabled(true)` khi grant không có nguồn `3`: SDK báo lỗi publish. Chặn ở LiveKit, không chỉ ẩn nút.

### 1.2. Tiếng hệ thống: thử lúc bấm, không đoán user-agent

Chrome trên máy tính thường cho `getDisplayMedia` kèm audio. Safari và iOS thường không. Chuỗi user-agent đổi và giả được. Không có API đồng bộ "trình duyệt này có share audio không" đáng tin trước khi người dùng chọn màn hình.

Cách làm: nút "Kèm tiếng máy" luôn hiện trên máy có `navigator.mediaDevices.getDisplayMedia`. Khi bật, gọi `setScreenShareEnabled(true, { audio: true })`. Nếu promise reject, hoặc không xuất hiện track audio của screen share, tắt tùy chọn và hiện một câu: trình duyệt không gửi được tiếng máy. Đó là feature check lúc có cử chỉ người dùng — `getDisplayMedia` bắt buộc có gesture, không được gọi thầm lúc tải trang.

### 1.3. Giơ tay là trạng thái phiên

Hàng đợi sống vài phút, xong buổi là vô nghĩa. Ghi bảng nghĩa là phải dọn khi `done`, khi rớt mạng, khi reload gateway. Chat thì ngược lại: câu hỏi còn giá trị ngày hôm sau.

Gateway giữ `Map<sessionId, HandRow[]>`. Restart API thì hàng đợi mất. Chấp nhận và nói trên UI không có gì — học sinh giơ lại. Đừng "chữa" bằng cách ghi DB cho giống chat.

Thứ tự: push khi giơ, giữ `at = Date.now()`. Hai người cùng lúc vẫn có thứ tự đến server (một process xử lý lần lượt). Không sort lại theo tên.

### 1.4. Kết thúc buổi là một transaction của nhiều hệ

Nút một cái, phía server làm tuần tự. Ảnh bảng phải ra **trước** khi xóa phòng LiveKit và trước khi client bị đá, vì `editor.toImage` chạy trên trình duyệt đang mở. Bài 19 đã có `uploadBoardSnapshot`. Bài này gọi nó rồi mới `POST .../end`.

---

## Phần 2 – Thực hành

---

### Bước 1: Bật và tắt chia sẻ màn hình

**Mục đích:** gia sư có một nút. Track đi qua LiveKit, không qua Socket.io.

Trong toolbar gia sư, component đã nằm trong `<LiveKitRoom>`:

```tsx
'use client';

import { useLocalParticipant, useTracks } from '@livekit/components-react';
import { Track } from 'livekit-client';
import { useState } from 'react';
import { useRoomStore } from '@/stores/room-store';

export function ShareButton() {
  const { localParticipant } = useLocalParticipant();
  const sharing = useRoomStore((s) => s.sharing);
  const setLocalMedia = useRoomStore((s) => s.setLocalMedia);
  const [withAudio, setWithAudio] = useState(false);
  const [note, setNote] = useState<string | null>(null);
  const canPickScreen =
    typeof navigator !== 'undefined' && typeof navigator.mediaDevices?.getDisplayMedia === 'function';

  async function toggle() {
    const next = !sharing;
    try {
      await localParticipant.setScreenShareEnabled(next, { audio: next && withAudio });
      setLocalMedia({ sharing: localParticipant.isScreenShareEnabled });
      setNote(null);
      if (next && withAudio && !hasScreenAudio(localParticipant)) {
        setNote('Trình duyệt không gửi tiếng máy. Hình vẫn đang chia sẻ.');
      }
    } catch {
      setLocalMedia({ sharing: false });
      setNote('Không chia sẻ được. Nếu bạn vừa bật kèm tiếng, thử lại chỉ hình.');
    }
  }

  if (!canPickScreen) return null;

  return (
    <div className="flex flex-col gap-1">
      <label className="text-xs">
        <input
          type="checkbox"
          checked={withAudio}
          onChange={(e) => setWithAudio(e.target.checked)}
        />{' '}
        Kèm tiếng máy
      </label>
      <button type="button" onClick={() => void toggle()}>
        {sharing ? 'Dừng chia sẻ' : 'Chia sẻ màn hình'}
      </button>
      {note ? <p className="text-xs">{note}</p> : null}
    </div>
  );
}

function hasScreenAudio(participant: { getTrackPublication: (s: Track.Source) => { track?: unknown } | undefined }): boolean {
  return Boolean(participant.getTrackPublication(Track.Source.ScreenShareAudio)?.track);
}
```

Giải thích từng dòng:

- **`getDisplayMedia` có tồn tại không**
  Không có thì ẩn nút (môi trường không share được). Không đọc `navigator.userAgent`.

- **`setScreenShareEnabled(next, { audio })`**
  `audio: true` xin track tiếng hệ thống trong cùng hộp chọn màn hình của trình duyệt. `next === false` thì tắt, `audio` không còn nghĩa.

- **Store `sharing` lấy từ `isScreenShareEnabled` sau await**
  Người dùng bấm Cancel trên hộp chọn màn hình: promise reject hoặc cờ vẫn false. Nút không được kẹt ở "Đang chia sẻ".

- **`hasScreenAudio` sau khi bật**
  Một số trình duyệt nuốt `audio: true` và chỉ trả track hình. Đó là kết quả feature check, hiện một câu, không coi là lỗi đỏ.

- **Học sinh không mount `ShareButton`**
  Ẩn nút không thay grant. Nếu bạn muốn chắc, để học sinh bấm cũng được: LiveKit từ chối. Bài này ẩn nút với `role !== 'tutor'` **và** grant tutor đã có source `3`.

**Kết quả mong đợi:** Chrome trên máy tính, gia sư chia sẻ một cửa sổ, học sinh thấy track. Checkbox tiếng: nếu hệ thống cho, học sinh nghe tiếng tab; nếu không, thấy câu chú thích và vẫn có hình. Cancel hộp thoại: nút về "Chia sẻ màn hình".

**Ý nghĩa:** share là publish track. Quyền nằm ở `canPublishSources` từ bài 18.

```bash
git add web/src/components/room
git commit -m "bai-21 buoc-1: chia se man hinh livekit"
```

---

### Bước 2: Layout khi có track màn hình

**Mục đích:** vùng share lớn, mặt người thu lại.

```tsx
const screens = useTracks([Track.Source.ScreenShare], { onlySubscribed: false });
const screen = screens.find((t) => t.publication?.track);
```

Nếu `screen` có track: render `<VideoTrack trackRef={screen} />` trong khối `flex-1` (chỗ bảng đang chiếm — khi share, bảng xuống dưới hoặc thu thành nửa dưới; chọn một: **share thế chỗ bảng**, bảng vẫn mount bên dưới với `h-40` để sync không ngắt). Nếu không có screen: bảng `flex-1` như bài 19, `VideoGrid` là dải `h-28`.

Đừng unmount `<Whiteboard />` khi chuyển layout. Unmount là ngắt `useSync`, người khác tưởng bạn rời bảng.

**Kết quả mong đợi:** bật share, vùng lớn là màn hình, dải mặt người còn, bảng không mất nét khi dừng share (whiteboard không bị tạo lại — kiểm tra bằng một nét vẽ sẵn, dừng share, nét còn).

**Ý nghĩa:** layout theo "cái gì cần nhìn", process sync không phụ thuộc layout.

```bash
git add web/src/components/room/room-client.tsx web/src/components/room/video-grid.tsx
git commit -m "bai-21 buoc-2: layout khi co share man hinh"
```

---

**Tiếp theo:** hàng giơ tay và nút kết thúc buổi — [bai-21-share-man-hinh-gio-tay01.md](./bai-21-share-man-hinh-gio-tay01.md).
