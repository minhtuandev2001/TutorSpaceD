# Bài 18 (tiếp) – Socket trên Nest, UI, webhook

Phần trước: [bai-18-quyen-dieu-khien.md](./bai-18-quyen-dieu-khien.md). `RoomControlService` gọi `this.gateway.emitState`. Bước này viết gateway đó.

---

### Bước 4: Namespace `/room` trên Nest

**Mục đích:** báo cho người đang ngồi. Không tạo server HTTP mới trong `web/`.

`api/src/modules/room/room.gateway.ts`:

```typescript
import {
  ConnectedSocket,
  MessageBody,
  OnGatewayConnection,
  SubscribeMessage,
  WebSocketGateway,
  WebSocketServer,
} from '@nestjs/websockets';
import { JwtService } from '@nestjs/jwt';
import type { Server, Socket } from 'socket.io';
import { RoomAccessService } from './room-access.service.js';

@WebSocketGateway({
  namespace: '/room',
  cors: { origin: process.env.WEB_ORIGIN, credentials: true },
})
export class RoomGateway implements OnGatewayConnection {
  @WebSocketServer()
  server: Server;

  constructor(
    private readonly jwt: JwtService,
    private readonly access: RoomAccessService,
  ) {}

  async handleConnection(client: Socket): Promise<void> {
    try {
      const payload = await this.jwt.verifyAsync<{ sub: number }>(client.handshake.auth?.token);
      client.data.userId = payload.sub;
    } catch {
      client.disconnect();
    }
  }

  @SubscribeMessage('session:join')
  async join(
    @ConnectedSocket() client: Socket,
    @MessageBody() body: { sessionId: number },
  ): Promise<{ ok: true }> {
    const userId = client.data.userId as number | undefined;
    if (!userId) throw new Error('chua xac thuc');
    const allowed = await this.access.canJoin(body.sessionId, userId);
    if (!allowed) throw new Error('khong thuoc lop');
    await client.join(`session-${body.sessionId}`);
    return { ok: true };
  }

  emitState(sessionId: number, payload: unknown): void {
    this.server.to(`session-${sessionId}`).emit('room:state', payload);
  }
}
```

`RoomAccessService` là provider trong `RoomModule`. Method `canJoin` gọi repository: chủ lớp hoặc học sinh trong lớp. Gateway không viết SQL.

```typescript
import { Injectable } from '@nestjs/common';
import { RoomRepository } from './room.repository.js';

@Injectable()
export class RoomAccessService {
  constructor(private readonly repo: RoomRepository) {}

  async canJoin(sessionId: number, userId: number): Promise<boolean> {
    const session = await this.repo.findSession(sessionId);
    if (!session) return false;
    if (session.teacherId === userId) return true;
    return this.repo.isStudentInSession(sessionId, userId);
  }
}
```

Giải thích từng dòng:

- **`namespace: '/room'`**
  Tách khỏi gateway thông báo bài 14 (namespace mặc định, room `user-<id>`). Hai gateway một process Nest, hai đường nối. Client chat và quyền phòng không đè handler `notification`.

- **Cùng `WEB_ORIGIN`**
  Trình duyệt mở socket từ origin Next. Nest trả header CORS cho namespace này. Cookie vẫn không dùng để auth socket (bài 14): client gửi JWT ngắn trong `handshake.auth.token`, xin từ `GET /api/auth/ws-token`.

- **`handleConnection`**
  Sai token thì đứt trước khi `session:join`. Không để socket lạ ngồi trong process.

- **`session:join` rồi mới `client.join`**
  Tên room Socket.io `session-<id>` trùng quy ước với tên phòng LiveKit cho dễ đọc, nhưng đây là room Socket.io, không phải room media. Kiểm tra thuộc lớp **trước** `join`. Tin client gửi `sessionId` mà không kiểm là nghe trộm phòng khác.

- **`return { ok: true }`**
  Nest biến giá trị return thành ack. Client biết join thất bại thay vì im.

- **`emitState`**
  `server.to(...).emit` tới mọi socket đã join, kể cả gia sư. Gọi từ `RoomControlService` sau khi DB đã lưu. Thứ tự: ghi DB, rồi emit. Emit trước, DB lỗi, thì UI tưởng đã khóa.

Đăng ký `RoomGateway` trong `RoomModule`. `JwtModule` đã global từ bài 03 thì không import lại; nếu không, import `JwtModule` đúng cách dự án đang dùng.

Client, trong `RoomClient` (đã là client component):

```tsx
useEffect(() => {
  let socket: Socket | null = null;
  let cancelled = false;
  void (async () => {
    const res = await fetch('/api/auth/ws-token', { credentials: 'include' });
    const body = (await res.json()) as { data: { token: string } };
    if (cancelled) return;
    socket = io(`${process.env.NEXT_PUBLIC_WS_URL}/room`, {
      auth: { token: body.data.token },
    });
    socket.emit('session:join', { sessionId }, () => {
      /* ack */
    });
    socket.on('room:state', (payload: { locked?: boolean; invite?: { userId: number; mic?: boolean; cam?: boolean }; kickedUserId?: number }) => {
      if (typeof payload.locked === 'boolean') useRoomStore.getState().setLocked(payload.locked);
      if (payload.kickedUserId === myUserId) setError('Bạn đã rời phòng');
      if (payload.invite?.userId === myUserId) {
        void localParticipant.setMicrophoneEnabled(Boolean(payload.invite.mic ?? true));
        if (payload.invite.cam) void localParticipant.setCameraEnabled(true);
      }
    });
  })();
  return () => {
    cancelled = true;
    socket?.disconnect();
  };
}, [sessionId]);
```

`myUserId` lấy từ session người dùng mà trang đã biết (prop từ server, hoặc `GET /api/auth/me`). `localParticipant` chỉ có bên trong `LiveKitRoom` — đặt listener này trong component con bên trong `LiveKitRoom`, không đặt trong `page.tsx`.

`NEXT_PUBLIC_WS_URL` là origin API mà trình duyệt nối thẳng (bài 14), ví dụ `http://localhost:3001`. Không đi qua rewrite `/api` của Next: WebSocket không được rewrite đó chuyển.

**Kết quả mong đợi:** hai trình duyệt trong cùng buổi. Gia sư khóa phòng. Học sinh đang ngồi thấy store `locked === true` mà không refresh. Học sinh không trong lớp không join được room socket (ack lỗi).

**Ý nghĩa:** realtime điều khiển lớp là Socket.io của Nest. LiveKit chỉ chuyên track.

```bash
git add api/src/modules/room web/src/components/room
git commit -m "bai-18 buoc-4: socket room state tren nest"
```

---

### Bước 5: Thanh điều khiển

**Mục đích:** gia sư bấm được bốn việc. Học sinh thấy lời mời.

Trên toolbar gia sư (chỉ `role === 'tutor'`):

- Nút "Tắt mic tất cả" → `POST /api/rooms/${sessionId}/mute-all`.
- Nút "Khóa phòng" / "Mở phòng" đọc `locked` từ store, gửi `{ locked: !locked }`.
- Danh sách `participants` trong store: với người không phải mình, nút "Mời nói" (`invite-speaker`, `mic: true`, `cam: false`) và "Đá" (`kick`).

Học sinh: không render các nút đó. Khi nhận `invite`, `setMicrophoneEnabled` như bước 4, và một dòng chữ "Giáo viên mời bạn nói". Nếu trình duyệt từ chối quyền mic, dòng chữ đổi thành "Máy chưa cho dùng mic" — tile vẫn tắt, gia sư nhìn thấy `micOn === false`.

Mọi `fetch` dùng `credentials: 'include'` và đọc lỗi `body.error.message`.

**Kết quả mong đợi:**

- Tắt mic tất cả: track mic học sinh (nếu đang publish vì bạn đã mời thử) im, và học sinh không publish lại được cho đến khi được mời lần nữa.
- Mời nói: học sinh được quyền; nếu em chấp nhận quyền trình duyệt thì gia sư nghe thấy.
- Đá: máy học sinh ngắt LiveKit (`removeParticipant`) và thấy câu đã bị đưa ra.
- Khóa: máy học sinh **mới** (chưa admitted) không lấy token, trang phòng `notFound` hoặc bạn đổi trang 17 để hiện message 403. Sửa nhỏ ở `page.tsx`: 403 với message "Phòng đã khóa" thì render một đoạn chữ, đừng `notFound()` chung với "không thuộc lớp". Đọc `error.message`.

**Ý nghĩa:** một nút, một POST, một dòng DB, một emit. UI không gọi LiveKit REST.

```bash
git add web/src api/src/modules/room
git commit -m "bai-18 buoc-5: thanh dieu khien gia su"
```

---

### Bước 6: Webhook `participant_joined`

**Mục đích:** JWT xin trước lúc khóa không dùng để lẻn vào sau.

LiveKit gửi webhook khi có người join. Bật trong `livekit.yaml` trên VPS (file không commit):

```yaml
webhook:
  urls:
    - https://<api-cua-ban>/api/livekit/webhook
  api_key: devkey
```

`api_key` trùng key Nest đang giữ. Local thì chưa có URL công khai: dùng tunnel hoặc kiểm tra bằng cách gọi service từ một test nội bộ. Production bài 28 mới có domain API. Bạn vẫn viết endpoint ngay, và có thể giả lập bằng một request đã ký nếu muốn — không bắt buộc cho tiêu chí "khóa thì token mới bị 403", vì nhánh đó đã nằm trong `RoomTokenService`. Webhook đóng lỗ còn lại.

`main.ts` của API: `NestFactory.create(AppModule, { rawBody: true })` để kiểm chữ ký trên đúng byte LiveKit đã gửi.

```typescript
import { WebhookReceiver } from 'livekit-server-sdk';

@Public()
@Post('livekit/webhook')
async webhook(@Req() req: RawBodyRequest<Request>, @Headers('authorization') auth?: string) {
  const receiver = new WebhookReceiver(
    this.config.getOrThrow<string>('LIVEKIT_API_KEY'),
    this.config.getOrThrow<string>('LIVEKIT_API_SECRET'),
  );
  const event = await receiver.receive(req.rawBody, auth);
  if (event.event !== 'participant_joined' || !event.room?.name || !event.participant?.identity) {
    return { ok: true };
  }
  await this.controls.onJoined(event.room.name, event.participant.identity);
  return { ok: true };
}
```

`onJoined(roomName, identity)`:

- `sessionId` = số sau tiền tố `session-`.
- `userId` = số sau `user-`.
- Không parse được thì return.
- Nếu là chủ lớp thì return.
- Đọc `rooms`. Nếu `!isLocked`, thêm `userId` vào `admittedUserIds` (không trùng) và save.
- Nếu `isLocked` và id không nằm trong `admittedUserIds`, `removeParticipant`.

`@Public()` vì LiveKit không gửi cookie của user. Chữ ký webhook là xác thực. Không `@Public()` thì guard JWT 401 và LiveKit tắt webhook.

**Kết quả mong đợi:** học sinh lấy token, gia sư khóa, học sinh **mới lúc đó** `room.connect`: webhook thấy join, `removeParticipant`, máy học sinh rớt. Học sinh đã có mặt từ trước (id đã admitted) reconnect vẫn ở lại.

**Ý nghĩa:** token là vé in lúc cửa còn mở. Khóa cửa được kiểm thêm lúc bước vào, không chỉ lúc in vé.

```bash
git add api/src/main.ts api/src/modules/room infra/livekit/livekit.yaml.example
git commit -m "bai-18 buoc-6: webhook chan vao khi phong khoa"
```

Thêm khối `webhook:` dạng mẫu vào `livekit.yaml.example`, URL để placeholder.

---

### Bước 7: Câu trả lời

`docs/tra-loi/bai-18.md`.

```bash
git add docs/tra-loi/bai-18.md
git commit -m "bai-18 buoc-7: tra loi cau hoi quyen phong"
git tag bai-18
```

---

## Tiêu chí hoàn thành

- [ ] Tắt mic tất cả: học sinh không tự bật lại được cho đến khi được mời.
- [ ] Mời nói: quyền publish đổi không cần rời phòng; từ chối quyền mic của trình duyệt thì tile vẫn tắt.
- [ ] Khóa phòng: học sinh chưa admitted không lấy token.
- [ ] Học sinh đã admitted rớt mạng rồi vào lại vẫn được; người chỉ kịp cầm token cũ thì webhook đá.
- [ ] Đá: `removeParticipant`, máy học sinh ngắt.

## Câu hỏi kiểm tra

Trả lời trong [docs/tra-loi/bai-18.md](./tra-loi/bai-18.md).

1. `updateParticipant` khác việc bảo học sinh xin token mới rồi connect lại ở điểm nào trên hình và tiếng đang xem?

2. Vì sao vừa có cột `is_locked` vừa emit `room:state`? Bỏ một trong hai thì ai bị hại?

3. "Class-bombing" trong bài này là gì? Chặn bằng so sánh nào, không phải bằng cách giấu `sessionId`?

4. Học sinh gọi `room-token` xong, gia sư mới khóa, rồi học sinh mới `connect`. Nhánh nào đá họ? Học sinh đã admitted, rớt mạng, vào lại — vì sao không bị đá?

5. Vì sao mute track mic rồi còn `setPublish` với `sources` rỗng? Chỉ mute thì học sinh làm được gì tiếp?
