# Bài 14 – Thông báo trong ứng dụng

**Mục tiêu:** Học sinh đang mở web thì thấy badge ngay khi có bài mới hoặc bài vừa được chấm. Học sinh đang tắt máy thì mở lại vẫn thấy dòng đó trong danh sách. Nhắc hạn mỗi bài chỉ một lần. Đánh dấu đã đọc thì badge giảm.

```
Service nghiệp vụ
    notifyUser()
        ├─ INSERT notifications
        └─ gateway.emit → room user-<id>
                │
                ▼
        socket.io-client (JWT 60 giây, không đi qua rewrite Next)
```

Socket.io sống trên Nest, cùng process API. Không bọc Next bằng `server.mjs`.

---

## Phần 1 – Lý thuyết

### 1.1. Hai lớp: bảng và socket

Realtime chỉ tới được máy đang nối. Tắt máy giữa chừng thì sự kiện mất. Dòng trong `notifications` còn đó khi họ đăng nhập lại. Thứ tự trong `notifyUser` là ghi bảng trước, phát socket sau. Ghi thất bại thì không phát một thông báo không có id để đánh dấu đã đọc. Phát thất bại (người đó offline) thì dòng vẫn còn cho lần mở sau.

### 1.2. Cookie không sang cổng socket

Trình duyệt gọi `/api/...` cùng origin với web, Next rewrite sang Nest, cookie httpOnly đi theo. WebSocket không đi qua rewrite đó. Client nối thẳng `NEXT_PUBLIC_WS_URL` (ví dụ `http://localhost:3001`). Cookie gắn với origin web, không được gửi sang cổng 3001.

`GET /api/auth/ws-token` (cookie web, đã đăng nhập) trả JWT sống 60 giây, claim `sub` là id user. Client giữ token trong bộ nhớ, đưa vào `auth` của handshake, rồi bỏ. Không ghi `localStorage`. Hết hạn thì xin token mới lúc reconnect.

### 1.3. Xác thực lúc nối, room theo user

`handleConnection` kiểm JWT. Sai thì `disconnect`. Đúng thì `join('user-' + sub)`. Mọi thông báo của người đó phát vào room này.

Room lớp (`class-12`) dành cho việc cả lớp cùng nghe, ví dụ trạng thái phòng học ở bài 20. Thông báo "bài của bạn đã chấm" không phải việc của cả lớp. Room user tránh việc học sinh A nhận payload điểm của học sinh B.

Không kiểm tra quyền ở từng event `notification` phía client để "đỡ" handshake. Socket không auth là socket được nghe room nếu họ đoán được tên room hoặc nếu server lỡ để họ join. Cửa là lúc nối.

### 1.4. Nhắc hạn phải nhớ là đã nhắc

Job mỗi giờ tìm bài hạn trong 24 giờ tới, assignee chưa nộp. Không có dấu "đã gửi" thì cùng một bài bị nhắc 24 lần. Dấu đó là một dòng `notifications` type `deadline_soon` có `payload.assignmentId` trùng. Có rồi thì bỏ qua. Đó là idempotent của cron, cùng ý với sinh lại lịch ở bài 09.

---

## Phần 2 – Thực hành

### Bước 1: Gói và token ngắn

**Mục đích:** Nest nói Socket.io được, web có client, và có URL socket công khai.

```bash
cd api && npm i @nestjs/websockets @nestjs/platform-socket.io socket.io
cd ../web && npm i socket.io-client
```

Giải thích từng tham số:

- `cd api &&` — gateway chạy trong API.
- `@nestjs/websockets` — `@WebSocketGateway`, `OnGatewayConnection`.
- `@nestjs/platform-socket.io` — adapter Socket.io cho Nest. Thiếu gói này, gateway không đứng trên Socket.io.
- `socket.io` — server.
- `cd ../web` — client ở frontend.
- `socket.io-client` — `io()` trên trình duyệt.

`api/.env` và `.env.example`: `WEB_ORIGIN=http://localhost:3000`. `web/.env`: `NEXT_PUBLIC_WS_URL=http://localhost:3001`. Cổng 3001 là cổng Nest đã listen từ bài 01, không phải cổng Next.

Trong `AuthController`, thêm route đã đăng nhập (không `@Public()`):

```typescript
@Get('ws-token')
async wsToken(@CurrentUser() user: AuthUser) {
  const token = await this.jwt.signAsync(
    { sub: user.id, role: user.role },
    { expiresIn: '60s' },
  );
  return { token };
}
```

Giải thích từng dòng:

- `@Get('ws-token')` — `GET /api/auth/ws-token`. Cookie đi qua rewrite như mọi API khác.
- `signAsync` — cùng `JwtService` và cùng secret với cookie đăng nhập, để gateway một cách verify. `expiresIn: '60s'` chỉ áp cho lần ký này, không đổi tuổi cookie.
- `sub` — id user, đúng claim gateway đọc. Không nhét quyền chi tiết vào token ngắn; room chỉ cần biết bạn là ai.
- `return { token }` — interceptor thành `{ data: { token } }`.

**Kết quả mong đợi:** Đăng nhập, `GET /api/auth/ws-token` → `{ data: { token } }`. Giải mã token (jwt.io hoặc một dòng debug) thấy `exp` cách `iat` khoảng 60 giây. Không cookie → 401.

**Ý nghĩa:** Token ngắn chỉ để bắt tay socket. Nó không thay cookie của các API còn lại.

```bash
git add api/package.json api/package-lock.json api/.env.example web/package.json web/package-lock.json web/.env.example api/src/modules/auth
git commit -m "bai-14 buoc-1: ws-token va goi socket"
```

### Bước 2: Gateway

**Mục đích:** Socket không token thì rớt. Socket đúng thì vào room của đúng user. Service khác phát được vào room đó.

`api/src/modules/notifications/notifications.gateway.ts`:

```typescript
import { OnGatewayConnection, WebSocketGateway, WebSocketServer } from '@nestjs/websockets';
import { JwtService } from '@nestjs/jwt';
import { Logger } from '@nestjs/common';
import type { Server, Socket } from 'socket.io';

@WebSocketGateway({ cors: { origin: process.env.WEB_ORIGIN, credentials: true } })
export class NotificationsGateway implements OnGatewayConnection {
  private readonly logger = new Logger(NotificationsGateway.name);

  @WebSocketServer()
  server: Server;

  constructor(private readonly jwt: JwtService) {}

  async handleConnection(client: Socket) {
    try {
      const token = client.handshake.auth?.token;
      if (typeof token !== 'string' || !token) {
        client.disconnect();
        return;
      }
      const payload = await this.jwt.verifyAsync<{ sub: number }>(token);
      client.data.userId = payload.sub;
      await client.join(`user-${payload.sub}`);
    } catch (error) {
      this.logger.warn(`socket rejected: ${(error as Error).message}`);
      client.disconnect();
    }
  }

  emitToUser(userId: number, event: string, payload: unknown) {
    this.server.to(`user-${userId}`).emit(event, payload);
  }
}
```

Giải thích từng dòng:

- `@WebSocketGateway` — Nest gắn class này vào server HTTP của API, không tạo process thứ hai. `cors.origin` là origin web. Socket từ trang `localhost:3000` nối tới `localhost:3001` là cross-origin, không có CORS thì trình duyệt chặn.
- `credentials: true` — cho phép handshake kèm cookie nếu sau này có. Token vẫn đi trong `auth`, không dựa vào cookie.
- `process.env.WEB_ORIGIN` đọc lúc class được đánh giá. Hãy bảo đảm `ConfigModule` đã nạp `.env` trước khi module gateway khởi tạo (bài 02 đã `ConfigModule.forRoot({ isGlobal: true })` ở đầu `AppModule`). Nếu origin undefined, tạm thời không client nào nối được — đó là lỗi cấu hình dễ thấy, hơn là để `origin: true` mở mọi nơi.
- `@WebSocketServer() server` — Nest gán instance Socket.io sau khi gateway lên. Đừng dùng `server` trong constructor: lúc đó chưa gán. `emitToUser` chỉ chạy khi đã có kết nối hoặc khi service gọi sau lúc boot, thì đã gán xong.
- `handleConnection` — mỗi socket mới. Không có decorator event nào khác ở bài này: client không gửi lệnh nghiệp vụ qua socket thông báo. Server chỉ đẩy.
- `handshake.auth.token` — đúng chỗ `io(url, { auth: { token } })` đặt. Không đọc query string: query dính vào log proxy.
- Token không phải chuỗi thì `disconnect` và `return`. `disconnect` trong `try` không ném, nên không cần `catch` cho nhánh này.
- `verifyAsync` — sai chữ ký hoặc hết 60 giây thì ném, rơi xuống `catch`, đóng socket. Không `join`.
- `client.data.userId` — để bài 20 biết socket này là ai mà không verify lại mỗi event. Bài này chưa đọc lại field đó.
- `join('user-' + sub)` — room. Tên có tiền tố `user-` để khỏi trùng room `class-` sau này.
- `catch` — log một dòng, không log cả token. Rồi ngắt.
- `emitToUser` — `to(room).emit`. Socket không ở room thì lời gọi không lỗi, chỉ không ai nhận. Đó là trường hợp offline, bảng đã lưu.

`JwtModule` phải có mặt trong module thông báo (import `AuthModule` nếu module đó export `JwtModule`, đúng cách bài 03 đã export để module khác verify). Đăng ký `NotificationsGateway` trong `providers`.

**Kết quả mong đợi:** Bật API, chưa cần UI. Một script ngắn dùng `socket.io-client` với token vừa xin thì nối được. Token `abc` thì socket bị ngắt, log "socket rejected".

**Ý nghĩa:** Room là danh sách người nhận. Không có danh sách đó, `emit` toàn server sẽ đưa thông báo của người này cho mọi tab đang mở.

```bash
git add api/src/modules/notifications
git commit -m "bai-14 buoc-2: gateway socket thong bao"
```

### Bước 3: Bảng `notifications`

**Mục đích:** Có dòng để người offline đọc, và để cron biết đã nhắc.

```typescript
import { Column, CreateDateColumn, Entity, PrimaryGeneratedColumn } from 'typeorm';

export type NotificationType = 'assignment_new' | 'assignment_graded' | 'deadline_soon' | 'session_reminder';

export type NotificationPayload = {
  title: string;
  body: string;
  link?: string;
  assignmentId?: number;
};

@Entity({ name: 'notifications' })
export class NotificationEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'user_id' })
  userId: number;

  @Column({ type: 'enum', enum: ['assignment_new', 'assignment_graded', 'deadline_soon', 'session_reminder'], enumName: 'notification_type' })
  type: NotificationType;

  @Column({ type: 'jsonb' })
  payload: NotificationPayload;

  @Column({ name: 'read_at', type: 'timestamptz', nullable: true })
  readAt: Date | null;

  @CreateDateColumn({ name: 'created_at', type: 'timestamptz' })
  createdAt: Date;
}
```

Giải thích từng dòng:

- Bốn `type` — bài mới, đã chấm, sắp hạn, nhắc buổi. `session_reminder` để bài 15 khỏi thêm giá trị enum bằng migration nữa. Bài này chưa phát type đó.
- `payload` — tiêu đề, nội dung, link tương đối (`/student/assignments/3`), và `assignmentId` khi thông báo gắn với một bài. Cron tìm theo `assignmentId`.
- `readAt` null — chưa đọc. Badge đếm `read_at IS NULL`. Không dùng boolean `read`: mốc thời gian cho biết đọc lúc nào.
- `userId` — người nhận, không phải người gây ra sự kiện. Một bài giao cho 20 em là 20 dòng.

Index `(user_id, read_at)` giúp badge. Thêm `@Index(['userId', 'readAt'])` trên class rồi generate migration `CreateNotifications`.

**Kết quả mong đợi:** Bảng có enum `notification_type` gồm bốn giá trị, `payload` jsonb, `read_at` null được.

**Ý nghĩa:** Socket là đường nhanh. Bảng là đường chắc. Thiếu bảng thì tắt tab là mất thông báo.

```bash
git add api/src/modules/notifications api/src/database
git commit -m "bai-14 buoc-3: bang notifications"
```

Phần tiếp: [Bài 14 – phần 2](./bai-14-thong-bao-in-app01.md) (`notifyUser`, cron hạn, chuông trên nav).
