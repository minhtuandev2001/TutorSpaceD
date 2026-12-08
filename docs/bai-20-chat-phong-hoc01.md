# Bài 20 (tiếp) – Cột chat, lịch sử, xem lại

Phần trước: [bai-20-chat-phong-hoc.md](./bai-20-chat-phong-hoc.md).

---

### Bước 3: Cột chat

**Mục đích:** điền `<aside>` trống của bài 19. Gửi tin có trạng thái đang gửi / đã nhận / lỗi.

`web/src/components/room/chat-panel.tsx` (`'use client'`):

- Header chữ "Chat".
- Danh sách tin: tên, giờ (`createdAt` hiển thị `vi-VN`), nội dung. Không render HTML; đưa `content` vào text node của React (React escape sẵn). Đừng `dangerouslySetInnerHTML`.
- Ô input và nút Gửi. Enter gửi, Shift+Enter xuống dòng nếu bạn dùng `<textarea>`.

Dữ liệu:

```tsx
type ChatLine = {
  id: number | string;
  userId: number;
  authorName: string;
  content: string;
  createdAt: string;
  pending?: boolean;
  failed?: boolean;
};

const query = useQuery({
  queryKey: ['messages', sessionId],
  queryFn: () => fetchMessages(sessionId),
});
```

`fetchMessages` GET `/api/sessions/${id}/messages`, `credentials: 'include'`, trả `body.data`.

Socket đã nối ở bài 18. Đừng `io()` lần thứ hai. Đưa socket xuống `ChatPanel` bằng prop hoặc một context nhỏ `RoomSocket`. Nghe:

```tsx
socket.on('chat:new', (message: ChatLine) => {
  queryClient.setQueryData<ChatLine[]>(['messages', sessionId], (prev) => {
    const list = prev ?? [];
    if (list.some((row) => row.id === message.id)) return list;
    return [...list.filter((row) => row.pending !== true || row.content !== message.content), message];
  });
});
```

Gửi:

```tsx
const tempId = `tmp-${Date.now()}`;
queryClient.setQueryData<ChatLine[]>(['messages', sessionId], (prev) => [
  ...(prev ?? []),
  { id: tempId, userId: me, authorName: 'Bạn', content: text, createdAt: new Date().toISOString(), pending: true },
]);
socket.emit('chat:send', { sessionId, content: text }, (err: Error | null, ack?: { id: number }) => {
  if (err || !ack?.id) {
    queryClient.setQueryData<ChatLine[]>(['messages', sessionId], (prev) =>
      (prev ?? []).map((row) => (row.id === tempId ? { ...row, pending: false, failed: true } : row)),
    );
    return;
  }
  queryClient.setQueryData<ChatLine[]>(['messages', sessionId], (prev) =>
    (prev ?? []).map((row) => (row.id === tempId ? { ...row, id: ack.id, pending: false } : row)),
  );
});
```

Giải thích từng dòng:

- **Tin tạm `tmp-...`**
  Hiện ngay, mờ (`pending`). Người dùng không chờ vòng mạng mới thấy chữ mình vừa gõ.

- **Ack có `id`**
  Đổi id tạm thành id số. `chat:new` tới sau (hoặc trước) thì `some(id)` hoặc cùng content pending bị bỏ, không nhân đôi.

- **`err`**
  Socket.io gọi ack lỗi với đối số đầu là lỗi khi server `WsException`. Dòng chuyển `failed`, nút "Gửi lại" gọi lại cùng `content` và xóa dòng failed.

- **`setQueryData` chứ không chỉ `invalidateQueries`**
  Invalidate thì refetch cả 200 tin mỗi câu chat. Được, nhưng chậm và giật. Sửa cache tại chỗ; refetch khi mới vào phòng là đủ.

Auto-scroll:

```tsx
const scrollerRef = useRef<HTMLDivElement>(null);
const stickRef = useRef(true);

function onScroll() {
  const el = scrollerRef.current;
  if (!el) return;
  const distance = el.scrollHeight - el.scrollTop - el.clientHeight;
  stickRef.current = distance < 48;
}

useEffect(() => {
  if (!stickRef.current) return;
  scrollerRef.current?.scrollTo({ top: scrollerRef.current.scrollHeight });
}, [query.data?.length]);
```

Giải thích:

- **`distance < 48`**
  Coi là "đang ở đáy" nếu còn dưới 48px. Ngưỡng này nuốt làm tròn pixel và một hàng đang render. Đang đọc tin phía trên thì `stickRef` false, tin mới không kéo viewport.

- **Effect theo `length`**
  Có tin mới và đang dính đáy thì kéo xuống. Không phụ thuộc cả mảng (tránh scroll khi chỉ đổi `pending`).

**Kết quả mong đợi:** hai máy thấy tin trong vòng một nhịp. Kéo lên đọc tin cũ, máy kia gửi tiếp: thanh không nhảy xuống đáy. Kéo sát đáy rồi có tin mới: thanh xuống. Gửi 20 tin thật nhanh: một phần bị lỗi "quá nhanh", dòng đó đỏ, bấm gửi lại thì đi nếu đã qua cửa sổ 10 giây.

**Ý nghĩa:** optimistic và ack là cặp. Scroll có điều kiện là để người đọc lịch sử không bị giật.

```bash
git add web/src/components/room
git commit -m "bai-20 buoc-3: cot chat va optimistic ack"
```

---

### Bước 4: Vào giữa buổi

**Mục đích:** snapshot HTTP trước, socket sau, không tin trùng.

Thứ tự trong panel:

1. `useQuery` tải 200 tin cuối (đã `ORDER BY id` tăng dần sau `reverse` ở repository).
2. Socket đã join từ lúc mở phòng. Mọi `chat:new` có `id` đã nằm trong mảng thì bỏ.

Nếu socket tới **trước** khi query trả về: `setQueryData` trên `undefined` tạo mảng một phần tử, rồi queryFn ghi đè cả mảng và **xóa** tin vừa tới. Chặn bằng:

```tsx
queryFn: async () => {
  const rows = await fetchMessages(sessionId);
  const current = queryClient.getQueryData<ChatLine[]>(['messages', sessionId]) ?? [];
  const ids = new Set(rows.map((r) => r.id));
  const extras = current.filter((row) => typeof row.id === 'number' && !ids.has(row.id));
  return [...rows, ...extras];
},
```

Giải thích: query là nền. Tin socket đã đến và có id số mà nền chưa có thì nối vào đuôi. Id tạm `tmp-` không nối vào kết quả queryFn (chúng nằm ở cache cho đến khi ack).

**Kết quả mong đợi:** mở phòng khi đã có vài tin trong DB: thấy ngay các tin đó, không cần ai gửi lại. Tin gửi trong lúc query đang bay không mất và không hiện hai lần.

**Ý nghĩa:** HTTP là snapshot, socket là phần đuôi. Id tăng là khóa khử trùng.

```bash
git add web/src/components/room
git commit -m "bai-20 buoc-4: lich su 200 tin khong trung socket"
```

---

### Bước 5: Xem lại sau buổi

**Mục đích:** buổi `done` vẫn đọc được chat, không cần LiveKit.

Trên trang chi tiết buổi (từ lịch), nếu bạn là chủ lớp hoặc học sinh của lớp, hiện danh sách cùng `GET /api/sessions/:id/messages`. Buổi đã `done` vẫn 200. Không mở `RoomClient`, không xin token LiveKit.

Endpoint GET không được từ chối chỉ vì `status === 'done'`. Từ chối thuộc lớp thì vẫn 403. Giới hạn 200 tin: thêm query `?before=<id>` sau nếu buổi dài — bài này 200 tin cuối là đủ tiêu chí "xem lại". Nếu bạn muốn **toàn bộ** cho buổi ngắn, `limit` 500 trong repository khi gọi từ trang xem lại và ghi rõ trên UI "500 tin gần nhất" nếu chạm trần. Đừng im lặng cắt.

**Kết quả mong đợi:** kết thúc buổi (dù nút đầy đủ là bài 21, bạn có thể tạm `UPDATE sessions SET status = 'done'`). Mở lại buổi từ lịch, thấy tin, không có ô gửi nếu status khác `live` và `upcoming`. Ẩn form gửi khi `done`.

**Ý nghĩa:** chat là artifact, cùng chỗ với PNG bảng (bài 19) trên trang buổi. Bài 25 đọc cả hai.

```bash
git add web/src api/src/modules/chat
git commit -m "bai-20 buoc-5: xem lai chat sau buoi"
```

---

### Bước 6: Rời phòng

**Mục đích:** ngắt socket khi rời route, để gateway không giữ socket chết.

Cleanup `useEffect` bài 18 đã `socket.disconnect()`. Giữ nguyên. Thêm `useRoomStore.getState().reset()` trong cleanup của `RoomClient` để tay giơ và danh sách người không dính sang buổi sau.

Đừng `disconnect` khi chỉ `Reconnecting` của LiveKit. Socket.io app và LiveKit là hai kết nối. Mất media không có nghĩa là rời trang.

**Kết quả mong đợi:** rời trang phòng, trên server log (tạm) số socket trong room giảm. Vào buổi khác, không thấy tin buổi cũ trong cột chat (query key có `sessionId`).

**Ý nghĩa:** mỗi buổi một room socket, một query key, một lần reset store.

```bash
git add web/src/components/room
git commit -m "bai-20 buoc-6: ngat socket khi roi phong"
```

---

### Bước 7: Câu trả lời

`docs/tra-loi/bai-20.md`.

```bash
git add docs/tra-loi/bai-20.md
git commit -m "bai-20 buoc-7: tra loi cau hoi chat"
git tag bai-20
```

---

## Tiêu chí hoàn thành

- [ ] Tin mới tới máy kia qua gateway Nest, và có một dòng `chat_messages`.
- [ ] Vào giữa buổi thấy tới 200 tin cuối, không nhân đôi với `chat:new`.
- [ ] Tin thứ 11 trong 10 giây bị ack lỗi, không insert.
- [ ] Buổi `done` vẫn đọc được lịch sử, không mở LiveKit.
- [ ] Không có server Socket.io trong `web/`.

## Câu hỏi kiểm tra

Trả lời trong [docs/tra-loi/bai-20.md](./tra-loi/bai-20.md).

1. Ack của `chat:send` giải quyết trạng thái nào trên ô tin? Nếu server chỉ `emit('chat:new')` mà không `return` id thì máy gửi thiếu thông tin gì?

2. "Đang ở đáy" tính bằng công thức nào trên phần tử cuộn? Vì sao không phải `scrollTop === 0`?

3. Vào giữa buổi, tin có thể tới từ GET và từ `chat:new`. Khóa nào để không vẽ hai dòng? Query trả về sau socket thì làm gì để không mất tin socket?

4. Vì sao handler `chat:send` nằm trên `RoomGateway` của Nest, không nằm trong route Next? WebSocket của chat có đi qua rewrite `/api` không?

5. Rate limit 10 tin / 10 giây đặt ở gateway chứ không đặt bằng cách disable nút. Nêu một cách vượt nút nếu chỉ chặn trên UI.
