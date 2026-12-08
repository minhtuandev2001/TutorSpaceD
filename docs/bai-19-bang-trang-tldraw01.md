# Bài 19 (tiếp) – Bảng trong phòng, ảnh đề, PNG

Phần trước: [bai-19-bang-trang-tldraw.md](./bai-19-bang-trang-tldraw.md).

---

### Bước 4: Bảng chiếm phần lớn trang phòng

**Mục đích:** video là dải nhỏ; bảng là nơi giảng.

```bash
cd web
npm i tldraw @tldraw/sync
```

Layout trong `RoomClient`, dưới banner reconnect:

```tsx
<div className="flex h-[100dvh] flex-col">
  <div className="h-28 shrink-0 border-b border-neutral-800">
    <VideoGrid />
  </div>
  <div className="flex min-h-0 flex-1">
    <div className="min-w-0 flex-1">
      <Whiteboard sessionId={sessionId} />
    </div>
    <aside className="hidden w-72 border-l border-neutral-800 md:block" />
  </div>
</div>
```

Cột phải để trống cho chat bài 20. `hidden` trên màn hẹp: bảng full width, chat không nuốt điện thoại ở bài này.

`web/src/components/room/whiteboard.tsx`:

```tsx
'use client';

import { useSync } from '@tldraw/sync';
import { Tldraw, type TLAssetStore } from 'tldraw';
import 'tldraw/tldraw.css';
import { fetchBoardToken } from '@/lib/board-token';

const assets: TLAssetStore = {
  async upload(_asset, file) {
    const url = await uploadBoardFile(file);
    return { src: url };
  },
  resolve(asset) {
    return asset.props.src;
  },
};

export function Whiteboard({ sessionId }: { sessionId: number }) {
  const store = useSync({
    uri: async () => {
      const { token, url } = await fetchBoardToken(sessionId);
      return `${url}?token=${encodeURIComponent(token)}`;
    },
    assets,
  });

  if (store.status === 'loading') return <p className="p-4">Đang nối bảng...</p>;
  if (store.status === 'error') return <p className="p-4">Không mở được bảng</p>;
  return (
    <div className="h-full">
      <Tldraw store={store.store} />
    </div>
  );
}
```

`fetchBoardToken` giống `fetchRoomToken`, path `board-token`, đọc `body.data`.

`uploadBoardFile` gọi presign folder `boards` như bài 07 rồi `PUT` file. Nếu bạn chưa muốn chèn ảnh ở bước này, `upload` có thể `throw new Error('chua gan upload')` — nhưng `assets` vẫn phải có, nếu không ảnh dán vào bảng thành base64 trong document sync và làm socket nặng. Hãy nối presign ngay, đừng để base64.

Whitelist upload bài 07: thêm folder `boards`, content-type `image/png`, `image/jpeg`, `application/pdf`. Cả tutor và student trong lớp được xin presign (học sinh chèn ảnh bài làm). Service presign kiểm tra thuộc lớp, không chỉ role.

Giải thích từng dòng:

- **`uri` là hàm async**
  Mỗi lần socket cần URL, xin vé mới. Hết hạn 4 giờ thì lần reconnect của sync lấy token mới, không cần reload trang.

- **`store.status`**
  `useSync` bản hiện tại trả `{ status, store }`, không trả store trần. `loading` khi chưa xong handshake. `error` khi token sai hoặc `board-sync` tắt.

- **`<Tldraw store={store.store} />`**
  Editor dùng document từ room, không dùng store local riêng. Hai trình duyệt cùng `sessionId` là cùng room id.

- **`tldraw.css`**
  Thiếu file này thì toolbar không có vị trí. Import một lần trong component là đủ.

**Kết quả mong đợi:** hai trình duyệt, hai user trong lớp, cùng buổi. Một bên vẽ nét, bên kia thấy trong vòng một nhịp mắt (mục tiêu cảm nhận < 300ms trên localhost). Tắt `board-sync`: UI "Không mở được bảng", video LiveKit vẫn chạy.

**Ý nghĩa:** bảng và video hỏng độc lập. Đúng lý do tách process.

```bash
git add web/src web/package.json web/package-lock.json api/src
git commit -m "bai-19 buoc-4: bang tldraw trong trang phong"
```

---

### Bước 5: Quyền vẽ

**Mục đích:** cả lớp sửa được shape của nhau trong giai đoạn này.

Không truyền `isReadonly: true` ở `handleSocketConnect`. Không lọc theo role trong `board-sync`. Ai có vé (đã thuộc lớp) thì vẽ được, kể cả shape người kia vừa tạo: chọn, kéo, resize.

Giai đoạn sau có thể giao mỗi học sinh một vùng. Không làm trong bài này. Không thêm trang "bảng riêng" song song.

**Kết quả mong đợi:** học sinh kéo hình gia sư vừa vẽ; gia sư thấy hình dịch chuyển. Undo một bên không xóa trắng bản của bên kia (mỗi người undo lịch sử của mình; nếu bạn thấy xóa nhầm, ghi lại — đó là hành vi editor, không phải mất sync).

**Ý nghĩa:** dạy kèm cần học sinh viết lên cùng bảng. Khóa bút học sinh là tính năng khác, chưa có trong lộ trình tới bài 21.

```bash
git add board-sync/src/server.ts
git commit -m "bai-19 buoc-5: ca lop deu ve duoc"
```

Commit chỉ khi bạn sửa server. Nếu server đã để mặc định ghi được, bỏ commit trống và sang bước 6.

---

### Bước 6: Chèn ảnh và từng trang PDF

**Mục đích:** đề bài nằm trên bảng, vẽ đè được.

Trong `onMount` của `<Tldraw>`, lưu `editor` vào một ref để nút "Chèn đề" dùng:

```tsx
const editorRef = useRef<Editor | null>(null);
<Tldraw store={store.store} onMount={(editor) => { editorRef.current = editor; }} />
```

Nút gọi lần lượt:

1. `<input type="file" accept="image/png,image/jpeg,application/pdf">`.
2. Ảnh: `uploadBoardFile` → nhận URL → `editor.createAssets` rồi `editor.createShape`.
3. PDF: `pdfjs-dist` render từng trang lên canvas, `toBlob` PNG, lặp bước 2, xếp `y` tăng dần theo chiều cao trang.

```typescript
import { AssetRecordType, type Editor } from 'tldraw';

async function placeImage(editor: Editor, src: string, x: number, y: number, w: number, h: number) {
  const assetId = AssetRecordType.createId();
  editor.createAssets([
    {
      id: assetId,
      type: 'image',
      typeName: 'asset',
      props: {
        name: 'de.png',
        src,
        w,
        h,
        mimeType: 'image/png',
        isAnimated: false,
        fileSize: 0,
      },
      meta: {},
    },
  ]);
  editor.createShape({
    type: 'image',
    x,
    y,
    props: { assetId, w, h },
  });
}
```

Giải thích từng dòng:

- **`AssetRecordType.createId()`**
  Id asset theo kiểu tldraw, không phải số tự tăng của Postgres.

- **`src` là URL R2 (hoặc URL công khai bạn đã cấu hình ở bài 07)**
  Document sync chỉ chứa URL, không chứa byte. Người vào sau tải ảnh từ URL đó. `resolve` trả `asset.props.src`.

- **`createShape` type `image`**
  Shape trỏ `assetId`. Bạn và học sinh vẽ shape khác đè lên. Ảnh không phải nền khóa.

Cài `pdfjs-dist` trong `web/`. Worker của pdfjs phải được trỏ đúng file worker của đúng version vừa cài (làm theo README của version đó, một dòng `GlobalWorkerOptions.workerSrc`). Đừng fetch PDF từ domain lạ nếu chưa bật CORS trên R2; file người dùng chọn từ đĩa thì `File` local, không cần CORS.

**Kết quả mong đợi:** một PNG hiện trên bảng ở cả hai máy. Một PDF 2 trang thành hai ảnh, kéo được. Vẽ nét đè lên ảnh, máy kia thấy nét.

**Ý nghĩa:** đề bài là asset. Bảng không cần hiểu PDF.

```bash
git add web/src web/package.json web/package-lock.json api/src
git commit -m "bai-19 buoc-6: chen anh va trang pdf len bang"
```

---

### Bước 7: PNG khi kết thúc buổi

**Mục đích:** có file xem lại không cần mở tldraw. Nút "Kết thúc buổi" đầy đủ là bài 21; bài này có hàm xuất ảnh để bài 21 gọi.

Migration `whiteboard_snapshots`:

```sql
CREATE TABLE "whiteboard_snapshots" (
  "id" SERIAL PRIMARY KEY,
  "session_id" integer NOT NULL REFERENCES "sessions"("id"),
  "object_key" varchar(300) NOT NULL,
  "created_at" timestamptz NOT NULL DEFAULT now()
);
```

Entity tương ứng, cột `object_key` là key R2 folder `boards`, không phải URL ký có hạn.

Hàm client:

```typescript
export async function uploadBoardSnapshot(editor: Editor, sessionId: number): Promise<string> {
  const ids = [...editor.getCurrentPageShapeIds()];
  const image = await editor.toImage(ids, { format: 'png', background: true, padding: 16 });
  if (!image?.blob) throw new Error('Không xuất được ảnh bảng');
  const file = new File([image.blob], `session-${sessionId}.png`, { type: 'image/png' });
  return uploadBoardFile(file);
}
```

`POST /api/sessions/:id/board-snapshot` body `{ objectKey: string }`, chỉ chủ lớp. Service kiểm tra key bắt đầu bằng prefix folder `boards` (đừng tin key trỏ sang folder `submissions` của người khác), insert một dòng.

Người xem lại buổi (trang lịch, buổi `done`) gọi `GET` trả presigned GET hoặc URL công khai đúng cách bài 07 đang đọc file — cùng một cơ chế, đừng lưu URL hết hạn vào cột.

**Kết quả mong đợi:** bấm thử "Lưu ảnh bảng" (nút tạm của gia sư) tạo một dòng `whiteboard_snapshots` và mở được PNG có nét vừa vẽ. Học sinh gọi POST thì 403.

**Ý nghĩa:** artifact buổi học là ảnh. Document sync là bản đang dạy. Bài 25 gắn ảnh này vào báo cáo sau buổi.

```bash
git add api/src web/src
git commit -m "bai-19 buoc-7: luu png bang trang"
```

---

### Bước 8: Câu trả lời

Thử hai profile trình duyệt: vẽ cùng lúc, kéo cùng một hình, tắt `board-sync` giữa chừng rồi bật lại (bảng trống — đúng giới hạn RAM), video vẫn còn.

`docs/tra-loi/bai-19.md`.

```bash
git add docs/tra-loi/bai-19.md
git commit -m "bai-19 buoc-8: tra loi cau hoi bang trang"
git tag bai-19
```

---

## Tiêu chí hoàn thành

- [ ] Hai người vẽ cùng lúc trên `board-sync`, video LiveKit vẫn chạy khi tắt process bảng.
- [ ] Token bảng do `api/` ký bằng `BOARD_TOKEN_SECRET`; URL sai room bị hủy trước upgrade.
- [ ] Ảnh và từng trang PDF nằm trên bảng, vẽ đè được.
- [ ] PNG lưu `whiteboard_snapshots` theo object key, mở lại được từ buổi.

## Câu hỏi kiểm tra

Trả lời trong [docs/tra-loi/bai-19.md](./tra-loi/bai-19.md).

1. Hai người sửa cùng một shape thì bài này trông cậy vào cơ chế nào của tldraw? Việc bạn phải đảm bảo trên server là gì để cơ chế đó còn đúng?

2. Vì sao `TLSocketRoom` không nằm trong route của Next, và cũng không nằm trong process `api/` dù Nest giữ được WebSocket? Restart `api` khi bảng đang dùng thì bảng còn không?

3. Đổi PDF thành từng ảnh PNG mất gì so với file PDF gốc? Trong phòng dạy kèm, đánh đổi đó đổi lấy thao tác gì?

4. Dòng `whiteboard_snapshots` sẽ được bài nào dùng lại? Vì sao không lưu URL presigned vào cột `object_key`?

5. Token bảng và token LiveKit khác nhau ở secret và ở tên room. Dùng chung `JWT_SECRET` của cookie đăng nhập thì rủi ro gì?
