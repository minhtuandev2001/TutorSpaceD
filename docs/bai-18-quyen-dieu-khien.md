# Bài 18 – Quyền điều khiển trong phòng

**Mục tiêu:** gia sư tắt mic cả lớp, mời một học sinh nói, khóa phòng, đá người. Học sinh đang ở trong phòng thấy đổi ngay. Học sinh vào sau khi khóa không nhận token.

```
  Nút trên web ──POST /api/rooms/:sessionId/...──► RoomControlService (Nest)
        │                                              │
        │                                              ├─ RoomServiceClient ──► LiveKit (HTTPS)
        │                                              ├─ UPDATE bảng rooms
        │                                              └─ socket emit room:state  (namespace /room)
        ▼
  Học sinh đang nối: setMicrophoneEnabled / toast
  Học sinh chưa vào: POST room-token → 403
```

Socket.io vẫn là gateway **trên Nest**, namespace `/room`. Không mở server Socket trong Next.

**Mục tài liệu:** [LiveKit](./glossary/05-realtime-webrtc.md#7-livekit), Room Service `UpdateParticipant`.

---

## Phần 1 – Lý thuyết

### 1.1. Đổi quyền tại chỗ, không phát token mới để "lật"

`AccessToken` là ảnh quyền lúc vào. Muốn học sinh đang ngồi bắt đầu được nói, có hai cách:

| | Xin token mới rồi reconnect | `RoomServiceClient.updateParticipant` |
| --- | --- | --- |
| Trải nghiệm | Rớt hình vài giây | Track đang xem không đứt |
| Ai làm | Client phải biết là mình được mời | Server đổi permission; LiveKit thu hồi JWT cũ của người đó và cấp JWT mới **cho kết nối đang mở** |
| Phù hợp | Lần join đầu (bài 16) | Mời nói, tắt mic, giữa buổi |

Gọi đúng overload hiện tại của SDK:

```typescript
await roomService.updateParticipant(room, identity, {
  permission: { canSubscribe, canPublish, canPublishData, canPublishSources },
});
```

Permission cập nhật **cả cụm**. Chỉ gửi `canPublish: true` mà bỏ `canSubscribe` có thể làm người đó mất quyền nghe. Hãy gửi đủ các cờ bạn muốn giữ.

`mutePublishedTrack(room, identity, trackSid, true)` tắt một track đã publish. Mặc định LiveKit không cho server unmute hộ (quyền riêng tư). Học sinh vẫn tự unmute được nếu `canPublish` còn true. Muốn "tắt và không bật lại": mute track **rồi** `canPublish: false` (hoặc bỏ `MICROPHONE` khỏi `canPublishSources`).

Số `TrackSource` của LiveKit: camera `1`, microphone `2`, màn hình `3`, tiếng màn hình `4`.

### 1.2. DB và socket, mỗi thứ một việc

| | Bảng `rooms` | Socket `room:state` |
| --- | --- | --- |
| Ai đọc | `create` token, người vào sau | Người đang ngồi trong phòng |
| Sống sót restart API | Có | Không — người đang mở trang xin lại bằng `GET` trạng thái |

Người vào sau không nhận event cũ. Khóa phòng chỉ nằm trên socket thì họ vẫn xin được token. Chỉ nằm trên DB thì người đang học không thấy nút đổi cho đến khi refresh.

### 1.3. Khóa phòng và lỗ "token xin trước"

`isLocked` kiểm trong `RoomTokenService`: học sinh → 403. Người đã cầm JWT từ **trước** lúc khóa vẫn join được cho đến khi LiveKit từ chối. Đóng lỗ đó bằng webhook `participant_joined`:

- Nếu phòng không khóa: thêm `userId` vào `admitted_user_ids`.
- Nếu phòng đang khóa, học sinh, và id **không** nằm trong danh sách đã vào: `removeParticipant`.

Học sinh đã ở trong phòng (có trong `admitted_user_ids`) rớt 4G rồi vào lại vẫn được. Người chỉ kịp xin token, chưa kịp join, thì bị đá. Gia sư không bị webhook này đá.

### 1.4. Trình duyệt vẫn là chủ mic

Server cấp `canPublish` không bật được mic vật lý. Sau khi được mời, client gọi `setMicrophoneEnabled(true)`. Trình duyệt có thể hiện hộp xin quyền. Học sinh bấm chặn thì tile vẫn tắt — gia sư thấy cam off, đó là kết quả đúng, không phải bug quyền LiveKit.

---

## Phần 2 – Thực hành

---

### Bước 1: Bảng `rooms`

**Mục đích:** sự thật bền cho khóa phòng và danh sách người đã được vào.

Migration:

```typescript
import { MigrationInterface, QueryRunner } from 'typeorm';

export class CreateRooms1732410000000 implements MigrationInterface {
  name = 'CreateRooms1732410000000';

  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`
      CREATE TABLE "rooms" (
        "id" SERIAL PRIMARY KEY,
        "session_id" integer NOT NULL UNIQUE REFERENCES "sessions"("id"),
        "is_locked" boolean NOT NULL DEFAULT false,
        "allow_student_publish" boolean NOT NULL DEFAULT false,
        "admitted_user_ids" jsonb NOT NULL DEFAULT '[]'::jsonb,
        "speaker_user_ids" jsonb NOT NULL DEFAULT '[]'::jsonb
      )
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`DROP TABLE "rooms"`);
  }
}
```

Entity `api/src/modules/room/room.entity.ts`:

```typescript
import { Column, Entity, PrimaryGeneratedColumn } from 'typeorm';

@Entity({ name: 'rooms' })
export class RoomEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ name: 'session_id', unique: true })
  sessionId: number;

  @Column({ name: 'is_locked', default: false })
  isLocked: boolean;

  @Column({ name: 'allow_student_publish', default: false })
  allowStudentPublish: boolean;

  @Column({ name: 'admitted_user_ids', type: 'jsonb', default: [] })
  admittedUserIds: number[];

  @Column({ name: 'speaker_user_ids', type: 'jsonb', default: [] })
  speakerUserIds: number[];
}
```

Giải thích từng dòng:

- **`session_id` UNIQUE**
  Một buổi, một dòng phòng. Không tạo hai trạng thái khóa.

- **`is_locked`**
  Học sinh mới không lấy token. Không đá người đã admitted, trừ khi bạn gọi API đá riêng.

- **`allow_student_publish`**
  Công tắc cả lớp. Bài này để dành; mời từng người dùng `speaker_user_ids`. Token học sinh `canPublish` nếu id nằm trong `speaker_user_ids` **hoặc** cờ này bật.

- **`admitted_user_ids`**
  Ai đã `participant_joined` lúc cửa còn mở. Webhook đọc mảng này.

- **`speaker_user_ids`**
  Ai được publish giữa buổi. `create` token lần sau (reconnect dài) vẫn đúng, không chỉ dựa vào permission LiveKit đang nhớ.

`RoomRepository` thêm `getOrCreate(sessionId)` (insert nếu chưa có, trả entity) và `save(room)`. Vẫn QueryBuilder hoặc `repository.save` của TypeORM **bên trong** class repository của module, không gọi từ controller.

Chạy migration.

**Kết quả mong đợi:** bảng `rooms` tồn tại, chưa có dòng nào cho đến lần vào phòng đầu.

**Ý nghĩa:** trạng thái "lớp học này đang khóa" là dữ liệu sản phẩm, không phải biến nhớ trong gateway.

```bash
git add api/src/database/migrations api/src/modules/room
git commit -m "bai-18 buoc-1: bang rooms cho trang thai phong"
```

---

### Bước 2: Client Room Service trong Nest

**Mục đích:** một class gọi LiveKit. Controller không `new RoomServiceClient` mỗi request.

`api/src/modules/room/livekit-admin.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { RoomServiceClient, type ParticipantInfo } from 'livekit-server-sdk';

const SOURCE_CAMERA = 1;
const SOURCE_MIC = 2;
const SOURCE_SCREEN = 3;

@Injectable()
export class LiveKitAdminService {
  private readonly rooms: RoomServiceClient;

  constructor(config: ConfigService) {
    this.rooms = new RoomServiceClient(
      config.getOrThrow<string>('LIVEKIT_HTTP_URL'),
      config.getOrThrow<string>('LIVEKIT_API_KEY'),
      config.getOrThrow<string>('LIVEKIT_API_SECRET'),
    );
  }

  list(room: string): Promise<ParticipantInfo[]> {
    return this.rooms.listParticipants(room);
  }

  setPublish(room: string, identity: string, sources: number[]): Promise<unknown> {
    return this.rooms.updateParticipant(room, identity, {
      permission: {
        canSubscribe: true,
        canPublish: sources.length > 0,
        canPublishData: true,
        canPublishSources: sources,
      },
    });
  }

  muteTrack(room: string, identity: string, trackSid: string): Promise<unknown> {
    return this.rooms.mutePublishedTrack(room, identity, trackSid, true);
  }

  remove(room: string, identity: string): Promise<unknown> {
    return this.rooms.removeParticipant(room, identity);
  }

  tutorSources(): number[] {
    return [SOURCE_CAMERA, SOURCE_MIC, SOURCE_SCREEN];
  }

  speakerSources(mic: boolean, cam: boolean): number[] {
    const sources: number[] = [];
    if (mic) sources.push(SOURCE_MIC);
    if (cam) sources.push(SOURCE_CAMERA);
    return sources;
  }
}
```

Giải thích từng dòng:

- **`LIVEKIT_HTTP_URL`**
  `https://live...`, đúng biến bài 16. Truyền `wss://` vào `RoomServiceClient` thì REST không chạy.

- **`listParticipants`**
  Để tắt mic tất cả: duyệt người, mute từng track audio không phải gia sư.

- **`setPublish` luôn gửi `canSubscribe: true`**
  Cụm permission thay cả cụm. Quên subscribe là học sinh bị câm tai giữa buổi.

- **`canPublish: sources.length > 0`**
  Mảng rỗng = không được gửi track. Không để `canPublish: true` với sources rỗng rồi đoán SDK hiểu thế nào.

- **`mutePublishedTrack(..., true)`**
  Tham số cuối `true` là muted. Server không unmute (`false`) trong bài này.

- **Hằng số 1, 2, 3**
  Enum `TrackSource` của protocol LiveKit. Để số có tên hằng trong file này, không rải số ở controller.

**Kết quả mong đợi:** API khởi động. Chưa gọi thì LiveKit không có request admin.

**Ý nghĩa:** secret Room Admin chỉ xuất hiện trong constructor này.

```bash
git add api/src/modules/room/livekit-admin.service.ts
git commit -m "bai-18 buoc-2: room service client trong nest"
```

---

### Bước 3: API điều khiển, chỉ chủ lớp

**Mục đích:** bốn hành động, một service, guard bằng dữ liệu lớp chứ không bằng mỗi role.

| Method | Đường | Body |
| --- | --- | --- |
| `POST` | `/api/rooms/:sessionId/lock` | `{ locked: boolean }` |
| `POST` | `/api/rooms/:sessionId/mute-all` | không body |
| `POST` | `/api/rooms/:sessionId/invite-speaker` | `{ studentId: number, mic?: boolean, cam?: boolean }` |
| `POST` | `/api/rooms/:sessionId/kick` | `{ studentId: number }` |

Dùng `POST` cho kick thay vì `DELETE` kèm body: nhiều client và proxy bỏ body của `DELETE`. Hành động vẫn là "đá".

DTO class-validator: `locked` bắt buộc boolean; `studentId` là int; `mic`/`cam` optional boolean. `forbidNonWhitelisted` chặn field lạ.

`RoomControlService` (ý chính, bạn viết đủ nhánh):

```typescript
async assertTeacher(sessionId: number, userId: number): Promise<void> {
  const session = await this.repo.findSession(sessionId);
  if (!session) throw new NotFoundException('Không có buổi học này');
  if (session.teacherId !== userId) throw new ForbiddenException('Chỉ gia sư chủ lớp');
}

async lock(sessionId: number, userId: number, locked: boolean) {
  await this.assertTeacher(sessionId, userId);
  const room = await this.repo.getOrCreate(sessionId);
  room.isLocked = locked;
  await this.repo.save(room);
  this.gateway.emitState(sessionId, { locked });
  return { locked };
}

async muteAll(sessionId: number, userId: number) {
  await this.assertTeacher(sessionId, userId);
  const roomName = `session-${sessionId}`;
  const people = await this.admin.list(roomName);
  for (const person of people) {
    if (person.identity === `user-${userId}`) continue;
    for (const track of person.tracks) {
      if (track.source === 2 && track.sid) {
        await this.admin.muteTrack(roomName, person.identity, track.sid);
      }
    }
    await this.admin.setPublish(roomName, person.identity, []);
  }
  const room = await this.repo.getOrCreate(sessionId);
  room.speakerUserIds = [];
  await this.repo.save(room);
  this.gateway.emitState(sessionId, { mutedAll: true });
  return { ok: true };
}
```

`inviteSpeaker`: `assertTeacher`, kiểm tra học sinh thuộc lớp (`isStudentInSession`), `setPublish` với `speakerSources(mic ?? true, cam ?? false)`, thêm id vào `speakerUserIds`, `emit` `{ invite: { userId, mic, cam } }`.

`kick`: `removeParticipant`, xóa id khỏi `speakerUserIds` và `admittedUserIds`, emit `{ kickedUserId }`.

Sửa `RoomTokenService.create` **sau** khi đã biết `isStudent`:

```typescript
const roomRow = await this.repo.getOrCreate(sessionId);
if (isStudent && roomRow.isLocked && !roomRow.admittedUserIds.includes(user.id)) {
  throw new ForbiddenException('Phòng đã khóa');
}
const sources = isTeacher
  ? this.admin.tutorSources()
  : roomRow.speakerUserIds.includes(user.id) || roomRow.allowStudentPublish
    ? this.admin.speakerSources(true, true)
    : [];
at.addGrant({
  room: `session-${sessionId}`,
  roomJoin: true,
  canPublish: sources.length > 0,
  canSubscribe: true,
  canPublishData: true,
  canPublishSources: sources,
});
```

`getOrCreate` trên mọi lần xin token tạo dòng `rooms` sớm, để webhook có chỗ ghi admitted. Chấp nhận dòng phòng cho buổi chưa ai vào LiveKit.

Controller mỏng, `@CurrentUser()`, trả object cho interceptor bọc `{ data }`.

**Kết quả mong đợi:** học sinh gọi `mute-all` → 403. Gia sư chủ lớp gọi `lock` `{ locked: true }` → 200. Học sinh **chưa** từng join gọi `room-token` → 403, message "Phòng đã khóa". Gia sư vẫn lấy được token.

**Ý nghĩa:** nút trên UI không phải quyền. Quyền là service so `teacher_id`.

```bash
git add api/src/modules/room
git commit -m "bai-18 buoc-3: api khoa phong tat mic moi nguoi"
```

---

**Tiếp theo:** gateway Socket.io trên Nest, UI, webhook — [bai-18-quyen-dieu-khien01.md](./bai-18-quyen-dieu-khien01.md).
