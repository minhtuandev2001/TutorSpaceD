# Bài 21 (tiếp) – Giơ tay và kết thúc buổi

Phần trước: [bai-21-share-man-hinh-gio-tay.md](./bai-21-share-man-hinh-gio-tay.md).

---

### Bước 3: Hàng giơ tay trên gateway

**Mục đích:** thứ tự công bằng, chỉ trong RAM của `RoomGateway`.

Thêm vào gateway (cùng file bài 18):

```typescript
type Hand = { userId: number; name: string; at: number };
private readonly hands = new Map<number, Hand[]>();

@SubscribeMessage('hand:raise')
async raise(
  @ConnectedSocket() client: Socket,
  @MessageBody() body: { sessionId: number },
) {
  const userId = client.data.userId as number;
  if (!client.rooms.has(`session-${body.sessionId}`)) throw new WsException('Chưa vào phòng');
  const name = await this.chat.displayName(userId);
  const list = this.hands.get(body.sessionId) ?? [];
  if (!list.some((row) => row.userId === userId)) {
    list.push({ userId, name, at: Date.now() });
    this.hands.set(body.sessionId, list);
  }
  this.server.to(`session-${body.sessionId}`).emit('hands:update', list);
  return { ok: true as const };
}

@SubscribeMessage('hand:lower')
lower(@ConnectedSocket() client: Socket, @MessageBody() body: { sessionId: number }) {
  const userId = client.data.userId as number;
  this.removeHand(body.sessionId, userId);
  return { ok: true as const };
}

dismissHand(sessionId: number, userId: number): void {
  this.removeHand(sessionId, userId);
}

private removeHand(sessionId: number, userId: number): void {
  const list = (this.hands.get(sessionId) ?? []).filter((row) => row.userId !== userId);
  this.hands.set(sessionId, list);
  this.server.to(`session-${sessionId}`).emit('hands:update', list);
}
```

`displayName` là một query `full_name` trong repository user hoặc chat — không nhận tên từ client.

Giải thích từng dòng:

- **`Map` theo `sessionId`**
  Không theo socket id. Reload trang đổi socket nhưng cùng user: `some(userId)` không thêm dòng thứ hai.

- **`at: Date.now()`**
  Thứ tự push đã là thứ tự tới server. `at` để UI hiện "đã giơ được bao lâu" và để bạn không sort lại theo tên (sort theo tên là mất công bằng).

- **`hands:update` cả mảng**
  Client thay cả `raisedHands`, không tự push. Tránh hai máy lệch khi một sự kiện bị mất: lần sau nhận cả hàng.

- **Không `INSERT`**
  Không migration ở bước này. Đó là điểm khác chat.

Khi `invite-speaker` thành công, service gọi `gateway.dismissHand(sessionId, studentId)` để người được mời rời hàng. Nút "Bỏ qua" của gia sư chỉ `dismissHand`, không `setPublish`.

`handleDisconnect`: nếu socket là người cuối của user đó trong room, `removeHand`. Cách đơn giản hơn, chấp nhận được: không tự hạ tay khi rớt mạng; tay nằm đến khi gia sư bỏ qua hoặc học sinh bấm lại. Chọn cách đơn giản và ghi một câu trên UI gia sư: "Tay không tự mất khi học sinh mất mạng". Đừng nửa vời dọn theo disconnect nếu bạn chưa đếm số socket mỗi user.

**Kết quả mong đợi:** ba học sinh bấm giơ tay. Cả phòng, gồm gia sư, thấy cùng thứ tự. Học sinh bấm lần hai không nhân đôi. `hand:lower` xóa đúng mình. Restart `api`: hàng về rỗng, chat trong Postgres còn.

**Ý nghĩa:** tín hiệu ngắn ở RAM gateway. Lịch sử ở bảng.

```bash
git add api/src/modules/room api/src/modules/chat
git commit -m "bai-21 buoc-3: hang gio tay trong ram gateway"
```

---

### Bước 4: Nút và viền trên tile

**Mục đích:** học sinh biết mình đang giơ; gia sư xử lý từng người.

Học sinh, một nút toggle. Đang giơ nếu `raisedHands` có `userId` của mình. Bấm: `hand:raise` hoặc `hand:lower`, chờ ack. Chưa ack thì không đổi chữ nút thành "Đang giơ tay" — tránh báo đã giơ khi server từ chối vì chưa `session:join`.

```tsx
socket.on('hands:update', (list: HandRow[]) => {
  useRoomStore.getState().setRaisedHands(list);
});
```

Tile trong `VideoGrid`: nếu `raisedHands.some(h => h.userId === person.userId)` thì thêm class viền `border-2 border-amber-400` và chữ "Giơ tay".

Gia sư: nút chữ `Giơ tay (${raisedHands.length})`. Mở danh sách đúng thứ tự mảng. Mỗi dòng hai nút:

- "Mời nói" → `POST invite-speaker` `{ studentId, mic: true, cam: false }` (bài 18). Service đã `dismissHand`.
- "Bỏ qua" → `POST /api/rooms/:sessionId/hands/dismiss` body `{ studentId }`, chỉ chủ lớp, gọi `dismissHand`.

**Kết quả mong đợi:** viền hiện cùng lúc trên máy học sinh và gia sư. Mời nói: học sinh nhận `invite` như bài 18 và biến mất khỏi hàng. Bỏ qua: mất khỏi hàng, mic không bật.

**Ý nghĩa:** store Zustand bài 17 là nơi UI đọc hàng. Gateway là nơi xếp hàng.

```bash
git add web/src/components/room api/src/modules/room
git commit -m "bai-21 buoc-4: ui gio tay va moi noi"
```

---

### Bước 5: Kết thúc buổi

**Mục đích:** một nút của gia sư dọn media, đánh dấu buổi, giữ chat và ảnh.

Thứ tự **cố định**:

1. Trên trình duyệt gia sư: `uploadBoardSnapshot` (bài 19) khi editor còn mount. Được `objectKey`.
2. `POST /api/sessions/:id/end` body `{ objectKey: string }`, cookie, chỉ chủ lớp.
3. Service, trong lúc client **vẫn** còn trong phòng:
   - lưu `whiteboard_snapshots` (kiểm tra prefix key như bài 19);
   - `UPDATE` buổi `status = 'done'` nếu đang `upcoming` hoặc `live`;
   - xóa mảng tay của `sessionId` trên gateway;
   - `emit` `session:ended` tới room socket;
   - `RoomServiceClient.deleteRoom('session-' + id)` **cuối cùng**.
4. Client nghe `session:ended`: `room.disconnect()` LiveKit, `socket.disconnect()`, `router.push` về lịch.

```typescript
async end(sessionId: number, userId: number, objectKey: string) {
  await this.assertTeacher(sessionId, userId);
  await this.snapshots.save(sessionId, objectKey);
  await this.sessions.markDone(sessionId);
  this.gateway.emitEnded(sessionId);
  await this.admin.deleteRoom(`session-${sessionId}`);
}
```

Trên gateway, thêm:

```typescript
emitEnded(sessionId: number): void {
  this.hands.delete(sessionId);
  this.server.to(`session-${sessionId}`).emit('session:ended', { sessionId });
}
```

`clearHands` có thể chính là `this.hands.delete` bên trong `emitEnded`. Một lần gọi là đủ; đừng vừa `clearHands` vừa `emitEnded` nếu cả hai đều `delete` — giữ `emitEnded` như trên và bỏ lời gọi `clearHands` riêng.

Thêm `deleteRoom` trên `LiveKitAdminService` gọi `this.rooms.deleteRoom(name)`. LiveKit ném nếu room chưa từng có ai; bắt lỗi "not found" và coi như xong, đừng 500 cả nút kết thúc.

Không `DELETE FROM chat_messages`. Không xóa file R2 của ảnh.

Chưa gọi job ghi hình. Chỗ này là nơi bài 22 sẽ `enqueue` egress **sau** khi đã có `objectKey` và **trước hoặc sau** `deleteRoom` tùy Egress cần phòng còn sống — bài 22 sẽ nói. Bài này không xếp job giả.

Nếu bước 1 (xuất PNG) lỗi: không gọi `end`. Hiện "Chưa lưu được ảnh bảng". Buổi vẫn `live`, phòng vẫn mở. Ảnh sai còn hơn là đóng phòng rồi không còn editor để xuất.

**Kết quả mong đợi:** gia sư bấm "Kết thúc buổi". Các máy mất hình LiveKit, socket ngắt, lịch hiện buổi `done`, PNG mở được từ trang buổi, chat còn. Học sinh bấm endpoint `end` thì 403 và phòng không đóng.

**Ý nghĩa:** UI một nút. Thứ tự server là hợp đồng: ảnh trước, xóa phòng media sau. Làm ngược thì `toImage` không còn chạy trên máy gia sư vì họ đã bị `deleteRoom` đá.

```bash
git add api/src/modules/room web/src/components/room
git commit -m "bai-21 buoc-5: ket thuc buoi giu chat va anh bang"
```

---

### Bước 6: Câu trả lời

Thử: share trên Chrome; giơ tay ba tài khoản học sinh; mời một, bỏ qua một; kết thúc; mở lại buổi thấy chat và PNG, không vào được LiveKit (`room-token` 403 vì `done`, bài 16).

`docs/tra-loi/bai-21.md`.

```bash
git add docs/tra-loi/bai-21.md
git commit -m "bai-21 buoc-6: tra loi cau hoi share va gio tay"
git tag bai-21
```

---

## Tiêu chí hoàn thành

- [ ] Gia sư chia sẻ được cửa sổ trên Chrome; tiếng máy tùy trình duyệt, có câu báo khi không có track audio.
- [ ] Có share thì vùng hình lớn, bảng không bị unmount.
- [ ] Ba học sinh giơ tay đúng thứ tự; mời nói và bỏ qua từng người; restart API thì hàng tay mất, chat còn.
- [ ] Kết thúc buổi: PNG và chat còn, LiveKit room đóng, `sessions.status = done`. Học sinh gọi `end` thì 403.

## Câu hỏi kiểm tra

Trả lời trong [docs/tra-loi/bai-21.md](./tra-loi/bai-21.md).

1. Giơ tay không có bảng, chat có bảng `chat_messages`. Tiêu chí nào khiến một tín hiệu realtime không được ghi DB?

2. "Kèm tiếng máy" kiểm tra năng lực trình duyệt bằng cách nào? Vì sao không đọc user-agent lúc tải trang?

3. `deleteRoom` chạy trước `uploadBoardSnapshot` thì ảnh bảng mất ở khâu nào? Chat có mất theo không?

4. Học sinh không có nguồn màn hình trong grant, nhưng vẫn gọi `setScreenShareEnabled(true)` (nút bị hiện nhầm). Chặn ở tầng nào, và ẩn nút có thay thế tầng đó không?
