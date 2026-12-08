# Bài 28 (tiếp) – Phát hành, theo dõi, và hai tuần dùng thật

Phần trước (DNS, biến, Compose, Caddy): [bai-28-deploy-production.md](./bai-28-deploy-production.md).

---

### Bước 4: Image, migration, lần lên máy đầu tiên

**Mục đích:** API và worker cùng một image. Schema đổi xong rồi process mới mới nhận khách.

`api/Dockerfile`:

```dockerfile
FROM node:22-bookworm-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-bookworm-slim
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
EXPOSE 3001
CMD ["node", "dist/main.js"]
```

Giải thích từng dòng:

- `FROM node:22-bookworm-slim AS build` — stage build có TypeScript và devDependency. `AS build` để stage sau chép kết quả, không mang `tsc` vào image chạy.
- `WORKDIR /app` — mọi lệnh sau nằm trong `/app`.
- `COPY package.json package-lock.json` — copy lock trước source để lớp `npm ci` được cache khi chỉ sửa code.
- `npm ci` — cài đúng lockfile. `npm install` trên máy build có thể nâng version.
- `COPY . .` rồi `npm run build` — ra thư mục `dist`. `tsconfig` phải xuất `dist` đúng như các bài trước (`node dist/main.js`).
- Stage hai `node:22-bookworm-slim` — image chạy, không có compiler.
- `NODE_ENV=production` — Nest và các thư viện tắt đường dev.
- `npm ci --omit=dev` — không cài `typescript` vào image cuối. Image nhỏ hơn, ít thứ để khai thác hơn.
- `COPY --from=build /app/dist ./dist` — chỉ bytecode đã dịch. Không copy `.env`.
- `EXPOSE 3001` — ghi chú. Compose mới là nơi quyết định có publish cổng hay không. Dockerfile `EXPOSE` không mở firewall.
- `CMD ["node", "dist/main.js"]` — mặc định là API. Service `worker` trong Compose ghi đè bằng `command: node dist/worker.js`. Cùng image.

`api/src/database/run-migrations.ts`:

```typescript
import { AppDataSource } from './data-source.js';

const ds = await AppDataSource.initialize();
await ds.runMigrations();
await ds.destroy();
console.log('migration xong');
```

Giải thích từng dòng:

- Import DataSource bài 02, bản đã build thành `dist/database/data-source.js`. Đuôi import vẫn `.js`.
- `initialize()` — mở Postgres theo `DATABASE_URL` của môi trường container, tức Neon khi chạy trên VPS.
- `runMigrations()` — áp mọi file chưa có trong bảng `migrations`. File đã chạy không chạy lại.
- `destroy()` — đóng pool rồi process thoát mã 0. Compose `run --rm` xóa container này. Nó không đứng nghe cổng.
- `console.log` — trong `docker compose run` bạn thấy một dòng rồi prompt trở lại.

Trên VPS, lần đầu:

```bash
export TAG=v1.0.0
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml run --rm api node dist/database/run-migrations.js
docker compose -f docker-compose.production.yml up -d
docker compose -f docker-compose.production.yml run --rm api node dist/database/seed-admin.js
```

Giải thích từng tham số:

- `export TAG=v1.0.0` — Compose thay `${TAG}` trong tên image. Thiếu biến thì image thành `...:` rỗng và pull lỗi.
- `pull` — tải image đã push. Máy VPS không cần source để chạy, nhưng cần `Caddyfile`, yaml LiveKit, và `.env.production`.
- `run --rm api` — tạo container từ service `api` (đúng image và đúng env_file), chạy lệnh phía sau thay vì `CMD`, xóa container khi xong.
- `node dist/database/run-migrations.js` — lệnh thay `CMD`. Chạy xong, API cũ (nếu có) vẫn là bản đang `up`. Bạn mới `up -d` sau đó.
- `up -d` — bật hoặc thay api, worker, livekit, egress, redis, sync, caddy. Cùng tag nên api và worker khớp nhau.
- `seed-admin.js` — script bài 27, đã build vào `dist`. `ADMIN_EMAIL` và `ADMIN_PASSWORD` có trong `.env.production`. Lần hai không tạo thêm user.

**Kết quả mong đợi:** `https://api.tutorspace.app/api/health` trả `{ "data": { "ok": true } }` (đúng hình dạng interceptor bài 04). `https://app.tutorspace.app` mở trang đăng nhập, đăng nhập được bằng admin vừa seed. Ổ cắm LiveKit: hai máy vào một phòng thử. Log `docker compose logs egress` không báo connection refused.

**Ý nghĩa:** migration là một process ngắn, chết trước khi process phục vụ khách đổi sang code mới. Seed admin không có route HTTP.

```bash
git add api/Dockerfile api/src/database/run-migrations.ts
git commit -m "bai-28 buoc-4: image api va lenh migration"
```

---

### Bước 5: Phát hành bằng tag

**Mục đích:** `main` là chỗ tích hợp. Tag `v*` là bản đang chạy. Rollback là chạy lại tag cũ, sau khi bạn đã biết migration của tag mới có đảo được không.

`.github/workflows/deploy.yml`:

```yaml
name: deploy
on:
  push:
    tags:
      - "v*"
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
        working-directory: web
      - run: npm run build
        working-directory: web
      - run: npm ci
        working-directory: api
      - run: npm run build
        working-directory: api
      - name: image api
        run: |
          echo "${{ secrets.GHCR_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker build -t ghcr.io/TEN_BAN/tutorspace-api:${{ github.ref_name }} api
          docker push ghcr.io/TEN_BAN/tutorspace-api:${{ github.ref_name }}
      - name: vercel web
        run: npx vercel deploy --prod --yes
        working-directory: web
        env:
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
          VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
          VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
      - name: vps
        run: |
          ssh deploy@IP_VPS "cd /opt/tutorspace && TAG=${{ github.ref_name }} docker compose -f docker-compose.production.yml pull && TAG=${{ github.ref_name }} docker compose -f docker-compose.production.yml run --rm api node dist/database/run-migrations.js && TAG=${{ github.ref_name }} docker compose -f docker-compose.production.yml up -d"
```

Giải thích từng dòng:

- `on.push.tags: "v*"` — chỉ tag dạng `v1.0.0`, `v1.0.1`. Push lên `main` không deploy production. Push `main` vẫn nên chạy workflow CI đã có từ bài 01 (lint, build) trong file khác.
- `npm ci` và `npm run build` ở cả `web` và `api` — tag không build được thì dừng, không push image, không SSH.
- `docker build ... api` — context là thư mục `api`, nơi có Dockerfile bước 4.
- Tag image là `github.ref_name`, tức `v1.0.0`. Trùng `TAG` trên VPS.
- `vercel deploy --prod` — chỉ thư mục `web`. Token là secret của GitHub Actions, không phải biến trong code Next. Project Vercel đã trỏ root directory `web` thì lệnh này không đụng `api`.
- `ssh deploy@IP_VPS` — user deploy, khóa SSH nằm trong secret `SSH_KEY` (bước `webfactory/ssh-agent` hoặc `appleboy/ssh-action` nếu bạn không muốn nhét key vào lệnh). Tài khoản này không phải root. Nó thuộc group `docker`.
- Ba lệnh trên VPS nối bằng `&&` — migration lỗi thì không `up -d`. Đó là thứ tự mục 1.4.
- Không có bước nào copy `.env.production` từ GitHub lên VPS. File đó đã nằm trên máy.

Rollback khi bản mới lỗi mà migration **tương thích ngược** (chỉ thêm cột nullable, không đổi nghĩa cột cũ): trên VPS `TAG=v1.0.0 docker compose ... up -d` với tag trước. Khi migration đã xóa cột, chạy lại image cũ sẽ 500. Bài học: migration của các bài trước thêm cột và thêm giá trị enum, hạn chế `DROP COLUMN` trong cùng bản với code đã bỏ đọc cột đó. Muốn xóa cột thì một bản sau, khi không còn process nào đọc cột.

**Kết quả mong đợi:** `git tag v1.0.0 && git push origin v1.0.0` làm workflow xanh. Vercel hiện deployment production của `web`. `docker compose ps` trên VPS thấy api và worker cùng lúc vừa tạo. Sửa một chữ trên trang, tag `v1.0.1`, thấy chữ mới trên `app` và API vẫn khỏe.

**Ý nghĩa:** tag là tên của một bộ đôi (web trên Vercel, image trên VPS) đã build cùng commit. `main` có thể đi trước tag một vài commit chưa phát hành.

```bash
git add .github/workflows/deploy.yml
git commit -m "bai-28 buoc-5: phat hanh bang tag v"
```

---

### Bước 6: Sentry, uptime, thử khôi phục

**Mục đích:** biết hỏng trước khi gia sư nhắn tin, và biết bản sao lưu mở ra được.

Trên API, khởi tạo Sentry trước `NestFactory.create`, DSN từ `SENTRY_DSN` của VPS. Trên web, SDK Next theo hướng dẫn Sentry cho App Router, DSN là biến Vercel. Hai project Sentry (một web, một api) hoặc một project với `environment` khác nhau. Lỗi UI và lỗi SQL không trộn một danh sách thì dễ lọc hơn; một project cũng chấp nhận được nếu bạn gắn tag `runtime: web` và `runtime: api`.

Route tạm, chỉ để thử, xóa trước khi mời gia sư:

```typescript
@Get('debug-sentry')
@Roles('admin')
debugSentry() {
  throw new Error('thu sentry production');
}
```

Giải thích từng dòng:

- `@Roles('admin')` — không để route ném lỗi mở cho cả internet. Bot sẽ tạo nhiều sự kiện rác và có thể đụng chỗ khác nếu bạn lỡ để route làm thêm việc.
- `throw new Error` — filter bài 04 biến thành 500 cho client, message chung "Lỗi hệ thống". Sentry vẫn nhận stack nội bộ nếu SDK bắt `onApplicationError` hoặc bạn gọi `Sentry.captureException` trong filter trước khi trả message chung. Gắn `captureException` trong nhánh 500 của filter, không gắn ở nhánh 400.
- Xóa route sau khi dashboard Sentry đã có sự kiện. Commit riêng `bai-28 buoc-6b: go route debug-sentry`.

UptimeRobot (hoặc tương đương), khoảng 5 phút, báo email:

- `https://api.tutorspace.app/api/health`
- `https://live.tutorspace.app` (một request HTTPS tới signaling; mã 200 hoặc 404 cố định đều được, miễn là hết TLS và có phản hồi — chọn URL LiveKit thật sự trả 200 nếu có)
- `https://sync.tutorspace.app`

Không ping `app` một mình rồi tưởng API còn sống. Vercel có thể sống trong khi VPS chết.

Bản sao lưu:

- Neon: bật PITR trong dashboard. Một lần, tạo nhánh restore hoặc làm theo hướng dẫn Neon để mở dữ liệu ở một thời điểm hôm qua. Đọc được một dòng `users` là đạt. Xóa nhánh thử.
- Postgres trên VPS: cron `pg_dump` không mở cổng. Ví dụ mỗi đêm `pg_dump "$DATABASE_URL" | gzip` rồi upload R2 bằng CLI, xóa bản cũ hơn 7 ngày. Một lần, tải file về máy dev và `pg_restore` vào Postgres local, đếm `users`.

**Kết quả mong đợi:** sự kiện "thu sentry production" trong Sentry, có stack, không có mật khẩu trong payload. Tắt container `api` vài phút, email uptime tới. Bật lại, email hồi. Restore thử đọc được dữ liệu.

**Ý nghĩa:** backup chưa restore một lần thì chưa phải backup. Sentry chưa nhận một lỗi cố ý thì bạn chưa biết DSN production có đúng không.

```bash
git add api/src web/src
git commit -m "bai-28 buoc-6: sentry va duong health de theo doi"
```

---

### Bước 7: Hai tuần với gia sư thật

**Mục đích:** kết thúc dự án bằng người dùng, không bằng một checklist tự chấm.

Mời một hoặc hai gia sư. Họ tự tạo lớp, tự mời học sinh, dạy ít nhất vài buổi trên `https://app.tutorspace.app`. Bạn không ngồi cạnh để chỉ từng nút. Bạn trực lỗi:

- Mỗi ngày nhìn Sentry và thư uptime.
- Mỗi tuần ghi feedback vào backlog trong `docs/plan/02-danh-sach-chuc-nang.md`: việc họ vướng, việc họ không dùng, việc họ hỏi lại.
- Sửa lỗi thì tag `v1.0.x` mới, không sửa tay file trên VPS.

Ba điều chỉ hai tuần thật mới cho thấy: chỗ họ không tìm ra nút, buổi học mạng học sinh thật (không phải Wi-Fi nhà bạn), và việc họ có viết báo cáo hay bỏ qua dialog.

**Kết quả mong đợi:** hai tuần không cần bạn đăng nhập hộ để "cứu" một buổi. Những chỗ vướng nằm trong backlog kèm quyết định làm sau hoặc không làm.

**Ý nghĩa:** các bài 01–27 chứng minh hệ thống chạy. Bài này chứng minh một gia sư dùng được khi bạn không đứng cạnh.

Điền [`docs/tra-loi/bai-28.md`](./tra-loi/bai-28.md), kể cả ngày bắt đầu hai tuần và tag đang chạy:

```bash
git add docs/tra-loi/bai-28.md docs/plan/02-danh-sach-chuc-nang.md
git commit -m "bai-28 buoc-7: tra loi va mo hai tuan dung that"
git tag bai-28
```

Tag git `bai-28` là mốc học xong bài. Tag `v1.0.0` là bản đang phục vụ. Hai tên khác nhau.

---

## Câu hỏi kiểm tra

1. Vì sao migration chạy trong container một lần trước `up -d`? Đảo thứ tự thì request gặp gì?
2. Mở 5432 hoặc 6379 ra internet thì ai tìm thấy cổng đó, và họ làm gì tiếp?
3. Tag `v*` khác push thẳng `main` ở chỗ nào? Rollback một bản chỉ thêm cột nullable làm những lệnh nào?
4. Kể ba điều hai tuần gia sư thật cho thấy, mà bài kiểm thử trên máy bạn không cho thấy.
5. Vì sao `DATABASE_URL` và `JWT_SECRET` không có trên project Vercel?
6. Vì sao Caddy giữ cổng 443, còn LiveKit không nghe 443 trên cùng VPS?

## Checklist

- [ ] `https://app.tutorspace.app` chạy luồng đăng nhập và vào lớp
- [ ] Phòng học và bảng trắng qua `live` và `sync`, không qua localhost
- [ ] Push tag `v*` build web, đẩy image, migrate, rồi mới `up -d`
- [ ] Sentry nhận lỗi thử; uptime báo khi tắt `api`
- [ ] Đã restore thử một bản sao lưu và đọc được dữ liệu
- [ ] Đã bắt đầu hai tuần với gia sư thật, hoặc đã ghi ngày sẽ bắt đầu trong phần trả lời
- [ ] Tag `bai-28`
