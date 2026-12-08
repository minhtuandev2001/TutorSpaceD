# Bài 22 – Ghi hình buổi học và trang xem lại

**Mục tiêu:** giữa buổi học, gia sư bật ghi hình. LiveKit Egress dựng một video MP4 của cả phòng, ghi thẳng lên Cloudflare R2. Khi file sẵn sàng, thành viên lớp mở trang xem lại: video, ảnh bảng trắng (bài 19) và chat (bài 20).

```
 Gia sư bấm "Bắt đầu ghi"
        │
        ▼
 API Nest  ── startRoomCompositeEgress ──►  Egress (Chrome ảo, cùng VPS với LiveKit)
        │                                        │
        │  lưu egressId, status = recording      │  MP4 ghi thẳng vào R2
        │                                        ▼
        │                                 webhook egress_ended
        ▼                                        │
 worker BullMQ  ◄────────────────────────────────┘
        │
        │  duration, size, status = ready
        ▼
 Trang xem lại xin presigned GET (hết hạn sau 15 phút)
```

Bài này nối bài 07 (R2), bài 15 (BullMQ, process `worker`), bài 16–17 (LiveKit, room `session-{id}`) và bài 19–20 (ảnh bảng, chat).

---

## Phần 1 – Lý thuyết

### 1.1. Egress là process khác với SFU

LiveKit server ở bài 16 là **SFU**: nó chuyển tiếp từng track audio/video, không ghép chúng thành một file. **Egress** là chương trình riêng. Nó tham gia phòng như một người xem vô hình, mở một Chrome không màn hình, vẽ layout, rồi mã hóa thành MP4.

| Chế độ | Egress làm gì | Khi nào hợp |
| --- | --- | --- |
| **RoomComposite** | Một Chrome vẽ cả phòng thành một video | Bài giảng: lời gia sư, hình người đang nói, và khung phòng |
| TrackEgress | Ghi từng track thành file riêng | Cần bản gốc từng camera để dựng lại sau |
| WebEgress | Ghi một URL bất kỳ | Không dùng trong TutorSpaceD |

TutorSpaceD dùng **RoomComposite**, layout `grid`. Người xem lại thấy một khung hình duy nhất, không phải một tập file rời.

> RoomComposite tốn CPU vì nó chạy trình duyệt thật trên VPS. Một bản ghi khoảng 720p thường ngốn cỡ một vCPU và khoảng 1 GB RAM. VPS 4 vCPU đang vừa làm SFU vừa ghi **ba** phòng cùng lúc sẽ hết CPU: hình buổi học trực tiếp bị giật. Mặc định tắt ghi. Gia sư bật khi cần. Trên production, container `egress` nằm cạnh LiveKit, không nhét Chrome vào process Nest.

### 1.2. File đi thẳng vào R2, trạng thái đi qua job

Egress nói chuyện được với mọi nơi có API S3. R2 là một nơi như vậy. Ta đưa cho Egress endpoint, bucket và key. Egress tự `PutObject`. Process Nest không nhận byte của video.

File xong **sau** khi gia sư bấm dừng, thường vài chục giây đến vài phút (Chrome đóng, MP4 được hoàn tất, upload nốt). Request HTTP của nút "Dừng" không được đứng chờ việc đó.

Chuỗi trạng thái trên bảng `recordings`:

| `status` | Nghĩa |
| --- | --- |
| `recording` | Egress đang chạy. Đã có `egressId`. |
| `processing` | Đã gọi `stopEgress`. File chưa được xác nhận. |
| `ready` | Webhook báo xong. Có thời lượng và dung lượng. Trang xem lại được phép phát. |
| `failed` | Egress lỗi, hoặc job xử lý webhook thất bại hết số lần thử. |

`egressId` là mã phiên do LiveKit cấp. Webhook và job đối chiếu bằng mã này. Không có mã thì không biết file nào thuộc buổi nào.

### 1.3. Webhook phải kiểm chữ ký, và phải dùng body thô

LiveKit POST tới `https://api.tutorspace.app/api/webhooks/livekit` khi egress kết thúc. Route này **không** có cookie gia sư, nên gắn `@Public()`. Cửa đó chỉ an toàn nếu `WebhookReceiver` kiểm chữ ký HMAC bằng `LIVEKIT_API_SECRET`.

Chữ ký tính trên **đúng các byte** LiveKit đã gửi. `JSON.parse` rồi `JSON.stringify` lại sẽ đổi khoảng trắng và làm chữ ký lệch. Nest cần `rawBody: true`.

Webhook có thể tới hai lần. Job dùng `jobId` cố định theo `egressId` để lần thứ hai không tạo việc mới. Processor vẫn phải chịu được việc chạy lại: nếu dòng đã `ready` thì thoát.

### 1.4. Xem lại bằng presigned GET

Bucket production không để public. API kiểm tra người gọi là thành viên lớp, rồi ký một URL GET sống 15 phút. Hết hạn thì trang xin URL mới. Một link lộ ra chat cũng hết hạn, và người không đăng nhập không xin được URL mới.

Ảnh bảng trắng và tin chat đã có từ bài 19 và 20. Trang xem lại chỉ ghép chúng cạnh video. Bài 25 thêm tab báo cáo trên cùng trang này.

---

## Phần 2 – Thực hành

Làm trong repo, ba terminal khi tới bước chạy: API, worker, và terminal gõ `curl` / `git`. Egress chạy bằng Docker (bước 2).

---

### Bước 1: Bảng `recordings`

**Mục đích:** có một dòng cho mỗi lần bấm ghi, để biết buổi nào, Egress nào, file nào, và đang ở trạng thái nào.

Tạo `api/src/modules/recordings/recording.entity.ts`. Import tương đối trong `api/` luôn có đuôi `.js`.

```typescript
import { Column, CreateDateColumn, Entity, Index, PrimaryGeneratedColumn } from 'typeorm';

export type RecordingStatus = 'recording' | 'processing' | 'ready' | 'failed';

@Entity({ name: 'recordings' })
export class RecordingEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Index()
  @Column({ name: 'session_id', type: 'int' })
  sessionId: number;

  @Column({ type: 'enum', enum: ['recording', 'processing', 'ready', 'failed'] })
  status: RecordingStatus;

  @Column({ name: 'egress_id', type: 'varchar', nullable: true })
  egressId: string | null;

  @Column({ name: 'file_key', type: 'varchar', nullable: true })
  fileKey: string | null;

  @Column({ name: 'duration_sec', type: 'int', nullable: true })
  durationSec: number | null;

  @Column({ name: 'size_bytes', type: 'bigint', nullable: true })
  sizeBytes: string | null;

  @Column({ name: 'started_by', type: 'int' })
  startedBy: number;

  @CreateDateColumn({ name: 'created_at', type: 'timestamptz' })
  createdAt: Date;
}
```

Giải thích từng dòng:

- `import { Column, CreateDateColumn, Entity, Index, PrimaryGeneratedColumn } from 'typeorm';`
  Lấy đúng các decorator TypeORM mà file này dùng. Gói `typeorm` là package npm, không thêm đuôi `.js`.
- `export type RecordingStatus = 'recording' | 'processing' | 'ready' | 'failed';`
  Kiểu dùng chung cho entity, service và DTO trả về. Bốn chuỗi này là toàn bộ vòng đời một lần ghi, đã nêu ở mục 1.2.
- `@Entity({ name: 'recordings' })`
  Bảng tên `recordings`, số nhiều, `snake_case`, cùng quy ước với `sessions` và `submissions`.
- `export class RecordingEntity {`
  Class để module khác import. Thân class nằm giữa cặp ngoặc này.
- `@PrimaryGeneratedColumn()`
  Cột `id` kiểu integer, Postgres tự tăng. Mỗi lần bấm ghi là một dòng mới, kể cả khi cùng một buổi ghi hai lần.
- `id: number;`
  Khóa chính trong TypeScript.
- `@Index()`
  Index trên cột ngay bên dưới. Trang xem lại và danh sách lớp lọc theo buổi rất thường.
- `@Column({ name: 'session_id', type: 'int' })`
  Cột SQL tên `session_id`. Ghi `type: 'int'` để generate migration không đoán nhầm thành varchar.
- `sessionId: number;`
  Buổi học mà file này thuộc về. Khóa ngoại logic tới `sessions.id`. Bài này không tạo `@ManyToOne` vì service chỉ cần id để kiểm tra quyền qua repository buổi học đã có.
- `@Column({ type: 'enum', enum: ['recording', 'processing', 'ready', 'failed'] })`
  Postgres nhận một enum. Giá trị nằm ngoài bốn chuỗi này sẽ bị database từ chối.
- `status: RecordingStatus;`
  Trạng thái hiện tại. Dòng mới bắt đầu ở `recording` sau khi Egress đã nhận lệnh.
- `@Column({ name: 'egress_id', type: 'varchar', nullable: true })`
  Mã phiên Egress. `nullable` vì dòng có thể được tạo trong transaction trước khi LiveKit trả mã, và vì lần gọi lỗi thì chưa có mã.
- `egressId: string | null;`
  `null` chứ không phải `undefined`, để cột nullable trong DB và trong object domain là một kiểu.
- `@Column({ name: 'file_key', type: 'varchar', nullable: true })`
  Key object trên R2, ví dụ `recordings/15/42.mp4`. Đây là key, không phải URL công khai.
- `fileKey: string | null;`
  Để trống cho đến khi service quyết định key (ngay trước khi start egress).
- `@Column({ name: 'duration_sec', type: 'int', nullable: true })`
  Thời lượng file, đơn vị giây, số nguyên. Webhook LiveKit trả nanosecond; processor chia trước khi ghi cột này.
- `durationSec: number | null;`
  `null` khi chưa có file hoàn chỉnh.
- `@Column({ name: 'size_bytes', type: 'bigint', nullable: true })`
  Dung lượng byte. `bigint` vì file buổi 90 phút có thể vượt quá 2 tỉ byte, tức quá giới hạn integer 32-bit.
- `sizeBytes: string | null;`
  Driver `pg` trả `bigint` về Node dưới dạng **chuỗi**, để không mất độ chính xác. Entity khai báo `string` cho khớp runtime. Khi hiển thị MB thì `Number(sizeBytes)`.
- `@Column({ name: 'started_by', type: 'int' })`
  Id gia sư đã bấm ghi. Phục vụ audit khi một lớp có trợ giảng sau này.
- `startedBy: number;`
  Bắt buộc. Không ghi thì không tạo dòng.
- `@CreateDateColumn({ name: 'created_at', type: 'timestamptz' })`
  TypeORM tự điền thời điểm INSERT, kiểu có múi giờ, lưu UTC như mọi cột thời gian của dự án.
- `createdAt: Date;`
  Dấu `}` ở dòng kế đóng class.

Đăng ký entity trong `TypeOrmModule.forFeature` và trong mảng entity của `data-source.ts` (cùng chỗ các entity từ bài 02). Rồi sinh migration:

```bash
cd api
npx typeorm migration:generate -d src/database/data-source.ts src/database/migrations/CreateRecordings
npx typeorm migration:run -d src/database/data-source.ts
```

Giải thích từng tham số:

- `cd` — chuyển terminal vào package API, nơi có `package.json` và `data-source.ts`.
- `api` — thư mục Nest. Lệnh typeorm phía sau đọc đường dẫn tương đối từ đây.
- `npx` — chạy file nhị phân của package đã cài, không cần cài global.
- `typeorm` — CLI của TypeORM.
- `migration:generate` — so entity với database hiện tại và viết file migration cho phần lệch. Database local phải đang chạy (bài 02).
- `-d` — cờ "data source". CLI cần một file DataSource, không boot cả app Nest.
- `src/database/data-source.ts` — đúng file bài 02 đã dùng cho bảng `users`.
- `src/database/migrations/CreateRecordings` — thư mục và tên gốc của file sẽ sinh. CLI tự thêm timestamp phía trước.
- `migration:run` — áp các migration chưa có trong bảng `migrations`.
- Các tham số `-d` và đường dẫn lặp lại — `run` cũng cần cùng DataSource để biết URL Postgres và thư mục migration.

**Kết quả mong đợi:** `migration:run` in `CreateRecordings... has been executed successfully`. Trong `psql`, `\d recordings` cho thấy `session_id`, `status`, `egress_id`, `file_key`, `duration_sec`, `size_bytes`, `started_by`, `created_at`. Cột `size_bytes` kiểu `bigint`.

**Ý nghĩa:** mọi bước sau chỉ cập nhật dòng này. Trạng thái là nguồn sự thật cho nút ghi trên UI và cho trang xem lại. Không có dòng `ready` thì không ký URL.

```bash
git add api/src/modules/recordings/recording.entity.ts api/src/database api/src/app.module.ts
git commit -m "bai-22 buoc-1: tao bang recordings"
```

(`app.module.ts` hoặc module TypeORM chỗ bạn khai báo entity — thêm đúng file đó nếu path khác.)

---

### Bước 2: Container Egress và dịch vụ bật / tắt

**Mục đích:** API gọi được LiveKit để bắt đầu và dừng RoomComposite, và Egress ghi file vào đúng key trên R2.

#### 2.1. Biến môi trường

Thêm vào `api/.env` và `api/.env.example` (example để giá trị trống):

```bash
LIVEKIT_HTTP_URL=http://127.0.0.1:7880
LIVEKIT_API_KEY=devkey
LIVEKIT_API_SECRET=secret-dai-it-nhat-32-ky-tu
LIVEKIT_WEBHOOK_URL=http://host.docker.internal:3001/api/webhooks/livekit
```

Giải thích từng tham số:

- `LIVEKIT_HTTP_URL` — gốc HTTP của API LiveKit (Twirp), nơi `EgressClient` gửi lệnh start/stop. Đây không phải URL WebSocket của trình duyệt.
- `http://127.0.0.1:7880` — máy dev: LiveKit bài 16 publish cổng 7880. Production đổi thành `https://live.tutorspace.app`.
- `LIVEKIT_API_KEY` — tên khóa, trùng khóa trong `livekit.yaml` bài 16.
- `devkey` — giá trị dev. Production là chuỗi ngẫu nhiên riêng, không commit.
- `LIVEKIT_API_SECRET` — secret đi cặp với key. `EgressClient` ký JWT bằng secret này. `WebhookReceiver` kiểm chữ ký bằng cùng secret.
- `secret-dai-it-nhat-32-ky-tu` — chỗ thay bằng secret thật đã ghi trong `livekit.yaml`.
- `LIVEKIT_WEBHOOK_URL` — URL LiveKit sẽ POST sự kiện tới. Trên máy dev, container Docker gọi `host.docker.internal` để tới Nest đang chạy trên Windows/macOS.
- `http://host.docker.internal:3001/api/webhooks/livekit` — cổng 3001 là cổng API Nest local. Prefix toàn cục vẫn là `api`.

`LIVEKIT_URL` dạng `ws://` hoặc `wss://` (bài 16, dành cho trình duyệt) **giữ nguyên**. `EgressClient` cần HTTP. Nếu đưa `wss://` vào `EgressClient`, lệnh start thất bại ngay từ bước bắt tay.

Trong `livekit.yaml` thêm khối webhook (file bài 16):

```yaml
webhook:
  api_key: devkey
  urls:
    - http://host.docker.internal:3001/api/webhooks/livekit
```

Giải thích từng dòng:

- `webhook:` — mở mục cấu hình sự kiện LiveKit đẩy ra ngoài.
- `api_key: devkey` — LiveKit ký webhook bằng secret của đúng key này. Key phải tồn tại trong mục `keys:` đã có từ bài 16.
- `urls:` — danh sách URL nhận POST. Có thể nhiều URL; dự án chỉ một.
- `- http://host.docker.internal:3001/api/webhooks/livekit` — một phần tử của danh sách. Production thay bằng `https://api.tutorspace.app/api/webhooks/livekit`.

#### 2.2. Service Egress trong Compose

Thêm service vào file compose đang chạy LiveKit (máy dev hoặc VPS). Egress không publish cổng ra internet. Nó chủ động nối tới LiveKit và Redis.

```yaml
egress:
  image: livekit/egress:latest
  restart: unless-stopped
  environment:
    EGRESS_CONFIG_BODY: |
      log_level: info
      api_key: devkey
      api_secret: secret-dai-it-nhat-32-ky-tu
      ws_url: ws://livekit:7880
      insecure: true
      redis:
        address: redis:6379
  depends_on:
    - livekit
    - redis
```

Giải thích từng dòng:

- `egress:` — tên service. `docker logs egress` chỉ đúng container này.
- `image: livekit/egress:latest` — image Chrome + bộ mã hóa của LiveKit. Nặng hơn image SFU. Lần pull đầu sẽ lâu.
- `restart: unless-stopped` — process Chrome chết thì Docker bật lại, trừ khi bạn đã `docker compose stop egress`.
- `environment:` — biến môi trường của container.
- `EGRESS_CONFIG_BODY: |` — LiveKit đọc cả cấu hình từ một biến, dạng chuỗi nhiều dòng. Dấu `|` giữ xuống dòng. Cách này đủ cho dev. Production nên gắn file YAML như bài 16, để secret không nằm trong `docker compose config` của mọi người.
- `log_level: info` — log vận hành, chưa cần `debug`.
- `api_key: devkey` — cùng key với `livekit.yaml`, để egress được LiveKit chấp nhận.
- `api_secret: secret-dai-it-nhat-32-ky-tu` — cùng secret. Lệch một ký tự là egress không join phòng được.
- `ws_url: ws://livekit:7880` — WebSocket nội bộ mạng Docker, tên service `livekit`, cổng 7880. Không dùng `localhost` ở đây: `localhost` trong container là chính container egress.
- `insecure: true` — dev dùng `ws://` không TLS. Production đặt `false` và `wss://livekit:7880` (hoặc hostname nội bộ đã có chứng chỉ).
- `redis:` — egress và LiveKit dùng Redis để giao việc ghi hình.
- `address: redis:6379` — hostname service Redis bài 02 / bài 15, cổng mặc định.
- `depends_on:` — Compose khởi động `livekit` và `redis` trước egress. Đây chỉ là thứ tự tạo container, không thay healthcheck.
- `- livekit` và `- redis` — hai phụ thuộc.

LiveKit server cũng cần trỏ Redis thì mới điều phối được egress. Trong `livekit.yaml`:

```yaml
redis:
  address: redis:6379
```

Nếu Redis local có mật khẩu, cả hai chỗ thành `redis:6379` kèm `password:`. Dev bài 02 thường chưa đặt mật khẩu. Production (bài 28) có `--requirepass`, và hai file này phải cùng mật khẩu.

```bash
docker compose up -d egress livekit
docker logs egress --tail 30
```

**Kết quả mong đợi:** log egress có dòng kiểu connected / service started, không lặp `connection refused` tới `livekit:7880`.

#### 2.3. `EgressService` trong Nest

Cài SDK nếu bài 16 chưa cài trong `api/`:

```bash
cd api && npm i livekit-server-sdk
```

Giải thích từng tham số:

- `cd api` — vào package backend.
- `&&` — chỉ cài khi đã vào đúng thư mục.
- `npm i` — ghi dependency vào `api/package.json`.
- `livekit-server-sdk` — `EgressClient`, `EncodedFileOutput`, `S3Upload`, `WebhookReceiver`. SDK trình duyệt nằm ở `web/`, không thêm vào API.

Tạo `api/src/modules/recordings/egress.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import {
  EgressClient,
  EgressInfo,
  EncodedFileOutput,
  EncodedFileType,
  S3Upload,
} from 'livekit-server-sdk';

@Injectable()
export class EgressService {
  private readonly client: EgressClient;

  constructor(private readonly config: ConfigService) {
    this.client = new EgressClient(
      config.getOrThrow<string>('LIVEKIT_HTTP_URL'),
      config.getOrThrow<string>('LIVEKIT_API_KEY'),
      config.getOrThrow<string>('LIVEKIT_API_SECRET'),
    );
  }

  startRoom(roomName: string, filepath: string): Promise<EgressInfo> {
    const accountId = this.config.getOrThrow<string>('R2_ACCOUNT_ID');
    const output = new EncodedFileOutput({
      fileType: EncodedFileType.MP4,
      filepath,
      output: {
        case: 's3',
        value: new S3Upload({
          accessKey: this.config.getOrThrow<string>('R2_ACCESS_KEY_ID'),
          secret: this.config.getOrThrow<string>('R2_SECRET_ACCESS_KEY'),
          bucket: this.config.getOrThrow<string>('R2_BUCKET'),
          region: 'auto',
          endpoint: `https://${accountId}.r2.cloudflarestorage.com`,
          forcePathStyle: true,
        }),
      },
    });
    return this.client.startRoomCompositeEgress(roomName, output, { layout: 'grid' });
  }

  stop(egressId: string): Promise<EgressInfo> {
    return this.client.stopEgress(egressId);
  }
}
```

Giải thích từng dòng:

- `import { Injectable } from '@nestjs/common';`
  Decorator để Nest đưa class này vào DI.
- `import { ConfigService } from '@nestjs/config';`
  Đọc biến môi trường đã khai báo từ bài 02. Không gọi `process.env` rải rác, để thiếu biến thì app không boot (`getOrThrow`).
- Khối `import { EgressClient, ... } from 'livekit-server-sdk';`
  `EgressClient` gọi API LiveKit. `EgressInfo` là kiểu kết quả. `EncodedFileOutput` mô tả file MP4. `EncodedFileType` là enum định dạng. `S3Upload` là đích S3/R2.
- `@Injectable()`
  Cho phép constructor được Nest gọi.
- `export class EgressService {`
  Tên service hạ tầng, chưa chứa luật "ai được ghi buổi này". Luật đó nằm ở `RecordingsService` bước sau.
- `private readonly client: EgressClient;`
  Một client dùng lại cho mọi lần ghi. Tạo trong constructor, không tạo mỗi request.
- `constructor(private readonly config: ConfigService) {`
  Nest inject `ConfigService`. `private readonly` vừa gán field vừa cấm sửa sau này.
- `this.client = new EgressClient(`
  Ba tham số: host HTTP, api key, api secret. SDK tự ký JWT mỗi lệnh.
- `config.getOrThrow<string>('LIVEKIT_HTTP_URL'),`
  Thiếu biến thì ném lỗi lúc khởi động, không đợi đến lúc gia sư bấm ghi giữa buổi.
- Hai dòng key và secret
  Cùng cặp với `livekit.yaml`. Generic `<string>` để TypeScript biết `getOrThrow` không trả `undefined`.
- `startRoom(roomName: string, filepath: string): Promise<EgressInfo>`
  Hàm mỏng: nhận tên phòng LiveKit và key R2, trả thông tin egress (có `egressId`). Không đụng database.
- `const accountId = this.config.getOrThrow<string>('R2_ACCOUNT_ID');`
  Account Cloudflare đã có từ bài 07, dùng để ghép endpoint.
- `const output = new EncodedFileOutput({`
  Mô tả "ghi thành file gì, để đâu".
- `fileType: EncodedFileType.MP4,`
  Một file MP4, trình duyệt phát được bằng thẻ `<video>`.
- `filepath,`
  Key object, do `RecordingsService` quyết định trước, ví dụ `recordings/15/42.mp4`. Giữ key này trong DB để sau đó ký GET đúng object.
- `output: {`
  Oneof của protobuf: file này đi ra ngoài bằng cách nào.
- `case: 's3',`
  Nhánh S3. R2 dùng nhánh này.
- `value: new S3Upload({`
  Tham số kết nối bucket.
- `accessKey` và `secret`
  Token R2 bài 07, quyền ghi object. Egress giữ chúng trong bộ nhớ của container để upload, Nest không chuyển tiếp byte.
- `bucket: this.config.getOrThrow<string>('R2_BUCKET'),`
  Cùng bucket `tutorspace-dev` lúc học, bucket production ở bài 28.
- `region: 'auto',`
  R2 không dùng region AWS. Giá trị `auto` là giá trị Cloudflare yêu cầu với SDK S3.
- `` endpoint: `https://${accountId}.r2.cloudflarestorage.com` ``
  Endpoint riêng của account. Thiếu endpoint thì SDK gửi lên AWS và thất bại.
- `forcePathStyle: true,`
  URL dạng `endpoint/bucket/key`. R2 cần path-style. Để mặc định virtual-host thì request ký sai host.
- `return this.client.startRoomCompositeEgress(roomName, output, { layout: 'grid' });`
  Bắt đầu composite. Tham số ba là tùy chọn layout. `grid` chia ô đều cho người trong phòng, đúng lựa chọn của bài. Layout `speaker` (người đang nói phóng to) là biến thể, không làm trong bài này.
- `stop(egressId: string): Promise<EgressInfo>`
  Dừng một phiên. Egress đóng Chrome, hoàn tất MP4, upload nốt, rồi mới gửi webhook.
- `return this.client.stopEgress(egressId);`
  SDK trả info ngay khi LiveKit **nhận** lệnh dừng, không phải khi file đã nằm trên R2. Vì thế service gọi xong phải đặt `processing`, chưa đặt `ready`.

`output: { case: 's3', value }` là kiểu của `livekit-server-sdk` 2.x. Nếu bản bạn cài là 1.x và TypeScript không nhận `case`, đặt `s3: new S3Upload({ ... })` thẳng trên `EncodedFileOutput` và bỏ khối `output`. Đừng cài thêm một major thứ hai để "cho khớp bài".

**Kết quả mong đợi:** `npx tsc -p tsconfig.json` trong `api/` không báo lỗi ở file này. Chưa gọi được start cho đến khi có dòng `recordings` và quyền gia sư (bước 3 của phần tiếp).

**Ý nghĩa:** Nest chỉ phát lệnh và nhớ `egressId`. CPU của Chrome nằm ở container `egress`. File không đi qua RAM của API. Đó là cách một video buổi học 90 phút không làm sập process HTTP.

```bash
git add api/src/modules/recordings/egress.service.ts api/package.json api/package-lock.json api/.env.example
git commit -m "bai-22 buoc-2: egress room composite ghi thang len r2"
```

Không commit `api/.env`.

---

Phần tiếp (webhook, job, trang xem lại, xóa file): [bai-22-ghi-hinh-buoi-hoc01.md](./bai-22-ghi-hinh-buoi-hoc01.md).
