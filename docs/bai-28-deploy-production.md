# Bài 28 – Đưa TutorSpaceD lên production

**Mục tiêu:** học sinh và gia sư dùng `https://app.tutorspace.app`. Trang web nằm trên Vercel. Mọi process sống lâu nằm trên một VPS: API Nest, worker BullMQ, LiveKit, Egress, Redis, và sync bảng trắng. Postgres dùng Neon (hoặc Postgres trên VPS nhưng không mở cổng ra internet). R2 giữ file. Sau bài này bạn mời một đến hai gia sư dùng thật hai tuần.

```
 Trình duyệt
     │
     ├── https://app.tutorspace.app          Vercel, chỉ Next.js
     │         /api/*  rewrite
     ├── https://api.tutorspace.app          VPS, Nest HTTP + Socket.io
     ├── wss://live.tutorspace.app           VPS, LiveKit (qua Caddy)
     └── wss://sync.tutorspace.app           VPS, tldraw sync (qua Caddy)

 VPS, Docker, không có domain:
     worker (cùng image API, lệnh khác)
     egress
     redis
```

Web không giữ `DATABASE_URL`, `JWT_SECRET`, khóa R2, hay secret LiveKit. Những biến đó chỉ có trên VPS.

---

## Phần 1 – Lý thuyết

### 1.1. Vì sao web và API không nằm cùng một chỗ

| Thành phần | Nơi chạy | Vì sao |
| --- | --- | --- |
| `web/` Next.js | Vercel | Trang và rewrite `/api`. Request ngắn, Vercel cấp HTTPS cho `app` |
| `api/` Nest | VPS | HTTP, Socket.io, JWT, SQL. Process không tắt giữa các request |
| `worker` | VPS | BullMQ: email, bản ghi. Không có cổng public |
| LiveKit + Egress | VPS | WebRTC, UDP, Chrome ghi hình. Không chạy trên Vercel |
| sync tldraw | VPS | WebSocket giữ state bảng |
| Redis | VPS, mạng Docker | Hàng đợi và phối hợp LiveKit. Không mở 6379 |
| Postgres | Neon, hoặc VPS không publish cổng | Dữ liệu học sinh, bản sao lưu có sẵn nếu dùng Neon |
| R2 | Cloudflare | File, video |

Vercel chạy hàm theo request. Socket.io, worker, và UDP media cần process đứng lâu và cần cổng UDP. Đặt Nest lên Vercel sẽ mất ba thứ đó.

### 1.2. Trình duyệt vẫn nói chuyện với một origin cho HTTP

Cookie `access_token` là httpOnly, gắn với host mà trình duyệt thấy.

Luồng production:

1. Trang ở `https://app.tutorspace.app`.
2. `fetch('/api/classes')` đi tới chính host `app`.
3. Next rewrite (biến `API_INTERNAL_URL`) chuyển tiếp tới `https://api.tutorspace.app`.
4. Nest trả `Set-Cookie`. Vercel gửi lại response đó cho trình duyệt như response của `app`. Cookie nằm ở `app.tutorspace.app`.

Socket.io không đi qua rewrite (bài 14). Client nối `NEXT_PUBLIC_WS_URL=https://api.tutorspace.app` bằng JWT ngắn. CORS của Nest chỉ nhận `WEB_ORIGIN=https://app.tutorspace.app`.

Gọi trực tiếp `api.tutorspace.app` từ một trang khác sẽ không mang cookie của `app`. App luôn dùng đường dẫn tương đối `/api/...`.

### 1.3. Một địa chỉ IP, một process nghe cổng 443

Caddy trên VPS giữ cổng 443 và cấp chứng chỉ cho:

- `api.tutorspace.app` → container `api`
- `live.tutorspace.app` → cổng signaling của LiveKit (7880)
- `sync.tutorspace.app` → sync server

LiveKit bài 16 từng muốn TURN TLS trên 443. Trên một IP, cổng 443 chỉ một process nghe. Nếu LiveKit chiếm 443 thì `api` mất HTTPS. Bài này để Caddy giữ 443. Media đi bằng UDP 50000–60000 và TURN UDP 7881. TURN TLS (cổng 5349, kèm chứng chỉ) là bước sau, khi bạn đã có file cert riêng. Khai báo `tls_port` mà chưa có cert thì container LiveKit không khởi động.

Mạng trường chỉ cho ra cổng 443 vẫn mở được trang và signaling `wss` (vì đi qua Caddy). Nếu sau này nhiều học sinh kẹt ở TURN, bước tiếp là IP thứ hai cho riêng TURN, hoặc TLS passthrough cho hostname `turn`. Không lấy 443 khỏi Caddy để đổi lấy TURN.

### 1.4. Migration chạy trước khi process mới nhận request

Image mới chứa code giả định cột mới đã có. Thứ tự trên VPS:

1. Kéo image mới.
2. Chạy một container một lần: `node dist/database/run-migrations.js` (hoặc lệnh typeorm bạn đã dùng).
3. `docker compose up -d` để API và worker mới thay process cũ.

Đảo bước 2 và 3 thì process mới phục vụ request trên schema cũ trong khoảng thời gian đó và trả 500. Neon giữ bản sao theo thời điểm (PITR). Postgres tự cài trên VPS thì cron `pg_dump` mỗi ngày, file đẩy lên R2, giữ 7 ngày. Cổng 5432 không có trong firewall public.

---

## Phần 2 – Thực hành

Làm trên bản đã qua bài 27. Domain ví dụ của giáo trình là `tutorspace.app`. Domain của bạn thay đúng từng chỗ, cùng một kiểu tên.

---

### Bước 1: DNS

**Mục đích:** mỗi hostname trỏ đúng máy, và hostname media không bị proxy chặn UDP.

Trên Cloudflare DNS:

| Bản ghi | Kiểu | Đích | Proxy |
| --- | --- | --- | --- |
| `app` | CNAME | đích Vercel chỉ sau khi thêm domain trong project Vercel | theo hướng dẫn Vercel |
| `api` | A | IP public của VPS | có thể bật proxy nếu đã bật WebSockets cho hostname này |
| `live` | A | cùng IP VPS | tắt proxy (DNS only) |
| `sync` | A | cùng IP VPS | tắt proxy (DNS only) |

Giải thích từng dòng:

- `app` → Vercel — chỉ Next. Không tạo bản ghi `app` trỏ IP VPS.
- `api` → VPS — Nest. Proxy Cloudflare trên `api` được phép khi WebSocket của Socket.io đi qua. Nếu socket lỗi 1006 ngay sau deploy, tắt proxy `api` để thử, rồi bật lại khi đã chắc.
- `live` DNS only — gói UDP và WebSocket signaling của LiveKit hỏng khi proxy HTTP đứng giữa theo cách mặc định của đám mây cam.
- `sync` DNS only — cùng lý do, kết nối bảng trắng là WebSocket dài.

**Kết quả mong đợi:** `dig +short api.tutorspace.app` ra IP VPS. `dig +short app.tutorspace.app` ra đích Vercel, không ra IP VPS.

**Ý nghĩa:** nhầm bản ghi `app` sang VPS là mất giao diện Vercel. Bật proxy trên `live` là phòng học không có hình trong khi API vẫn "khỏe".

```bash
git add docs
git commit -m "bai-28 buoc-1: ghi dns production vao so tay"
```

Bước này có thể chỉ là ghi chú trong sổ của bạn nếu không có file trong repo. Vẫn commit một dòng trong `api/.env.example` ở bước 2 nếu bạn chưa đổi gì để commit. Không tạo commit rỗng.

---

### Bước 2: Biến môi trường, mỗi nơi một tập

**Mục đích:** secret chỉ ở nơi dùng secret. File example đủ tên để deploy không thiếu biến.

`web` trên Vercel, Environment Production:

```bash
API_INTERNAL_URL=https://api.tutorspace.app
NEXT_PUBLIC_WS_URL=https://api.tutorspace.app
NEXT_PUBLIC_LIVEKIT_URL=wss://live.tutorspace.app
NEXT_PUBLIC_SYNC_URL=wss://sync.tutorspace.app
SENTRY_DSN=
```

Giải thích từng biến:

- `API_INTERNAL_URL` — gốc Nest cho rewrite server-side của Next. Có `https`, không có dấu `/` cuối, không có path `/api` nếu code rewrite đã tự thêm prefix. Mở `next.config` bài 01 và ghép cho khớp đúng một lần.
- `NEXT_PUBLIC_WS_URL` — origin Socket.io, chính host `api`, vì trình duyệt nối thẳng, không qua rewrite.
- `NEXT_PUBLIC_LIVEKIT_URL` — `wss` vì signaling đi qua Caddy với TLS.
- `NEXT_PUBLIC_SYNC_URL` — WebSocket bảng trắng.
- `SENTRY_DSN` — khóa công khai của project web trên Sentry. DSN web không phải secret server, nhưng cũng không commit giá trị production vào git. Để trên Vercel.

Không thêm `DATABASE_URL`, `JWT_SECRET`, `R2_SECRET_ACCESS_KEY`, `LIVEKIT_API_SECRET`, `RESEND_API_KEY`. Next không cần chúng. Có chúng trên Vercel là bản sao secret nằm ở chỗ UI bị lộ là mất luôn.

`api/.env.example` (commit, giá trị trống) liệt kê đủ cho VPS. File thật trên VPS tên `.env.production`, không commit:

```bash
DATABASE_URL=
JWT_SECRET=
WEB_ORIGIN=https://app.tutorspace.app
LIVEKIT_HTTP_URL=http://livekit:7880
LIVEKIT_URL=wss://live.tutorspace.app
LIVEKIT_API_KEY=
LIVEKIT_API_SECRET=
LIVEKIT_WEBHOOK_URL=https://api.tutorspace.app/api/webhooks/livekit
REDIS_URL=redis://:MAT_KHAU@redis:6379
REDIS_PASSWORD=
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET=
RESEND_API_KEY=
SENTRY_DSN=
ADMIN_EMAIL=
ADMIN_PASSWORD=
TZ=Asia/Ho_Chi_Minh
```

Giải thích từng nhóm:

- `DATABASE_URL` — chuỗi Neon, có `sslmode=require`. Process trong Docker nối ra internet tới Neon, không nối `localhost`.
- `JWT_SECRET` — chuỗi dài khác hẳn secret dev. Đổi secret làm mọi cookie cũ hết hiệu lực.
- `WEB_ORIGIN` — đúng `https://app.tutorspace.app`, không dấu `/` cuối. CORS và link email bài 25 dùng biến này.
- `LIVEKIT_HTTP_URL=http://livekit:7880` — API gọi Egress trong mạng Docker, HTTP nội bộ, tên service `livekit`.
- `LIVEKIT_URL=wss://live.tutorspace.app` — URL ghi vào token cho trình duyệt, nếu code bài 16 nhét URL này vào token. Khác với URL nội bộ.
- `LIVEKIT_WEBHOOK_URL` — LiveKit trên VPS gọi ra `https://api...` qua Caddy, hoặc gọi `http://api:3001` trong mạng Docker. Cách nội bộ `http://api:3001/api/webhooks/livekit` đỡ vòng ra internet. Chọn một và ghi đúng vào `livekit.yaml`.
- `REDIS_URL` — có mật khẩu, hostname `redis` là tên service, không phải IP public.
- `TZ` — tuần của admin và ngày trong tiêu đề email tính theo giờ Việt Nam.

Đối chiếu từng tên với `getOrThrow` trong code. Biến code đang đọc mà example không có thì thêm example trước khi deploy. Deploy thiếu biến thì Nest chết lúc boot, và log nói rõ tên biến.

**Kết quả mong đợi:** project Vercel không chứa tên biến `DATABASE_URL` hay `JWT_SECRET`. File `.env.production` nằm trên VPS, `ls` thấy nó, `git status` ở máy dev không thấy nó.

**Ý nghĩa:** hai tập biến là hai ranh giới đã giữ từ bài 01. Production không phải lúc để gộp cho tiện.

```bash
git add api/.env.example web/.env.example
git commit -m "bai-28 buoc-2: liet ke bien production"
```

---

### Bước 3: Compose trên VPS và Caddy

**Mục đích:** một lệnh dựng API, worker, LiveKit, egress, Redis, sync, và HTTPS. Không publish Postgres hay Redis.

Tạo `docker-compose.production.yml` ở gốc repo. Image API bạn build và đẩy lên ghcr (hoặc build ngay trên VPS). Ví dụ dưới dùng image đã có tag.

```yaml
services:
  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    depends_on:
      - api
      - livekit
      - sync

  api:
    image: ghcr.io/TEN_BAN/tutorspace-api:${TAG}
    restart: unless-stopped
    env_file: .env.production
    command: node dist/main.js
    expose:
      - "3001"

  worker:
    image: ghcr.io/TEN_BAN/tutorspace-api:${TAG}
    restart: unless-stopped
    env_file: .env.production
    command: node dist/worker.js

  redis:
    image: redis:7
    restart: unless-stopped
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes:
      - redisdata:/data

  livekit:
    image: livekit/livekit-server:latest
    restart: unless-stopped
    command: --config /etc/livekit.yaml
    volumes:
      - ./livekit.production.yaml:/etc/livekit.yaml:ro
    ports:
      - "7881:7881/udp"
      - "50000-60000:50000-60000/udp"
    expose:
      - "7880"

  egress:
    image: livekit/egress:latest
    restart: unless-stopped
    environment:
      EGRESS_CONFIG_FILE: /etc/egress.yaml
    volumes:
      - ./egress.production.yaml:/etc/egress.yaml:ro
    depends_on:
      - livekit
      - redis

  sync:
    build: ./sync-server
    restart: unless-stopped
    expose:
      - "5858"

volumes:
  caddy_data:
  redisdata:
```

`Caddyfile`:

```caddy
api.tutorspace.app {
  reverse_proxy api:3001
}

live.tutorspace.app {
  reverse_proxy livekit:7880
}

sync.tutorspace.app {
  reverse_proxy sync:5858
}
```

Giải thích từng dòng của Compose và Caddyfile:

- `caddy` `ports` `80` và `443` — chỉ hai cổng web này ra internet, cộng UDP 443 cho HTTP/3. Caddy tự xin chứng chỉ Let's Encrypt lần đầu có request HTTPS hợp lệ, miễn là DNS đã trỏ tới VPS.
- `443:443/udp` — HTTP/3. Không phải dải media. Media là các dòng `ports` của `livekit`.
- `./Caddyfile:ro` — chỉ đọc. Container không sửa file cấu hình trên đĩa host.
- `caddy_data` — chứng chỉ nằm ở volume này. Mất volume thì Caddy xin chứng chỉ lại, có hạn mức Let's Encrypt, nên không xóa volume khi `down`.
- `api` không có `ports:` — không publish 3001 ra IP public. `expose` chỉ là ghi chú trong mạng Docker. Caddy tới `api:3001` bằng tên service.
- `command: node dist/main.js` — process HTTP. Cùng image với worker.
- `worker` `command: node dist/worker.js` — BullMQ bài 15 và processor bản ghi bài 22. Không `ports`. Không hostname.
- Cùng `image:` và cùng `${TAG}` — hai service không được lệch phiên bản. Lệch là worker không hiểu job mà API vừa xếp.
- `env_file: .env.production` — secret trên VPS. File này nằm cạnh compose trên server, trong `.gitignore`.
- `redis` không `ports` — 6379 chỉ trong mạng Docker. `requirepass` lấy từ biến shell hoặc từ file env của Compose (`REDIS_PASSWORD` trong `.env` cạnh compose, Compose tự đọc file `.env` cho phép nội suy `${REDIS_PASSWORD}`).
- `volumes: redisdata` — hàng đợi không mất hết khi restart. Email đã lên lịch còn trong Redis.
- `livekit` publish UDP 7881 và 50000–60000 — media và TURN UDP. Không publish 443, không publish 7880 ra internet. Signaling đi Caddy → `livekit:7880`.
- `egress` không `ports` — Chrome nội bộ, nối `ws://livekit:7880` như bài 22. File yaml production dùng key thật và `insecure: false` nếu URL là `wss` nội bộ; với `ws://` trong mạng Docker thì `insecure: true` chỉ trong mạng đó, không mở ra ngoài.
- `sync` `build: ./sync-server` — process bài 19. `expose` 5858 phải trùng cổng process đang nghe và trùng `reverse_proxy` trong Caddyfile.
- `volumes:` cuối file — khai báo tên volume. Thiếu khối này thì `caddy_data` và `redisdata` vẫn chạy với volume ẩn danh, khó backup hơn.

`livekit.production.yaml` dựa trên file bài 16, sửa:

```yaml
port: 7880
rtc:
  tcp_port: 7881
  port_range_start: 50000
  port_range_end: 60000
  use_external_ip: true
redis:
  address: redis:6379
  password: MAT_KHAU_TRUNG_REDIS
keys:
  PROD_KEY: PROD_SECRET
webhook:
  api_key: PROD_KEY
  urls:
    - http://api:3001/api/webhooks/livekit
turn:
  enabled: true
  udp_port: 7881
```

`tls_port: 5349` chỉ thêm khi bạn đã có `cert_file` và `key_file`. Thiếu hai file đó mà vẫn khai báo `tls_port` thì LiveKit không lên. Bài này dùng TURN UDP. Signaling `wss` đã có TLS nhờ Caddy.

Mật khẩu Redis trong yaml phải trùng `--requirepass`. Không commit secret thật. Trên VPS, file này tạo tại chỗ hoặc sinh từ template. Bản trong git dùng placeholder.

Firewall VPS (ufw hoặc security group):

- Cho phép 22 (SSH; siết theo IP của bạn nếu nhà mạng có IP ổn định), 80, 443, UDP 443, UDP 7881, UDP 50000–60000.
- Không cho phép 3001, 5432, 6379, 7880, 5858 từ `0.0.0.0/0`.

**Kết quả mong đợi:** sau khi DNS đã trỏ và `docker compose -f docker-compose.production.yml up -d`, `curl -I https://api.tutorspace.app/api/health` trả 200 và có khóa TLS. `curl` tới `http://IP_VPS:3001` thì bị từ chối hoặc timeout. `curl` tới `http://IP_VPS:6379` cũng vậy.

**Ý nghĩa:** cửa vào công khai chỉ là 443 (và UDP media). Mọi thứ khác đứng sau Caddy hoặc đứng trong mạng Docker.

```bash
git add docker-compose.production.yml Caddyfile
git commit -m "bai-28 buoc-3: compose production va caddy"
```

Không commit `.env.production` và không commit yaml đã điền secret.

---

Phần tiếp (thứ tự migrate, CI theo tag, theo dõi lỗi, hai tuần dùng thật): [bai-28-deploy-production01.md](./bai-28-deploy-production01.md).
