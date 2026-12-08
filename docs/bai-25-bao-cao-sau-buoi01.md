# Bài 25 (tiếp) – Thông báo, email, và tab báo cáo

Phần trước (bảng và API): [bai-25-bao-cao-sau-buoi.md](./bai-25-bao-cao-sau-buoi.md).

---

### Bước 3: Thông báo và email sau khi lưu

**Mục đích:** mỗi học sinh của lớp biết là đã có báo cáo, cả trong chuông thông báo lẫn trong hộp thư.

Mở enum thông báo bài 14, thêm giá trị `session_report`. Postgres không cho `ALTER TYPE ... ADD VALUE` chạy trong transaction ở nhiều phiên bản. Migration viết tay:

```typescript
import { MigrationInterface, QueryRunner } from 'typeorm';

export class AddSessionReportNotification1735000000000 implements MigrationInterface {
  name = 'AddSessionReportNotification1735000000000';
  transaction = false;

  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(
      `ALTER TYPE "notifications_type_enum" ADD VALUE IF NOT EXISTS 'session_report'`,
    );
  }

  public async down(): Promise<void> {
    return;
  }
}
```

Giải thích từng dòng:

- `transaction = false` — TypeORM mặc định bọc migration trong một transaction. `ADD VALUE` của enum Postgres bị từ chối trong transaction đó. Tắt transaction cho riêng migration này.
- `notifications_type_enum` — tên type TypeORM sinh cho cột enum. Kiểm tra bằng `\dT` trong psql nếu tên bên bạn khác (có thể có tiền tố). Sửa cho đúng tên thật trước khi chạy.
- `ADD VALUE IF NOT EXISTS` — chạy lại migration không lỗi khi giá trị đã có. Postgres 16 mà dự án dùng nhận cú pháp này.

- `down` rỗng — Postgres không có lệnh xóa một giá trị enum an toàn nếu đã có dòng dùng giá trị đó. Ghi chú trong đầu: revert migration này không gỡ giá trị. Chấp nhận được với một nhãn thông báo.

Sửa type TypeScript `NotificationType` bài 14 thêm `'session_report'`.

`notifyClass` trong `ReportsService`:

```typescript
private async notifyClass(session: SessionEntity, report: SessionReportEntity): Promise<void> {
  const students = await this.classes.listStudents(session.classId);
  const when = session.startsAt.toLocaleDateString('vi-VN');
  const title = `Báo cáo buổi học ${when}`;
  for (const student of students) {
    const mine = report.studentNotes.find((n) => n.studentId === student.id);
    const body = mine ? `${report.content}\n\nNhận xét của bạn: ${mine.note}` : report.content;
    try {
      await this.notifications.notifyUser(student.id, 'session_report', {
        title,
        body: body.slice(0, 280),
        link: `/sessions/${session.id}/playback?tab=report`,
      });
      await this.mailer.enqueue({
        to: student.email,
        subject: title,
        template: 'session-report',
        data: {
          topic: session.topic ?? 'Buổi học',
          when,
          excerpt: report.content.slice(0, 400),
          personalNote: mine?.note ?? null,
          link: `${this.config.getOrThrow<string>('WEB_ORIGIN')}/sessions/${session.id}/playback?tab=report`,
        },
        jobId: `session-report-${session.id}-${student.id}`,
      });
    } catch (err) {
      this.logger.error(`Báo cáo đã lưu nhưng không báo được cho user ${student.id}`, err);
    }
  }
}
```

Giải thích từng dòng:

- `listStudents` — id, email, tên. Email lấy từ DB, không lấy từ body.
- `toLocaleDateString('vi-VN')` — tiêu đề người đọc. Mốc lưu DB vẫn là UTC. Hàm này chạy trên server, múi giờ là múi giờ process. Trên VPS đặt `TZ=Asia/Ho_Chi_Minh` trong compose bài 28 để ngày không lệch một ngày so với giờ Việt Nam.
- Vòng `for` — từng học sinh một thông báo và một email. Không gửi một mail chung vì mỗi người một `personalNote`.
- `mine` — câu của đúng học sinh đó, đã lọc trước khi đưa vào email. Không ghép cả mảng `studentNotes` vào template.
- `body.slice(0, 280)` — chuông thông báo chỉ một đoạn. Bản đầy đủ nằm ở trang.
- `link` tương đối — app web dùng path nội bộ.
- `mailer.enqueue` — hàm bọc `mailQueue.add` bài 15. Nếu tên method bên bạn là `add`, gọi đúng tên đó. Template `session-report` là file mới cạnh `session-reminder`: tiêu đề, đoạn `excerpt`, đoạn nhận xét nếu có, nút trỏ `link`.
- `jobId: \`session-report-${session.id}-${student.id}\`` — gia sư bấm lưu hai lần thì không gửi hai email cho cùng một người, chừng nào job cũ còn trong Redis. Sửa báo cáo sau khi job đã `removeOnComplete` có thể gửi lại. Với báo cáo, gửi lại khi sửa là chấp nhận được: phụ huynh thấy bản mới. Nếu bạn không muốn gửi lại, giữ jobId và đừng xóa job complete. Bài này chọn gửi lại khi job cũ đã dọn, vì sửa nội dung là một tin mới.
- `link` ghép từ `WEB_ORIGIN` — hộp thư không có origin tương đối. Local thì biến này là `http://localhost:3000`. Production (bài 28) là `https://app.tutorspace.app`. Thiếu biến thì `getOrThrow` làm API không boot, thay vì gửi email với link `undefined`.
- `catch` — báo cáo đã `save`. Mất một email không được trả 500 khiến gia sư tưởng là chưa lưu và bấm lại hoảng loạn. Log để bạn thấy trên worker hoặc API.

Template email chỉ render `excerpt` và `personalNote` của một người. Không có vòng lặp in mọi note.

**Kết quả mong đợi:** sau PUT, mỗi học sinh có một dòng `notifications` type `session_report`. Redis có job mail, hoặc hộp thư dev của Resend nhận thư. Thư của A không chứa câu của B. Tắt Resend (sai API key): PUT vẫn 200, log có lỗi, dòng `session_reports` vẫn còn.

**Ý nghĩa:** báo cáo là thứ phụ huynh mở trong email. Thông báo trong app là bản ngắn của cùng sự kiện. Cả hai đi sau khi dòng DB đã nằm yên.

```bash
git add api/src/modules/reports api/src/modules/notifications api/src/database/migrations api/src/modules/mailer
git commit -m "bai-25 buoc-3: thong bao va email bao cao buoi"
```

---

### Bước 4: Hộp thoại lúc kết thúc, và tab trên trang xem lại

**Mục đích:** gia sư viết đúng lúc còn nhớ. Học sinh đọc trên trang đã có video và chat.

Sửa luồng "Kết thúc buổi" bài 21. Sau khi API kết thúc buổi trả 200, nếu role là tutor, `router.push` không về lịch ngay. Mở dialog:

- Tiêu đề: `Báo cáo: {session.topic}`.
- Textarea `content`, bắt buộc.
- Danh sách học sinh của lớp, mỗi người một textarea ngắn gắn `studentId`. Pre-fill nếu GET báo cáo đã có dữ liệu (gia sư viết dở từ lần trước).
- Nút "Lưu và về lịch" gọi PUT rồi đẩy về lịch.
- Nút "Để sau" về lịch, không gọi PUT.

Trang playback bài 22 thêm tab "Báo cáo". Tab gọi `GET /api/sessions/:id/report`. `data === null` thì tutor thấy nút "Viết báo cáo" mở cùng dialog; học sinh thấy "Gia sư chưa viết báo cáo buổi này". Có data thì hiện `content`, `updatedAt`, và các câu trong `studentNotes` đã được server lọc.

**Kết quả mong đợi:** kết thúc buổi, dialog mở, topic nằm trên tiêu đề. Lưu xong, học sinh A đăng nhập thấy tab có phần chung và chỉ câu của A. Đăng nhập học sinh B, câu của A không có trong HTML (xem DOM, không chỉ nhìn bằng mắt). Tutor thấy đủ các câu.

**Ý nghĩa:** cùng một GET, hai hình dạng JSON. Kiểm tra bằng hai tài khoản, và bằng response mạng, không bằng việc "UI có vẻ đã giấu".

```bash
git add web/src
git commit -m "bai-25 buoc-4: dialog bao cao va tab xem lai"
```

---

### Bước 5: Tỷ lệ báo cáo trên dashboard gia sư

**Mục đích:** gia sư thấy mình đang bỏ sót bao nhiêu buổi.

Trong repository báo cáo:

```typescript
async countRecent(tutorId: number): Promise<{ sessions: number; reports: number }> {
  const rows = await this.dataSource
    .createQueryBuilder()
    .select('COUNT(s.id)', 'sessions')
    .addSelect('COUNT(r.id)', 'reports')
    .from('sessions', 's')
    .innerJoin('classes', 'c', 'c.id = s.class_id AND c.tutor_id = :tutorId', { tutorId })
    .leftJoin('session_reports', 'r', 'r.session_id = s.id')
    .where(`s.status = 'done'`)
    .andWhere(`s.ends_at > NOW() - INTERVAL '30 days'`)
    .getRawOne<{ sessions: string; reports: string }>();
  return {
    sessions: Number(rows?.sessions ?? 0),
    reports: Number(rows?.reports ?? 0),
  };
}
```

Giải thích từng dòng:

- `COUNT(s.id)` — số buổi `done` trong 30 ngày của các lớp tutor này chủ. `COUNT` đếm hàng sau join. Left join sang báo cáo không nhân hàng vì unique một báo cáo mỗi buổi.
- `COUNT(r.id)` — `COUNT` bỏ qua null. Buổi chưa có báo cáo không tăng số này. Đó là lý do đếm `r.id` chứ không đếm `*`.
- `c.tutor_id = :tutorId` — chỉ lớp của người gọi. Tham số, không nối id vào SQL.
- `s.status = 'done'` — buổi đang sống hoặc đã nghỉ không bị đòi báo cáo.
- `INTERVAL '30 days'` — cửa sổ cố định, đủ gần để nhắc thói quen. Không lấy cả năm kẻo một tháng lười bị che bởi chín tháng chăm.
- `Number(rows?.sessions ?? 0)` — `COUNT` của `pg` thường là chuỗi.

`GET /api/tutor/report-stats`, `@Roles('tutor')`. Dashboard hiện `reports/sessions buổi gần đây đã có báo cáo`.

**Kết quả mong đợi:** hai buổi `done` trong 30 ngày, một buổi có báo cáo. API trả `{ "data": { "sessions": 2, "reports": 1 } }`. Buổi của tutor khác không bị đếm vào.

**Ý nghĩa:** con số này không chấm điểm gia sư. Nó nhắc việc còn thiếu, đúng chỗ họ mở app mỗi ngày.

```bash
git add api/src/modules/reports web/src
git commit -m "bai-25 buoc-5: ty le bao cao tren dashboard"
```

Điền [`docs/tra-loi/bai-25.md`](./tra-loi/bai-25.md):

```bash
git add docs/tra-loi/bai-25.md
git commit -m "bai-25 buoc-6: tra loi cau hoi kiem tra"
git tag bai-25
```

---

## Câu hỏi kiểm tra

1. Vì sao dialog báo cáo mở ngay sau khi kết thúc buổi? Việc này thuộc quyết định sản phẩm hay ràng buộc của database?
2. Học sinh có đọc được note của bạn học qua API không? Chỗ nào trong service ngăn điều đó? UI giấu dòng thì đã đủ chưa?
3. Buổi kết thúc mà chưa viết báo cáo thì dữ liệu thế nào? Gia sư viết hôm sau bằng đường nào?
4. Video, ảnh bảng, chat và báo cáo đứng cạnh nhau trên một trang thì học sinh giữ được gì sau buổi học?
5. `COUNT(r.id)` khác `COUNT(*)` thế nào trong query có left join?
6. Vì sao email của học sinh A không được render cả mảng `studentNotes`?

## Checklist

- [ ] Kết thúc buổi thì dialog mở, có sẵn chủ đề
- [ ] Học sinh nhận thông báo và email
- [ ] Hai tài khoản học sinh: mỗi người chỉ thấy note của mình trong response
- [ ] Dashboard hiện đúng tỷ lệ trong 30 ngày
- [ ] Tag `bai-25`
