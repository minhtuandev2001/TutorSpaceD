# Bài 15 – Email nhắc lịch (BullMQ + Resend)

**Mục tiêu:** trước buổi học 30 phút, gia sư và học sinh nhận **một** email nhắc; khi giao bài hoặc chấm bài cũng có email đúng mẫu. Request HTTP không chờ nhà cung cấp email.

```
  Trình duyệt                api (Nest, cổng 3001)              Redis                 worker (cùng code api/)
  POST /assignments ───────► MailerService.enqueue() ──add──►  hàng đợi "mail"  ◄── process ── MailProcessor
  (trả về ngay)              không gọi Resend                   job + delay              │
                                                                                          └── Resend HTTPS ──► hộp thư
  Cron 5 phút (trong worker) quét buổi sắp bắt đầu ──enqueue──► cùng hàng đợi
```

- **api/:** process HTTP. Xếp job rồi trả response. Không gửi email trong request.
- **worker:** process thứ hai, cùng thư mục `api/`, khởi động bằng `NestFactory.createApplicationContext`. Không `listen` cổng. Chỉ process này chạy `@Processor`.
- **Redis:** đã có từ bài 02. BullMQ giữ job, giờ hẹn, và số lần thử lại.

Bạn tự gõ code trong bài. Chạy worker **và** API cùng lúc khi thử.

**Mục tài liệu:** [BullMQ & Redis](./glossary/03-backend-orm.md#10-bullmq--redis), [Workers](https://docs.bullmq.io/guide/workers), [Job schedulers](https://docs.bullmq.io/guide/job-schedulers).

---

## Phần 1 – Lý thuyết

### 1.1. Vì sao không gửi email trong request?

Gọi Resend mất vài trăm mili-giây đến vài giây, và có lúc lỗi mạng. Nếu `AssignmentsService.create` `await` gửi mail cho 30 học sinh, người bấm "Giao bài" phải chờ, và một lần timeout làm cả request 500 dù bài đã lưu.

Hàng đợi tách hai việc:

| Việc | Chạy ở đâu | Thất bại thì |
| --- | --- | --- |
| Lưu bài tập, trả `{ data }` | Process HTTP | User thấy lỗi ngay, sửa và gửi lại |
| Gửi email | Process worker, sau khi job được lấy | BullMQ thử lại, user không bị 500 |

> Request chỉ được phép làm việc mà user đang chờ. Việc "nhắc sau 30 phút" không thuộc request đó.

### 1.2. Bốn từ của BullMQ

- **Queue:** tên hàng, ở bài này là `mail`. Producer và worker phải dùng đúng tên thì mới thấy chung một danh sách trong Redis.
- **Job:** một việc cụ thể. Phần `name` (ví dụ `send-email`) chọn nhánh trong processor. Phần `data` là payload JSON.
- **Worker / processor:** vòng lặp lấy job và chạy. Trong Nest, class gắn `@Processor('mail')` và `extends WorkerHost`.
- **Job scheduler:** lịch lặp lưu **trong Redis** (`upsertJobScheduler`). Process chết rồi sống lại không tạo lịch thứ hai, vì khóa lịch là một chuỗi cố định.

### 1.3. `delay`, `attempts`, `backoff`, `jobId`

| Option | Chặn sự cố nào |
| --- | --- |
| `delay` | Gửi đúng lúc (trước buổi 30 phút), không gửi ngay lúc cron chạy |
| `attempts: 3` | Resend lỗi tạm (mạng, 429, 5xx) — làm lại, không mất thư |
| `backoff` exponential, gốc 60 giây | Lần 2 chờ ~1 phút, lần 3 chờ ~2 phút, tránh dội API khi Resend đang quá tải |
| `jobId` cố định theo buổi + user | Cron chạy lại không tạo thư thứ hai cho cùng một người, cùng một buổi |

`jobId` là idempotence: cùng khóa thì Redis từ chối job trùng. Cron được phép "quét hơi rộng"; thư không nhân đôi.

### 1.4. Worker là `ApplicationContext`, không phải server HTTP

`NestFactory.create()` dựng app HTTP và `listen()` mở cổng. Worker không nhận request. `NestFactory.createApplicationContext(WorkerModule)` chỉ dựng đồ thị dependency injection: Config, TypeORM, BullMQ, processor. Process treo vì BullMQ giữ kết nối Redis, không phải vì có cổng.

Vì sao không nhét processor vào chính process API?

| | Processor trong API | Processor trong worker riêng |
| --- | --- | --- |
| Deploy | Sửa template email phải restart API, mọi request rớt | Restart worker, API vẫn trả lịch và bài tập |
| Số process | Một process vừa HTTP vừa gửi mail | Scale worker (thêm process) mà không nhân bản API |
| Sự cố | Vòng gửi mail nghẽn event loop của API | API và mail hỏng độc lập |

`@Processor` chỉ được khai báo trong module mà **worker** import. Nếu `AppModule` cũng import processor, process API thành worker thứ hai: job bị hai bên giành, log rối, và bạn tưởng "đã tắt worker" nhưng mail vẫn gửi từ API.

### 1.5. Resend thay cho SMTP từ máy bạn

Máy nhà và VPS mới không có "uy tín" gửi mail. Gmail và Outlook nhìn IP lạ, thiếu SPF/DKIM, rồi bỏ vào spam hoặc từ chối. Resend (hoặc SES) gửi thay bạn, ký domain, giữ reputation. Tài khoản miễn phí đủ cho lớp học thật ở giai đoạn này.

Dev đặt `MAIL_DISABLED=true`: processor nhận job, ghi log, **không** gọi Resend. Hàng đợi vẫn chạy; bạn không đốt hạn mức và không spam hộp thư thật.

### 1.6. Opt-out

Email vô chủ bị đánh dấu spam, domain gửi bị hạ điểm. Cột `email_opt_out` (jsonb) trên `users` để từng người tắt từng loại. Kiểm tra **trước khi xếp job**, và kiểm tra lại **trong processor**: người có thể tắt trong lúc job đang `delay` 30 phút.

---

## Phần 2 – Thực hành

Redis của bài 02 phải đang chạy (`docker compose up -d`). API đang `npm run start:dev` trong một terminal. Terminal khác dành cho worker từ bước 5.

---

### Bước 1: Cài gói trong `api/`

**Mục đích:** có BullMQ cho Nest, và SDK Resend. Gói nằm trong `api/`, không cài ở `web/`.

```bash
cd api
npm i @nestjs/bullmq bullmq resend
```

Giải thích từng tham số:

- **`cd api`**
  Mọi dependency backend ghi vào `api/package.json`. Đứng ở gốc repo thì npm tạo `package.json` mới ở nhầm chỗ.

- **`npm i`**
  Tải gói vào `api/node_modules` và ghi `dependencies`.

- **`@nestjs/bullmq`**
  `BullModule`, `@Processor`, `@InjectQueue` — cách Nest gắn hàng đợi vào dependency injection.

- **`bullmq`**
  Thư viện nói chuyện với Redis. `@nestjs/bullmq` không tự mang bản BullMQ bạn sẽ import (`Queue`, `Job`); cài tường minh để khóa phiên bản.

- **`resend`**
  SDK gọi `https://api.resend.com`. Chỉ processor dùng. Web không được chứa API key.

**Kết quả mong đợi:** `api/package.json` có ba gói trong `dependencies`. `npm` kết thúc bằng exit code 0.

**Ý nghĩa:** web không gửi mail. Key và hàng đợi thuộc process Nest.

```bash
git add api/package.json api/package-lock.json
git commit -m "bai-15 buoc-1: cai bullmq va resend"
```

---

### Bước 2: Biến môi trường và `BullModule`

**Mục đích:** cả API và worker biết Redis nào, và biết khi nào được phép gọi Resend.

Thêm vào `api/.env` (file này không commit). Thêm **tên** biến vào `api/.env.example` (file này được commit, không ghi giá trị thật):

```bash
REDIS_URL=redis://localhost:6379
RESEND_API_KEY=
MAIL_FROM=TutorSpaceD <onboarding@resend.dev>
MAIL_DISABLED=true
WEB_PUBLIC_URL=http://localhost:3000
```

Giải thích từng tham số:

- **`REDIS_URL`**
  BullMQ nhận một URL. Docker bài 02 publish Redis ở cổng 6379 trên máy bạn. Production đổi thành Redis trên VPS; code không đổi.

- **`RESEND_API_KEY`**
  Để trống khi `MAIL_DISABLED=true`. Khi gửi thật, dán key từ dashboard Resend. Key chỉ ở `api/.env`.

- **`MAIL_FROM`**
  Địa chỉ người gửi. `onboarding@resend.dev` là địa chỉ thử của Resend, chỉ giao được tới email bạn đã xác minh trên dashboard. Domain riêng (SPF/DKIM) là việc trước production, không chặn bài này.

- **`MAIL_DISABLED=true`**
  Processor bỏ qua Resend. Đổi `false` khi bạn muốn một thư thật.

- **`WEB_PUBLIC_URL`**
  Gốc link trong email ("Vào phòng", "Xem bài"). Email mở ngoài app, nên link phải là URL tuyệt đối, không phải đường dẫn `/room/...`.

`api/src/config/bull-options.ts` — hàm dùng chung, để API và worker không mỗi nơi một chuỗi Redis:

```typescript
import { ConfigService } from '@nestjs/config';

export function bullRootOptions(config: ConfigService) {
  return {
    connection: { url: config.getOrThrow<string>('REDIS_URL') },
  };
}
```

Giải thích từng dòng:

- **`import { ConfigService } from '@nestjs/config';`**
  Đọc biến môi trường qua lớp đã có từ bài 02, không gọi `process.env` rải rác. `getOrThrow` làm process chết ngay nếu thiếu `REDIS_URL`, thay vì lỗi Redis khó hiểu lúc job đầu tiên.

- **`export function bullRootOptions(config: ConfigService) {`**
  Hàm thuần, không phải provider. `AppModule` và `WorkerModule` cùng gọi để options không lệch.

- **`return { connection: { url: config.getOrThrow<string>('REDIS_URL') } };`**
  Đúng hình dạng `BullModule.forRoot` của `@nestjs/bullmq`: một kết nối ioredis qua URL. `}` đóng hàm.

Trong `AppModule` (file đã có), thêm import và đưa vào mảng `imports` — cạnh `ConfigModule` và `TypeOrmModule`, không xóa module cũ:

```typescript
import { BullModule } from '@nestjs/bullmq';
import { ConfigService } from '@nestjs/config';
import { bullRootOptions } from './config/bull-options.js';

BullModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (config: ConfigService) => bullRootOptions(config),
}),
```

Giải thích từng dòng:

- **`import { BullModule } from '@nestjs/bullmq';`**
  Module gốc mở kết nối Redis cho mọi queue trong process này.

- **`import { bullRootOptions } from './config/bull-options.js';`**
  Đuôi `.js` vì `api/` là ESM (bài 01). File nguồn vẫn là `.ts`.

- **`BullModule.forRootAsync({`**
  `forRootAsync` chờ ConfigModule sẵn rồi mới đọc URL. `forRoot` đồng bộ dễ chạy trước khi biến môi trường được nạp.

- **`inject: [ConfigService],`**
  Nest truyền `ConfigService` vào `useFactory`. Không `new ConfigService()` tay.

- **`useFactory: (config: ConfigService) => bullRootOptions(config),`**
  Factory trả đúng object connection. Một dòng, vì toàn bộ quyết định nằm trong `bullRootOptions`.

**Kết quả mong đợi:** `npm run start:dev` vẫn lên. Log không có `ECONNREFUSED 6379`. Nếu có, Redis chưa chạy.

**Ý nghĩa:** kết nối hàng đợi là hạ tầng của process, khai báo một lần ở root. Từng hàng (`mail`) khai báo ở module nghiệp vụ, bước 4.

```bash
git add api/.env.example api/src/config/bull-options.ts api/src/app.module.ts
git commit -m "bai-15 buoc-2: cau hinh bullmq qua redis url"
```

Không `git add api/.env`.

---

### Bước 3: Ba template HTML

**Mục đích:** một chỗ sinh `subject` và `html`. Processor không ghép chuỗi tiêu đề rải rác.

`api/src/modules/mailer/mail-templates.ts`:

```typescript
export type MailTemplateName = 'session-reminder' | 'assignment-new' | 'assignment-graded';

export type SessionReminderData = {
  className: string;
  startsAtLabel: string;
  roomUrl: string;
};

export type AssignmentNewData = {
  className: string;
  title: string;
  dueLabel: string;
  assignmentUrl: string;
};

export type AssignmentGradedData = {
  title: string;
  scoreLabel: string;
  commentPreview: string;
  submissionUrl: string;
};

export type MailTemplateData = SessionReminderData | AssignmentNewData | AssignmentGradedData;

function layout(title: string, bodyHtml: string): string {
  return `<!DOCTYPE html>
<html lang="vi">
<head><meta charset="utf-8"><title>${escapeHtml(title)}</title></head>
<body style="font-family:sans-serif;line-height:1.5;color:#111">
  <h1 style="font-size:18px">${escapeHtml(title)}</h1>
  ${bodyHtml}
</body>
</html>`;
}

function button(href: string, label: string): string {
  return `<p><a href="${escapeHtml(href)}" style="display:inline-block;padding:10px 16px;background:#111;color:#fff;text-decoration:none">${escapeHtml(label)}</a></p>`;
}

export function escapeHtml(value: string): string {
  return value
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;');
}

export function renderTemplate(
  template: MailTemplateName,
  data: MailTemplateData,
): { subject: string; html: string } {
  if (template === 'session-reminder') {
    const row = data as SessionReminderData;
    const subject = `Còn 30 phút: ${row.className}`.slice(0, 60);
    const html = layout(
      subject,
      `<p>Buổi ${escapeHtml(row.className)} bắt đầu lúc ${escapeHtml(row.startsAtLabel)}.</p>
       ${button(row.roomUrl, 'Vào phòng học')}`,
    );
    return { subject, html };
  }
  if (template === 'assignment-new') {
    const row = data as AssignmentNewData;
    const subject = `Bài mới: ${row.title}`.slice(0, 60);
    const html = layout(
      subject,
      `<p>${escapeHtml(row.className)} — hạn ${escapeHtml(row.dueLabel)}.</p>
       ${button(row.assignmentUrl, 'Xem bài')}`,
    );
    return { subject, html };
  }
  const row = data as AssignmentGradedData;
  const subject = `Đã chấm: ${row.title}`.slice(0, 60);
  const html = layout(
    subject,
    `<p>Điểm: ${escapeHtml(row.scoreLabel)}</p>
     <p>${escapeHtml(row.commentPreview)}</p>
     ${button(row.submissionUrl, 'Xem chi tiết')}`,
  );
  return { subject, html };
}
```

Giải thích từng dòng:

- **`export type MailTemplateName = ...`**
  Chỉ ba chuỗi hợp lệ. Processor và producer dùng chung union này; gõ sai tên template thì TypeScript báo lúc build, không phải lúc học sinh không nhận thư.

- **Các `export type ...Data`**
  Mỗi mẫu một hình dữ liệu. `session-reminder` cần tên lớp, giờ đã format, và một URL phòng. Không nhét cả entity TypeORM vào job: job là JSON thuần, sống trong Redis, không có method.

- **`function layout`**
  Khung HTML tối thiểu, `lang="vi"` và `charset="utf-8"` để dấu tiếng Việt không vỡ trên client mail cũ.

- **`function button`**
  Một nút, một việc. Email nhắc có một CTA chính. Link phụ (nếu sau này có lịch) để dạng chữ, không làm nút thứ hai cạnh nút chính.

- **`escapeHtml`**
  Tên lớp và nhận xét là dữ liệu người dùng. Nhét thẳng vào HTML là XSS trong client mail (một nhận xét chứa `<img onerror>`). Escape bốn ký tự trước khi ghép.

- **`renderTemplate`**
  Trả `subject` đã cắt 60 ký tự (hộp thư cắt tiêu đề dài, và bài này chốt giới hạn đó) cùng `html`. Nhánh `assignment-graded` nằm sau hai `if` vì union còn đúng một kiểu.

- **`.slice(0, 60)`**
  Cắt theo code unit UTF-16. Tiêu đề tiếng Việt có dấu vẫn nằm dưới một dòng trên điện thoại. Cắt cụt giữa từ là chấp nhận được với giới hạn này.

**Kết quả mong đợi:** file biên dịch được. Chưa có email nào gửi.

**Ý nghĩa:** nội dung thư là hàm thuần, test được bằng cách gọi `renderTemplate` và đọc chuỗi, không cần Redis.

```bash
git add api/src/modules/mailer/mail-templates.ts
git commit -m "bai-15 buoc-3: template email tieng viet"
```

---

### Bước 4: `MailerService` chỉ xếp job

**Mục đích:** mọi chỗ trong API (giao bài, chấm bài, cron) gọi một hàm. Hàm đó ghi Redis rồi return. Không import `Resend` trong file này.

`api/src/modules/mailer/mailer.types.ts`:

```typescript
import type { MailTemplateData, MailTemplateName } from './mail-templates.js';

export type SendEmailJob = {
  to: string;
  template: MailTemplateName;
  data: MailTemplateData;
  userId: number;
};
```

Giải thích từng dòng:

- **`import type`**
  Chỉ dùng lúc biên dịch. File job không kéo logic render vào producer.

- **`SendEmailJob`**
  Payload nằm trong Redis. `to` là email đã đọc từ bảng `users` lúc xếp job. `userId` để processor kiểm tra opt-out lần nữa, không tin mỗi địa chỉ.

`api/src/modules/mailer/mailer.service.ts`:

```typescript
import { InjectQueue } from '@nestjs/bullmq';
import { Injectable } from '@nestjs/common';
import { Queue } from 'bullmq';
import { renderTemplate } from './mail-templates.js';
import type { SendEmailJob } from './mailer.types.js';

@Injectable()
export class MailerService {
  constructor(@InjectQueue('mail') private readonly mailQueue: Queue) {}

  async enqueue(job: SendEmailJob, opts: { delayMs: number; jobId: string }): Promise<void> {
    const existing = await this.mailQueue.getJob(opts.jobId);
    if (existing) return;

    const rendered = renderTemplate(job.template, job.data);
    try {
      await this.mailQueue.add(
        'send-email',
        { ...job, subject: rendered.subject },
        {
          jobId: opts.jobId,
          delay: Math.max(0, opts.delayMs),
          attempts: 3,
          backoff: { type: 'exponential', delay: 60_000 },
          removeOnComplete: 1000,
          removeOnFail: 5000,
        },
      );
    } catch (err) {
      const message = err instanceof Error ? err.message : '';
      if (message.toLowerCase().includes('job') && message.toLowerCase().includes('exist')) return;
      throw err;
    }
  }
}
```

Giải thích từng dòng:

- **`@InjectQueue('mail')`**
  Token của queue tên `mail`. Cùng một process có thể có nhiều queue; kiểu `Queue` không đủ để Nest chọn.

- **`private readonly mailQueue: Queue`**
  Producer. Method `add` ghi Redis. Chưa có worker thì job nằm chờ, không mất.

- **`getJob(opts.jobId)`**
  Nếu cron đã xếp `session-reminder-12-5` rồi, lần quét sau thấy job và thoát. Đây là chặn trùng trước khi `add`.

- **`if (existing) return;`**
  Im lặng là đúng: trùng khóa không phải lỗi nghiệp vụ. Người gọi (cron) tiếp tục người kế tiếp.

- **`renderTemplate` ngay lúc xếp**
  `subject` đóng băng trong payload. Đổi template sau đó không đổi thư đã hẹn. Chủ đích: thư đúng với dữ liệu lúc xếp (tên lớp, giờ). Giờ hiển thị phải được format ở nơi gọi (múi giờ người nhận), không format trong worker bằng múi giờ của server.

- **`this.mailQueue.add('send-email', ...)`**
  Tên job `send-email`. Processor bước 6 rẽ nhánh theo tên này. Job scheduler của cron sẽ dùng tên khác (`scan-upcoming`) trên cùng queue.

- **`delay: Math.max(0, opts.delayMs)`**
  Số mili-giây BullMQ chờ trước khi job thành "chờ lấy". Âm (cron chạy trễ) thì gửi ngay, không ném lỗi.

- **`attempts: 3` và `backoff`**
  Đúng bảng ở mục 1.3. `60_000` là 60 giây, dấu `_` chỉ để đọc.

- **`removeOnComplete` / `removeOnFail`**
  Giữ 1000 job thành công và 5000 job thất bại gần nhất để Bull Board còn gì để xem, rồi Redis xóa phần cũ. Không giới hạn thì danh sách phình mãi.

- **`catch`**
  Hai cron chồng nhau có thể cùng vượt qua `getJob` rồi cùng `add`. BullMQ ném lỗi job id đã tồn tại. Nuốt đúng lỗi đó; lỗi Redis thật thì `throw` để cron thất bại và được scheduler thử lại.

`api/src/modules/mailer/mailer.module.ts`:

```typescript
import { BullModule } from '@nestjs/bullmq';
import { Module } from '@nestjs/common';
import { MailerService } from './mailer.service.js';

@Module({
  imports: [BullModule.registerQueue({ name: 'mail' })],
  providers: [MailerService],
  exports: [MailerService, BullModule],
})
export class MailerModule {}
```

Giải thích từng dòng:

- **`registerQueue({ name: 'mail' })`**
  Đăng ký queue trong process hiện tại. Phải khớp `@InjectQueue('mail')` và `@Processor('mail')`.

- **`exports: [MailerService, BullModule]`**
  Module khác import `MailerModule` thì inject được service. Export `BullModule` để Bull Board (bước 10) thấy queue. Module này **không** khai báo `MailProcessor`.

Gắn `MailerModule` vào `imports` của `AppModule`.

**Kết quả mong đợi:** API khởi động, log có BullMQ kết nối. Chưa gọi `enqueue` thì Redis chưa có job `send-email`.

**Ý nghĩa:** API đã có khả năng xếp việc. Việc **làm** việc đó là process khác — phần tiếp.

```bash
git add api/src/modules/mailer api/src/app.module.ts
git commit -m "bai-15 buoc-4: mailer service chi xep job"
```

---

**Tiếp theo:** worker `ApplicationContext`, processor, cron, opt-out, Bull Board — [bai-15-email-nhac-lich01.md](./bai-15-email-nhac-lich01.md).
