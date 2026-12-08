# Bài 01 (tiếp) – Khởi tạo dự án

Phần trước (lý thuyết, bước 1 đến bước 4): [bai-01-khoi-tao-du-an.md](./bai-01-khoi-tao-du-an.md). Các chỗ ghi "xem 1.3", "mục 1.4" đều nằm ở file đó.

---

### Bước 5: Tạo backend NestJS, bật ESM

**Mục đích:** sinh `api/` là một package NestJS 11 riêng, không có repo Git lồng bên trong, rồi bật ESM và prefix `/api`.

Từ **gốc** `TutorSpaceD` (nếu bạn đang đứng trong `web/`, chạy `cd ..` trước):

```bash
npx @nestjs/cli@11 new api --package-manager npm --language ts --strict --skip-git
```

Giải thích từng tham số:

- **`npx @nestjs/cli@11`**
  CLI NestJS, khóa major 11 cho khớp stack của khóa học. Không ghi `@11` thì một ngày nào đó CLI 12 có thể scaffold khác cấu trúc, và bài sau không còn đối chiếu được.

- **`new`**
  Lệnh tạo project. Nó sinh `api/package.json`, `api/tsconfig.json`, `api/src/main.ts`, module và controller mẫu.

- **`api`**
  Tên folder backend. Đứng cạnh `web/`, không nằm trong `web/`. Hai package, hai `node_modules`.

- **`--package-manager npm`**
  Cài bằng npm, cùng `web/`. Lockfile là `package-lock.json` để CI dùng `npm ci`.

- **`--language ts`**
  Mã nguồn TypeScript. Nest còn hỗ trợ JavaScript thuần; khóa học không dùng đường đó vì decorator và DTO dựa trên kiểu.

- **`--strict`**
  Bật kiểm tra TypeScript chặt trong `tsconfig` của `api/`. Lỗi kiểu lộ lúc build, không đợi đến lúc request thật.

- **`--skip-git`**
  Không tạo `.git` trong `api/`. Repo Git là folder gốc TutorSpaceD. Một `.git` lồng bên trong khiến `git status` ở gốc bỏ qua cả `api/`, và commit các bước sau không thấy file backend.

#### 5.1. `"type": "module"`

Mở `api/package.json`. Nếu chưa có `"type": "module"`, thêm cạnh các khóa đầu file (cùng cấp với `"name"`, không nhét vào trong `"scripts"`):

```json
"type": "module"
```

Giải thích:

- **`"type"`**
  Khóa bảo Node cách đọc file `.js` của package này. Không có khóa này thì Node coi `.js` là CommonJS, trong khi `tsc` với `nodenext` lại phát `import`. Hai bên lệch thì `node dist/main.js` đổ ngay dòng đầu.

- **`"module"`**
  Giá trị ESM. Mọi file `.js` trong package, kể cả `dist/`, dùng `import` / `export`. `require()` trong code của bạn sẽ là lỗi cú pháp.

Sửa script production cho khớp file build ra:

```json
"start:prod": "node dist/main.js"
```

- **`start:prod`**
  Tên script chạy bản đã biên dịch, không phải bản watch. Dev vẫn dùng `start:dev`. Tách hai script để máy bạn sửa code thì tự reload, còn CI và server thật chạy đúng file `dist/`.

- **`node dist/main.js`**
  Node không chạy `.ts`. `nest build` ghi `dist/main.js`. Ghi rõ đuôi `.js` vì ESM không đoán đuôi. Script `start:dev` giữ nguyên dạng CLI sinh ra (`nest start --watch`).

#### 5.2. Đuôi `.js` trên import nội bộ

Mở `api/tsconfig.json` và xác nhận trong `compilerOptions` đã có:

```json
"module": "nodenext",
"moduleResolution": "nodenext"
```

Nếu CLI đã ghi sẵn thì đừng đổi sang `"commonjs"`. Đổi là phá quy ước ESM của cả khóa học.

Sửa ba file scaffold. Chỉ đổi đường dẫn import nội bộ; đừng thêm `.js` vào `@nestjs/...`.

`api/src/main.ts` — cả file, tự gõ:

```typescript
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import { AppModule } from './app.module.js';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.setGlobalPrefix('api');
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );
  app.enableCors({
    origin: process.env.WEB_ORIGIN ?? 'http://localhost:3000',
    credentials: true,
  });
  await app.listen(process.env.PORT ?? 3001);
}
await bootstrap();
```

Giải thích từng dòng:

- **`import { NestFactory } from '@nestjs/core';`**
  `NestFactory` là hàm tạo ứng dụng. Đây là import package, không có đuôi file. `@nestjs/core` chính là "bộ máy": DI, vòng đời, chỗ gắn pipe và prefix.

- **`import { ValidationPipe } from '@nestjs/common';`**
  Pipe kiểm tra body và query theo class DTO (decorator `class-validator`). Bài 01 chưa có DTO nào, nhưng pipe gắn sẵn để bài 03 không phải nhớ bật lại. Thiếu pipe, field lạ trong JSON đi thẳng vào service.

- **`import { AppModule } from './app.module.js';`**
  Module gốc. Đuôi `.js` là tên file sau build (xem 1.3). File bạn đang sửa tên là `app.module.ts`. Viết `.ts` hoặc bỏ đuôi đều sai với `nodenext`.

- **`async function bootstrap() {`**
  Hàm khởi động. `async` vì bên trong có `await`. Tên `bootstrap` là quy ước Nest, không phải từ khóa. Bạn có thể đặt tên khác, nhưng mọi tài liệu Nest dùng tên này, giữ lại cho dễ đối chiếu.

- **`const app = await NestFactory.create(AppModule);`**
  Tạo ứng dụng HTTP. Khác microservice TCP: ở đây không có transporter. Nest dùng nền HTTP mặc định (Express) vì project vừa cài `@nestjs/platform-express`. `AppModule` là gốc cây module.

- **`app.setGlobalPrefix('api');`**
  Mọi route nhận thêm tiền tố `/api`. Controller `@Get()` ở gốc trở thành `GET /api`. Controller `@Controller('health')` trở thành `GET /api/health`. Prefix này trùng path mà Next rewrite, nên URL công khai và URL Nest là một (xem 1.4).

- **`app.useGlobalPipes(`**
  Gắn pipe cho mọi controller, kể cả controller tạo ở bài sau. Gắn trên từng method thì sớm muộn một route quên, và route đó nhận JSON không kiểm tra.

- **`new ValidationPipe({`**
  Tạo pipe với ba lựa chọn. Object này là cấu hình, không phải DTO. DTO xuất hiện khi bạn viết class có decorator, từ bài 03.

- **`whitelist: true,`**
  Thuộc tính không có decorator trong DTO bị cắt khỏi object trước khi vào handler. Client gửi thêm `"role": "admin"` mà DTO không khai báo thì field đó không tới service. Một mình `whitelist` chỉ cắt, không báo lỗi.

- **`forbidNonWhitelisted: true,`**
  Field lạ làm cả request bị từ chối (400), thay vì cắt im lặng. Bạn thấy lỗi ngay khi form gửi nhầm tên field. Hai cờ này đi cùng nhau trong dự án: vừa không nhận field lạ, vừa không nuốt lỗi.

- **`transform: true,`**
  Bật ép kiểu theo kiểu khai báo của DTO (`@Type(() => Number)` và các kiểu class-transformer). Không bật thì mọi thứ từ JSON là kiểu JSON thuần, query string mãi là `string`. Dấu phẩy đóng object options.

- **`app.enableCors({`**
  Cho một origin được gọi API kèm cookie. Rewrite cùng origin là đường chính. CORS vẫn cần khi bạn mở thẳng `localhost:3001` lúc debug, và khi Google OAuth (bài 03) nhảy giữa các URL.

- **`origin: process.env.WEB_ORIGIN ?? 'http://localhost:3000',`**
  Chỉ origin của web được phép. `??` dùng giá trị bên phải khi biến môi trường chưa set. Không để `origin: true` (phản chiếu mọi origin) vì cookie `credentials` cộng với origin tùy ý là cửa mở.

- **`credentials: true,`**
  Trình duyệt được gửi và nhận cookie trên request cross-origin. Bài 03 đặt cookie `access_token`. Thiếu dòng này thì login từ một origin khác origin API sẽ mất cookie. Đóng ngoặc của `enableCors`.

- **`await app.listen(process.env.PORT ?? 3001);`**
  Lắng nghe cổng. Mặc định 3001 để nhường 3000 cho Next. Biến `PORT` để máy deploy đổi cổng mà không sửa code. `listen` trả về Promise; `await` để log "đã chạy" chỉ xảy ra khi cổng thật sự mở.

- **`await bootstrap();`**
  Top-level await, hợp lệ vì package là ESM (xem 1.3). Không bọc trong IIFE. Nếu bỏ `await`, process có thể bị coi là xong việc trước khi `listen` hoàn tất, tùy cách Node xử lý Promise mồ côi.

`api/src/app.module.ts` — sửa dòng import nội bộ:

```typescript
import { Module } from '@nestjs/common';
import { AppController } from './app.controller.js';
import { AppService } from './app.service.js';

@Module({
  imports: [],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

Giải thích những dòng khác scaffold thuần ở chỗ đuôi file:

- **`import { AppController } from './app.controller.js';`**
  Controller mẫu. Quên đuôi `.js` thì `nest start --watch` báo không tìm thấy module ngay khi lưu, trước cả khi bạn viết tính năng. Sửa một lần ở scaffold để mọi file bạn tạo sau này bắt chước đúng.

- **`import { AppService } from './app.service.js';`**
  Service mẫu, được nhét vào `providers` để Nest inject vào controller. Đuôi `.js` cùng lý do. Import này còn lặp lại trong `app.controller.ts`.

- **`controllers: [AppController]`**
  Nest chỉ đăng ký route của controller có tên trong mảng này. Quên khai báo thì decorator `@Get()` bên trong không có tác dụng, và không có log "Mapped route".

- **`providers: [AppService]`**
  Đăng ký service vào DI của module. Controller khai báo `constructor(private readonly appService: AppService)` thì Nest tìm đúng class này nhờ metadata decorator.

`api/src/app.controller.ts` — sửa import:

```typescript
import { Controller, Get } from '@nestjs/common';
import { AppService } from './app.service.js';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get()
  getHello(): string {
    return this.appService.getHello();
  }
}
```

- **`import { AppService } from './app.service.js';`**
  Cùng file service, đuôi `.js`. Controller không tự `new AppService()`. Nó khai báo cần class đó và Nest đưa instance vào.

- **`@Controller()`**
  Không có path riêng. Cộng với prefix toàn cục, `GET /` của controller này là `GET /api`.

- **`@Get()`**
  Method xử lý HTTP GET đúng path của controller. Trả chuỗi hello của scaffold. Bài 02 thêm `GET /api/health` bằng controller khác; route này giữ lại để bạn biết process API còn sống khi chưa có database.

#### 5.3. Biến môi trường của API

Tạo `api/.env` và `api/.env.example` với cùng nội dung:

```bash
PORT=3001
WEB_ORIGIN=http://localhost:3000
```

- **`PORT=3001`**
  `main.ts` đọc `process.env.PORT`. File `.env` chưa được Nest nạp tự động ở bài này (bài 02 mới cài `@nestjs/config`). Khi bạn chạy trên máy, export biến hoặc tạm thời dựa vào `?? 3001`. `.env.example` vẫn ghi sẵn để bài 02 có chỗ thêm `DATABASE_URL` mà không nghĩ ra tên mới. Đừng commit `api/.env`. `.gitignore` gốc đã có `api/.env` và `**/.env`. Commit **chỉ** `api/.env.example`.

- **`WEB_ORIGIN=http://localhost:3000`**
  Origin được CORS cho phép. Khớp địa chỉ Next ở bước 2. Production đổi giá trị này, không sửa code.

Cài nhanh để `start:dev` đọc được `.env` ngay từ bài này, khỏi phải export tay. Trong `api/`:

```bash
cd api
npm i @nestjs/config
```

Rồi trong `app.module.ts`, import config **trước** mọi thứ khác. Thay cả file:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { AppController } from './app.controller.js';
import { AppService } from './app.service.js';

@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true })],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

- **`ConfigModule.forRoot({ isGlobal: true })`**
  Đọc `api/.env` vào `process.env` lúc khởi động, và cho mọi module sau này inject `ConfigService` mà không cần import lại. `isGlobal: true` tránh cảnh mỗi module bài sau đều phải nhớ `imports: [ConfigModule]`. Gọi `forRoot` ở `AppModule` vì đây là module gốc, chạy trước các module con.

Chạy:

```bash
npm run start:dev
```

**Kết quả mong đợi:** log có dòng `Nest application successfully started` và không có `Mapped {/, GET}` trần. Có dạng `Mapped {/api, GET}` (prefix đã dính vào). Terminal khác:

```bash
curl -i http://localhost:3001/api
```

Thân response là chuỗi hello của Nest (thường `Hello World!`), mã 200.

**Ý nghĩa:** `api/` là process thứ hai, cổng 3001, path bắt đầu bằng `/api`. Import nội bộ đã theo luật ESM. Bài 02 chỉ việc thêm module database, không sửa lại hệ module.

Để `start:dev` chạy. Terminal khác, từ gốc repo:

```bash
git add api
git commit -m "bai-01 buoc-5: tao api nestjs esm prefix api"
```

Không commit `api/.env` và `api/node_modules`. `git status` không được hiện hai đường đó.

---

### Bước 6: Web chuyển `/api` sang Nest

**Mục đích:** trình duyệt gọi `localhost:3000/api/...` và tới đúng Nest, cùng path.

Tạo hoặc sửa `web/next.config.ts` thành:

```typescript
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  async rewrites() {
    const api = process.env.API_INTERNAL_URL ?? 'http://localhost:3001';
    return [{ source: '/api/:path*', destination: `${api}/api/:path*` }];
  },
};

export default nextConfig;
```

Nếu scaffold đã có `next.config.ts` với vài khóa khác, giữ các khóa đó và thêm `rewrites` vào cùng object. Đừng tạo file config thứ hai.

Giải thích từng dòng:

- **`import type { NextConfig } from 'next';`**
  `import type` chỉ lấy kiểu, xóa hết khi biên dịch. File config không kéo code runtime của Next vào chỉ để có kiểu. `NextConfig` giúp bạn gõ sai tên `rewrites` thì TypeScript báo, thay vì Next im lặng bỏ qua khóa lạ.

- **`const nextConfig: NextConfig = {`**
  Object cấu hình. Next đọc default export của file này lúc khởi động. Sửa file xong phải **tắt và bật lại** `npm run dev`, vì rewrite không phải thứ hot-reload đáng tin trên mọi bản.

- **`async rewrites() {`**
  Hàm trả về danh sách luật chuyển tiếp. `async` vì chữ ký của Next cho phép bạn đọc env hoặc chờ cấu hình. Ta không `await` gì, nhưng giữ `async` đúng kiểu `NextConfig`. Rewrite chạy trên server Next, không phải trong trình duyệt.

- **`const api = process.env.API_INTERNAL_URL ?? 'http://localhost:3001';`**
  Địa chỉ process Nest. `??` chỉ thay khi biến là `null` hoặc `undefined`, không thay khi chuỗi rỗng. Biến không có tiền tố `NEXT_PUBLIC_` nên chỉ process Node của Next thấy. Trình duyệt không nhận được URL nội bộ này trong bundle.

- **`return [{ source: '/api/:path*', destination: `${api}/api/:path*` }];`**
  `source` là path trên cổng 3000. `:path*` lấy mọi đoạn phía sau `/api/`, kể cả nhiều cấp (`auth/login`). `destination` ghép host Nest và **giữ** tiền tố `/api`, vì Nest cũng prefix `api`. Một dấu sao ở `source` khớp một đoạn; `*` ở `:path*` khớp phần còn lại. Quên `/api` ở destination thì Nest nhận `GET /health` trong khi route thật là `GET /api/health`, và bạn được 404 khó hiểu.

- **`export default nextConfig;`**
  Next chỉ nhìn default export. `export { nextConfig }` không đủ. Đây là quy ước của `next.config`, khác với component React bạn hay named-export.

Tạo `web/.env` và `web/.env.example`:

```bash
API_INTERNAL_URL=http://localhost:3001
NEXT_PUBLIC_WS_URL=http://localhost:3001
```

- **`API_INTERNAL_URL`**
  Đúng tên biến trong `rewrites`. Server Component các bài sau cũng `fetch` URL này và tự gắn header cookie. Không đặt `DATABASE_URL` trong `web/.env`. Web không có lý do biết mật khẩu Postgres.

- **`NEXT_PUBLIC_WS_URL`**
  URL WebSocket. Tiền tố `NEXT_PUBLIC_` là hợp đồng của Next: biến được nhúng vào JS gửi xuống trình duyệt. Socket.io không đi qua rewrite HTTP, nên trình duyệt phải biết cổng 3001. Bài 01 chưa nối socket; ghi biến bây giờ để khỏi phát minh tên khác ở bài 14.

API vẫn đang chạy ở cổng 3001. Trong `web/`, tắt dev server nếu còn, rồi:

```bash
cd web
npm run dev
```

**Kết quả mong đợi:**

```bash
curl -i http://localhost:3000/api
```

Cùng thân hello, cùng 200, như `curl http://localhost:3001/api`. Trang `http://localhost:3000` vẫn là nền đen.

Nếu 3001 được mà 3000 trả 404, rewrite chưa ăn: kiểm tra lại destination có `/api`, rồi khởi động lại `npm run dev`. Nếu cả hai đều lỗi, Nest chưa chạy.

**Ý nghĩa:** người dùng và trình duyệt chỉ thấy một origin. Nest vẫn là process xử lý `/api`. Bài 03 đặt cookie trên response của Nest; vì response đi qua rewrite, cookie thuộc `localhost:3000`.

```bash
cd ..
git add web/next.config.ts web/.env.example
git commit -m "bai-01 buoc-6: rewrite /api sang nest"
```

Không commit `web/.env`.

---

### Bước 7: Chốt cây thư mục

**Mục đích:** tạo các folder trống mà bài sau sẽ đổ file vào, để khỏi tranh cãi "file này nằm đâu" khi đang viết tính năng.

Từ gốc repo:

```bash
mkdir -p web/src/components/layout web/src/components/calendar web/src/components/room web/src/lib
mkdir -p api/src/common api/src/database api/src/modules
```

Cây sau bước này:

```
TutorSpaceD/
├── docs/
├── web/src/
│   ├── app/                     trang Next
│   ├── components/ui/           shadcn (bước 4)
│   ├── components/layout/
│   ├── components/calendar/     bài 10
│   ├── components/room/         bài 16 trở đi
│   └── lib/                     hàm gọi API phía trình duyệt
└── api/src/
    ├── main.ts
    ├── app.module.ts
    ├── common/                  filter, guard — bài 04
    ├── database/                entity, migration — bài 02
    └── modules/                 auth, classes, ...
```

Giải thích những chỗ dễ đặt nhầm:

- **`web/src/lib/`**
  Hook và hàm `fetch` của trình duyệt. Không đặt repository, không đặt entity, không import `typeorm` từ đây. SQL không có đường vào bundle UI.

- **`api/src/modules/`**
  Mỗi nghiệp vụ một folder Nest (`auth`, `classes`, `health`). Controller nhận HTTP, service giữ luật, repository (từ bài 05) giữ QueryBuilder. Bài 01 chưa tạo module nghiệp vụ; folder đứng sẵn.

- **`api/src/database/`**
  Entity và migration dùng chung, không nhét entity vào từng module rồi để bảng lệch tên. Bài 02 viết file đầu tiên trong này.

- **`api/src/common/`**
  Guard, filter, decorator dùng cho mọi module. Bài 04. Để trong một module nghiệp vụ thì module khác phải import chéo một thứ không phải nghiệp vụ của module đó.

**Kết quả mong đợi:** `ls api/src` thấy `common`, `database`, `modules` cạnh `main.ts`. `web/` không có folder `db/`.

**Ý nghĩa:** cây folder là quyết định kiến trúc, làm một lần. Bài sau chỉ thêm file vào đúng nhánh.

Git không lưu folder trống. Tạo file giữ chỗ để commit có hiệu lực:

```bash
printf '' > web/src/lib/.gitkeep
printf '' > api/src/common/.gitkeep
printf '' > api/src/database/.gitkeep
printf '' > api/src/modules/.gitkeep
git add web/src/lib api/src/common api/src/database api/src/modules
git commit -m "bai-01 buoc-7: chot cay thu muc web va api"
```

Folder `components/layout`, `calendar`, `room` có thể thêm `.gitkeep` cùng cách nếu bạn muốn chúng có mặt trong Git trước bài 10. Không bắt buộc cho tiêu chí bài 01.

---

### Bước 8: Workflow CI

**Mục đích:** mỗi lần đẩy code, GitHub build cả `web/` và `api/`. Máy bạn chưa cần có remote để viết file; workflow nằm trong repo.

Tạo `.github/workflows/ci.yml` ở gốc TutorSpaceD:

```yaml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: cd web && npm ci && npm run lint && npm run build
      - run: cd api && npm ci && npm run lint && npm run build
```

Giải thích từng dòng:

- **`name: CI`**
  Tên hiện trên tab Actions. Đặt ngắn để nhìn lịch sử biết job nào. Tên này không ảnh hưởng lệnh chạy.

- **`on: [push, pull_request]`**
  Chạy khi đẩy nhánh và khi mở hoặc cập nhật pull request. Hai sự kiện, vì đẩy thẳng lên nhánh chính và review PR đều cần biết build còn sống. Không gắn lịch cron: khóa học chưa có việc chạy đêm.

- **`jobs:`** và **`build:`**
  Một job tên `build`. Có thể tách job `web` và job `api` để chạy song song; bài này để tuần tự cho dễ đọc log từ trên xuống dưới. Job thứ hai chỉ có ý nghĩa khi bạn muốn một cái xanh, một cái đỏ độc lập.

- **`runs-on: ubuntu-latest`**
  Máy ảo Ubuntu do GitHub cấp, không phải máy bạn. Lỗi "máy tôi chạy được" mà CI đỏ thường là do quên commit lockfile, hoặc do đường dẫn chỉ đúng trên Windows. `npm ci` trên Ubuntu sẽ phơi những lỗi đó.

- **`- uses: actions/checkout@v4`**
  Lấy đúng commit đang chạy về máy CI. Không có bước này thì các lệnh sau không thấy `web/` và `api/`. `@v4` là major của action, khóa để GitHub không tự nhảy bản hành vi khác.

- **`- uses: actions/setup-node@v4`**
  Cài Node trên máy ảo. Ảnh Ubuntu không bảo đảm sẵn đúng bản Node mà khóa học dùng.

- **`node-version: 20`**
  Khớp bước 1. Viết `20` là major: GitHub lấy bản 20 mới nhất. Đừng để mặc định của action, vì mặc định đổi theo thời gian và một ngày CI có thể dùng Node 18.

- **`cd web && npm ci && npm run lint && npm run build`**
  `npm ci` cài **đúng** `package-lock.json`, không sửa lockfile. `npm install` trên CI có thể cập nhật bản gói và làm build khác máy bạn. `&&` dừng cả bước nếu lint hoặc build lỗi, job đỏ. Làm web trước api chỉ là thứ tự đọc log.

- **`cd api && npm ci && npm run lint && npm run build`**
  Cùng chuỗi cho backend. `nest build` sẽ thất bại nếu một import nội bộ thiếu đuôi `.js`. Đó là lưới cuối cùng, sau mắt bạn lúc gõ.

**Kết quả mong đợi:** trên máy, trong từng folder, `npm run lint` và `npm run build` đều thoát mã 0. Trên GitHub, sau khi bạn đẩy repo, job CI xanh. Chưa có remote thì coi như file đã đúng nếu hai lệnh build trên máy đều qua.

**Ý nghĩa:** hai app, hai lần build trong một workflow. Xanh nghĩa là cả giao diện lẫn API còn biên dịch được. Không nói gì về database, vì bài 01 chưa có Postgres.

```bash
git add .github/workflows/ci.yml
git commit -m "bai-01 buoc-8: ci lint va build web va api"
```

---

### Bước 9: Đối chiếu tiêu chí

**Mục đích:** chạy lại đúng các cửa mà các bài sau sẽ giả định là đã có.

1. `cd api && npm run start:dev` — log sẵn sàng, `curl http://localhost:3001/api` trả hello.
2. `cd web && npm run dev` — `http://localhost:3000` nền đen, có nút shadcn.
3. `curl http://localhost:3000/api` trả cùng hello.
4. `api/package.json` có `"type": "module"`. Mọi `from './...` trong `api/src` có đuôi `.js`.
5. `web/.env` không có `DATABASE_URL`. `api/.env` không bị Git theo dõi: `git check-ignore -v api/.env web/.env` in ra dòng khớp trong `.gitignore`.

**Kết quả mong đợi:** năm mục trên đều đúng. Không có `.git` bên trong `api/` hay `web/`.

**Ý nghĩa:** bạn đã có hai process và một đường `/api` xuyên suốt. Dừng ở đây trước khi nối Postgres. Bài 02 giả định cổng, prefix, ESM, và `ConfigModule` như file này.

Không có commit riêng nếu bạn không sửa file. Nếu sửa một import sót đuôi `.js`:

```bash
git add api/src
git commit -m "bai-01 buoc-9: sua import esm con thieu duoi js"
```

---

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-01.md`](./tra-loi/bai-01.md), rồi commit:

```bash
git add docs/tra-loi/bai-01.md
git commit -m "bai-01 buoc-10: tra loi cau hoi kiem tra"
git tag bai-01
```

1. `page.tsx` làm gì, controller Nest làm gì? Vì sao không gộp hai thứ vào một Route Handler của Next?
2. Request từ trình duyệt tới `http://localhost:3000/api` đi qua những process nào? Path mà Nest nhận được là gì? Vì sao destination của rewrite vẫn có tiền tố `/api`?
3. Vì sao trong `app.module.ts` phải viết `from './app.controller.js'` khi file trên đĩa tên là `app.controller.ts`? Bỏ đuôi `.js` thì lỗi xảy ra lúc nào, và lỗi đó nói gì?
4. `"type": "module"` đổi cách Node đọc file nào? Top-level `await bootstrap()` liên quan thế nào đến khóa đó?
5. `whitelist` và `forbidNonWhitelisted` khác nhau ra sao? Vì sao dự án bật cả hai từ bài này, khi chưa có DTO đăng ký?
6. `API_INTERNAL_URL` và `NEXT_PUBLIC_WS_URL` khác nhau ở chỗ ai được đọc biến? Vì sao `web/.env` không được có chuỗi kết nối database?
7. CI gọi `npm ci` chứ không gọi `npm install`. Khác nhau thế nào, và vì sao workflow phải build cả `web/` lẫn `api/`?

## Checklist

- [ ] `web` dev ở cổng 3000, nền đen, nút shadcn
- [ ] `api` dev ở cổng 3001, `GET /api` trả hello
- [ ] `GET localhost:3000/api` tới được Nest
- [ ] `"type": "module"` và import nội bộ có đuôi `.js`
- [ ] `.env` của hai app không nằm trong Git
- [ ] Workflow CI có lint và build cả hai
- [ ] Câu hỏi đã ghi trong `docs/tra-loi/bai-01.md`

Xong thì nhắn **"xong bài 01"**. Bài 02: PostgreSQL trong Docker, TypeORM, `synchronize: false`, migration bảng `users`.
