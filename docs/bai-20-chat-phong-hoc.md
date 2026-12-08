# Bài 20 – Chat trong phòng học

**Mục tiêu:** chat nằm trong cột phải của phòng. Tin đi qua Socket.io **trên Nest** (namespace `/room` đã có từ bài 18), và **mỗi tin một dòng Postgres**. Vào giữa buổi thì lịch sử lấy bằng HTTP, không nhồi qua socket. Sau buổi, trang buổi học đọc lại đúng bảng đó.

```
  Ô nhập  ──emit chat:send──►  RoomGateway (Nest)
                                  │  1. thuộc lớp?
                                  │  2. ≤ 2000 ký tự, ≤ 10 tin / 10 giây
                                  │  3. INSERT chat_messages
                                  │  4. emit chat:new tới room socket session-<id>
                                  └── ack { id } về đúng socket gửi

  Vào phòng ──GET /api/sessions/:id/messages──► 200 tin cuối
```

**Mục tài liệu:** [Socket.io](./glossary/05-realtime-webrtc.md#3-socket-io). Gateway bài 14 là thông báo cá nhân (`user-<id>`). Chat buổi học là room `session-<id>` trên namespace `/room`.

---

## Phần 1 – Lý thuyết

### 1.1. Socket là ống, bảng là trí nhớ

Socket.io không lưu tin khi người nhận đang offline hoặc vào muộn. Buổi học cần đọc lại câu hỏi (bài 25 dùng chính lịch sử này). Vì vậy:

1. Ghi `chat_messages` trước.
2. Phát `chat:new` kèm bản ghi đã có `id`.
3. Người vào sau `GET` các id đã có, rồi chỉ nhận id lớn hơn.

Bỏ bước 1: mất lịch sử. Bỏ bước 2: người đang ngồi phải refresh. Làm ngược (emit rồi mới insert): người kia thấy tin, insert lỗi, tin ma không có id.

### 1.2. Ack

`socket.emit('chat:send', body, (ack) => { ... })`. Callback chạy khi server `return` hoặc ném lỗi. Không ack thì ô nhập chỉ có thể đoán: hiện tin mờ mãi, hoặc hiện đậm dù server đã từ chối vì quá nhanh.

Trong Nest, giá trị `return` của `@SubscribeMessage` thành ack thành công. `WsException` thành ack lỗi.

### 1.3. Không mở Socket.io trong Next

Bài 14 đã chọn Nest làm process giữ kết nối. Chat dùng **cùng** `RoomGateway`, không thêm server trong `web/` và không thêm namespace nếu không cần. Thêm namespace nghĩa là thêm một lần xin `ws-token` và một kết nối. Cùng `/room` thì một socket mang `room:state`, `chat:new`, và (bài 21) `hands:update`.

### 1.4. Lịch sử không đi qua socket

200 tin × vài trăm byte vẫn là một snapshot, có phân trang, có cache TanStack Query. Socket dành cho tin **mới hơn** snapshot. Trùng tin khi snapshot và socket chồng nhau: client bỏ qua `chat:new` nếu `id` đã có trong mảng.

### 1.5. Rate limit là luật server

10 tin / 10 giây trên mỗi user, đếm trong RAM của gateway. UI vô hiệu hóa nút chỉ là gợi ý; người sửa JS vẫn emit được. Đếm trong RAM: restart API thì bộ đếm về 0 — chấp nhận, vì đây không phải hạn mức tính tiền. Đừng tạo bảng `chat_rate` cho việc này.

---

## Phần 2 – Thực hành

---

### Bước 1: Bảng `chat_messages`

**Mục đích:** một tin một dòng, gắn buổi và người gửi.

Migration:

```typescript
await queryRunner.query(`
  CREATE TABLE "chat_messages" (
    "id" SERIAL PRIMARY KEY,
    "session_id" integer NOT NULL REFERENCES "sessions"("id"),
    "user_id" integer NOT NULL REFERENCES "users"("id"),
    "content" text NOT NULL,
    "attachments" jsonb NOT NULL DEFAULT '[]'::jsonb,
    "created_at" timestamptz NOT NULL DEFAULT now()
  )
`);
await queryRunner.query(
  `CREATE INDEX "idx_chat_messages_session_id" ON "chat_messages" ("session_id", "id")`,
);
```

`down` xóa index rồi xóa bảng.

Entity:

```typescript
import { Column, CreateDateColumn, Entity, JoinColumn, ManyToOne, PrimaryGeneratedColumn } from 'typeorm';
import { UserEntity } from '../users/user.entity.js';

@Entity({ name: 'chat_messages' })
export class ChatMessageEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'session_id' })
  sessionId: number;

  @Column({ name: 'user_id' })
  userId: number;

  @ManyToOne(() => UserEntity)
  @JoinColumn({ name: 'user_id' })
  user: UserEntity;

  @Column({ type: 'text' })
  content: string;

  @Column({ type: 'jsonb', default: [] })
  attachments: { key: string; name: string }[];

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;
}
```

Giải thích từng dòng:

- **`session_id` có khóa ngoại**
  Không có tin của buổi không tồn tại. Index `(session_id, id)` phục vụ "200 tin cuối của buổi này": lọc theo buổi, sắp theo id.

- **`user_id` vừa là cột vừa là `ManyToOne`**
  Cột để insert không cần load user. Relation để query lịch sử lấy `full_name` khi cần. `JoinColumn` trùng tên cột, không tạo cột thứ hai.

- **`content` text**
  Không `varchar(2000)` ở DB: giới hạn 2000 là luật ứng dụng (đếm ký tự Unicode trong service). DB để text phòng khi bạn nới giới hạn bằng migration riêng... Thực ra đổi giới hạn ứng dụng không cần migration nếu cột đã là text. Giữ text.

- **`attachments` jsonb**
  Mảng `{ key, name }` trỏ file R2 đã presign (cùng kiểu bài 07). Bài này có thể để mảng rỗng. Đừng nhét base64.

- **`created_at`**
  `timestamptz`, do database điền. Thứ tự hiển thị dùng `id` tăng, không dùng `created_at`, vì id có thứ tự trong một bảng và dùng để chống trùng với socket.

Import path `UserEntity` sửa cho đúng chỗ entity user trong repo của bạn.

**Kết quả mong đợi:** migration chạy, `\d chat_messages` có đủ cột và index.

**Ý nghĩa:** chat sống sót sau khi socket ngắt và sau khi buổi `done`.

```bash
git add api/src/database/migrations api/src/modules/room
git commit -m "bai-20 buoc-1: bang chat messages"
```

Đặt entity trong `api/src/modules/chat/` nếu bạn muốn module riêng. Bài này để trong module `chat` và export repository cho gateway.

---

### Bước 2: Ghi tin và phát tin

**Mục đích:** một method, đúng thứ tự insert → emit → ack.

`api/src/modules/chat/chat.repository.ts` — `insert` và `listLatest(sessionId, limit)`:

```typescript
async listLatest(sessionId: number, limit: number) {
  const rows = await this.dataSource
    .createQueryBuilder()
    .select('m.id', 'id')
    .addSelect('m.session_id', 'sessionId')
    .addSelect('m.user_id', 'userId')
    .addSelect('u.full_name', 'authorName')
    .addSelect('m.content', 'content')
    .addSelect('m.created_at', 'createdAt')
    .from('chat_messages', 'm')
    .innerJoin('users', 'u', 'u.id = m.user_id')
    .where('m.session_id = :sessionId', { sessionId })
    .orderBy('m.id', 'DESC')
    .limit(limit)
    .getRawMany<{
      id: number;
      sessionId: number;
      userId: number;
      authorName: string;
      content: string;
      createdAt: string;
    }>();
  return rows.reverse();
}
```

`DESC` + `limit` lấy 200 tin mới nhất, `reverse()` để UI vẽ từ cũ đến mới.

`ChatService.send`:

```typescript
async send(sessionId: number, userId: number, content: string) {
  const text = content.trim();
  if (!text || text.length > 2000) {
    throw new BadRequestException('Tin nhắn từ 1 đến 2000 ký tự');
  }
  const allowed = await this.rooms.canJoin(sessionId, userId);
  if (!allowed) throw new ForbiddenException('Bạn không thuộc lớp của buổi này');
  const saved = await this.repo.insert({ sessionId, userId, content: text, attachments: [] });
  const row = await this.repo.findOneJoined(saved.id);
  if (!row) throw new BadRequestException('Không đọc lại được tin vừa lưu');
  return row;
}
```

Gateway — thêm vào `RoomGateway` bài 18, không tạo gateway mới:

```typescript
private readonly recent = new Map<number, number[]>();

@SubscribeMessage('chat:send')
async onChat(
  @ConnectedSocket() client: Socket,
  @MessageBody() body: { sessionId: number; content: string },
) {
  const userId = client.data.userId as number;
  this.assertRate(userId);
  const inRoom = client.rooms.has(`session-${body.sessionId}`);
  if (!inRoom) throw new WsException('Chưa vào phòng');
  try {
    const message = await this.chat.send(body.sessionId, userId, body.content);
    this.server.to(`session-${body.sessionId}`).emit('chat:new', message);
    return { ok: true as const, id: message.id };
  } catch (err) {
    const text = err instanceof Error ? err.message : 'Không gửi được';
    throw new WsException(text);
  }
}

private assertRate(userId: number): void {
  const now = Date.now();
  const prev = (this.recent.get(userId) ?? []).filter((t) => now - t < 10_000);
  if (prev.length >= 10) throw new WsException('Bạn gửi quá nhanh');
  prev.push(now);
  this.recent.set(userId, prev);
}
```

Giải thích từng dòng:

- **`client.rooms.has`**
  Socket.io tự cho socket một room trùng id của nó, cộng các room đã `join`. `session:join` ở bài 18 đã `join` khi thuộc lớp. Không join mà vẫn `chat:send` thì từ chối, kể cả khi họ thuộc lớp: buộc đúng thứ tự, và tránh emit vào room họ chưa nghe... Thực ra họ thuộc lớp thì `chat.send` cũng kiểm tra lại. Kiểm tra `rooms.has` là để không phát tin vào buổi họ không đang ngồi trên socket này. Giữ cả hai: gateway kiểm tra room socket, service kiểm tra lớp.

- **`assertRate` trước insert**
  Tin thứ 11 trong 10 giây không được thành dòng DB.

- **`insert` rồi `emit`**
  Payload `chat:new` là bản ghi có `id` và `authorName`. Client không tự bịa tên.

- **`return { ok, id }`**
  Ack cho **đúng** người gửi. `emit` là cho cả phòng, kể cả người gửi. Client người gửi sẽ thấy tin hai lần nếu không khử theo `id` — làm ở bước 3.

- **`WsException`**
  Ack lỗi. `BadRequestException` của HTTP không tự thành ack socket; bắt và bọc `WsException`.

`GET /api/sessions/:id/messages` — cùng `canJoin`, gọi `listLatest(id, 200)`, return mảng. Interceptor bọc `{ data: [...] }`.

Module chat export `ChatService`. `RoomModule` import `ChatModule`.

**Kết quả mong đợi:** hai client đã `session:join`. Gửi một tin: cả hai nhận `chat:new` cùng `id`. Postgres có một dòng. Gửi 11 tin trong vài giây: tin thứ 11 ack lỗi, không có dòng thứ 11. User ngoài lớp không join được nên không gửi được.

**Ý nghĩa:** luật nằm ở server. Socket chỉ vận chuyển kết quả đã ghi.

```bash
git add api/src/modules/chat api/src/modules/room
git commit -m "bai-20 buoc-2: gui chat qua gateway nest va luu db"
```

---

**Tiếp theo:** cột chat, optimistic UI, xem lại sau buổi — [bai-20-chat-phong-hoc01.md](./bai-20-chat-phong-hoc01.md).
