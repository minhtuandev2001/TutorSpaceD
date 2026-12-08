# Giáo trình: TutorSpaceD — fullstack cho gia sư online

**TutorSpaceD** là web giúp gia sư quản lý lớp, lịch, phòng học trực tuyến và bài tập. Giáo trình này vừa xây sản phẩm thật, vừa dạy NestJS + Next.js + PostgreSQL theo từng bài.

Kiến trúc đích (chi tiết ở [`plan/03-tech-stack-va-kien-truc.md`](./plan/03-tech-stack-va-kien-truc.md)):

```
  Trình duyệt ──HTTPS /api/*──► web (Next.js) ──rewrite──► api (NestJS ESM)
                     │                                      │
                     └── WebRTC / LiveKit ──────────────────┘
```

- **`web/`:** giao diện Next.js. Không kết nối database, không giữ `JWT_SECRET`.
- **`api/`:** NestJS với `"type": "module"`. Mọi luật nghiệp vụ, SQL, auth, hàng đợi, Socket.io.
- **Media:** LiveKit (+ Egress), sync bảng trắng — process riêng trên VPS.

---

## Cách học

1. Đọc [`plan/01-tong-quan-du-an.md`](./plan/01-tong-quan-du-an.md) → [`plan/04-lo-trinh-toan-du-an.md`](./plan/04-lo-trinh-toan-du-an.md) trước khi làm bài 01.
2. Mỗi bài là một (hoặc vài) file `docs/bai-XX-*.md`. Bài dài được tách: `bai-01-….md`, `bai-01-…01.md`, …
3. Mỗi bài có **Phần 1 – Lý thuyết** và **Phần 2 – Thực hành**. Mỗi bước thực hành ghi rõ:
   - **Mục đích** của bước.
   - Tạo file nào, ở đâu (kèm lệnh).
   - **Toàn bộ code**, kèm **giải thích từng dòng**: dòng đó làm gì và vì sao phải viết như vậy.
   - **Kết quả mong đợi** khi chạy.
   - **Ý nghĩa**: rút ra được gì.
   - Lệnh **commit** với message cụ thể.
4. Bạn **tự gõ lại** code (không copy-paste), chạy, rồi so sánh với kết quả mong đợi.
5. Cuối mỗi bài có **câu hỏi kiểm tra**. Trả lời vào `docs/tra-loi/bai-XX.md` và commit cùng bước cuối.
6. Gặp thuật ngữ lạ → [`thuat-ngu.md`](./thuat-ngu.md).
7. Làm xong một bài thì có thể nhắn "xong bài XX" để được review trước khi sang bài tiếp.

### Quy ước commit

```
bai-XX buoc-Y: <mo-ta-ngan>
```

Ví dụ: `bai-01 buoc-2: tao web bang create-next-app`.  
Khi xong cả bài: `git tag bai-XX`.

Xem lịch sử: `git log --oneline`. Quay lại đúng thời điểm một bài: `git checkout bai-05` (quay về nhánh: `git checkout main`).

### Cấu trúc repo (sau khi làm vài bài)

```
TutorSpaceD/
├── docs/                 # giáo trình, thuật ngữ, câu trả lời
├── web/                  # Next.js (bài 01+)
├── api/                  # NestJS ESM (bài 01+)
└── docker-compose.yml    # Postgres + Redis (bài 02+)
```

Ban đầu repo chỉ có `docs/`. Bạn tạo `web/` và `api/` ở bài 01.

---

## Lộ trình

### Giai đoạn A — Nền tảng (bài 01–07)

Trạm kiểm tra: *Tạo tài khoản gia sư → tạo lớp → nhận mã → học sinh đăng ký, nhập mã → vào được lớp.*

| Bài | File | Nội dung |
| --- | --- | --- |
| 01 | [`bai-01-khoi-tao-du-an.md`](./bai-01-khoi-tao-du-an.md) | `web/` Next.js + `api/` NestJS ESM, rewrite `/api`, CI |
| 02 | [`bai-02-typeorm-postgres.md`](./bai-02-typeorm-postgres.md) | Docker Postgres/Redis, TypeORM, migration `users`, health |
| 03 | [`bai-03-auth-dang-ky-dang-nhap.md`](./bai-03-auth-dang-ky-dang-nhap.md) | Đăng ký/đăng nhập, JWT cookie, Google |
| 04 | [`bai-04-phan-quyen-role-guard.md`](./bai-04-phan-quyen-role-guard.md) | Guard, role, format `{ data }` / `{ error }` |
| 05 | [`bai-05-quan-ly-lop-hoc.md`](./bai-05-quan-ly-lop-hoc.md) | CRUD lớp, N-N học sinh |
| 06 | [`bai-06-ma-tham-gia.md`](./bai-06-ma-tham-gia.md) | Mã tham gia lớp |
| 07 | [`bai-07-upload-file-r2.md`](./bai-07-upload-file-r2.md) | Presigned URL Cloudflare R2 |

### Giai đoạn B — Lịch (bài 08–10)

Trạm kiểm tra: *Lịch lặp T3–T5 19h → dời 1 buổi → nghỉ 1 buổi → lịch tổng đúng màu.*

| Bài | File | Nội dung |
| --- | --- | --- |
| 08 | [`bai-08-buoi-hoc-don-le.md`](./bai-08-buoi-hoc-don-le.md) | Entity sessions, tạo buổi |
| 09 | [`bai-09-lich-lap-dinh-ky.md`](./bai-09-lich-lap-dinh-ky.md) | rrule, override, nghỉ/dời |
| 10 | [`bai-10-ui-lich.md`](./bai-10-ui-lich.md) | Calendar UI |

### Giai đoạn C — Bài tập (bài 11–15)

Trạm kiểm tra: *Giao bài → nộp ảnh → chấm 3 bài → thông báo + email.*

| Bài | File | Nội dung |
| --- | --- | --- |
| 11 | [`bai-11-giao-bai-tap.md`](./bai-11-giao-bai-tap.md) | Assignments |
| 12 | [`bai-12-nop-bai.md`](./bai-12-nop-bai.md) | Submissions, muộn |
| 13 | [`bai-13-cham-bai.md`](./bai-13-cham-bai.md) | Chấm điểm + nhận xét |
| 14 | [`bai-14-thong-bao-in-app.md`](./bai-14-thong-bao-in-app.md) | Socket.io trên Nest |
| 15 | [`bai-15-email-nhac-lich.md`](./bai-15-email-nhac-lich.md) | BullMQ + Resend |

### Giai đoạn D — Phòng học (bài 16–22)

Trạm kiểm tra: *Lớp thật 45 phút: video, bảng trắng, chat, giơ tay, share, lưu vết.*

| Bài | File | Nội dung |
| --- | --- | --- |
| 16 | [`bai-16-livekit-server.md`](./bai-16-livekit-server.md) | LiveKit + TURN + token |
| 17 | [`bai-17-video-audio.md`](./bai-17-video-audio.md) | Join phòng |
| 18 | [`bai-18-quyen-dieu-khien.md`](./bai-18-quyen-dieu-khien.md) | Tắt mic, khóa phòng |
| 19 | [`bai-19-bang-trang-tldraw.md`](./bai-19-bang-trang-tldraw.md) | Bảng trắng |
| 20 | [`bai-20-chat-phong-hoc.md`](./bai-20-chat-phong-hoc.md) | Chat |
| 21 | [`bai-21-share-man-hinh-gio-tay.md`](./bai-21-share-man-hinh-gio-tay.md) | Share + giơ tay |
| 22 | [`bai-22-ghi-hinh-buoi-hoc.md`](./bai-22-ghi-hinh-buoi-hoc.md) | Egress → R2 |

### Giai đoạn E — Hoàn thiện (bài 23–28)

Trạm kiểm tra: *1–2 gia sư thật dùng 2 tuần trên production.*

| Bài | File | Nội dung |
| --- | --- | --- |
| 23 | [`bai-23-trac-nghiem-tu-cham.md`](./bai-23-trac-nghiem-tu-cham.md) | Trắc nghiệm |
| 24 | [`bai-24-so-diem-excel.md`](./bai-24-so-diem-excel.md) | Sổ điểm + Excel |
| 25 | [`bai-25-bao-cao-sau-buoi.md`](./bai-25-bao-cao-sau-buoi.md) | Báo cáo buổi |
| 26 | [`bai-26-giao-dien-hoc-sinh-mobile.md`](./bai-26-giao-dien-hoc-sinh-mobile.md) | Mobile HS |
| 27 | [`bai-27-trang-admin.md`](./bai-27-trang-admin.md) | Admin |
| 28 | [`bai-28-deploy-production.md`](./bai-28-deploy-production.md) | Deploy |

---

## Tài liệu kèm theo

- [`thuat-ngu.md`](./thuat-ngu.md): bảng thuật ngữ nhanh, bổ sung dần sau mỗi bài.
- [`glossary/`](./glossary/): giải thích dài hơn theo nhóm (web, frontend, Nest/ORM, DB, realtime, devops).
- [`plan/`](./plan/): tổng quan sản phẩm, danh sách chức năng, tech stack, lộ trình phụ thuộc.
- [`tra-loi/`](./tra-loi/): chỗ bạn viết câu trả lời cuối bài.
- [`_STYLE-GUIDE.md`](./_STYLE-GUIDE.md): quy ước viết bài (cho người soạn giáo trình).

Mỗi bài dài được tách: mở file không số trước (lý thuyết + bước đầu), rồi file `…01.md` (phần tiếp).
