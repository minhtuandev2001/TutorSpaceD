# Bài 16 – LiveKit server (SFU, TURN, cổng)

**Mục tiêu:** một máy chủ LiveKit trên VPS (khuyến nghị Singapore) nhận video/audio của phòng học. Bài này dựng server và mở đúng cổng. **Token** do `api/` ký ở phần tiếp — trình duyệt không giữ API secret.

```
  Laptop / điện thoại
        │  wss://live.<domain>          (signaling, qua Caddy cổng 443)
        │  UDP 50000–60000              (media, thẳng vào LiveKit)
        │  UDP 3478 / TCP 5349          (TURN khi UDP media bị chặn)
        ▼
  Caddy :443 ──► 127.0.0.1:7880  LiveKit
  api Nest (bài sau) ký JWT bằng API secret, trả { token, url } cho trình duyệt
```

**Mục tài liệu:** [Realtime & WebRTC](./glossary/05-realtime-webrtc.md), [LiveKit self-hosting](https://docs.livekit.io/home/self-hosting/deployment/).

---

## Phần 1 – Lý thuyết

### 1.1. Mesh và SFU

WebRTC là cách trình duyệt gửi audio/video đã mã hóa. Ai chuyển tiếp gói tin thì mới là quyết định kiến trúc.

| | Mesh (mỗi người gửi thẳng cho từng người khác) | SFU (Selective Forwarding Unit) |
| --- | --- | --- |
| 5 người bật cam | Mỗi máy gửi 4 luồng | Mỗi máy gửi 1 luồng lên server, server chuyển tiếp |
| Ghi hình cả phòng | Không có chỗ "đứng giữa" để thu | Server (Egress, bài 22) thu được |
| Máy học sinh yếu | Phải encode nhiều lần | Encode một lần; server chọn lớp chất lượng (simulcast, bài 17) |

LiveKit là SFU bạn tự chạy. Dự án không viết `RTCPeerConnection` tay: signaling, ICE, và chuyển tiếp gói là việc của LiveKit.

> Học sinh tắt cam thì không có luồng video của em đó. SFU không đỡ được một thiết kế "ai cũng bật cam". Bài 17 để `video: false` với học sinh vì lý do này.

### 1.2. STUN, TURN, và vì sao vẫn cần cổng UDP

Hai trình duyệt thường không thấy IP thật của nhau (NAT). 

- **STUN:** hỏi một máy bên ngoài "tôi đang ra internet bằng địa chỉ nào?". Hai bên thử nối thẳng. LiveKit làm việc này trong ICE, bạn không chạy server STUN riêng.
- **TURN:** khi nối thẳng thất bại, gói đi vòng qua server bạn. Tốn băng thông VPS, cứu mạng khách / trường học chặn UDP lạ.

Ba đường media, từ rẻ đến đắt:

| Đường | Cổng | Khi nào dùng |
| --- | --- | --- |
| UDP thẳng tới SFU | UDP `50000–60000` | Wifi nhà, nhiều 4G |
| ICE qua TCP | TCP `7881` | UDP bị chặn nhưng cổng cao còn mở |
| TURN | UDP `3478`, TLS TCP `5349` (bài này) hoặc `443` (khi VPS media không chạy web) | Mạng chỉ cho vài cổng |

Signaling (vào phòng, đổi track) là WebSocket `wss`, không phải UDP. Signaling chết thì không có phòng. Media chết thì vào phòng nhưng không có hình — hai bệnh khác nhau.

### 1.3. Vì sao không nhét LiveKit vào Nest hay Next

LiveKit giữ hàng nghìn gói UDP mỗi giây và tiến trình chạy lâu. Nest của dự án là HTTP + Socket.io + hàng đợi. Trộn UDP media vào đó thì một lỗi video làm rớt API nộp bài. Next trên Vercel không mở dải UDP.

Ba process, đúng [plan/03](./plan/03-tech-stack-va-kien-truc.md): `web/`, `api/`, và media. Bài này là process media.

### 1.4. Cổng 443 chỉ có một chủ

Caddy (hoặc nginx) cần `443` để trình duyệt mở `wss://live.domain` không kèm số cổng — nhiều mạng trường chỉ cho 80/443.

TURN TLS cũng muốn `443` vì cùng lý do. **Một máy, một cổng 443.** Bài này chọn:

- `443` thuộc Caddy, reverse proxy tới LiveKit `127.0.0.1:7880` (signaling).
- TURN TLS ở `5349`, kèm chứng chỉ cùng domain.
- UDP `3478` và `50000–60000` mở trên firewall.

Mạng chặn mọi thứ trừ 443 vẫn vào được signaling, và **có thể** mất media. Cách gỡ ở production: VPS chỉ chạy LiveKit, TURN TLS chiếm `443`, signaling qua cổng khác đã có TLS — việc của bài 28 khi bạn biết phòng đã chạy trên wifi và 4G. Đừng chặn bài 16 vì chưa có multiplexing.

### 1.5. `network_mode: host` trên VPS Linux

Docker ánh xạ dải UDP (`50000-60000:50000-60000/udp`) hay làm ICE quảng bá sai IP. LiveKit trên VPS Linux nên dùng mạng host: process nghe cổng thẳng trên máy, không NAT của Docker. Docker Desktop trên Windows/macOS không hỗ trợ `host` giống Linux. Thử nội bộ trên laptop: dùng bản `ports:` ở bước 2, `use_external_ip: false`. Gọi hai thiết bị thật thì làm trên VPS.

### 1.6. Key và secret

`livekit.yaml` có cặp `API key: API secret`. Nest ký JWT bằng secret đó. Trình duyệt chỉ nhận JWT đã ký (phần tiếp). Secret trong repo là secret đã lộ — file thật không commit.

---

## Phần 2 – Thực hành

Làm trên VPS Ubuntu đã có Docker Engine (không phải Docker Desktop). SSH bằng user có quyền `docker`. Domain: một bản ghi A `live.<domain-của-bạn>` trỏ IP VPS trước khi xin chứng chỉ.

---

### Bước 1: Firewall

**Mục đích:** mở đúng đường media và signaling, không mở 7880 ra internet.

Trên VPS:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 7881/tcp
sudo ufw allow 5349/tcp
sudo ufw allow 3478/udp
sudo ufw allow 50000:60000/udp
sudo ufw enable
sudo ufw status
```

Giải thích từng tham số:

- **`ufw allow OpenSSH`**
  Giữ SSH. Bật firewall khi chưa cho SSH là tự khóa máy.

- **`80/tcp` và `443/tcp`**
  Caddy xin chứng chỉ (HTTP-01) và phục vụ `wss`.

- **`7881/tcp`**
  ICE-TCP của LiveKit (`rtc.tcp_port`). Không phải TURN UDP.

- **`5349/tcp`**
  TURN qua TLS ở bài này, vì 443 đã dành cho Caddy.

- **`3478/udp`**
  TURN UDP.

- **`50000:60000/udp`**
  Dải media. Thiếu dải này: signaling thành công, hình im.

- **Không có 7880**
  Signaling chỉ vào qua Caddy trên localhost. API secret vẫn cần cho REST của LiveKit, nhưng không cần phơi cổng 7880.

**Kết quả mong đợi:** `ufw status` liệt kê các dòng trên, trạng thái active. SSH của bạn không bị đứt.

**Ý nghĩa:** bạn vẽ được sơ đồ cổng trước khi đổ lỗi cho React. Bước này là lệnh trên VPS, chưa có file trong repo. Commit gộp vào bước 2, khi `infra/livekit` đã có mặt.

---

### Bước 2: `infra/livekit` trên repo

**Mục đích:** cấu hình đọc được, review được, không nhét cờ dài trên command line.

Tạo `infra/livekit/livekit.yaml.example`:

```yaml
port: 7880
rtc:
  tcp_port: 7881
  port_range_start: 50000
  port_range_end: 60000
  use_external_ip: true
keys:
  devkey: replace-with-openssl-rand-hex-32
turn:
  enabled: true
  domain: live.example.com
  tls_port: 5349
  udp_port: 3478
  cert_file: /etc/livekit/certs/fullchain.pem
  key_file: /etc/livekit/certs/privkey.pem
```

Giải thích từng dòng:

- **`port: 7880`**
  HTTP và WebSocket signaling. Caddy proxy tới đây. Client không gõ `:7880` nếu họ dùng `wss://live.domain`.

- **`rtc.tcp_port: 7881`**
  Cổng TCP cho ICE khi UDP không đi. Khớp rule `ufw`.

- **`port_range_start` / `port_range_end`**
  Mỗi phiên media xin cổng UDP trong đoạn này. Khớp `50000:60000/udp`. Đoạn ngắn hơn thì hết cổng khi nhiều phòng.

- **`use_external_ip: true`**
  VPS có IP công khai. LiveKit tự điền IP đó vào ICE. `false` trên laptop vì IP "công khai" của máy nhà không phải địa chỉ người kia gọi tới được; khi thử local, đặt `false` và chỉ gọi trong cùng một máy.

- **`keys`**
  Một dòng: tên key, dấu hai chấm, secret. Sinh secret trên VPS: `openssl rand -hex 32`. Tên key (ví dụ `devkey`) là `LIVEKIT_API_KEY` ở `api/` phần sau. Secret là `LIVEKIT_API_SECRET`. Không commit dòng đã thay.

- **`turn.enabled`**
  Bật TURN tích hợp, không thuê TURN ngoài.

- **`turn.domain`**
  Hostname trong URL TURN mà client nhận qua signaling. Phải trùng chứng chỉ TLS và bản ghi DNS. Đổi `live.example.com` thành domain của bạn ở **cả** file example (dạng mẫu) — file chạy thật là bản copy, bước 3.

- **`tls_port: 5349`**
  TURN TLS không chiếm 443. Xem mục 1.4.

- **`udp_port: 3478`**
  TURN UDP.

- **`cert_file` / `key_file`**
  Đường dẫn **trong** container (volume sẽ gắn vào đúng chỗ này). `fullchain.pem` gồm chứng chỉ lá và chuỗi trung gian. `privkey.pem` là khóa riêng.

`infra/livekit/docker-compose.yml` cho **VPS Linux**:

```yaml
services:
  caddy:
    image: caddy:2
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
  livekit:
    image: livekit/livekit-server:latest
    command: --config /etc/livekit.yaml
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./livekit.yaml:/etc/livekit.yaml:ro
      - /etc/livekit/certs:/etc/livekit/certs:ro
volumes:
  caddy_data:
  caddy_config:
```

Giải thích từng dòng:

- **`network_mode: host`**
  Cả Caddy và LiveKit dùng stack mạng của máy. `443` của Caddy là `443` của VPS. Không viết khối `ports:` khi đã `host` — Docker bỏ qua hoặc báo lỗi tùy phiên bản.

- **`caddy:2`**
  Reverse proxy có TLS tự động. File cấu hình ở bước 3.

- **`command: --config /etc/livekit.yaml`**
  Process trong image đọc đúng file đã mount. Không cấu hình bằng biến môi trường rải.

- **`./livekit.yaml` chỉ đọc**
  Bản đã điền secret, nằm trên VPS, **không** commit. Example mới được commit.

- **`/etc/livekit/certs` trên host → cùng path trong container**
  Khớp `cert_file` trong yaml. `:ro` để process không sửa khóa.

- **`restart: unless-stopped`**
  Máy reboot thì Docker bật lại, trừ khi bạn đã `docker compose stop`.

`infra/livekit/Caddyfile`:

```caddyfile
live.example.com {
  reverse_proxy 127.0.0.1:7880
}
```

Giải thích:

- **`live.example.com`**
  Site block. Đổi thành domain thật trước khi chạy. Caddy xin chứng chỉ Let's Encrypt cho tên này và chấm dứt TLS trên 443.

- **`reverse_proxy 127.0.0.1:7880`**
  WebSocket `wss` được Caddy nâng cấp và chuyển tới LiveKit. Chỉ loopback, khớp quyết định không mở 7880 ra firewall.

Thêm vào `.gitignore` ở gốc repo:

```
infra/livekit/livekit.yaml
```

**Kết quả mong đợi:** `git status` thấy `Caddyfile`, `docker-compose.yml`, `livekit.yaml.example`. Không thấy `livekit.yaml` sau khi bạn tạo bản copy trên máy (bước 3, file đó nên chỉ ở VPS).

**Ý nghĩa:** signaling và media là hai listener. Compose nói rõ process nào giữ cổng nào.

```bash
git add .gitignore infra/livekit/docker-compose.yml infra/livekit/Caddyfile infra/livekit/livekit.yaml.example
git commit -m "bai-16 buoc-2: compose livekit va caddy"
```

---

### Bước 3: Chứng chỉ TURN và khởi động

**Mục đích:** TURN TLS có cert thật. Signaling dùng cert của Caddy. Hai cert, hai cổng.

Trên VPS, trong thư mục đã copy `infra/livekit` (cùng `docker-compose.yml`):

```bash
sudo mkdir -p /etc/livekit/certs
sudo docker run --rm -p 80:80 \
  -v /etc/livekit/certs:/etc/letsencrypt \
  certbot/certbot certonly --standalone \
  -d live.example.com \
  --agree-tos -m you@example.com --non-interactive
sudo cp /etc/livekit/certs/live/live.example.com/fullchain.pem /etc/livekit/certs/fullchain.pem
sudo cp /etc/livekit/certs/live/live.example.com/privkey.pem /etc/livekit/certs/privkey.pem
```

Certbot image sắp xếp path theo `/etc/letsencrypt/live/<domain>/`. Nếu `ls` không thấy đúng path đó, tìm `fullchain.pem` vừa tạo và copy về đúng hai file mà yaml trỏ (`/etc/livekit/certs/fullchain.pem` và `privkey.pem`).

Giải thích:

- **`--standalone` chiếm cổng 80**
  Chạy **trước** khi Caddy lên, nếu không hai bên giành 80. Xong thì container certbot thoát (`--rm`), cổng 80 trống.

- **Copy ra path ngắn**
  Yaml trong repo không chứa tên domain trong path cert, để example không giả vờ biết domain của bạn. Bản chạy trên VPS trỏ path cố định.

Copy example thành `livekit.yaml`, sửa `domain`, `keys`, giữ nguyên path cert.

Rồi:

```bash
cd infra/livekit
sudo docker compose up -d
sudo docker compose logs -f livekit
```

**Kết quả mong đợi:** log LiveKit có dòng server started, không có lỗi "could not parse config", "address already in use", hay "cert". `sudo ss -ulpn | grep 50000` (hoặc `ss -ulpn | head`) cho thấy process lắng nghe trong dải UDP. `curl -I http://127.0.0.1:7880` trên VPS trả status của LiveKit (404 hoặc 200 tùy path `/`), không "connection refused". Từ máy bạn, `wss://live.example.com` chưa join được phòng vì chưa có token — đó là phần sau, không phải lỗi Caddy nếu trình duyệt hết lỗi chứng chỉ khi mở `https://live.example.com`.

**Ý nghĩa:** server media sống độc lập với `api/`. API có thể tắt, LiveKit vẫn chạy, và ngược lại.

```bash
git add infra/livekit/livekit.yaml.example infra/livekit/Caddyfile
git commit -m "bai-16 buoc-3: mau cau hinh turn tls 5349"
```

Chỉ commit nếu example/Caddyfile còn sửa domain mẫu. Secret nằm trên VPS, ngoài git.

---

**Tiếp theo:** Nest ký token, không ký trong Next — [bai-16-livekit-server01.md](./bai-16-livekit-server01.md).
