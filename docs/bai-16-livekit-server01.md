# Bài 16 (tiếp) – Token phòng do `api/` ký

Phần trước (SFU, cổng, Compose): [bai-16-livekit-server.md](./bai-16-livekit-server.md).

---

### Bước 4: SDK và biến môi trường của API

**Mục đích:** chỉ process Nest giữ secret LiveKit. `web/.env` không có key này.

```bash
cd api
npm i livekit-server-sdk
```

Giải thích:

- **`livekit-server-sdk`**
  Ký `AccessToken` và, từ bài 18, gọi Room Service API. Chạy trên server. Gói client React là bài 17, cài trong `web/`.

Thêm vào `api/.env` và **tên biến** vào `api/.env.example`:

```bash
LIVEKIT_URL=wss://live.example.com
LIVEKIT_HTTP_URL=https://live.example.com
LIVEKIT_API_KEY=devkey
LIVEKIT_API_SECRET=same-secret-as-livekit-yaml
```

Giải thích từng tham số:

- **`LIVEKIT_URL`**
  Đưa cho trình duyệt. `wss` là WebSocket qua TLS, vào Caddy cổng 443. Không có path, không có secret.

- **`LIVEKIT_HTTP_URL`**
  `RoomServiceClient` (bài 18) gọi REST. Cùng host, scheme `https`, không phải `wss`. SDK server không dùng URL WebSocket.

- **`LIVEKIT_API_KEY`**
  Đúng tên bên trái trong `keys:` của `livekit.yaml` trên VPS.

- **`LIVEKIT_API_SECRET`**
  Đúng chuỗi bên phải. Lệch một ký tự thì JWT vẫn "ký được" ở Nest nhưng LiveKit từ chối lúc join.

**Kết quả mong đợi:** `git status` không liệt kê `api/.env`. `api/.env.example` có bốn tên biến, giá trị để trống hoặc placeholder rõ là ví dụ.

**Ý nghĩa:** hai URL vì hai giao thức. Secret một nơi.

```bash
git add api/package.json api/package-lock.json api/.env.example
git commit -m "bai-16 buoc-4: sdk livekit va bien moi truong api"
```

---

### Bước 5: Ai được nhận token

**Mục đích:** mọi đường vào phòng (nút trên lịch, link trong email bài 15) đều đi qua một hàm. Hàm đó đọc Postgres rồi mới ký.

Quyền bài này, trước khi có khóa phòng (bài 18):

| Người | Điều kiện | `canPublish` |
| --- | --- | --- |
| Gia sư | `classes.teacher_id` trùng `user.id` của buổi | `true` |
| Học sinh | có dòng `class_students` của lớp chứa buổi | `false` |
| Người khác | — | không có token, 403 |

`canSubscribe: true` cho cả hai: học sinh phải nghe được gia sư. `canPublish: false` nghĩa là học sinh không gửi track mic/cam/share. Bài 18 mới nới quyền lúc đang học, bằng Room Service, không bằng cách bảo client tự ký lại.

`api/src/modules/room/room.repository.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { DataSource } from 'typeorm';

export type SessionAccessRow = {
  sessionId: number;
  status: string;
  teacherId: number;
  className: string;
};

@Injectable()
export class RoomRepository {
  constructor(private readonly dataSource: DataSource) {}

  findSession(sessionId: number): Promise<SessionAccessRow | undefined> {
    return this.dataSource
      .createQueryBuilder()
      .select('s.id', 'sessionId')
      .addSelect('s.status', 'status')
      .addSelect('c.teacher_id', 'teacherId')
      .addSelect('c.name', 'className')
      .from('sessions', 's')
      .innerJoin('classes', 'c', 'c.id = s.class_id')
      .where('s.id = :sessionId', { sessionId })
      .getRawOne<SessionAccessRow>();
  }

  async isStudentInSession(sessionId: number, userId: number): Promise<boolean> {
    const row = await this.dataSource
      .createQueryBuilder()
      .select('cs.student_id', 'studentId')
      .from('class_students', 'cs')
      .innerJoin('sessions', 's', 's.class_id = cs.class_id')
      .where('s.id = :sessionId', { sessionId })
      .andWhere('cs.student_id = :userId', { userId })
      .getRawOne<{ studentId: number }>();
    return row != null;
  }
}
```

Giải thích từng dòng:

- **`findSession`**
  Một query lấy buổi và chủ lớp. Không có buổi thì `getRawOne` trả `undefined` — service sẽ 404, không ký token "phòng ma".

- **`c.teacher_id`**
  Cột thật trên Postgres (bài 05 `JoinColumn`). Alias `teacherId` để code đọc camelCase.

- **`isStudentInSession`**
  Join `class_students` với `sessions` theo `class_id`. Học sinh của lớp khác, dù biết `sessionId`, không có dòng. Không tin `role` trong JWT một mình: role `student` không có nghĩa là thuộc lớp này.

- **Tham số `:sessionId` / `:userId`**
  Không nối chuỗi vào SQL.

`api/src/modules/room/room-token.service.ts`:

```typescript
import { ForbiddenException, Injectable, NotFoundException } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { AccessToken } from 'livekit-server-sdk';
import type { AuthUser } from '../../common/types/auth-user.js';
import { RoomRepository } from './room.repository.js';

@Injectable()
export class RoomTokenService {
  constructor(
    private readonly repo: RoomRepository,
    private readonly config: ConfigService,
  ) {}

  async create(sessionId: number, user: AuthUser): Promise<{ token: string; url: string }> {
    const session = await this.repo.findSession(sessionId);
    if (!session) throw new NotFoundException('Không có buổi học này');
    if (session.status === 'done' || session.status === 'rested') {
      throw new ForbiddenException('Buổi học đã kết thúc');
    }

    const isTeacher = session.teacherId === user.id;
    const isStudent = !isTeacher && (await this.repo.isStudentInSession(sessionId, user.id));
    if (!isTeacher && !isStudent) {
      throw new ForbiddenException('Bạn không thuộc lớp của buổi này');
    }

    const at = new AccessToken(
      this.config.getOrThrow<string>('LIVEKIT_API_KEY'),
      this.config.getOrThrow<string>('LIVEKIT_API_SECRET'),
      {
        identity: `user-${user.id}`,
        ttl: 60 * 60 * 4,
      },
    );
    at.addGrant({
      room: `session-${sessionId}`,
      roomJoin: true,
      canPublish: isTeacher,
      canSubscribe: true,
      canPublishData: true,
    });

    return {
      token: await at.toJwt(),
      url: this.config.getOrThrow<string>('LIVEKIT_URL'),
    };
  }
}
```

Giải thích từng dòng:

- **`AuthUser`**
  Đúng object bài 04: `{ id, role, email }` từ DB, không đọc claim `role` rồi tin. Nếu file type của bạn đang để cạnh decorator thì import đúng path đó; tên field phải là `id`.

- **`status === 'done' | 'rested'`**
  Không phát token cho buổi đã xong hoặc đã nghỉ. `upcoming` và `live` được vào (vào sớm vài phút vẫn cần token).

- **`isTeacher` so `teacherId === user.id`**
  Gia sư khác, dù `role === 'tutor'`, không phải chủ lớp này thì không vào. Chống "class-bombing": biết id buổi không đủ.

- **`identity: user-${user.id}`**
  Chuỗi ổn định. Bài 18 mute/kick dùng đúng identity này. Đừng dùng email: email đổi được, và nó lộ trong metadata phòng.

- **`ttl: 60 * 60 * 4`**
  JWT sống 4 giờ, đơn vị giây. Một buổi ngắn hơn TTL nên không hết hạn giữa giờ. Hết hạn thì client xin lại cùng endpoint (bài 17), không gia hạn tại trình duyệt.

- **`room: session-${sessionId}`**
  Tên phòng LiveKit. Khác `sessionId` số ở URL Nest. Mọi người trong buổi phải nhận cùng tên thì mới thấy nhau.

- **`roomJoin: true`**
  Grant cho phép vào đúng room đã ghi. Thiếu thì token hợp lệ nhưng join bị từ chối.

- **`canPublish: isTeacher`**
  Boolean tính trên server. Học sinh nhận `false`. Sửa bằng DevTools không đổi JWT vì secret không ở client.

- **`canPublishData: true`**
  Data channel (bài sau có thể dùng). Không phải quyền bật cam.

- **`return { token, url }`**
  Controller trả object này. Interceptor bài 04 bọc thành `{ data: { token, url } }`. Đừng tự bọc thêm `data` trong service — client sẽ phải đọc `data.data`.

Nếu `AuthUser` chưa có file riêng, tạo `api/src/common/types/auth-user.ts`:

```typescript
export type AuthUser = {
  id: number;
  role: 'tutor' | 'student';
  email: string;
};
```

`api/src/modules/room/room.controller.ts`:

```typescript
import { Controller, Param, ParseIntPipe, Post } from '@nestjs/common';
import { CurrentUser } from '../../common/decorators/current-user.decorator.js';
import type { AuthUser } from '../../common/types/auth-user.js';
import { RoomTokenService } from './room-token.service.js';

@Controller('sessions')
export class RoomTokenController {
  constructor(private readonly tokens: RoomTokenService) {}

  @Post(':id/room-token')
  create(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
    return this.tokens.create(id, user);
  }
}
```

Giải thích từng dòng:

- **`@Controller('sessions')`**
  Prefix toàn cục `api` đã có từ bài 01, nên URL là `POST /api/sessions/:id/room-token`. Cùng origin với web nhờ rewrite.

- **`ParseIntPipe`**
  `:id` không phải số thì 400, trước khi chạm repository.

- **Không `@Public()`**
  Guard JWT toàn cục. Không cookie thì 401, không tới chỗ ký.

- **`return this.tokens.create`**
  Promise object `{ token, url }`. Không `res.json` tay.

`api/src/modules/room/room.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { RoomRepository } from './room.repository.js';
import { RoomTokenController } from './room.controller.js';
import { RoomTokenService } from './room-token.service.js';

@Module({
  controllers: [RoomTokenController],
  providers: [RoomRepository, RoomTokenService],
  exports: [RoomTokenService],
})
export class RoomModule {}
```

`exports` để bài 18 gọi lại `create` khi kiểm tra khóa phòng, không copy hàm ký.

Đưa `RoomModule` vào `AppModule`.

**Kết quả mong đợi:** đăng nhập gia sư chủ lớp, `POST /api/sessions/<id>/room-token` với cookie (trình duyệt hoặc `curl -b`). HTTP 200, body dạng `{ "data": { "token": "<jwt>", "url": "wss://..." } }`. Học sinh trong lớp: 200, giải mã payload (không cần verify) tại [jwt.io](https://jwt.io) hoặc `cut` — phần giữa của JWT, base64 — thấy `video` grant `canPublish: false`. Tài khoản không thuộc lớp: 403 `{ error: ... }`. Không gửi `LIVEKIT_API_SECRET` trong JSON.

Cách xem payload không cần trang web: phần giữa của token (giữa hai dấu chấm) là base64url.

```bash
node -e "const t=process.argv[1].split('.')[1]; console.log(Buffer.from(t,'base64url').toString())" 'DÁN_TOKEN'
```

**Ý nghĩa:** quyền publish là claim đã ký. Client muốn "tự cấp quyền" thì phải có secret — secret không rời `api/`.

```bash
git add api/src/modules/room api/src/common/types/auth-user.ts api/src/app.module.ts
git commit -m "bai-16 buoc-5: api ky token phong livekit"
```

---

### Bước 6: Hai thiết bị thấy nhau

**Mục đích:** chứng minh server và token, trước khi làm UI phòng ở bài 17.

Trang tạm `web/src/app/room-test/page.tsx` là client component (`'use client'`). Cài đúng hai gói trong `web/`:

```bash
cd web
npm i livekit-client @livekit/components-react
```

Trang làm ba việc: nút gọi `POST /api/sessions/<id>/room-token` (`credentials: 'include'`), đọc `body.data.token` và `body.data.url`, render `<LiveKitRoom token serverUrl connect audio video>` bọc `<VideoConference />`. Ô nhập `sessionId`. Xong bài 17 thì xóa trang này hoặc để sau route `/tutor/room` — đừng để trang test không kiểm tra quyền trên server. Quyền thật đã nằm ở API; trang test chỉ là kính soi.

Ma trận, hai tài khoản thật (một tutor chủ lớp, một học sinh trong lớp), hai máy:

| | Kết quả cần thấy |
| --- | --- |
| Hai laptop cùng wifi | Thấy và nghe nhau |
| Điện thoại 4G và laptop wifi | Thấy và nghe nhau |
| `docker compose logs livekit` khi một bên không có hình | Có ICE/TURN, hoặc lỗi cert nếu bạn trỏ sai `turn.domain` |

Học sinh `canPublish: false` thì máy học sinh **không** gửi được cam. Muốn thấy hình hai chiều ở bước này, tạm thời hai tài khoản đều là... không. Đừng nới `canPublish` cho học sinh để "dễ test". Hãy đăng nhập **hai gia sư** chỉ nếu cả hai là chủ — không đúng dữ liệu. Cách thử hình học sinh: dùng hai trình duyệt cùng tài khoản tutor (hai identity trùng sẽ đá nhau). Cách đúng với grant hiện tại: máy tutor bật cam, máy học sinh **thấy** hình tutor và **không** publish được. Đó là bài test của grant, không phải lỗi.

**Kết quả mong đợi:** học sinh thấy hình gia sư. Gia sư không thấy track video từ học sinh. Log LiveKit không báo invalid token.

**Ý nghĩa:** lỗi "vào phòng không có hình" từ giờ được tách: token (403 hoặc `canPublish`), signaling (`wss` chết), hoặc UDP/TURN (log LiveKit). Bài 17 xây UI trên đường đã thông.

```bash
git add web/package.json web/package-lock.json web/src/app/room-test
git commit -m "bai-16 buoc-6: thu hai thiet bi voi token api"
```

---

### Bước 7: Câu trả lời

Viết `docs/tra-loi/bai-16.md`.

```bash
git add docs/tra-loi/bai-16.md
git commit -m "bai-16 buoc-7: tra loi cau hoi livekit"
git tag bai-16
```

---

## Tiêu chí hoàn thành

- [ ] LiveKit trên VPS lên không lỗi config; signaling qua `wss://live...` cổng 443.
- [ ] `POST /api/sessions/:id/room-token` trả `{ data: { token, url } }`; secret không có trong `web/.env`.
- [ ] Học sinh trong lớp nhận `canPublish: false` và vẫn thấy hình gia sư.
- [ ] Người không thuộc lớp nhận 403.
- [ ] Hai mạng (wifi và 4G) nghe và thấy được luồng gia sư đang publish.

## Câu hỏi kiểm tra

Trả lời trong [docs/tra-loi/bai-16.md](./tra-loi/bai-16.md).

1. Lớp 5 người bật cam, mesh khác SFU ở chỗ nào trên đường uplink của một máy học sinh? Bài này chọn SFU vì việc gì mà mesh không làm được trong lộ trình (gợi ý: bài 22)?

2. JWT LiveKit trong bài chứa những grant nào? Vì sao `canPublish` phụ thuộc "có phải chủ lớp không", không phụ thuộc mỗi `user.role === 'tutor'`?

3. TURN TLS để ở 5349, signaling để ở 443 qua Caddy. Mỗi cổng gỡ tình huống mạng nào? Tình huống nào **chưa** gỡ được với cách chia cổng này?

4. Trình duyệt tự ký token được không? Chặn bằng thứ gì nằm ở đâu? `LIVEKIT_HTTP_URL` dùng cho ai, `LIVEKIT_URL` dùng cho ai?

5. Học sinh biết `sessionId`, gọi `POST /api/sessions/:id/room-token`. Ba kết quả 401, 403, 200 khác nhau khi nào?
