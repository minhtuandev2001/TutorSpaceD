# Bài 15 (tiếp) – Worker, cron nhắc lịch, opt-out

Phần trước (lý thuyết, bước 1–4): [bai-15-email-nhac-lich.md](./bai-15-email-nhac-lich.md).

---

### Bước 5: Process worker bằng `ApplicationContext`

**Mục đích:** một process Nest thứ hai, không mở cổng, chỉ để `@Processor` sống.

`api/src/worker.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';
import { BullModule } from '@nestjs/bullmq';
import { bullRootOptions } from './config/bull-options.js';
import { MailWorkerModule } from './modules/mailer/mail-worker.module.js';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'postgres' as const,
        url: config.getOrThrow<string>('DATABASE_URL'),
        autoLoadEntities: true,
        synchronize: false,
      }),
    }),
    BullModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => bullRootOptions(config),
    }),
    MailWorkerModule,
  ],
})
export class WorkerModule {}
```

Giải thích từng dòng:

- **`ConfigModule.forRoot({ isGlobal: true })`**
  Worker là process mới, không kế thừa module đã nạp trong API. `isGlobal` để processor inject `ConfigService` không cần import lại.

- **`TypeOrmModule.forRootAsync`**
  Cron đọc bảng `sessions` và `users`. `synchronize: false` như bài 02: schema chỉ đổi bằng migration. `autoLoadEntities` nhận entity mà `MailWorkerModule` đưa vào `forFeature`.

- **`type: 'postgres' as const`**
  TypeORM cần literal `'postgres'`, không phải `string` rộng. `as const` giữ literal đó trong factory.

- **`BullModule.forRootAsync` cùng `bullRootOptions`**
  Cùng Redis với API. Hai process, một hàng đợi. API `add`, worker `process`.

- **`MailWorkerModule`**
  Nơi duy nhất đăng ký processor. `AppModule` không import file này.

`api/src/worker.ts`:

```typescript
import 'reflect-metadata';
import { NestFactory } from '@nestjs/core';
import { WorkerModule } from './worker.module.js';

async function start() {
  const app = await NestFactory.createApplicationContext(WorkerModule);
  app.enableShutdownHooks();
}
await start();
```

Giải thích từng dòng:

- **`import 'reflect-metadata';`**
  Bật `Reflect.metadata` trước decorator. Giống `main.ts` của API: DI dựa trên kiểu tham số constructor.

- **`NestFactory.createApplicationContext(WorkerModule)`**
  Dựng module, gọi `onModuleInit`, **không** gắn HTTP adapter, không `listen`. Processor BullMQ bắt đầu lấy job trong `onModuleInit` của `@nestjs/bullmq`.

- **`app.enableShutdownHooks()`**
  Ctrl+C chạy hook đóng kết nối Redis và Postgres. Thiếu dòng này, terminal có thể treo vì socket Redis còn mở.

- **`await start();`**
  Top-level await, hợp lệ vì `package.json` của `api/` có `"type": "module"`.

Trong `api/package.json`, thêm script (giữ `start:dev` cũ):

```json
"start:worker": "nest start --watch --entryFile worker"
```

Giải thích:

- **`nest start --watch`**
  Cùng CLI với API, tự biên dịch lại khi sửa file.

- **`--entryFile worker`**
  Vào `src/worker.ts` thay vì `src/main.ts`. Không đổi entry mặc định của API.

**Kết quả mong đợi:** một terminal `npm run start:dev`, terminal khác `npm run start:worker`. Worker in log Nest "Nest application successfully started" và **không** có dòng "listening on 3001". API vẫn chiếm 3001. Hai process cùng lúc là đúng.

**Ý nghĩa:** "worker" trong dự án này vẫn là Nest (DI, Config, TypeORM), chỉ bỏ cửa HTTP. Không viết file script rời gọi Resend mà không qua module.

```bash
git add api/src/worker.ts api/src/worker.module.ts api/package.json
git commit -m "bai-15 buoc-5: worker nest application context"
```

---

### Bước 6: Processor gửi Resend

**Mục đích:** job `send-email` biến thành một lần gọi Resend, hoặc một dòng log nếu đang tắt mail.

`api/src/modules/mailer/mail.processor.ts`:

```typescript
import { Processor, WorkerHost } from '@nestjs/bullmq';
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { Job } from 'bullmq';
import { Resend } from 'resend';
import { renderTemplate } from './mail-templates.js';
import type { SendEmailJob } from './mailer.types.js';
import { MailerRepository } from './mailer.repository.js';

type SendPayload = SendEmailJob & { subject: string };

@Injectable()
@Processor('mail')
export class MailProcessor extends WorkerHost {
  constructor(
    private readonly config: ConfigService,
    private readonly repo: MailerRepository,
  ) {
    super();
  }

  async process(job: Job<SendPayload>): Promise<void> {
    if (job.name !== 'send-email') return;

    const optedOut = await this.repo.isOptedOut(job.data.userId, job.data.template);
    if (optedOut) return;

    if (this.config.get<string>('MAIL_DISABLED') === 'true') {
      console.log(`[mail] disabled, bỏ ${job.id} → ${job.data.to} | ${job.data.subject}`);
      return;
    }

    const { html } = renderTemplate(job.data.template, job.data.data);
    const resend = new Resend(this.config.getOrThrow<string>('RESEND_API_KEY'));
    const result = await resend.emails.send({
      from: this.config.getOrThrow<string>('MAIL_FROM'),
      to: job.data.to,
      subject: job.data.subject,
      html,
    });
    if (result.error) {
      throw new Error(result.error.message);
    }
  }
}
```

Giải thích từng dòng:

- **`extends WorkerHost`**
  `@nestjs/bullmq` yêu cầu processor kế thừa lớp này và cài method `process`. Nest không gọi method tùy tên.

- **`@Processor('mail')`**
  Chỉ lấy job của queue `mail`. Đặt trên class, không đặt trên method.

- **`super()`**
  `WorkerHost` có constructor. Quên `super()` thì class không biên dịch.

- **`if (job.name !== 'send-email') return;`**
  Cùng queue sẽ có job `scan-upcoming` (bước 7). Processor này không xử lý nhánh đó; một processor khác trên cùng queue cũng nhận mọi job — xem `ReminderProcessor` ở bước 7. BullMQ giao **một** job cho **một** worker. Hai class `@Processor('mail')` trong cùng process sẽ tranh job. Vì vậy bước 7 **không** thêm processor thứ hai: `ReminderProcessor` sẽ là method trong cùng class này, phân nhánh theo `job.name`. Tạm thời nhánh lạ return: job bị đánh dấu hoàn thành.

  Sửa ngay khi đọc đến đây: đừng để `scan-upcoming` rơi vào `return` im lặng ở bản cuối. Bước 7 thay `process` bằng bản phân nhánh. Bản ở bước này chỉ để gửi thư, và bạn chưa xếp job scan.

- **`isOptedOut`**
  Job có thể nằm `delayed` nửa giờ. Người nhận tắt nhắc trong lúc đó thì processor bỏ job, tính là thành công (không retry).

- **`MAIL_DISABLED === 'true'`**
  So sánh chuỗi vì env luôn là string. Return bình thường: job **completed**, không failed. Bạn thấy trên Bull Board là đã chạy, và thấy log.

- **`throw new Error` khi `result.error`**
  SDK Resend thường không ném, mà trả `{ error }`. BullMQ chỉ retry khi `process` ném. Nuốt lỗi thì job "thành công" và thư không đi.

`api/src/modules/mailer/mailer.repository.ts` — QueryBuilder nằm ở đây, không nằm trong processor:

```typescript
import { Injectable } from '@nestjs/common';
import { DataSource } from 'typeorm';
import type { MailTemplateName } from './mail-templates.js';

const OPT_OUT_KEY: Record<MailTemplateName, string> = {
  'session-reminder': 'sessionReminder',
  'assignment-new': 'assignmentNew',
  'assignment-graded': 'assignmentGraded',
};

@Injectable()
export class MailerRepository {
  constructor(private readonly dataSource: DataSource) {}

  async isOptedOut(userId: number, template: MailTemplateName): Promise<boolean> {
    const key = OPT_OUT_KEY[template];
    const row = await this.dataSource
      .createQueryBuilder()
      .select(`COALESCE(u.email_opt_out ->> :key, 'false')`, 'flag')
      .from('users', 'u')
      .where('u.id = :userId', { userId })
      .setParameter('key', key)
      .getRawOne<{ flag: string }>();
    return row?.flag === 'true';
  }
}
```

Giải thích từng dòng:

- **`OPT_OUT_KEY`**
  Tên template (dấu gạch) khác khóa jsonb (camelCase) mà trang hồ sơ sẽ ghi. Map một chỗ.

- **`email_opt_out ->> :key`**
  Toán tử Postgres: lấy text của một khóa jsonb. `COALESCE` thành `'false'` khi cột còn `{}` (chưa tắt gì) hoặc khóa chưa có. Cột được thêm ở bước 9; trước migration, đừng gọi processor với DB thật.

- **`setParameter('key', key)`**
  Khóa jsonb là tham số, không ghép chuỗi từ input. `userId` cũng là tham số của `where`.

- **`row?.flag === 'true'`**
  `->>` trả text. Chỉ chuỗi `'true'` mới là tắt. Giá trị lạ coi như vẫn gửi.

`api/src/modules/mailer/mail-worker.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { MailerModule } from './mailer.module.js';
import { MailerRepository } from './mailer.repository.js';
import { MailProcessor } from './mail.processor.js';

@Module({
  imports: [MailerModule],
  providers: [MailerRepository, MailProcessor],
})
export class MailWorkerModule {}
```

Giải thích:

- **`imports: [MailerModule]`**
  Processor không cần `MailerService` để gửi, nhưng module worker đứng cạnh queue đã đăng ký. `MailProcessor` tự đăng ký với Bull khi được provider.

- **Không `exports`**
  API không import module này.

**Kết quả mong đợi:** sau bước 9 (cột opt-out) và khi bạn xếp thử một job, worker in `[mail] disabled, bỏ ...` nếu `MAIL_DISABLED=true`. Không có request HTTPS tới Resend.

**Ý nghĩa:** gửi mail là tác dụng phụ của job, có thể tắt, có thể thử lại, và đọc DB qua repository.

```bash
git add api/src/modules/mailer
git commit -m "bai-15 buoc-6: processor gui resend hoac bo qua"
```

---

### Bước 7: Cron 5 phút sinh job nhắc

**Mục đích:** không ai bấm nút cả. Worker tự quét buổi `upcoming` có `starts_at` trong cửa sổ `[now + 30 phút, now + 35 phút)`, rồi xếp một job delayed cho từng người.

Vì sao cửa sổ 5 phút khi cron cũng 5 phút: mỗi buổi rơi vào đúng một lần quét nếu cron đúng giờ. `jobId` chặn trường hợp quét chồng. Nếu một nhịp cron bị bỏ (worker tắt đúng lúc đó), buổi đó **không** được nhắc — cửa sổ không nhìn lại quá khứ. Chấp nhận ở bài này; nới cửa sổ về phía sau (ví dụ 25–35 phút) vẫn an toàn nhờ `jobId`, bạn có thể làm sau khi hiểu cơ chế.

Sửa `process` trong `mail.processor.ts` thành phân nhánh, và thêm scheduler.

`api/src/modules/mailer/session-reminder.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { MailerRepository, type ReminderRow } from './mailer.repository.js';
import { MailerService } from './mailer.service.js';

@Injectable()
export class SessionReminderService {
  constructor(
    private readonly repo: MailerRepository,
    private readonly mailer: MailerService,
    private readonly config: ConfigService,
  ) {}

  async scan(): Promise<number> {
    const now = Date.now();
    const from = new Date(now + 30 * 60_000);
    const to = new Date(now + 35 * 60_000);
    const rows = await this.repo.findReminderTargets(from, to);
    const web = this.config.getOrThrow<string>('WEB_PUBLIC_URL');
    for (const row of rows) {
      const sendAt = new Date(row.startsAt).getTime() - 30 * 60_000;
      await this.mailer.enqueue(
        {
          to: row.email,
          userId: row.userId,
          template: 'session-reminder',
          data: {
            className: row.className,
            startsAtLabel: new Intl.DateTimeFormat('vi-VN', {
              timeZone: 'Asia/Ho_Chi_Minh',
              hour: '2-digit',
              minute: '2-digit',
            }).format(new Date(row.startsAt)),
            roomUrl: `${web}/room/${row.sessionId}`,
          },
        },
        {
          delayMs: sendAt - Date.now(),
          jobId: `session-reminder-${row.sessionId}-${row.userId}`,
        },
      );
    }
    return rows.length;
  }
}
```

Giải thích từng dòng:

- **`from` / `to`**
  Mốc UTC tuyệt đối. Cột `starts_at` là `timestamptz`. So sánh bằng `Date`, không cộng trừ chuỗi giờ địa phương.

- **`sendAt = startsAt - 30 phút`**
  `delay` tính từ bây giờ tới mốc "trước buổi 30 phút", không delay cố định 30 phút kể từ lúc cron chạy. Cron chạy khi buổi còn 32 phút thì delay khoảng 2 phút.

- **`Intl.DateTimeFormat` với `Asia/Ho_Chi_Minh`**
  Email in giờ Việt Nam. DB vẫn UTC. Bài này chốt một múi giờ sản phẩm; hồ sơ múi giờ từng user là việc sau.

- **`roomUrl`**
  Trang phòng bài 17 sẽ đọc `sessionId` này. Link để trong email từ bây giờ, deep-link không phụ thuộc người nhận đang mở app.

- **`jobId`**
  `session-reminder-${sessionId}-${userId}`. Đổi công thức là đổi nghĩa "trùng".

Thêm vào `MailerRepository`:

```typescript
export type ReminderRow = {
  sessionId: number;
  startsAt: string;
  className: string;
  userId: number;
  email: string;
};

async findReminderTargets(from: Date, to: Date): Promise<ReminderRow[]> {
  const tutors = this.dataSource
    .createQueryBuilder()
    .select('s.id', 'sessionId')
    .addSelect('s.starts_at', 'startsAt')
    .addSelect('c.name', 'className')
    .addSelect('u.id', 'userId')
    .addSelect('u.email', 'email')
    .from('sessions', 's')
    .innerJoin('classes', 'c', 'c.id = s.class_id')
    .innerJoin('users', 'u', 'u.id = c.teacher_id')
    .where('s.status = :status', { status: 'upcoming' })
    .andWhere('s.starts_at >= :from AND s.starts_at < :to', { from, to });

  const students = this.dataSource
    .createQueryBuilder()
    .select('s.id', 'sessionId')
    .addSelect('s.starts_at', 'startsAt')
    .addSelect('c.name', 'className')
    .addSelect('u.id', 'userId')
    .addSelect('u.email', 'email')
    .from('sessions', 's')
    .innerJoin('classes', 'c', 'c.id = s.class_id')
    .innerJoin('class_students', 'cs', 'cs.class_id = c.id')
    .innerJoin('users', 'u', 'u.id = cs.student_id')
    .where('s.status = :status', { status: 'upcoming' })
    .andWhere('s.starts_at >= :from AND s.starts_at < :to', { from, to });

  const [a, b] = await Promise.all([
    tutors.getRawMany<ReminderRow>(),
    students.getRawMany<ReminderRow>(),
  ]);
  return [...a, ...b];
}
```

Giải thích từng dòng:

- **Hai query, không `UNION` trong một chuỗi SQL**
  Mỗi query một vai: gia sư qua `classes.teacher_id`, học sinh qua `class_students`. Dễ đọc, và QueryBuilder không phải ghép SQL tay. `Promise.all` chạy song song.

- **`s.starts_at >= :from AND s.starts_at < :to`**
  Nửa khoảng `[from, to)`. Buổi đúng mốc `to` thuộc cửa sổ sau, không bị hai nhịp cùng nhận. `jobId` vẫn là lưới an toàn.

- **`status = upcoming`**
  Buổi `rested`, `done`, `live` không nhắc.

- **Tên cột snake_case trong `from('sessions')`**
  QueryBuilder trên tên bảng thuần dùng tên cột Postgres (`class_id`, `teacher_id`), không dùng tên thuộc tính entity.

Sửa `MailProcessor.process`:

```typescript
async process(job: Job): Promise<void> {
  if (job.name === 'scan-upcoming') {
    await this.reminders.scan();
    return;
  }
  if (job.name !== 'send-email') return;
  // phần gửi Resend giữ nguyên, dùng job as Job<SendPayload>
}
```

Inject `SessionReminderService` vào processor. Đăng ký service trong `MailWorkerModule`.

Scheduler — `api/src/modules/mailer/mail-schedule.service.ts`:

```typescript
import { InjectQueue } from '@nestjs/bullmq';
import { Injectable, OnModuleInit } from '@nestjs/common';
import { Queue } from 'bullmq';

@Injectable()
export class MailScheduleService implements OnModuleInit {
  constructor(@InjectQueue('mail') private readonly mailQueue: Queue) {}

  async onModuleInit(): Promise<void> {
    await this.mailQueue.upsertJobScheduler(
      'scan-session-reminders',
      { every: 5 * 60 * 1000 },
      { name: 'scan-upcoming', data: {} },
    );
  }
}
```

Giải thích từng dòng:

- **`OnModuleInit`**
  Chạy một lần khi worker lên. API không có class này nên API không ghi lịch — dù có ghi thì `upsert` cũng idempotent.

- **`upsertJobScheduler`**
  Khóa `'scan-session-reminders'` nằm trong Redis. Restart worker cập nhật lịch, không thêm lịch thứ hai. API BullMQ 5; đừng dùng `queue.add(..., { repeat })` kiểu cũ, bản đó dễ nhân lịch khi restart.

- **`every: 5 * 60 * 1000`**
  5 phút, tính từ lúc upsert, không phải "phút thứ 0, 5, 10" của đồng hồ. Đủ cho cửa sổ bài này.

- **`name: 'scan-upcoming'`**
  Khớp nhánh trong `process`. `data` rỗng vì mốc thời gian lấy lúc chạy, không lúc xếp lịch.

**Kết quả mong đợi:** worker log không lỗi scheduler. Tạo một buổi `upcoming` có `starts_at` trong khoảng 30–35 phút tới (bằng SQL hoặc UI bài 08). Trong vòng một nhịp 5 phút, Redis có job id dạng `session-reminder-<sessionId>-<userId>` trạng thái delayed. Với `MAIL_DISABLED=true`, khi tới giờ, log `[mail] disabled`.

Đừng chờ 5 phút nếu muốn thấy ngay: trong processor, tạm gọi `this.reminders.scan()` một lần từ `onModuleInit` của `MailScheduleService` khi `MAIL_DISABLED=true`, rồi xóa lời gọi tạm trước khi commit. Cách sạch hơn: `npx tsx` không cần — dùng Redis CLI không bắt buộc. Bạn có thể rút `every` xuống `15000` lúc thử, xem một nhịp, rồi trả lại 5 phút **trước commit**.

**Ý nghĩa:** thời điểm gửi nằm trong `delay` của từng thư. Cron chỉ phát hiện buổi, không gửi trực tiếp.

```bash
git add api/src/modules/mailer
git commit -m "bai-15 buoc-7: cron 5 phut xep email nhac buoi"
```

---

### Bước 8: Email khi giao bài và khi chấm

**Mục đích:** cùng `MailerService`. Không gọi Resend từ `AssignmentsService`.

Trong service giao bài (bài 11), sau khi lưu assignment và đã có danh sách học sinh nhận: với mỗi học sinh, `enqueue` template `assignment-new`, `delayMs: 0`, `jobId: assignment-new-${assignment.id}-${userId}`.

Trong service chấm (bài 13), sau khi lưu điểm: một job `assignment-graded` cho đúng học sinh nộp, `jobId: assignment-graded-${submission.id}`. Chấm lại đè điểm thì **đổi** jobId (thêm `-v${số lần}` hoặc dùng id của lần chấm) nếu bạn muốn thư mới; giữ nguyên jobId thì lần chấm sau không gửi lại. Bài này chọn gửi lại: `jobId` gồm `submissionId` và `Date.now()` là sai (mỗi request một id, mất idempotence khi client bấm đúp). Dùng `assignment-graded-${submission.id}-${score}` — cùng điểm bấm đúp thì một thư; đổi điểm thì thư mới.

`data.assignmentUrl` và `submissionUrl` là URL tuyệt đối từ `WEB_PUBLIC_URL`. `dueLabel` format `vi-VN` + `Asia/Ho_Chi_Minh` như lời nhắc buổi.

Module bài tập `imports: [MailerModule]`.

**Kết quả mong đợi:** giao một bài khi worker đang chạy và `MAIL_DISABLED=true` → log một dòng cho mỗi học sinh, không lỗi 500 ở API. Thời gian response API không tăng theo số lần "gửi".

**Ý nghĩa:** thêm một loại thư là thêm một lần `enqueue` ở service nghiệp vụ và một nhánh template. Không thêm process mới.

```bash
git add api/src/modules
git commit -m "bai-15 buoc-8: xep email khi giao va cham bai"
```

---

### Bước 9: Cột `email_opt_out` và nút trên hồ sơ

**Mục đích:** người dùng tắt từng loại thư. Processor đã đọc cột này ở bước 6; giờ cột phải tồn tại.

Migration mới trong `api/src/database/migrations/` (đặt tên timestamp theo cách các migration bài 02 đang dùng):

```typescript
import { MigrationInterface, QueryRunner } from 'typeorm';

export class AddEmailOptOut1732400000000 implements MigrationInterface {
  name = 'AddEmailOptOut1732400000000';

  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(
      `ALTER TABLE "users" ADD "email_opt_out" jsonb NOT NULL DEFAULT '{}'::jsonb`,
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`ALTER TABLE "users" DROP COLUMN "email_opt_out"`);
  }
}
```

Giải thích từng dòng:

- **`jsonb NOT NULL DEFAULT '{}'`**
  Một cột, nhiều công tắc. Không thêm một cột boolean mỗi loại thư. `NOT NULL` để query `->>` không phải xử lý SQL NULL.

- **`down`**
  Migration phải hoàn tác được. Không sửa migration cũ của bảng `users`.

Thêm trên entity `User` (bài 02):

```typescript
@Column({ name: 'email_opt_out', type: 'jsonb', default: {} })
emailOptOut: {
  sessionReminder?: boolean;
  assignmentNew?: boolean;
  assignmentGraded?: boolean;
};
```

`PATCH /api/me/email-preferences` — DTO class-validator, cả ba field optional boolean. `whitelist` + `forbidNonWhitelisted` đã bật toàn cục: client gửi thêm `role` thì 400. Service chỉ `UPDATE` đúng user `@CurrentUser()`.

Trang hồ sơ trên `web/`: ba checkbox. Gọi PATCH với cookie (`credentials: 'include'`). Không gửi email từ trang này.

Chạy migration bằng đúng lệnh CLI bài 02 (thường là `npm run migration:run` trong `api/`).

**Kết quả mong đợi:** `\d users` trong `psql` có `email_opt_out jsonb`. Tắt `sessionReminder`, tạo buổi trong cửa sổ 30–35 phút: job không được xếp (service cron nên gọi `isOptedOut` **trước** `enqueue` — thêm lời gọi đó trong `SessionReminderService.scan` trước `mailer.enqueue`). Bật lại thì nhịp cron sau xếp được, nếu buổi còn trong cửa sổ.

**Ý nghĩa:** opt-out là dữ liệu sản phẩm, có migration, có API, có mặt trên UI. Biến `MAIL_DISABLED` chỉ là công tắc dev, không phải tính năng cho gia sư.

```bash
git add api/src api/src/database/migrations web/src
git commit -m "bai-15 buoc-9: email opt out tren ho so"
```

---

### Bước 10: Bull Board chỉ khi không phải production

**Mục đích:** nhìn job đang delayed, failed, completed. Hàng đợi không có UI thì "không thấy thư" không chẩn đoán được.

```bash
cd api
npm i @bull-board/api @bull-board/nestjs @bull-board/express
```

Trong `AppModule`, spread có điều kiện:

```typescript
import { BullBoardModule } from '@bull-board/nestjs';
import { ExpressAdapter } from '@bull-board/express';
import { BullMQAdapter } from '@bull-board/api/bullMQAdapter';

const devBoard =
  process.env.NODE_ENV === 'production'
    ? []
    : [
        BullBoardModule.forRoot({
          route: '/admin/queues',
          adapter: ExpressAdapter,
        }),
        BullBoardModule.forFeature({
          name: 'mail',
          adapter: BullMQAdapter,
        }),
      ];
```

Đưa `...devBoard` vào `imports`. `AppModule` phải đã import `MailerModule` (bước 4) để queue `mail` tồn tại trước `forFeature`.

Giải thích từng dòng:

- **`NODE_ENV === 'production'` thì mảng rỗng**
  Board là đồ nghề dev. Production không mount route. Đây không thay guard: bài 27 mới có trang admin. Đừng để bảng Redis mở trên VPS.

- **`route: '/admin/queues'`**
  Bull Board gắn vào Express bên dưới Nest, **không** đi qua prefix `api` và **không** đi qua rewrite của Next. Mở `http://localhost:3001/admin/queues` (cổng API), không mở cổng 3000.

- **`BullMQAdapter`**
  Board gốc viết cho Bull cũ. Queue BullMQ cần adapter này. Sai adapter thì trang trắng hoặc lỗi "not a bull queue".

Trong processor, khi đang thử retry: tạm `throw new Error('thu retry')` một lần, xem Bull Board. Job failed, rồi chờ backoff, rồi chạy lại. Xóa lệnh `throw` trước khi commit.

**Kết quả mong đợi:** trình duyệt mở `http://localhost:3001/admin/queues` thấy queue `mail`. Job nhắc buổi ở trạng thái delayed. Job `MAIL_DISABLED` chuyển completed. Job ném lỗi chuyển failed, `attemptsMade` tăng, tối đa 3.

**Ý nghĩa:** bạn quan sát được hàng đợi. "Email không tới" tách được thành: không có job, job delayed, job failed, hoặc job completed nhưng `MAIL_DISABLED`.

```bash
git add api/package.json api/package-lock.json api/src/app.module.ts api/src/modules/mailer
git commit -m "bai-15 buoc-10: bull board khi dev va mail disabled"
```

---

### Bước 11: Chạy thử trọn vòng

**Mục đích:** đối chiếu tiêu chí bài, rồi trả lời câu hỏi.

1. API và worker cùng chạy. `MAIL_DISABLED=true`.
2. Tạo buổi `upcoming` bắt đầu sau khoảng 32 phút. Đợi một nhịp quét (hoặc tạm hạ `every` như bước 7, rồi trả lại).
3. Bull Board: đúng một job delayed cho bạn, một cho mỗi học sinh trong lớp. Chạy nhịp thứ hai: không thêm job cùng id.
4. Tắt `sessionReminder` trên hồ sơ, xóa job delayed đó trong Board, quét lại: không có job mới cho bạn.
5. Giao bài và chấm một bài: log processor có `assignment-new` và `assignment-graded`.
6. `MAIL_DISABLED=false` với `RESEND_API_KEY` thật, `MAIL_FROM` mà Resend cho phép, gửi **một** thư tới email của chính bạn. Rồi đặt lại `MAIL_DISABLED=true`.
7. Viết câu trả lời vào `docs/tra-loi/bai-15.md`.

**Kết quả mong đợi:** một buổi chỉ một thư mỗi người; thư giao/chấm đúng mẫu; job lỗi thử lại rồi hiện failed nếu cả 3 lần ném; opt-out chặn đúng loại.

**Ý nghĩa:** email là kênh chậm, có hàng đợi, có công tắc, có lịch sử job. Thông báo trong app (bài 14) là kênh nhanh trên cùng một sự kiện — hai kênh không thay nhau.

```bash
git add docs/tra-loi/bai-15.md
git commit -m "bai-15 buoc-11: tra loi cau hoi email"
```

```bash
git tag bai-15
```

---

## Tiêu chí hoàn thành

- [ ] Một buổi trong cửa sổ 30–35 phút chỉ sinh một job mỗi người (`jobId`).
- [ ] Giao bài và chấm bài xếp đúng template, API không chờ Resend.
- [ ] Job ném lỗi thì thử lại, tới 3 lần thì failed trên Bull Board.
- [ ] Tắt một loại trên hồ sơ thì không còn job loại đó.
- [ ] `MAIL_DISABLED=true` vẫn hoàn thành job và không gọi Resend.
- [ ] Worker là `createApplicationContext`, không chiếm cổng 3001.

## Câu hỏi kiểm tra

Trả lời trong [docs/tra-loi/bai-15.md](./tra-loi/bai-15.md).

1. Vì sao `AssignmentsService` chỉ `enqueue`, không `await resend.emails.send`? Chuyện gì xảy ra với người đang bấm nút nếu Resend timeout 10 giây và lớp có 30 học sinh?

2. `delay`, `attempts`, `backoff`, `jobId` — mỗi cái chặn một sự cố nào? Cho một tình huống cụ thể từng cái trong bài này.

3. `NestFactory.createApplicationContext` khác `NestFactory.create` + `listen` ở điểm nào? Vì sao `@Processor('mail')` không được import từ `AppModule`?

4. Cron quét `[now+30 phút, now+35 phút)` chứ không quét "mọi buổi upcoming từ bây giờ". Buổi nào bị bỏ sót nếu worker tắt đúng một nhịp? `jobId` có cứu nhịp bị tắt đó không?

5. Worker bị kill giữa lúc `resend.emails.send` chưa trả về. Job đó trên Bull Board sẽ ở trạng thái nào khi worker sống lại, và vì sao không chắc hộp thư đã có đúng một thư?
