# Quy ước trình bày (nội bộ — học từ learn-microservice)

Dùng khi viết / sửa bài. Không bắt học viên đọc file này.

## Cấu trúc mỗi bài

1. `# Bài XX – Tiêu đề`
2. `**Mục tiêu:**` + sơ đồ ASCII nếu cần
3. `---`
4. `## Phần 1 – Lý thuyết` với `### 1.1.`, `### 1.2.`…
5. `---`
6. `## Phần 2 – Thực hành` với `### Bước N:` mỗi bước có:
   - `**Mục đích:**`
   - Lệnh / code đầy đủ
   - `Giải thích từng dòng:` (hoặc giải thích từng tham số lệnh) — mỗi dòng code là một bullet; ngay dưới là đoạn giải thích (có thể nhiều câu), không chỉ 1 cụm ngắn
   - `**Kết quả mong đợi:**` (đã chạy thử được thì ghi output mẫu)
   - `**Ý nghĩa:**` rút ra được gì
   - Lệnh commit: `bai-XX buoc-Y: mo-ta-ngan`
7. `## Câu hỏi kiểm tra` — học viên trả lời vào `docs/tra-loi/bai-XX.md`
8. Bài dài → tách `bai-XX-ten.md`, `bai-XX-ten01.md`, `bai-XX-ten02.md`; phần tiếp mở đầu bằng link về phần trước

## Giọng văn

- Tiếng Việt dạy học, rõ ràng, không emoji tiêu đề (🎯🧠…)
- Bảng so sánh khi có 2–3 lựa chọn
- Blockquote `>` cho câu then chốt
- Không bảo “copy-paste”; khuyến khích tự gõ

## Kỹ thuật TutorSpaceD (giữ nguyên)

- `web/` = Next.js UI; `api/` = NestJS ESM (`"type": "module"`, import tương đối đuôi `.js`)
- TypeORM + PostgreSQL, Auth JWT cookie, LiveKit, R2, BullMQ như plan
