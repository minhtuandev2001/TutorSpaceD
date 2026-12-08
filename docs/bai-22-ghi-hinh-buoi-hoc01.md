# Bài 22 (tiếp) – Webhook, trang xem lại, xóa bản ghi

Phần trước (lý thuyết, bảng `recordings`, Egress): [bai-22-ghi-hinh-buoi-hoc.md](./bai-22-ghi-hinh-buoi-hoc.md).

Room LiveKit của buổi học dùng đúng chuỗi bài 17: `session-{sessionId}`.

---

### Bước 3: API bật / tắt, webhook, job hoàn tất

**Mục đích:** gia sư bấm được hai nút; khi Egress xong, worker cập nhật dòng `recordings` thành `ready` hoặc `failed` mà không chặn request.

#### 3.1. Repository

`api/src/modules/recordings/recording.repository.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { IsNull, Not, Repository } from 'typeorm';
import { RecordingEntity, RecordingStatus } from './recording.entity.js';

@Injectable()
export class RecordingRepository {
  constructor(
    @InjectRepository(RecordingEntity)
    private readonly repo: Repository<RecordingEntity>,
  ) {}

  findById(id: number): Promise<RecordingEntity | null> {
    return this.repo.findOneBy({ id });
  }

  findActiveBySession(sessionId: number): Promise<RecordingEntity | null> {
    return this.repo.findOne({
      where: { sessionId, status: 'recording' as RecordingStatus },
    });
  }

  findReadyBySession(sessionId: number): Promise<RecordingEntity | null> {
    return this.repo.findOne({
      where: { sessionId, status: 'ready', fileKey: Not(IsNull()) },
      order: { id: 'DESC' },
    });
  }

  listReadyBySessions(sessionIds: number[]): Promise<RecordingEntity[]> {
    if (sessionIds.length === 0) return Promise.resolve([]);
    return this.repo
      .createQueryBuilder('r')
      .where('r.session_id IN (:...sessionIds)', { sessionIds })
      .andWhere('r.status = :status', { status: 'ready' })
      .orderBy('r.id', 'DESC')
      .getMany();
  }

  insert(row: Pick<RecordingEntity, 'sessionId' | 'startedBy' | 'fileKey'>): Promise<RecordingEntity> {
    return this.repo.save(
      this.repo.create({
        ...row,
        status: 'recording',
        egressId: null,
        durationSec: null,
        sizeBytes: null,
      }),
    );
  }

  async markProcessing(id: number, egressId: string): Promise<void> {
    await this.repo.update({ id }, { status: 'processing', egressId });
  }

  async markReady(egressId: string, durationSec: number, sizeBytes: string): Promise<void> {
    await this.repo
      .createQueryBuilder()
      .update(RecordingEntity)
      .set({ status: 'ready', durationSec, sizeBytes })
      .where('egress_id = :egressId', { egressId })
      .andWhere('status IN (:...statuses)', { statuses: ['recording', 'processing'] })
      .execute();
  }

  async markFailed(egressId: string): Promise<void> {
    await this.repo.update({ egressId }, { status: 'failed' });
  }

  async remove(id: number): Promise<void> {
    await this.repo.delete({ id });
  }
}
```

Giải thích từng dòng:

- `import { Injectable } from '@nestjs/common';` — class này là provider, không phải entity.
- `import { InjectRepository } from '@nestjs/typeorm';` — decorator lấy `Repository<RecordingEntity>` đã đăng ký bằng `forFeature`.
- `import { IsNull, Not, Repository } from 'typeorm';` — `IsNull` / `Not` để viết `fileKey IS NOT NULL` mà không ghép SQL tay. `Repository` là kiểu wrapper.
- `import { RecordingEntity, RecordingStatus } from './recording.entity.js';` — đuôi `.js` vì `api` là ESM. File nguồn vẫn là `.ts`.
- `@Injectable()` — Nest tạo được class.
- `export class RecordingRepository {` — mọi QueryBuilder và `repo.update` của bảng này nằm ở đây. Service không gọi `dataSource`.
- `constructor(` — mở constructor.
- `@InjectRepository(RecordingEntity)` — token DI là entity. Không dùng `@EntityRepository` (API cũ đã bỏ).
- `private readonly repo: Repository<RecordingEntity>,` — field nội bộ.
- `findById` — một dòng theo khóa chính, hoặc `null` nếu đã xóa.
- `findActiveBySession` — tối đa một lần ghi đang chạy cho một buổi. Service dựa vào đây để từ chối lần bấm thứ hai.
- `where: { sessionId, status: 'recording' as RecordingStatus }` — `as` chỉ để TypeScript khớp enum. Giá trị runtime vẫn là chuỗi `recording`.
- `findReadyBySession` — bản mới nhất đã xem được. `order: { id: 'DESC' }` lấy lần ghi sau cùng nếu gia sư ghi hai lần trong một buổi.
- `fileKey: Not(IsNull())` — không trả dòng `ready` mà quên key (dữ liệu hỏng). Không ký URL trên key rỗng.
- `listReadyBySessions` — tab "Bản ghi" của cả lớp. Nhận danh sách id buổi của lớp đó.
- `if (sessionIds.length === 0) return Promise.resolve([]);` — `IN ()` là SQL lỗi. Mảng rỗng trả ngay, không đụng Postgres.
- `.createQueryBuilder('r')` — alias `r`. Query này là đọc có điều kiện động, đúng chỗ của QueryBuilder.
- `.where('r.session_id IN (:...sessionIds)', { sessionIds })` — `:...sessionIds` trải mảng thành tham số. Không nối chuỗi id vào SQL.
- `.andWhere('r.status = :status', { status: 'ready' })` — chỉ bản đã xong.
- `.orderBy('r.id', 'DESC')` — mới hơn đứng trước.
- `.getMany()` — entity, không phải raw, vì cần đủ cột cho UI.
- `insert(...)` — tạo dòng `recording` trước khi gọi LiveKit, để đã có `id` đưa vào `fileKey`.
- `Pick<RecordingEntity, 'sessionId' | 'startedBy' | 'fileKey'>` — người gọi chỉ được truyền ba field. `status` do repository đặt, tránh service quên và để `ready` ngay từ đầu.
- `this.repo.create({ ...row, status: 'recording', egressId: null, ... })` — object chưa có `id`. `save` sẽ INSERT và trả object đã có `id`.
- `markProcessing` — sau khi `stopEgress` được LiveKit nhận. `update` theo `id` vừa ghi, đồng thời lưu `egressId` nếu lần start mới ghi mã (xem service).
- `markReady` — `status IN ('recording', 'processing')` nên webhook vẫn hoàn tất được khi gia sư quên bấm dừng (dòng còn `recording`). Dòng đã `ready` hoặc `failed` không bị ghi đè.
- `durationSec` và `sizeBytes` — processor đã đổi đơn vị. Repository không biết nanosecond.
- `markFailed` — mọi trạng thái cũ của cùng `egressId` chuyển thành `failed`.
- `remove` — xóa dòng sau khi object R2 đã xóa (bước 5). Xóa dòng trước sẽ mất `fileKey` nếu job R2 lỗi.

#### 3.2. Service bật và tắt

`api/src/modules/recordings/recordings.service.ts` (phần start/stop; phần phát và xóa thêm ở bước 4–5):

```typescript
import { ConflictException, Injectable, NotFoundException } from '@nestjs/common';
import { EgressService } from './egress.service.js';
import { RecordingRepository } from './recording.repository.js';
import { SessionsRepository } from '../sessions/sessions.repository.js';

@Injectable()
export class RecordingsService {
  constructor(
    private readonly recordings: RecordingRepository,
    private readonly sessions: SessionsRepository,
    private readonly egress: EgressService,
  ) {}

  async start(sessionId: number, userId: number) {
    const session = await this.sessions.findById(sessionId);
    if (!session) throw new NotFoundException('Không có buổi học');
    await this.sessions.assertTutorOwns(session.classId, userId);
    if (session.status !== 'live') {
      throw new ConflictException('Chỉ ghi khi buổi đang diễn ra');
    }
    const active = await this.recordings.findActiveBySession(sessionId);
    if (active) throw new ConflictException('Buổi này đang được ghi');

    const row = await this.recordings.insert({
      sessionId,
      startedBy: userId,
      fileKey: 'pending',
    });
    const fileKey = `recordings/${sessionId}/${row.id}.mp4`;
    await this.recordings.replaceFileKey(row.id, fileKey);

    try {
      const info = await this.egress.startRoom(`session-${sessionId}`, fileKey);
      await this.recordings.saveEgressId(row.id, info.egressId);
      return { id: row.id, egressId: info.egressId, status: 'recording' as const };
    } catch (err) {
      await this.recordings.markFailedById(row.id);
      throw err;
    }
  }

  async stop(sessionId: number, userId: number) {
    const session = await this.sessions.findById(sessionId);
    if (!session) throw new NotFoundException('Không có buổi học');
    await this.sessions.assertTutorOwns(session.classId, userId);
    const active = await this.recordings.findActiveBySession(sessionId);
    if (!active?.egressId) throw new ConflictException('Không có bản ghi đang chạy');
    await this.egress.stop(active.egressId);
    await this.recordings.markProcessing(active.id, active.egressId);
    return { id: active.id, status: 'processing' as const };
  }
}
```

Bạn thêm ba method nhỏ trên repository, cùng kiểu với `markProcessing`:

```typescript
async replaceFileKey(id: number, fileKey: string): Promise<void> {
  await this.repo.update({ id }, { fileKey });
}

async saveEgressId(id: number, egressId: string): Promise<void> {
  await this.repo.update({ id }, { egressId });
}

async markFailedById(id: number): Promise<void> {
  await this.repo.update({ id }, { status: 'failed' });
}
```

Giải thích từng dòng của `start` / `stop`:

- Các import `ConflictException`, `NotFoundException` — map sang 409 và 404 qua filter bài 04. 403 do `assertTutorOwns` ném `ForbiddenException` từ repository buổi học, không cần import lại ở đây nếu service không tự ném.
- `SessionsRepository` — repository buổi học đã có từ bài 08. Tên file của bạn có thể là `session.repository.ts`. Đổi import cho khớp, vẫn thêm đuôi `.js`.
- `assertTutorOwns(classId, userId)` — method bạn thêm nếu chưa có: gia sư chủ lớp thì đi tiếp, người khác thì `ForbiddenException`. Học sinh không ghi hình.
- `session.status !== 'live'` — chỉ ghi buổi đang mở phòng. Ghi một buổi `upcoming` tạo file rỗng và vẫn tốn egress.
- `findActiveBySession` — chặn hai Chrome cùng vẽ một phòng.
- `insert` với `fileKey: 'pending'` — cần `id` tự tăng trước khi biết key cuối. Giá trị tạm không bao giờ được ký GET vì status chưa `ready`.
- `` `recordings/${sessionId}/${row.id}.mp4` `` — key ổn định, đúng object Egress sẽ upload. Không dùng tên file người dùng gửi lên.
- `replaceFileKey` — ghi đè `pending` bằng key thật trước khi gọi LiveKit. Nếu process chết giữa hai lệnh, dòng kẹt `recording` với key `pending` và không có `egressId`; gia sư bấm lại sẽ bị 409 cho đến khi bạn đặt dòng đó `failed` bằng tay hoặc bằng một job dọn. Chấp nhận đường này ở bài học; production thêm cron "recording quá 15 phút mà egressId null → failed".
- `this.egress.startRoom(\`session-${sessionId}\`, fileKey)` — tên phòng trùng client bài 17. Lệch một ký tự thì Chrome vào phòng trống và MP4 không có tiếng.
- `info.egressId` — mã để stop và để webhook tìm dòng.
- `catch` — LiveKit từ chối (sai key, egress chưa chạy) thì dòng thành `failed`, lỗi ném tiếp để filter trả 500 với message chung. Gia sư bấm lại được vì không còn bản `recording`.
- `stop` — gọi LiveKit trước, `markProcessing` sau. Nếu `stopEgress` ném lỗi, status vẫn `recording`, gia sư bấm dừng lần nữa.
- Trả `{ status: 'processing' }` — UI hiện "Đang xử lý", chưa hiện nút xem lại.

`SessionsRepository.findById` và `assertTutorOwns` là tên gợi ý. Nếu bài 08 đặt tên khác, gọi đúng method đã có. Luật "chủ lớp" không viết lại bằng một query mới trong `RecordingsService`.

#### 3.3. Webhook

Trong `main.ts`, chỗ `NestFactory.create`, bật body thô:

```typescript
const app = await NestFactory.create(AppModule, { rawBody: true });
```

Giải thích từng dòng:

- `NestFactory.create(AppModule, { rawBody: true })` — tham số hai là tùy chọn Nest. `rawBody: true` giữ `Buffer` gốc trên `req.rawBody` bên cạnh body đã parse. Mặc định Nest chỉ giữ object JSON, và chữ ký webhook sẽ sai.

`api/src/modules/recordings/livekit-webhook.controller.ts`:

```typescript
import { Controller, Headers, Post, Req, UnauthorizedException } from '@nestjs/common';
import { InjectQueue } from '@nestjs/bullmq';
import { Queue } from 'bullmq';
import { WebhookReceiver } from 'livekit-server-sdk';
import { ConfigService } from '@nestjs/config';
import type { RawBodyRequest } from '@nestjs/common';
import type { Request } from 'express';
import { Public } from '../../common/decorators/public.decorator.js';

@Controller('webhooks')
export class LivekitWebhookController {
  private readonly receiver: WebhookReceiver;

  constructor(
    config: ConfigService,
    @InjectQueue('recordings') private readonly queue: Queue,
  ) {
    this.receiver = new WebhookReceiver(
      config.getOrThrow<string>('LIVEKIT_API_KEY'),
      config.getOrThrow<string>('LIVEKIT_API_SECRET'),
    );
  }

  @Public()
  @Post('livekit')
  async receive(
    @Req() req: RawBodyRequest<Request>,
    @Headers('authorization') authorization: string | undefined,
  ) {
    const raw = req.rawBody?.toString('utf8');
    if (!raw || !authorization) throw new UnauthorizedException();
    let event;
    try {
      event = await this.receiver.receive(raw, authorization);
    } catch {
      throw new UnauthorizedException();
    }
    if (event.event !== 'egress_ended' || !event.egressInfo?.egressId) {
      return { accepted: true };
    }
    const egressId = event.egressInfo.egressId;
    await this.queue.add(
      'finalize',
      { egressId },
      { jobId: `finalize-${egressId}`, attempts: 5, backoff: { type: 'exponential', delay: 10_000 }, removeOnComplete: 100 },
    );
    return { accepted: true };
  }
}
```

Giải thích từng dòng:

- `@Controller('webhooks')` — prefix lớp. Cùng global prefix `api`, URL đầy đủ là `/api/webhooks/livekit`.
- `private readonly receiver: WebhookReceiver` — một bộ kiểm chữ ký, tạo một lần.
- `@InjectQueue('recordings')` — hàng đợi tên `recordings`. Module phải `BullModule.registerQueue({ name: 'recordings' })`. API chỉ `.add()`. Processor không khai báo trong module API.
- `new WebhookReceiver(apiKey, apiSecret)` — secret lệch với LiveKit thì mọi webhook đều 401. Đó là kết quả đúng, không phải "tắt bảo mật cho dễ test".
- `@Public()` — guard JWT bài 04 bỏ qua route này. Người gọi là LiveKit, không có cookie.
- `@Post('livekit')` — method POST. LiveKit không gửi GET.
- `@Req() req: RawBodyRequest<Request>` — request Express có thêm `rawBody?: Buffer` khi đã bật tùy chọn ở `main.ts`.
- `@Headers('authorization')` — header chữ ký LiveKit đặt ở `Authorization`. Thiếu header là request giả.
- `req.rawBody?.toString('utf8')` — đúng chuỗi đã ký. Dùng `JSON.stringify(req.body)` sẽ 401 vĩnh viễn dù secret đúng.
- `if (!raw || !authorization) throw new UnauthorizedException()` — 401, không 200. Trả 200 cho request vô danh sẽ làm người ta tưởng webhook "ổn".
- `this.receiver.receive(raw, authorization)` — kiểm HMAC và parse event. Ném lỗi nếu chữ ký sai hoặc body không phải webhook.
- `catch { throw new UnauthorizedException(); }` — không trả chi tiết lỗi ký cho client. Chi tiết nằm trong log Nest nếu bạn log trước khi ném.
- `event.event !== 'egress_ended'` — LiveKit còn gửi `room_started`, `participant_joined`, `egress_started`. Những cái đó trả `{ accepted: true }` để LiveKit không gửi lại mãi. Chỉ `egress_ended` mới vào hàng đợi.
- `event.egressInfo?.egressId` — không có mã thì không biết cập nhật dòng nào.
- `queue.add('finalize', { egressId }, ...)` — payload chỉ có mã. Processor tự gọi LiveKit lấy `EgressInfo` mới. Không tin duration nằm trong webhook đã cache ở Redis nếu sau này schema đổi; một nguồn (API LiveKit) dễ đối chiếu hơn. Payload nhỏ cũng tránh nhét cả protobuf vào Redis.
- `jobId: \`finalize-${egressId}\`` — LiveKit POST lại cùng sự kiện thì BullMQ từ chối job trùng id (job cũ còn trong Redis). Đó là lần chống trùng thứ nhất.
- `attempts: 5` và `backoff` 10 giây, kiểu exponential — R2 hoặc LiveKit chập chờn thì thử lại, mỗi lần cách lâu hơn.
- `removeOnComplete: 100` — giữ 100 job thành công để xem trên Bull Board, không để Redis phình.
- `return { accepted: true }` — interceptor bọc thành `{ data: { accepted: true } }`. LiveKit chỉ cần HTTP 2xx.

#### 3.4. Processor trong worker

`api/src/modules/recordings/recording.processor.ts`:

```typescript
import { Processor, WorkerHost } from '@nestjs/bullmq';
import { Logger } from '@nestjs/common';
import { Job } from 'bullmq';
import { EgressClient, EgressStatus } from 'livekit-server-sdk';
import { ConfigService } from '@nestjs/config';
import { RecordingRepository } from './recording.repository.js';
import { StorageService } from '../storage/storage.service.js';

@Processor('recordings')
export class RecordingProcessor extends WorkerHost {
  private readonly logger = new Logger(RecordingProcessor.name);
  private readonly egress: EgressClient;

  constructor(
    config: ConfigService,
    private readonly recordings: RecordingRepository,
    private readonly storage: StorageService,
  ) {
    super();
    this.egress = new EgressClient(
      config.getOrThrow<string>('LIVEKIT_HTTP_URL'),
      config.getOrThrow<string>('LIVEKIT_API_KEY'),
      config.getOrThrow<string>('LIVEKIT_API_SECRET'),
    );
  }

  async process(job: Job): Promise<void> {
    if (job.name === 'delete') {
      await this.deleteObject(job as Job<{ recordingId: number; fileKey: string }>);
      return;
    }
    if (job.name !== 'finalize') return;
    const list = await this.egress.listEgress({ egressId: job.data.egressId });
    const info = list[0];
    if (!info) throw new Error(`Không thấy egress ${job.data.egressId}`);
    if (info.status === EgressStatus.EGRESS_FAILED) {
      await this.recordings.markFailed(info.egressId);
      return;
    }
    if (info.status !== EgressStatus.EGRESS_COMPLETE) {
      throw new Error(`Egress ${info.egressId} chưa xong: ${info.status}`);
    }
    const file = info.fileResults?.[0];
    if (!file) throw new Error(`Egress ${info.egressId} không có file`);
    const durationSec = Math.round(Number(file.duration) / 1_000_000_000);
    await this.recordings.markReady(info.egressId, durationSec, String(file.size));
    this.logger.log(`ready ${info.egressId} ${durationSec}s ${file.size}B`);
  }

  private async deleteObject(job: Job<{ recordingId: number; fileKey: string }>): Promise<void> {
    await this.storage.deleteObject(job.data.fileKey);
    await this.recordings.remove(job.data.recordingId);
  }

  @OnWorkerEvent('failed')
  async onFailed(job: Job | undefined, err: Error): Promise<void> {
    if (!job || job.name !== 'finalize') return;
    const attempts = job.opts.attempts ?? 1;
    if (job.attemptsMade < attempts) return;
    const egressId = (job.data as { egressId?: string }).egressId;
    if (!egressId) return;
    await this.recordings.markFailed(egressId);
    this.logger.error(`finalize hết lần thử ${egressId}`, err.stack);
  }
}
```

Thêm `OnWorkerEvent` vào import từ `@nestjs/bullmq`.

Giải thích thêm:

- `@OnWorkerEvent('failed')` — BullMQ gọi sau mỗi lần job ném lỗi, kể cả các lần còn được thử lại.
- `job.attemptsMade < attempts` — còn lượt thì chưa đổi `status`. UI vẫn hiện "Đang xử lý".
- Hết lượt — `markFailed`. Trang buổi hiện "Ghi hình lỗi", không hiện nút phát. Gia sư có thể ghi lại một lần mới (dòng cũ giữ `failed` để còn dấu vết).
- Job `delete` không đi vào nhánh này vì `job.name !== 'finalize'`. Xóa thất bại thì dòng DB còn, object có thể còn, bấm xóa lại.

Giải thích từng dòng:

- `@Processor('recordings')` — worker lắng nghe đúng queue mà controller đã `.add()`. Tên lệch một chữ thì job nằm trong Redis mãi.
- `extends WorkerHost` — cách đăng ký processor của `@nestjs/bullmq` hiện tại: một class, method `process`.
- `new Logger(...)` — log của Nest, có tên class, dễ lọc `docker logs`.
- `listEgress({ egressId })` — hỏi lại LiveKit thay vì tin payload. Trạng thái và `fileResults` lấy tại thời điểm job chạy.
- `if (!info) throw new Error(...)` — ném lỗi để BullMQ tính là lần thử thất bại và retry. `return` im lặng sẽ nuốt mất bản ghi.
- `EGRESS_FAILED` — LiveKit đã kết luận lỗi (Chrome crash, sai credential R2). `markFailed` rồi `return`: retry cũng không tạo ra file. Hết việc.
- `status !== EGRESS_COMPLETE` — webhook tới sớm, file còn `EGRESS_ENDING`. Ném lỗi để retry sau 10s, 20s, 40s...
- `info.fileResults?.[0]` — phần tử đầu là file MP4 của RoomComposite. TrackEgress mới có nhiều file; bài này không dùng.
- `Number(file.duration) / 1_000_000_000` — `FileInfo.duration` của LiveKit là **nanosecond**. Quên chia thì cột `duration_sec` thành số hàng tỉ và UI hiện thời lượng vô lý. `Math.round` ra giây nguyên.
- `String(file.size)` — cột `bigint` trong entity là chuỗi. `file.size` là số byte.
- `markReady` — chỉ cập nhật dòng đang `recording` hoặc `processing`. Buổi kết thúc mà gia sư quên bấm dừng thì Egress vẫn gửi `egress_ended` khi phòng đóng; lúc đó status có thể còn `recording`. Dòng đã `ready` hoặc `failed` không bị ghi đè. Job chạy hai lần vẫn an toàn.
- `this.logger.log` — một dòng để đối chiếu với object trên R2 khi kiểm thử.

Đăng ký `RecordingProcessor` trong `WorkerModule` bài 15, cùng chỗ processor email. **Không** đưa processor vào `RecordingsModule` của API. Nếu cả hai process cùng xử lý một queue, hai worker tranh job: thường không hỏng nhờ `jobId`, nhưng tốn kết nối và dễ double-log. API module chỉ `registerQueue` để `.add()`.

Controller HTTP của gia sư, `api/src/modules/recordings/recordings.controller.ts`:

```typescript
import { Controller, Param, ParseIntPipe, Post } from '@nestjs/common';
import { CurrentUser } from '../../common/decorators/current-user.decorator.js';
import type { AuthUser } from '../auth/auth-user.js';
import { Roles } from '../../common/decorators/roles.decorator.js';
import { RecordingsService } from './recordings.service.js';

@Controller('sessions')
export class RecordingsController {
  constructor(private readonly recordings: RecordingsService) {}

  @Post(':id/recording/start')
  @Roles('tutor')
  start(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
    return this.recordings.start(id, user.id);
  }

  @Post(':id/recording/stop')
  @Roles('tutor')
  stop(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
    return this.recordings.stop(id, user.id);
  }
}
```

Giải thích từng dòng:

- `@Controller('sessions')` — nằm cùng prefix với API buổi học. Có thể gộp vào `SessionsController` nếu bạn thích một controller mỗi tài nguyên. Tách file cho bài này dễ tìm.
- `@Post(':id/recording/start')` — `POST /api/sessions/15/recording/start`. POST vì có tác dụng phụ (bật Chrome trên VPS).
- `@Roles('tutor')` — guard bài 04. Học sinh gọi sẽ 403 trước khi vào service. Service vẫn kiểm tra chủ lớp, vì tutor lớp khác cũng có role `tutor`.
- `ParseIntPipe` — `:id` từ URL là chuỗi. Pipe đổi thành number hoặc 400.
- `@CurrentUser() user: AuthUser` — id lấy từ JWT đã đối chiếu DB, không lấy từ body.
- `return this.recordings.start(...)` — controller không có SQL. Interceptor bọc `{ data }`.

`RecordingsModule` import `TypeOrmModule.forFeature([RecordingEntity])`, `BullModule.registerQueue({ name: 'recordings' })`, và export service nếu module khác cần. Thêm module vào `AppModule`.

**Kết quả mong đợi:**

1. Vào phòng buổi đang `live`, `POST /api/sessions/15/recording/start` với cookie gia sư chủ lớp trả `{ "data": { "id": 1, "egressId": "EG_...", "status": "recording" } }`.
2. Cùng lệnh lần hai trả 409.
3. Học sinh gọi start trả 403.
4. `POST .../stop` trả `{ "data": { "id": 1, "status": "processing" } }`.
5. Vài chục giây sau, worker log `ready EG_...`. `SELECT status, duration_sec, file_key FROM recordings WHERE id = 1` ra `ready`, số giây hợp lý (buổi 1 phút thì khoảng 60, không phải `60000000000`), key `recordings/15/1.mp4`.
6. Dashboard R2 có object đúng key đó.
7. `curl` webhook không header `Authorization` trả 401.

**Ý nghĩa:** nút dừng trả lời ngay. Sự thật "file đã xem được" chỉ xuất hiện khi worker xác nhận với LiveKit. Chữ ký webhook là cửa duy nhất của route `@Public()`.

```bash
git add api/src/modules/recordings api/src/worker.ts api/src/main.ts api/src/app.module.ts
git commit -m "bai-22 buoc-3: webhook egress va job hoan tat ban ghi"
```

---

### Bước 4: API trang xem lại

**Mục đích:** thành viên lớp nhận một URL GET hết hạn, cộng ảnh bảng và đoạn chat của buổi, trong một response.

Thêm vào `StorageService` bài 07:

```typescript
import { GetObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

async createDownloadUrl(key: string, expiresIn = 900): Promise<string> {
  return getSignedUrl(
    this.s3,
    new GetObjectCommand({
      Bucket: this.config.getOrThrow<string>('R2_BUCKET'),
      Key: key,
    }),
    { expiresIn },
  );
}
```

Giải thích từng dòng:

- `GetObjectCommand` — lệnh đọc object. Presign lệnh này thì người cầm URL chỉ được GET đúng key, không được liệt kê bucket.
- `getSignedUrl` — cùng hàm bài 07 đã dùng cho PUT. Khác ở command.
- `expiresIn = 900` — 900 giây = 15 phút. Đủ xem một đoạn, ngắn hơn thời hạn "link gửi nhầm trong nhóm chat còn sống cả ngày".
- `Key: key` — key đã lưu, không nhận key từ query string của client. Client chỉ gửi id buổi. Server tự tìm key.

Trong `RecordingsService`, constructor thêm `StorageService`, repository ảnh bảng bài 19, và repository chat bài 20. Tên method `findSnapshotBySession` và `listBySession` đổi cho khớp code bạn đã có.

```typescript
async playback(sessionId: number, userId: number) {
  const session = await this.sessions.findById(sessionId);
  if (!session) throw new NotFoundException('Không có buổi học');
  await this.sessions.assertMember(session.classId, userId);
  const recording = await this.recordings.findReadyBySession(sessionId);
  const videoUrl = recording?.fileKey
    ? await this.storage.createDownloadUrl(recording.fileKey)
    : null;
  const board = await this.boards.findSnapshotBySession(sessionId);
  const chat = await this.chat.listBySession(sessionId);
  return {
    session: { id: session.id, topic: session.topic, startsAt: session.startsAt },
    recording: recording && {
      id: recording.id,
      durationSec: recording.durationSec,
      sizeBytes: recording.sizeBytes,
      videoUrl,
    },
    boardImageUrl: board?.key ? await this.storage.createDownloadUrl(board.key) : null,
    chat,
  };
}
```

Giải thích từng dòng:

- `assertMember` — gia sư chủ lớp **hoặc** học sinh thuộc lớp. Khách và học sinh lớp khác nhận 403. Viết method này một lần trên repository lớp, dùng lại ở bài 25.
- `findReadyBySession` — chưa `ready` thì `recording` trong JSON là `null`, trang vẫn mở được để xem bảng và chat.
- `createDownloadUrl(recording.fileKey)` — ký mỗi lần gọi playback, không lưu URL vào DB. URL trong DB sẽ hết hạn mà dòng vẫn tưởng còn dùng được.
- `boards.findSnapshotBySession` — method bài 19, trả key PNG đã chụp lúc kết thúc buổi. Chưa có ảnh thì `boardImageUrl` là `null`.
- `chat.listBySession` — bài 20, các tin đã lưu, theo thứ tự thời gian. Thành viên lớp được xem toàn bộ chat của buổi đó (chat phòng học là của cả lớp, khác nhận xét riêng ở bài 25).
- Object trả về — một trang, một request. UI không tự ghép ba nguồn với ba kiểu lỗi khác nhau.

Route:

```typescript
@Get(':id/playback')
@Roles('tutor', 'student')
playback(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
  return this.recordings.playback(id, user.id);
}
```

**Kết quả mong đợi:** `GET /api/sessions/15/playback` trả `videoUrl` bắt đầu bằng endpoint R2 và có query `X-Amz-Signature`. Mở URL đó trong tab ẩn danh thì phát được. Đợi hơn 15 phút, cùng URL trả 403 của R2. Gọi lại playback thì có chữ ký mới. User không thuộc lớp nhận 403 từ Nest, body `{ error: { code: "FORBIDDEN" } }`.

**Ý nghĩa:** quyền nằm ở lần xin URL, không nằm ở việc "giấu link". File MP4 không public.

```bash
git add api/src/modules/storage api/src/modules/recordings
git commit -m "bai-22 buoc-4: presigned get cho trang xem lai"
```

---

### Bước 5: UI xem lại, danh sách lớp, xóa file

**Mục đích:** gia sư và học sinh mở được trang; chủ lớp xóa được bản ghi và object R2 đi cùng.

#### 5.1. Xóa

Thêm `DeleteObjectCommand` vào `StorageService`:

```typescript
import { DeleteObjectCommand } from '@aws-sdk/client-s3';

async deleteObject(key: string): Promise<void> {
  await this.s3.send(
    new DeleteObjectCommand({
      Bucket: this.config.getOrThrow<string>('R2_BUCKET'),
      Key: key,
    }),
  );
}
```

Giải thích từng dòng:

- `DeleteObjectCommand` — một key, một object. Không dùng lệnh xóa cả prefix trong bài này.
- `this.s3.send` — thực thi. Lỗi mạng thì promise reject, job BullMQ retry.
- `Key: key` — key lấy từ dòng `recordings` do server đọc, không lấy từ body client.

Job `delete` chạy method `deleteObject` đã có trong processor ở bước 3. Nhánh `job.name === 'delete'` đứng trước các `return` khác, nên job xóa không bị bỏ qua. `StorageService` được inject ở constructor processor.

Thứ tự: xóa R2 trước, xóa dòng sau. Job chết giữa chừng thì dòng còn, gia sư bấm xóa lại (jobId mới theo timestamp sẽ trùng nếu bạn cố định id — dùng `jobId: \`delete-${recordingId}\`` và `removeOnComplete: true` để lần bấm sau vẫn thêm được sau khi job cũ đã xóa khỏi Redis). Nếu R2 đã xóa mà `remove` chưa chạy, lần retry `DeleteObject` trên key không còn vẫn thành công với S3/R2 (xóa object vắng mặt không lỗi), rồi `remove` chạy nốt.

Service:

```typescript
async remove(recordingId: number, userId: number) {
  const row = await this.recordings.findById(recordingId);
  if (!row) throw new NotFoundException('Không có bản ghi');
  const session = await this.sessions.findById(row.sessionId);
  if (!session) throw new NotFoundException('Không có buổi học');
  await this.sessions.assertTutorOwns(session.classId, userId);
  if (!row.fileKey || row.fileKey === 'pending') {
    await this.recordings.remove(row.id);
    return { deleted: true };
  }
  await this.queue.add(
    'delete',
    { recordingId: row.id, fileKey: row.fileKey },
    { jobId: `delete-${row.id}`, attempts: 5, backoff: { type: 'exponential', delay: 10_000 } },
  );
  return { queued: true };
}
```

Giải thích từng dòng:

- `assertTutorOwns` — học sinh không xóa tư liệu lớp. Tutor lớp khác cũng không.
- `fileKey === 'pending'` hoặc null — chưa có object. Xóa dòng ngay, không xếp job.
- `queue.add('delete', ...)` — API không chờ R2. UI nhận `queued: true` và refetch danh sách sau một nhịp.
- `jobId: \`delete-${row.id}\`` — hai cú bấm sát nhau chỉ một job.

`DELETE /api/recordings/:id` với `@Roles('tutor')`.

`GET /api/classes/:id/recordings` gọi `listReadyBySessions` sau khi lấy các buổi `done` của lớp và `assertMember`.

#### 5.2. Trang

`web/src/app/sessions/[id]/playback/page.tsx` là Server Component. Nó `fetch` `${API_INTERNAL_URL}/api/sessions/${id}/playback` và chuyển tiếp cookie (cùng cách các trang tutor đã làm từ bài 05).

Client component `PlaybackTabs` nhận data:

- Tab Video: `<video controls src={videoUrl} className="w-full rounded-lg border" />`. Không có `videoUrl` thì một dòng chữ "Bản ghi đang xử lý hoặc buổi này không bật ghi".
- Tab Bảng: `<img alt="Bảng trắng" src={boardImageUrl} />` hoặc chữ "Chưa lưu ảnh bảng".
- Tab Chat: danh sách `author` + `body` + giờ, `border` mảnh, nền như các card khác của dự án.

Drawer buổi `done` (bài 10) thêm nút "Xem lại buổi học" trỏ `/sessions/{id}/playback`.

Tab lớp "Bản ghi" liệt kê buổi có recording `ready`: chủ đề, ngày, thời lượng (`durationSec` đổi ra phút), dung lượng (`Number(sizeBytes) / 1024 / 1024` làm tròn 1 số). Chủ lớp thấy nút Xóa, gọi `DELETE`, rồi invalidate query.

Nút trên toolbar phòng học (chỉ tutor, buổi `live`): "Bắt đầu ghi" / "Dừng ghi". Trạng thái lấy từ một field `recording` bạn thêm vào payload join phòng, hoặc từ `GET` playback. Đang `recording` thì nút là "Dừng ghi".

**Kết quả mong đợi:** buổi 5 phút đã `ready` phát có tiếng gia sư trong `<video>`. Ảnh bảng và chat đúng buổi đó. Học sinh mở được trang, không thấy nút Xóa. Chủ lớp xóa: object biến khỏi R2, dòng biến khỏi bảng, tab lớp không còn buổi đó. Link presigned cũ trả 403.

**Ý nghĩa:** xem lại là một trang kể lại buổi học, không phải một URL MP4 thả nổi. Xóa là xóa cả tiền storage, vì R2 tính dung lượng theo object còn nằm trong bucket.

```bash
git add api/src/modules/recordings api/src/modules/storage web/src
git commit -m "bai-22 buoc-5: trang xem lai va xoa ban ghi"
```

---

### Bước 6: Kiểm thử và câu hỏi

**Mục đích:** xác nhận cả chuỗi trên máy thật trước khi sang bài 23.

Làm đúng thứ tự:

1. Hai trình duyệt trong một phòng `session-{id}` (bài 17). Gia sư bật ghi, nói một câu, dừng.
2. Trong lúc chờ, `SELECT status FROM recordings` thấy `processing`. Nút xem lại chưa có video.
3. Worker in `ready`. Object xuất hiện trên R2. Thời lượng gần với số giây bạn đã ghi.
4. Trang playback phát có tiếng. DevTools: request playback không chứa `fileKey` công khai vĩnh viễn; `videoUrl` có `X-Amz-Expires=900` (hoặc tương đương).
5. Sửa đồng hồ cho URL cũ chết, hoặc đợi 15 phút: thẻ video lỗi, bấm tải lại trang thì phát lại được.
6. Xóa. `aws` không cần. Dashboard R2 hết object. `SELECT` hết dòng.
7. Tắt container `egress`, bấm ghi: API trả lỗi, dòng `recordings` là `failed`, bấm lại sau khi bật egress thì ghi được.

**Kết quả mong đợi:** bảy mục trên đúng. Video có tiếng và có hình lưới những người đang bật camera.

**Ý nghĩa:** bạn đã thấy chỗ chậm (khoảng chờ `processing`) là của Egress, không phải của SQL. Chỗ phải khóa là route webhook và URL presigned.

Điền `docs/tra-loi/bai-22.md`. Sáu câu đã nằm sẵn trong file đó.

```bash
git add docs/tra-loi/bai-22.md
git commit -m "bai-22 buoc-6: tra loi cau hoi kiem tra"
git tag bai-22
```

---

## Câu hỏi kiểm tra

Viết câu trả lời vào [`docs/tra-loi/bai-22.md`](./tra-loi/bai-22.md).

1. RoomComposite khác TrackEgress ở chỗ nào? Vì sao bài giảng dùng RoomComposite?
2. Vì sao một VPS 4 vCPU không nên ghi ba phòng cùng lúc trong khi vẫn đang dạy trực tiếp? Bạn ước lượng tài nguyên mỗi bản ghi thế nào?
3. Presigned GET khác một URL public của bucket ở chỗ nào? Ai xin được URL mới, và URL sống bao lâu?
4. Job `finalize` thất bại hết 5 lần thì `status` phải là gì? Ai nhìn thấy điều đó trên UI?
5. Vì sao route webhook gắn `@Public()` mà vẫn không mở cho cả internet? `req.body` đã parse thì chữ ký hỏng ra sao?
6. Vì sao `file.duration` phải chia `1_000_000_000` trước khi ghi `duration_sec`?

## Checklist

- [ ] Bật ghi giữa buổi, dừng, MP4 nằm đúng key trên R2
- [ ] Trang xem lại có video, ảnh bảng, chat
- [ ] URL video hết hạn, xin lại bằng cách tải lại trang khi còn đăng nhập
- [ ] Xóa bản ghi thì object R2 cũng hết
- [ ] Webhook không chữ ký bị 401
- [ ] Đã commit `bai-22 buoc-1` … `bai-22 buoc-6` và tag `bai-22`
