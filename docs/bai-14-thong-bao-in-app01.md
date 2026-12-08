# Bài 14 – Thông báo trong ứng dụng (tiếp)

> Phần này nối [Bài 14 – phần 1](./bai-14-thong-bao-in-app.md). Gateway và bảng đã có. Phần này phát thông báo đúng chỗ trong service, nhắc hạn một lần, và vẽ chuông.

---

## Phần 2 – Thực hành (tiếp)

### Bước 4: `notifyUser`

**Mục đích:** Mọi chỗ cần báo đều gọi một hàm: ghi dòng, rồi phát room.

```typescript
@Injectable()
export class NotificationsService {
  constructor(
    private readonly repo: NotificationRepository,
    private readonly gateway: NotificationsGateway,
  ) {}

  async notifyUser(userId: number, type: NotificationType, payload: NotificationPayload) {
    const saved = await this.repo.save({ userId, type, payload, readAt: null });
    this.gateway.emitToUser(userId, 'notification', saved);
    return saved;
  }

  list(userId: number) {
    return this.repo.listForUser(userId);
  }

  async markRead(userId: number, ids: number[]) {
    await this.repo.markRead(userId, ids, new Date());
  }
}
```

`markRead` trong repository: `UPDATE notifications SET read_at = :now WHERE user_id = :userId AND id IN (:...ids) AND read_at IS NULL`. Luôn có `user_id` của người gọi. Không có điều kiện đó thì biết id là đánh dấu đọc được thông báo của người khác.

`listForUser`: `where userId`, `orderBy createdAt DESC`, `take(50)`.

Giải thích từng dòng:

- `save` trước `emit` — dòng có `id` và `createdAt` trước khi tới trình duyệt. Client dùng `id` để đánh dấu đọc.
- `emit` không `await` một ack của client. Người offline không được làm fail request giao bài. `emitToUser` đồng bộ trên process; lỗi hiếm (server socket chưa sẵn) thì bọc `try/catch` log, đừng ném ra khỏi `create` bài tập. Bản tối thiểu: gọi thẳng, vì gateway đã nuốt trường hợp không ai trong room.
- `readAt: null` — thông báo mới là chưa đọc.
- Event tên `notification` — một tên cho mọi type. Client nhìn `type` trong payload dòng, không mở nhiều listener.

Export `NotificationsService`. `AssignmentsModule` và module chứa `grade` import `NotificationsModule`. `NotificationsModule` không import ngược hai module đó.

**Kết quả mong đợi:** Gọi `notifyUser` từ một route tạm (rồi xóa) với hai tab cùng user: tab đang nối nhận event, bảng có một dòng. Tab không nối, mở `GET /api/notifications` vẫn thấy dòng.

**Ý nghĩa:** Controller không phát socket. Job và HTTP đều đi qua service nghiệp vụ, nên cả hai đều báo được.

```bash
git add api/src/modules/notifications
git commit -m "bai-14 buoc-4: ham notifyUser"
```

### Bước 5: Gắn vào giao bài và chấm bài

**Mục đích:** Đúng sự kiện thì mới có thông báo, không có route "tạo thông báo" cho client gọi.

Cuối `AssignmentsService.create`, sau khi `save` thành công:

```typescript
const recipients = dto.assigneeMode === 'all'
  ? await this.classRepo.studentIdsOfClass(dto.classId)
  : (dto.selectedStudentIds ?? []);
for (const studentId of recipients) {
  await this.notifications.notifyUser(studentId, 'assignment_new', {
    title: 'Bài tập mới',
    body: dto.title.trim(),
    link: `/student/assignments/${saved.id}`,
    assignmentId: saved.id,
  });
}
```

Giải thích từng dòng:

- Người nhận là assignee lúc tạo, không phải mọi học sinh từng ở lớp nếu mode `selected`.
- Vòng `for` tuần tự `await` — lớp gia sư nhỏ, vài chục dòng. Song song `Promise.all` cũng được; tuần tự dễ đọc lỗi từng người.
- `assignmentId` trong payload — cron và UI đều có id, không phải chỉ có câu chữ.
- `link` tương đối — client gắn origin của web. Đừng lưu `http://localhost` vào bảng.

Cuối `grade`, sau khi save điểm:

```typescript
await this.notifications.notifyUser(row.studentId, 'assignment_graded', {
  title: 'Bài đã được chấm',
  body: `${assignment.title}: ${dto.score} điểm`,
  link: `/student/assignments/${assignment.id}`,
  assignmentId: assignment.id,
});
```

Học sinh chỉ nhận điểm của mình vì `userId` là `row.studentId`.

**Kết quả mong đợi:** Giao bài cho hai học sinh: hai dòng `assignment_new`, học sinh thứ ba không có dòng. Tab của một trong hai học sinh đang mở socket thì nhận event `notification` ngay, không reload. Chấm bài: một dòng `assignment_graded` cho đúng học sinh đó, body có điểm.

**Ý nghĩa:** Thông báo là hệ quả của việc đã commit nghiệp vụ. Phát trước khi `save` bài thì có thể báo một bài rồi transaction rollback.

```bash
git add api/src/modules/assignments
git commit -m "bai-14 buoc-5: bao khi giao va cham"
```

### Bước 6: Cron sắp đến hạn

**Mục đích:** Mỗi giờ, mỗi cặp bài–học sinh chưa nộp chỉ được một `deadline_soon` trong cửa sổ 24 giờ.

BullMQ đã có từ bài 08. `NotificationsModule` `registerQueue({ name: 'notification-deadline' })`. Scheduler `upsertJobScheduler('deadline-soon-hourly', { every: 60 * 60 * 1000 }, { name: 'scan' })`.

Processor gọi `NotificationsService.scanDeadlines()`:

```typescript
async scanDeadlines() {
  const now = new Date();
  const until = new Date(now.getTime() + 24 * 60 * 60 * 1000);
  const due = await this.assignments.findDueBetween(now, until);
  for (const assignment of due) {
    const studentIds = assignment.assigneeMode === 'all'
      ? await this.classRepo.studentIdsOfClass(assignment.classId)
      : (assignment.selectedStudentIds ?? []);
    for (const studentId of studentIds) {
      if (await this.submissions.hasCurrent(assignment.id, studentId)) continue;
      if (await this.repo.alreadySent('deadline_soon', studentId, assignment.id)) continue;
      await this.notifyUser(studentId, 'deadline_soon', {
        title: 'Sắp đến hạn',
        body: assignment.title,
        link: `/student/assignments/${assignment.id}`,
        assignmentId: assignment.id,
      });
    }
  }
}
```

`alreadySent` trong repository:

```typescript
alreadySent(type: NotificationType, userId: number, assignmentId: number) {
  return this.repo
    .createQueryBuilder('n')
    .where('n.userId = :userId', { userId })
    .andWhere('n.type = :type', { type })
    .andWhere(`n.payload @> :needle::jsonb`, { needle: JSON.stringify({ assignmentId }) })
    .getExists();
}
```

Nếu bản TypeORM của bạn không thích `::jsonb` dính vào tên tham số (nó hay tách `:`), viết `CAST(:needle AS jsonb)` thay cho `:needle::jsonb`.

Giải thích từng dòng:

- Cửa sổ `now` đến `now + 24 giờ` — bài hạn tuần sau chưa nhắc. Bài đã quá hạn không nhắc bằng job này; bảng nộp đã hiện quá hạn.
- `hasCurrent` — đã có dòng `submissions` thì không nhắc "sắp hạn" nữa.
- `alreadySent` — có thông báo cùng type, cùng user, payload chứa đúng `assignmentId` thì thôi. Job chạy mỗi giờ trong 24 giờ nên không có dòng này sẽ thành 24 thông báo.
- `getExists` — chỉ cần biết có, không kéo payload về.
- `@>` — JSON bên trái chứa object bên phải. `{ assignmentId: 3, title: "..." }` chứa `{ assignmentId: 3 }`.

`findDueBetween` nằm trong `AssignmentRepository`: `due_at > :now AND due_at <= :until`.

`NotificationsModule` cần `forFeature` của `AssignmentEntity` và `SubmissionEntity` (hoặc gọi repository đã export). Đừng để cron nằm trong controller.

**Kết quả mong đợi:** Một bài hạn sau 2 giờ, học sinh chưa nộp, chưa có dòng `deadline_soon`. Gọi `scanDeadlines()` hai lần (hoặc đợi hai tick nếu bạn tạm đặt `every: 10_000` lúc thử, rồi trả lại một giờ). Bảng chỉ một dòng cho học sinh đó. Học sinh đã nộp không có dòng.

**Ý nghĩa:** Cron mà không nhớ đã gửi thì trở thành spam. Idempotent ở đây là một dòng đã tồn tại, không phải cờ trong RAM.

```bash
git add api/src/modules/notifications api/src/modules/assignments
git commit -m "bai-14 buoc-6: cron sap den han"
```

### Bước 7: Chuông

**Mục đích:** Lần mở trang có badge đúng nhờ query. Sự kiện mới cập nhật badge không reload nhờ socket, rồi invalidate để một cache.

`GET /api/notifications` trả 50 dòng của `@CurrentUser()`. `PATCH /api/notifications/read` body `{ ids: number[] }` gọi `markRead`. `PATCH /api/notifications/read-all` đánh dấu mọi dòng chưa đọc của user.

`web/src/components/notifications/notification-bell.tsx` (`'use client'`):

1. `useQuery` key `['notifications']` gọi GET.
2. `useEffect` xin `GET /api/auth/ws-token` (`credentials: 'include'`), rồi `io(process.env.NEXT_PUBLIC_WS_URL, { auth: { token: body.data.token } })`.
3. `socket.on('notification', () => queryClient.invalidateQueries({ queryKey: ['notifications'] }))`.
4. Cleanup `socket.disconnect()`.
5. Badge là số dòng `readAt == null`.
6. Dropdown: tiêu đề, `body`, thời gian `createdAt` dạng tương đối (viết hàm vài nhánh: dưới 1 phút, dưới 1 giờ, dưới 1 ngày, còn lại thì `toLocaleString` giờ Việt Nam). Bấm một dòng: PATCH read với `[id]`, rồi `router.push(payload.link)`.

Trang `/notifications` dùng cùng query, nút "Đánh dấu tất cả đã đọc".

Giải thích ý chính:

- Hai nguồn — query cho lần tải đầu (socket chưa kịp, hoặc vừa offline). Socket cho lúc đang ngồi trên trang. Invalidate sau event để khỏi cộng tay một dòng rồi lại lệch khi GET về.
- Token không vào `localStorage` — biến trong `useEffect` mất khi rời trang. Lần sau xin token mới.
- `disconnect` trong cleanup — Strict Mode của React gọi effect hai lần ở dev. Không ngắt thì dễ hai socket. Vẫn đúng user, nhưng hai lần invalidate. Cleanup giữ một socket.

**Kết quả mong đợi:** Học sinh mở app, badge 0. Gia sư giao bài ở máy khác: badge tăng không reload, dropdown có "Bài tập mới". Bấm dòng: sang trang bài, badge giảm, `read_at` không còn null. Tắt server socket (không tắt API HTTP — khó nếu cùng process; thay bằng tắt mạng của tab) rồi giao bài: mở lại trang, query vẫn hiện dòng. Cron đã thử ở bước 6 hiện trong cùng chuông.

**Ý nghĩa:** Badge là số dòng chưa đọc trong bảng, không phải số event socket đã nghe. Socket chỉ là tín hiệu "hãy đọc lại bảng".

```bash
git add web/src/components/notifications web/src/app api/src/modules/notifications
git commit -m "bai-14 buoc-7: chuong thong bao"
```

`git tag bai-14` khi các mục dưới đúng.

## Tiêu chí hoàn thành

- [ ] Giao bài: học sinh đang online thấy badge ngay; học sinh không mở tab, vào sau vẫn thấy dòng.
- [ ] Chấm bài: thông báo đúng học sinh, có điểm và link.
- [ ] Cron hạn: một bài một học sinh một dòng `deadline_soon` dù job chạy lại.
- [ ] Đánh dấu đọc làm badge giảm.
- [ ] Socket không token bị ngắt. API HTTP vẫn đi qua Next, socket thì không.

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-14.md`](./tra-loi/bai-14.md).

```bash
git add docs/tra-loi/bai-14.md
git commit -m "bai-14 buoc-8: tra loi cau hoi"
```

1. Đã `emit` realtime thì vì sao vẫn `INSERT` vào `notifications` trước? Mất một trong hai lớp thì người dùng mất tình huống nào?
2. Room `user-12` và room lớp khác nhau khi nào? Thông báo điểm dùng room nào, và dùng nhầm room lớp thì lộ gì?
3. Job hạn chạy mỗi giờ trong 24 giờ. Thiếu `alreadySent` thì một học sinh nhận bao nhiêu dòng cho một bài?
4. Vì sao kiểm JWT trong `handleConnection` chứ không đợi tới từng event? Cookie httpOnly của web có đi cùng socket sang `localhost:3001` không?
