# 03 — Tech stack & kiến trúc

## 1. Sơ đồ kiến trúc tổng thể

```
┌─────────────────────────────────────────────────────────┐
│                    NGƯỜI DÙNG (Trình duyệt)               │
└──────────────┬──────────────────────────────┬───────────┘
               │ HTTPS  /api/*                │ WebRTC + WebSocket
┌──────────────▼──────────────┐   ┌───────────▼───────────┐
│   WEB (Next.js)             │   │   MEDIA                 │
│   • UI (React)              │   │   • LiveKit (SFU)       │
│   • Rewrite /api → API      │   │   • LiveKit Egress      │
│   • Không đụng database     │   │   • tldraw sync         │
└──────────────┬──────────────┘   └───────────▲───────────┘
               │ HTTP nội bộ                  │ token + webhook
┌──────────────▼──────────────────────────────┴───────────┐
│   API (NestJS)                                           │
│   • Controller → Service → Repository                    │
│   • Auth JWT (cookie httpOnly) + Guard                   │
│   • TypeORM + PostgreSQL                                 │
│   • BullMQ (email, job nền)                              │
│   • Socket.io Gateway (chat, thông báo, trạng thái phòng)│
└──────┬────────────────┬──────────────────────────────────┘
       │                │
┌──────▼─────┐   ┌──────▼─────┐
│ PostgreSQL │   │ Cloudflare │
│ + Redis    │   │ R2 (file)  │
└────────────┘   └────────────┘
```

**Ba process, ba việc.** Web chỉ vẽ giao diện và chuyển `/api/*` sang Nest. Mọi luật nghiệp vụ, SQL, quyền, hàng đợi nằm trong Nest — process chạy lâu, không phải hàm serverless. Media (video, sync bảng trắng) là server riêng vì phải giữ kết nối liên tục và UDP.

**Vì sao không để API trong Next.js?** Route Handler gắn API vào vòng đời request của framework UI: Socket.io phải bọc server tùy chỉnh, worker BullMQ không có chỗ đứng, và auth/DB bị trộn với component. Nest tách module (controller, guard, pipe, queue) đúng chỗ từ bài đầu — khỏi "tách sau khi phình to".

## 2. Bảng công nghệ đầy đủ

### Frontend (`web/`)
| Công nghệ | Dùng để | Lý do chọn |
|---|---|---|
| **Next.js 15 (App Router) + TypeScript** | Giao diện | Routing, layout, Server/Client Component |
| **Tailwind CSS v4** | Style | Viết CSS nhanh, không phải đặt tên class |
| **shadcn/ui** | Bộ component (button, dialog, form...) | Đúng phong cách Vercel — tối giản, nền tối, viền mảnh |
| **Geist + Geist Mono** | Font chữ | Đẹp, hỗ trợ tiếng Việt, đúng style Vercel |
| **Lucide React** | Icon | Miễn phí, đầy đủ |
| **Zustand** | State client (phòng học: mic/cam/tay giơ) | Nhẹ hơn Redux |
| **TanStack Query** | Gọi API Nest (lớp, lịch, bài tập) | Cache + refetch tự động |
| **react-hook-form + zod** | Form trên trình duyệt | Báo lỗi ngay khi gõ. **Không** dùng zod ở API |
| **@schedule-x** hoặc FullCalendar | UI lịch tuần/tháng | Đừng tự vẽ calendar |
| **date-fns + rrule.js** | Hiển thị ngày giờ + mô tả chuỗi lặp | Luật sinh buổi chạy trên API; UI chỉ đọc kết quả |
| **tldraw** | Bảng trắng | Open source, sync multiplayer có sẵn |

### Backend (`api/` — NestJS)
| Công nghệ | Dùng để | Lý do chọn |
|---|---|---|
| **Node.js 20+ + TypeScript (ESM)** | Runtime của API | `"type": "module"` + `nodenext`; import tương đối có đuôi `.js` |
| **NestJS 11** | Toàn bộ HTTP, WebSocket, job | Module, DI, guard, pipe, filter — khung chuẩn, không tự bịa |
| **TypeORM 0.3 + QueryBuilder** | ORM | **Đã chốt**: QueryBuilder trong Repository |
| **PostgreSQL 16** | Database | Dữ liệu rất quan hệ (lớp–buổi–bài tập) |
| **@nestjs/config** | Biến môi trường | Một nguồn cấu hình, fail khi thiếu biến bắt buộc |
| **class-validator + class-transformer** | DTO | `ValidationPipe` toàn cục — input lạ bị loại |
| **Passport** (`local`, `jwt`, `google-oauth20`) | Đăng nhập | Email/mật khẩu + Google; JWT ký ở API |
| **bcryptjs** | Hash mật khẩu | Thuần JS, chạy ổn trên Windows, không cần biên dịch native |
| **Redis + @nestjs/bullmq** | Hàng đợi | Email nhắc lịch, sinh chuỗi buổi, xử lý ghi hình |
| **Socket.io + @WebSocketGateway** | Realtime app-layer | Chat, thông báo, trạng thái phòng — cùng process API |

### Media (phòng học)
| Công nghệ | Dùng để | Lý do chọn |
|---|---|---|
| **LiveKit** | Truyền video/audio (SFU) | Open source, WebRTC chuẩn, có SDK React, tự host được |
| **LiveKit Egress** | Ghi hình phòng → MP4 | Tự động, upload thẳng lên R2 |

### Hạ tầng
| Công nghệ | Dùng để | Lý do chọn |
|---|---|---|
| **Cloudflare R2** | Lưu file (ảnh bài, PDF, MP4) | Miễn phí chi phí băng thông đọc (egress) |
| **Vercel** | Host **chỉ** Next.js | UI tĩnh/SSR. API không deploy lên Vercel |
| **VPS (Singapore) + Docker** | Nest API, Redis, worker, LiveKit | Process chạy lâu + Socket.io + UDP media |
| **GitHub Actions** | CI/CD | Lint + build cả `web/` và `api/` |
| **Sentry** | Bắt lỗi production | SDK trên cả web và API |

## 3. Ranh giới web ↔ API

```
Trình duyệt  →  https://app…/api/classes     (cùng origin với UI)
Next rewrite →  http://api:3001/api/classes  (Nest, prefix toàn cục `api`)
```

- Cookie `access_token` (**httpOnly**, `SameSite=Lax`, `Secure` ở production) do Nest đặt, trình duyệt thấy nó thuộc host của web vì response đi qua rewrite. JavaScript trên trang **không đọc được** token.
- Next middleware chỉ kiểm tra **cookie có mặt** để redirect `/login`. Quyết định 401/403 là Guard của Nest.
- Socket.io **không** đi qua rewrite. Client xin JWT ngắn (`GET /api/auth/ws-token`, bài 14) rồi nối thẳng `NEXT_PUBLIC_WS_URL`.
- Server Component không mở TypeORM. Muốn dữ liệu lúc render thì `fetch(API_INTERNAL_URL)` và chuyển tiếp header cookie.

## 4. Quy ước code Nest + TypeORM (áp dụng từ bài 02)

```
Controller  →  Service (luật nghiệp vụ)  →  Repository (mọi QueryBuilder)
```

- Một phân hệ = một Nest module (`ClassesModule`, `AuthModule`...).
- Controller chỉ nhận HTTP: DTO, `@CurrentUser()`, gọi service, không chứa SQL.
- **100% QueryBuilder nằm trong Repository.** Service không gọi `dataSource.query()` hay `createQueryBuilder()`.
- Repository là `@Injectable()`, bọc `Repository<Entity>` của TypeORM (`TypeOrmModule.forFeature`). Không dùng `@EntityRepository` (API cũ, đã bỏ).
- `synchronize: false`. Schema đổi bằng migration CLI (`api/src/database/data-source.ts`), không để TypeORM tự sửa bảng.
- Tên bảng: `snake_case` số nhiều (`users`, `classes`, `class_students`, `sessions`...).
- Tên cột: `snake_case` (`created_at`, `full_name`...).
- `ValidationPipe` toàn cục: `whitelist`, `forbidNonWhitelisted`, `transform`.
- Exception filter chuẩn hóa lỗi. Interceptor chuẩn hóa thành công (trừ file tải về — `@RawResponse()`).

Ví dụ chuẩn một truy vấn QueryBuilder (bảng trạng thái bài tập cả lớp), **trong repository**:

```typescript
// assignment.repository.ts
getSubmissionBoard(classId: number, assignmentId: number) {
  return this.dataSource
    .createQueryBuilder()
    .select('u.fullName', 'studentName')
    .addSelect(
      `CASE
        WHEN sub.id IS NULL THEN 'not_submitted'
        WHEN sub.submittedAt > a.dueAt THEN 'late'
        ELSE 'submitted' END`,
      'status',
    )
    .from(ClassStudentEntity, 'cs')
    .innerJoin(UserEntity, 'u', 'u.id = cs.studentId')
    .leftJoin(AssignmentEntity, 'a', 'a.classId = cs.classId AND a.id = :assignmentId', { assignmentId })
    .leftJoin(SubmissionEntity, 'sub', 'sub.assignmentId = a.id AND sub.studentId = cs.studentId')
    .where('cs.classId = :classId', { classId })
    .getRawMany();
}
```

## 5. Quy ước chung khác

- Màu lớp học: palette 8 màu cố định, chọn khi tạo lớp, lưu dạng token (`blue`, `cyan`, `amber`...) — không lưu mã màu tùy ý.
- Thời gian lưu DB dạng **UTC** (`timestamptz`), hiển thị theo múi giờ người dùng.
- Mọi API trả JSON: `{ data: ... }` hoặc `{ error: { message, code } }`.
- File: `kebab-case` (`class-student.entity.ts`, `create-class.dto.ts`).
- API là **ESM**: `api/package.json` có `"type": "module"`. Import tương đối luôn ghi đuôi `.js` (`from './app.module.js'`), kể cả khi file nguồn là `.ts`. Package npm (`@nestjs/...`) không thêm đuôi.
- Hai file env: `web/.env` (URL API, không có mật khẩu DB) và `api/.env` (DATABASE_URL, JWT_SECRET, R2, LiveKit). Mỗi bên có `.env.example` được commit.
