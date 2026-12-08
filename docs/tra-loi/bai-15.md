# Trả lời bài 15

Viết dưới mỗi câu. Câu hỏi cũng nằm ở cuối [bai-15-email-nhac-lich01.md](../bai-15-email-nhac-lich01.md). Commit cùng bước cuối: `bai-15 buoc-11: tra loi cau hoi email`.

## 1. Vì sao `AssignmentsService` chỉ `enqueue`, không `await resend.emails.send`? Chuyện gì xảy ra với người đang bấm nút nếu Resend timeout 10 giây và lớp có 30 học sinh?

(Viết ở đây.)

## 2. `delay`, `attempts`, `backoff`, `jobId` — mỗi cái chặn một sự cố nào? Cho một tình huống cụ thể từng cái trong bài này.

(Viết ở đây.)

## 3. `NestFactory.createApplicationContext` khác `NestFactory.create` + `listen` ở điểm nào? Vì sao `@Processor('mail')` không được import từ `AppModule`?

(Viết ở đây.)

## 4. Cron quét `[now+30 phút, now+35 phút)` chứ không quét mọi buổi upcoming từ bây giờ. Buổi nào bị bỏ sót nếu worker tắt đúng một nhịp? `jobId` có cứu nhịp bị tắt đó không?

(Viết ở đây.)

## 5. Worker bị kill giữa lúc `resend.emails.send` chưa trả về. Job đó trên Bull Board sẽ ở trạng thái nào khi worker sống lại, và vì sao không chắc hộp thư đã có đúng một thư?

(Viết ở đây.)
