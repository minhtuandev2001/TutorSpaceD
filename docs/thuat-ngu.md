# Bảng thuật ngữ

Bảng tra cứu nhanh, được bổ sung sau mỗi bài. Giải thích đầy đủ nằm trong bài ở cột cuối. Chi tiết dài hơn có thể còn trong các file `plan/` và bài học tương ứng.

## Sản phẩm TutorSpaceD

| Thuật ngữ | Nghĩa ngắn gọn | Bài |
| --- | --- | --- |
| Lớp (class) | Nhóm học sinh của một gia sư, có tên + màu token, học sinh vào bằng mã | 05, 06 |
| Buổi học (session) | Một lần dạy có ngày giờ, thuộc một lớp | 08 |
| Chuỗi lặp (recurring rule) | Luật sinh buổi tự động, ví dụ T3–T5 19:00 hàng tuần | 09 |
| Override buổi | Sửa/nghỉ một buổi trong chuỗi mà không phá các buổi còn lại | 09 |
| Bài tập (assignment) | Việc gia sư giao, có hạn chót | 11 |
| Bài nộp (submission) | Kết quả học sinh nộp cho một bài | 12 |
| Phòng học (room) | Không gian online gắn buổi: video + bảng trắng + chat | 16–22 |
| Mã tham gia | Chuỗi 6 ký tự để học sinh tự vào lớp | 06 |

## Web & HTTP

| Thuật ngữ | Nghĩa ngắn gọn | Bài |
| --- | --- | --- |
| Frontend / Backend | UI trên trình duyệt / logic + dữ liệu trên server | 00, 01 |
| HTTP method | GET lấy, POST tạo, PATCH sửa, DELETE xóa | 01 |
| REST | Đặt URL theo tài nguyên + method | 01, 05 |
| JSON | Định dạng dữ liệu chữ mà client và server cùng hiểu | 01 |
| JWT | Token tự chứa thông tin đã ký; server không cần bảng session | 03 |
| Cookie httpOnly | Cookie trình duyệt tự gửi, JavaScript không đọc được | 03 |
| CORS | Trình duyệt chặn gọi cross-origin trừ khi server cho phép | 01, 14 |
| 401 / 403 | Chưa đăng nhập / đã đăng nhập nhưng không đủ quyền | 04 |

## Frontend (Next.js)

| Thuật ngữ | Nghĩa ngắn gọn | Bài |
| --- | --- | --- |
| Component | Mảnh UI tái sử dụng | 01 |
| App Router | Tổ chức trang theo folder `app/` | 01 |
| Server / Client Component | Chạy trên server Next / chạy trên trình duyệt (`'use client'`) | 01 |
| Rewrite | Next chuyển `/api/*` sang Nest mà trình duyệt vẫn thấy cùng origin | 01 |
| TanStack Query | Cache + refetch dữ liệu từ API | 05 |
| Zustand | State toàn cục phía client (phòng học) | 17 |
| shadcn/ui | Component copy vào repo, sửa được | 01 |

## Backend (NestJS)

| Thuật ngữ | Nghĩa ngắn gọn | Bài |
| --- | --- | --- |
| ESM / `"type": "module"` | File `.js` dùng `import`/`export`; import tương đối phải có đuôi `.js` | 01 |
| Module / Controller / Service | Nhóm phân hệ / nhận HTTP / luật nghiệp vụ | 01, 05 |
| Repository | Nơi duy nhất viết QueryBuilder | 02, 05 |
| Guard / Pipe / Filter | Quyền / validate DTO / chuẩn hóa lỗi | 04 |
| DTO + class-validator | Hình dạng body; ValidationPipe chặn field lạ | 03, 04 |
| Injection token | Tên để DI phân biệt nhiều provider cùng kiểu | 03 |

## Database & ORM

| Thuật ngữ | Nghĩa ngắn gọn | Bài |
| --- | --- | --- |
| PostgreSQL | Database quan hệ | 02 |
| Entity | Class TypeORM map một bảng | 02 |
| Migration | File mô tả thay đổi schema, chạy có kiểm soát | 02 |
| `synchronize: false` | Cấm TypeORM tự sửa bảng; chỉ dùng migration | 02 |
| QueryBuilder | Ghép SQL từng mảnh, tham số hóa chống injection | 05 |
| N-N / bảng trung gian | Quan hệ nhiều-nhiều qua bảng nối (`class_students`) | 05 |
| timestamptz / UTC | Thời gian có múi giờ; lưu UTC, hiện theo user | 08 |

## Realtime & media

| Thuật ngữ | Nghĩa ngắn gọn | Bài |
| --- | --- | --- |
| WebSocket / Socket.io | Kênh hai chiều giữ lâu; thư viện room + reconnect | 14, 20 |
| WebRTC / SFU | Truyền video P2P có hỗ trợ server trung gian | 16 |
| LiveKit | SFU tự host cho phòng học | 16 |
| TURN | Relay khi NAT chặn UDP trực tiếp | 16 |
| Presigned URL | URL ký sẵn để upload thẳng lên R2 | 07 |
| BullMQ / Redis | Hàng đợi job nền trên Redis | 15 |

## DevOps

| Thuật ngữ | Nghĩa ngắn gọn | Bài |
| --- | --- | --- |
| Docker Compose | Chạy nhiều container (Postgres, Redis…) bằng một file | 02 |
| `.env` / `.env.example` | Bí mật local / danh sách biến được commit | 01, 02 |
| CI | GitHub Actions lint + build mỗi lần push | 01 |
| Vercel / VPS | Host web / host api + LiveKit + worker | 28 |
