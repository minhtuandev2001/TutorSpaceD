# Bài 26 (tiếp) – Nộp ảnh, phòng học dọc, kiểm thử máy thật

Phần trước (khung và trang chủ): [bai-26-giao-dien-hoc-sinh-mobile.md](./bai-26-giao-dien-hoc-sinh-mobile.md).

---

### Bước 3: Nộp ảnh trong ba lần chạm

**Mục đích:** từ thẻ bài trên trang chủ, học sinh chụp vở và nộp mà không đi qua thư viện ảnh.

Ba lần chạm:

1. "Nộp bài" trên thẻ (trang chủ hoặc trang bài).
2. "Chụp ảnh" — input mở camera sau.
3. "Nộp" — nén, xin URL, PUT lên R2, rồi tạo submission như bài 12.

```bash
cd web && npm i browser-image-compression
```

Giải thích từng tham số:

- `cd web` — nén chạy trong trình duyệt, trước khi có URL.
- `browser-image-compression` — bọc canvas resize và encode JPEG. Tự viết canvas cũng được; thư viện này xử lý thêm hướng xoay từ EXIF, thứ học sinh hay gặp khi chụp dọc.

`web/src/components/submit-photo.tsx`:

```tsx
'use client';

import imageCompression from 'browser-image-compression';
import { useState } from 'react';

export function SubmitPhoto({ assignmentId }: { assignmentId: number }) {
  const [preview, setPreview] = useState<string | null>(null);
  const [file, setFile] = useState<File | null>(null);
  const [busy, setBusy] = useState(false);
  const [message, setMessage] = useState<string | null>(null);

  async function onPick(list: FileList | null) {
    const raw = list?.[0];
    if (!raw) return;
    const compressed = await imageCompression(raw, {
      maxSizeMB: 0.5,
      maxWidthOrHeight: 1600,
      useWebWorker: true,
      fileType: 'image/jpeg',
    });
    setFile(compressed);
    setPreview(URL.createObjectURL(compressed));
  }

  async function onSubmit() {
    if (!file || busy) return;
    setBusy(true);
    setMessage(null);
    try {
      const signed = await fetch('/api/storage/presign', {
        method: 'POST',
        credentials: 'include',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          folder: 'submissions',
          fileName: 'bai.jpg',
          contentType: 'image/jpeg',
        }),
      }).then((r) => r.json());
      const put = await fetch(signed.data.url, {
        method: 'PUT',
        headers: { 'Content-Type': 'image/jpeg' },
        body: file,
      });
      if (!put.ok) throw new Error('Tải ảnh lên thất bại');
      const saved = await fetch(`/api/assignments/${assignmentId}/submissions`, {
        method: 'POST',
        credentials: 'include',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          kind: 'file',
          files: [{ key: signed.data.key, name: 'bai.jpg', contentType: 'image/jpeg' }],
        }),
      });
      if (!saved.ok) throw new Error('Nộp bài thất bại');
      setMessage('Đã nộp');
    } catch (err) {
      setMessage(err instanceof Error ? err.message : 'Có lỗi');
    } finally {
      setBusy(false);
    }
  }

  return (
    <div className="grid gap-3">
      <label className="flex min-h-11 items-center justify-center rounded-md border">
        Chụp ảnh
        <input
          className="sr-only"
          type="file"
          accept="image/*"
          capture="environment"
          onChange={(e) => onPick(e.target.files)}
        />
      </label>
      {preview ? <img src={preview} alt="Xem trước bài làm" className="max-h-80 w-full object-contain" /> : null}
      <button type="button" className="min-h-11 rounded-md bg-foreground text-background" disabled={!file || busy} onClick={onSubmit}>
        {busy ? 'Đang nộp' : 'Nộp'}
      </button>
      {message ? <p>{message}</p> : null}
    </div>
  );
}
```

Đối chiếu path presign và path tạo submission với bài 07 và bài 12. Nếu route của bạn là `POST /api/uploads/presign` hoặc body khác tên field, gọi đúng route đã có. Đoạn trên dùng hình dạng đã mô tả ở bài 07: folder `submissions`, response `{ data: { url, key } }`.

Giải thích từng dòng:

- `'use client'` — `onChange` và `useState`.
- `imageCompression(raw, ...)` — trả một `File` mới, nhỏ hơn. File gốc không được PUT.
- `maxSizeMB: 0.5` — mục tiêu khoảng 500 KB. Ảnh vở chữ nhỏ có thể nhỉnh hơn một chút; thư viện cố đưa về dưới ngưỡng này.
- `maxWidthOrHeight: 1600` — cạnh dài. Đủ đọc chữ viết tay trên điện thoại của gia sư khi chấm, nhỏ hơn nhiều so với 4000px của cảm biến.
- `useWebWorker: true` — nén ngoài luồng UI để nút không đóng băng vài giây.
- `fileType: 'image/jpeg'` — một định dạng duy nhất cho pipeline chấm bài. PNG chụp vở nặng và không cần trong suốt.
- `URL.createObjectURL` — xem trước bản đã nén, để học sinh thấy đúng thứ sẽ nộp. Thu hồi URL khi unmount nếu bạn muốn chặt bộ nhớ (`URL.revokeObjectURL` trong cleanup). Với một ảnh, quên revoke cũng không làm hỏng bài nộp.
- `if (!file || busy) return` — chặn chạm đôi lúc request đầu chưa xong.
- `fetch('/api/storage/presign')` cùng origin — cookie httpOnly đi kèm nhờ `credentials: 'include'`.
- `PUT` lên `signed.data.url` — thẳng R2, không qua Nest, đúng bài 07. `Content-Type` phải trùng loại đã ký, nếu không R2 từ chối.
- POST submission với `key` server đã cấp — học sinh không tự nghĩ ra key.
- `capture="environment"` — gợi ý camera sau, camera chụp vở. Camera trước là `user`. Trình duyệt được phép bỏ qua gợi ý; trên mobile Chrome và Safari, `capture` thường mở camera thay vì thư viện.
- `accept="image/*"` — không hiện video hay pdf trong hộp chọn.
- `sr-only` — input thật trong suốt với mắt, label là vùng bấm 44px. Không dùng `display: none` trên input vì một số trình duyệt không mở hộp chọn từ input bị `display: none`.
- Nút "Nộp" `disabled` khi chưa có file — lần chạm 3 chỉ tồn tại sau lần chạm 2.
- `message` — "Đã nộp" hoặc câu lỗi. Học sinh cần một câu, không cần mã HTTP.

Trang `/student/assignments/[id]/submit` render `SubmitPhoto`. Nút trên trang chủ trỏ thẳng tới đó. Không chèn thêm màn "bạn muốn nộp bằng cách nào".

**Kết quả mong đợi:** trên điện thoại, ba lần chạm từ thẻ bài đến toast "Đã nộp". Trong DevTools (hoặc log R2) object nhỏ hơn 600 KB với một trang vở thường. Ảnh xem trước là ảnh đã nén. Nút không bấm được lần hai trong khi `busy`.

**Ý nghĩa:** bước chậm của nộp bài là byte trên radio của điện thoại. Nén trước khi PUT rút bước đó xuống còn vài giây.

```bash
git add web/src web/package.json web/package-lock.json
git commit -m "bai-26 buoc-3: nop anh ba lan cham"
```

---

### Bước 4: Phòng học khi màn hình dọc

**Mục đích:** video, bảng, chat dùng được trên điện thoại mà không cần xoay ngang mới thấy nút.

Sửa layout phòng bài 17–20:

- Khung ngoài: `flex h-dvh flex-col`. Không `h-screen`.
- Dải video: `grid grid-cols-2`. Khi máy xoay ngang (`landscape:`), `landscape:grid-cols-4` nếu bạn muốn nhiều ô hơn. Mỗi tile `aspect-video min-h-0`.
- Bảng trắng: `min-h-0 flex-1`. `min-h-0` để con flex được phép thấp hơn nội dung và tự cuộn, thay vì đẩy cả trang cao hơn viewport. tldraw đã có pinch-zoom; không tắt `touch-action` của canvas.
- Chat: một sheet kéo từ dưới, nút "Chat" trên thanh công cụ, cao khoảng 50dvh. Chat luôn mở bên cạnh bảng (layout bài 19) chỉ giữ từ `md:` trở lên. Trên dọc, hai cột cùng lúc làm bảng còn một vạch.
- Một dòng chữ cố định, `text-xs`: "Giữ TutorSpaceD mở trong lúc học". Khi `document.visibilityState` chuyển lại `visible`, không cần tự viết reconnect nếu hook LiveKit bài 17 đã làm. Kiểm tra bằng cách chuyển sang app khác 10 giây rồi quay lại: hình phải về, hoặc nút "Kết nối lại" hiện ra nếu SDK báo disconnected quá lâu.

`h-dvh` cần Tailwind 4, dự án đã dùng Tailwind 4. Nếu class chưa có, thêm vào CSS: `.h-dvh { height: 100dvh; }`.

**Kết quả mong đợi:** iPhone hoặc máy Android dọc: thấy video, thấy bảng, bấm được chat, nút cuối không nằm dưới thanh Safari. Xoay ngang không vỡ lưới thành một cột siêu rộng. Chuyển app rồi quay lại, phòng nối lại.

**Ý nghĩa:** `100dvh` và `min-h-0` là hai chỗ layout điện thoại hay hỏng im lặng. Sửa ở khung phòng, không sửa từng nút.

```bash
git add web/src
git commit -m "bai-26 buoc-4: phong hoc tren man hinh doc"
```

---

### Bước 5: Kiểm thử trên máy thật

**Mục đích:** xác nhận những thứ DevTools không giả lập được: quyền camera, bàn phím che ô nhập, thanh Safari, và tốc độ 4G.

Ma trận tối thiểu:

| Máy | Mạng | Việc |
| --- | --- | --- |
| Android Chrome | Wi-Fi | Trang chủ, nộp ảnh, vào phòng |
| Android Chrome | 4G | Nộp một ảnh, xem thời gian PUT |
| iOS Safari, nếu có | Wi-Fi | Cùng ba việc, chú ý `dvh` và camera |

Thêm một lượt giao diện tối nếu app có `dark`. Ảnh nộp phải vẫn đọc được chữ khi gia sư mở màn chấm.

Đường đầy đủ, đúng việc học sinh thật làm: mở link từ email báo cáo hoặc email bài tập → đăng nhập → thấy trang chủ → nộp ảnh → (gia sư chấm ở máy khác) → học sinh thấy điểm trên trang chủ hoặc trang bài.

Ghi lại máy nào lỗi vào `docs/tra-loi/bai-26.md` cùng câu trả lời, một đoạn ngắn: máy, hệ điều hành, việc bị kẹt.

**Kết quả mong đợi:** Android hoàn thành đường nộp ảnh. Nếu không có iPhone, ghi rõ "chưa có máy iOS" trong câu trả lời, và vẫn kiểm `dvh` bằng Safari desktop responsive nếu có. Không đánh dấu xong bài khi mới xem DevTools.

**Ý nghĩa:** điện thoại thật là môi trường của học sinh. Bản desktop chỉ là chỗ bạn viết code.

```bash
git add web/src docs/tra-loi/bai-26.md
git commit -m "bai-26 buoc-5: kiem thu dien thoai that va tra loi"
git tag bai-26
```

---

## Câu hỏi kiểm tra

1. Mobile-first trong Tailwind của bài này thể hiện bằng cách viết class nào trước, class nào sau?
2. Nén ảnh trên điện thoại bỏ những gì so với file camera gốc? Vì sao 1600px và khoảng 500 KB là ngưỡng của ảnh vở, không phải của ảnh kỷ yếu?
3. `100dvh` xử lý điều gì trên iOS mà `100vh` xử lý sai?
4. Vì sao buổi học đứng trên bài tập trên trang chủ?
5. `capture="environment"` gợi ý điều gì, và vì sao input không được `display: none`?
6. Kể một lỗi bạn chỉ thấy trên máy thật hoặc bạn chưa kiểm được vì thiếu máy nào.

## Checklist

- [ ] Trang chủ nói được việc kế tiếp ngay ở thẻ đầu
- [ ] Nộp ảnh: chụp rồi nộp, không qua màn chọn thư viện, file dưới khoảng 600 KB
- [ ] Bottom tab bốn mục, nút ít nhất 44px
- [ ] Phòng học dọc: video, bảng, chat, khung `dvh`
- [ ] Đã ghi máy thật đã thử trong phần trả lời
- [ ] Tag `bai-26`
