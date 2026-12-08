# Trả lời bài 20

Viết dưới mỗi câu. Câu hỏi cũng nằm ở cuối [bai-20-chat-phong-hoc01.md](../bai-20-chat-phong-hoc01.md). Commit cùng bước cuối: `bai-20 buoc-7: tra loi cau hoi chat`.

## 1. Ack của `chat:send` giải quyết trạng thái nào trên ô tin? Nếu server chỉ `emit('chat:new')` mà không `return` id thì máy gửi thiếu thông tin gì?

(Viết ở đây.)

## 2. "Đang ở đáy" tính bằng công thức nào trên phần tử cuộn? Vì sao không phải `scrollTop === 0`?

(Viết ở đây.)

## 3. Vào giữa buổi, tin có thể tới từ GET và từ `chat:new`. Khóa nào để không vẽ hai dòng? Query trả về sau socket thì làm gì để không mất tin socket?

(Viết ở đây.)

## 4. Vì sao handler `chat:send` nằm trên `RoomGateway` của Nest, không nằm trong route Next? WebSocket của chat có đi qua rewrite `/api` không?

(Viết ở đây.)

## 5. Rate limit 10 tin / 10 giây đặt ở gateway chứ không đặt bằng cách disable nút. Nêu một cách vượt nút nếu chỉ chặn trên UI.

(Viết ở đây.)
