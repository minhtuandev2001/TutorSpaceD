# Bài 19 – Bảng trắng tldraw

**Mục tiêu:** trong phòng học, bảng chiếm phần lớn màn hình. Gia sư và học sinh vẽ cùng lúc, thấy nhau. Sync chạy ở **process riêng** `board-sync/`, không nằm trong Next, không nằm trong request Nest.

```
  RoomClient (web)
     │  useSync  wss://<board-host>/connect/session-<id>-board?token=...
     ▼
  board-sync/          process Node riêng, TLSocketRoom trong RAM
     ▲
     │  JWT ký bằng BOARD_TOKEN_SECRET
  api/  POST /api/sessions/:id/board-token
        (chỉ khi đã được vào buổi — cùng luật bài 16)
```

Ảnh PNG lúc kết thúc buổi nằm ở phần tiếp. File shape trong RAM mất nếu process `board-sync` tắt; PNG trên R2 là bản giữ lại.

**Mục tài liệu:** [tldraw sync](./glossary/05-realtime-webrtc.md#8-bảng-trắng-sync-tldraw), [tldraw sync docs](https://tldraw.dev/docs/sync).

---

## Phần 1 – Lý thuyết

### 1.1. Vẽ và đồng bộ là hai tầng

`tldraw` trên trình duyệt là editor: bút, hình, chọn, undo. Phần nhiều người cùng sửa một tài liệu là `@tldraw/sync` (client) và `@tldraw/sync-core` (server). Server giữ **một** `TLSocketRoom` cho mỗi `roomId`. Mỗi thay đổi là một bản ghi nhỏ (delta) gửi qua WebSocket; room phát cho session khác và nhập vào tài liệu chuẩn.

Hai người vẽ cùng một chỗ không khóa hàng. tldraw hợp nhất theo kiểu CRDT: cùng một shape bị hai bên sửa thì các trường hợp lại theo luật của thư viện, không phải "ai gửi sau thì đè cả shape". Bạn không viết thuật toán đó. Bạn có trách nhiệm **chỉ tồn tại một room trên một process** cho mỗi id. Hai process cùng giữ room `session-9-board` thì hai nhóm không thấy nhau và ghi đè khi ai đó nối nhầm server.

### 1.2. Vì sao không nhét vào Next hay vào Nest HTTP

| Chỗ | Vì sao không |
| --- | --- |
| Next.js | Route handler sống theo request. Bảng cần WebSocket giữ document trong RAM hàng chục phút. Nhét vào Next là cùng lỗi kiến trúc với Socket.io (bài 14) |
| Nest `listen` | Làm được về kỹ thuật (Nest cũng là process sống lâu), nhưng tài liệu này cố tình tách: video là LiveKit, chat là Socket.io trên Nest, bảng là process sync. Restart API để sửa bug nộp bài không được xóa bảng đang dạy |
| Serverless | Không có RAM chung giữa các lần gọi |

`board-sync` là một package Node trong repo, `package.json` riêng, cổng riêng (5858).

### 1.3. Vé vào bảng

URL `wss://.../connect/session-9-board` mà không có bí mật thì ai đoán id cũng vẽ. Nest ký JWT bằng `BOARD_TOKEN_SECRET` (không dùng `JWT_SECRET` của cookie đăng nhập — hai bí mật, hai việc). Claim `room` phải trùng `roomId` trên URL. `board-sync` kiểm tra **trước** khi nâng cấp WebSocket. Sai thì hủy socket, chưa tạo room.

### 1.4. Ảnh và PDF

Bảng làm việc tốt với **ảnh**. PDF nhiều trang: vẽ từng trang ra canvas (`pdfjs-dist`), thành PNG, đưa lên R2 bằng presign bài 07 (thêm folder `boards`), rồi chèn image shape. Mất lớp chữ chọn được của PDF. Đổi lại, cả lớp vẽ đè trên cùng một mặt phẳng, không mở viewer thứ hai.

---

## Phần 2 – Thực hành

---

### Bước 1: Package `board-sync`

**Mục đích:** process sync tối thiểu, ESM, không Nest.

```bash
mkdir -p board-sync/src
cd board-sync
npm init -y
npm i @tldraw/sync-core ws jose
npm i -D typescript @types/node @types/ws
```

`board-sync/package.json` — giữ version npm vừa ghi, sửa các field sau cho có:

```json
{
  "name": "board-sync",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

`board-sync/tsconfig.json`:

```json
{
  "compilerOptions": {
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "target": "ES2023",
    "strict": true,
    "skipLibCheck": true,
    "rootDir": "./src",
    "outDir": "./dist",
    "types": ["node"]
  },
  "include": ["src"]
}
```

Giải thích:

- **`"type": "module"`**
  Cùng chế độ với `api/`. Import tương đối có đuôi `.js`.

- **Không `@nestjs/core`**
  Process này không có controller, không có guard. Một file server là đủ. Thêm Nest chỉ để "cho giống" là thêm một app phải deploy không có việc.

- **`jose`**
  Kiểm JWT. Không copy `JWT_SECRET` của cookie sang đây.

**Kết quả mong đợi:** `board-sync/package.json` có `type: module`. Chưa listen.

**Ý nghĩa:** bảng trắng là service thứ tư trong repo (`web`, `api`, LiveKit trên VPS, `board-sync`), đúng sơ đồ plan: sync bảng không nằm trong Next.

```bash
git add board-sync/package.json board-sync/package-lock.json board-sync/tsconfig.json
git commit -m "bai-19 buoc-1: package board-sync"
```

Thêm `board-sync/node_modules/` đã bị `**/node_modules/` trong `.gitignore`. `board-sync/.env` bị `**/.env`.

---

### Bước 2: Server WebSocket có kiểm token

**Mục đích:** một `TLSocketRoom` mỗi room, từ chối kết nối sai vé.

`board-sync/src/server.ts`:

```typescript
import { createServer } from 'node:http';
import { jwtVerify } from 'jose';
import { WebSocketServer } from 'ws';
import { TLSocketRoom } from '@tldraw/sync-core';

const secret = new TextEncoder().encode(process.env.BOARD_TOKEN_SECRET);
const rooms = new Map<string, TLSocketRoom>();

function roomFor(roomId: string): TLSocketRoom {
  let room = rooms.get(roomId);
  if (!room) {
    room = new TLSocketRoom({
      onSessionRemoved(_room, { numSessionsRemaining }) {
        if (numSessionsRemaining === 0) {
          _room.close();
          rooms.delete(roomId);
        }
      },
    });
    rooms.set(roomId, room);
  }
  return room;
}

const server = createServer((_req, res) => {
  res.writeHead(200, { 'content-type': 'text/plain; charset=utf-8' });
  res.end('board-sync');
});

const wss = new WebSocketServer({ noServer: true });

server.on('upgrade', (req, socket, head) => {
  void (async () => {
    try {
      const url = new URL(req.url ?? '/', 'http://127.0.0.1');
      const match = /^\/connect\/([^/]+)$/.exec(url.pathname);
      const token = url.searchParams.get('token');
      const sessionId = url.searchParams.get('sessionId');
      if (!match || !token || !sessionId) {
        socket.destroy();
        return;
      }
      const roomId = decodeURIComponent(match[1]);
      const { payload } = await jwtVerify(token, secret);
      if (payload.room !== roomId) {
        socket.destroy();
        return;
      }
      wss.handleUpgrade(req, socket, head, (ws) => {
        roomFor(roomId).handleSocketConnect({ sessionId, socket: ws });
      });
    } catch {
      socket.destroy();
    }
  })();
});

const port = Number(process.env.PORT ?? 5858);
server.listen(port, () => {
  console.log(`board-sync cổng ${port}`);
});
```

Giải thích từng dòng:

- **`Map` room**
  Một id, một `TLSocketRoom`. Biến nằm trong process. Hai lần `node dist/server.js` là hai bản đồ — đừng chạy hai bản trên cùng host nếu không có router dính phiên.

- **`onSessionRemoved` ... `numSessionsRemaining === 0`**
  Người cuối đi thì `close()` và xóa khỏi map. Document trong RAM biến mất. Cố ý ở bài này: bản giữ lâu là PNG (phần tiếp), không phải JSON shape. Đang dạy mà process chết thì bảng trắng — nói thẳng trong ý nghĩa, đừng hứa persist khi chưa viết.

- **`createServer` trả `board-sync`**
  `GET /` để bạn biết process sống. Không có REST vẽ hộ.

- **`noServer: true`**
  Tự xử lý `upgrade` để kịp kiểm JWT **trước** khi WebSocket tồn tại. Không có cửa sổ "nối xong mới xác thực".

- **`sessionId` trên query**
  `useSync` của tldraw gắn query này khi mở socket. Thiếu thì hủy. `handleSocketConnect` cần đúng id phiên trình duyệt, không phải id buổi học.

- **`payload.room !== roomId`**
  Token của bảng buổi 9 không mở được path buổi 10.

- **`handleSocketConnect({ sessionId, socket })`**
  API của `@tldraw/sync-core`. Room tự gắn listener message. Mọi người `isReadonly` mặc định false: cả lớp được vẽ (mục tiêu bài).

- **`catch { socket.destroy() }`**
  JWT hết hạn hoặc sai secret: không log token. Token là vé, không phải thứ để in ra.

`board-sync/.env`:

```bash
BOARD_TOKEN_SECRET=chuoi-dai-khac-jwt-secret
PORT=5858
```

**Kết quả mong đợi:** `npm run build && npm start` in `board-sync cổng 5858`. `curl http://127.0.0.1:5858` ra chữ `board-sync`. Trình duyệt mở `ws://` không token thì bị đứt, không có room trong map (bạn có thể tạm `console.log(rooms.size)` rồi xóa trước commit).

**Ý nghĩa:** xác thực xong mới có socket. Room không nằm trong Next.

```bash
git add board-sync
git commit -m "bai-19 buoc-2: websocket tldraw kiem tra jwt"
```

---

### Bước 3: Nest ký vé bảng

**Mục đích:** cùng luật vào buổi như token LiveKit. Secret bảng không đặt trong `web/.env`.

Thêm `BOARD_TOKEN_SECRET` vào `api/.env` và tên biến vào `api/.env.example`. Cùng giá trị với `board-sync/.env`. Thêm `BOARD_PUBLIC_URL=ws://localhost:5858` vào `api/.env` (production là `wss://board.<domain>`).

Trong `RoomTokenService` hoặc một `BoardTokenService` cạnh đó:

```typescript
async createBoardToken(sessionId: number, user: AuthUser): Promise<{ token: string; url: string }> {
  const session = await this.repo.findSession(sessionId);
  if (!session) throw new NotFoundException('Không có buổi học này');
  const isTeacher = session.teacherId === user.id;
  const isStudent = !isTeacher && (await this.repo.isStudentInSession(sessionId, user.id));
  if (!isTeacher && !isStudent) throw new ForbiddenException('Bạn không thuộc lớp của buổi này');

  const room = `session-${sessionId}-board`;
  const token = await this.jwt.signAsync(
    { sub: user.id, room },
    { secret: this.config.getOrThrow<string>('BOARD_TOKEN_SECRET'), expiresIn: '4h' },
  );
  const url = `${this.config.getOrThrow<string>('BOARD_PUBLIC_URL')}/connect/${room}`;
  return { token, url };
}
```

Giải thích từng dòng:

- **Cùng `findSession` / `isStudentInSession`**
  Không có cửa sau. Link email phòng không được tự mở bảng của lớp khác.

- **`room` tên `session-<id>-board`**
  Khác tên phòng LiveKit `session-<id>`. Hai hệ thống, hai id, kẻo nhầm log.

- **`secret` riêng trong `signAsync`**
  `JwtService` mặc định ký cookie bằng `JWT_SECRET`. Override `secret` để vé bảng không dùng được làm cookie đăng nhập và ngược lại.

- **`expiresIn: '4h'`**
  Khớp buổi. Hết hạn thì client gọi lại endpoint, `useSync` nhận `uri` dạng hàm (phần UI).

- **URL không kèm token**
  Token trả field riêng. Client gắn `?token=` lúc nối, để log server của Next không vô tình lưu URL đầy đủ nếu bạn lỡ đưa cả chuỗi vào `href`.

`POST /api/sessions/:id/board-token` trên controller room, giống `room-token`: không `@Public()`, `ParseIntPipe`, return `{ token, url }`.

**Kết quả mong đợi:** học sinh trong lớp nhận 200 `{ data: { token, url } }`. Người ngoài lớp 403. `board-sync` với đúng secret chấp nhận URL `url + '?token=' + token` khi client của tldraw thêm `sessionId`.

**Ý nghĩa:** Nest là chỗ quyết định ai được vẽ. `board-sync` chỉ kiểm vé, không có bảng `class_students`.

```bash
git add api/src/modules/room api/.env.example
git commit -m "bai-19 buoc-3: api ky token bang trang"
```

---

**Tiếp theo:** gắn bảng vào layout phòng, ảnh đề, PNG — [bai-19-bang-trang-tldraw01.md](./bai-19-bang-trang-tldraw01.md).
