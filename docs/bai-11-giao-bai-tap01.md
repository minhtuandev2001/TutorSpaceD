# Bài 11 – Giao bài tập (tiếp)

> Phần này nối [Bài 11 – phần 1](./bai-11-giao-bai-tap.md). Bảng và `isAssignee` đã có. Phần này ghi bài, liệt kê, và form trong tab lớp.

---

## Phần 2 – Thực hành (tiếp)

### Bước 4: Service tạo bài

**Mục đích:** Hạn ở tương lai, key file đúng folder, mọi học sinh được chọn đều thuộc lớp, người tạo là chủ lớp.

```typescript
async create(dto: CreateAssignmentDto, user: AuthUser) {
  await this.assertTutorOwns(dto.classId, user);
  const dueAt = new Date(dto.dueAt);
  if (Number.isNaN(dueAt.getTime()) || dueAt <= new Date()) {
    throw new BadRequestException('Hạn chót phải ở tương lai');
  }
  const memberIds = await this.classRepo.studentIdsOfClass(dto.classId);
  let selected: number[] | null = null;
  if (dto.assigneeMode === 'selected') {
    const ids = dto.selectedStudentIds ?? [];
    if (!ids.length) throw new BadRequestException('Chọn ít nhất một học sinh');
    const outsiders = ids.filter((id) => !memberIds.includes(id));
    if (outsiders.length) throw new BadRequestException('Có học sinh không thuộc lớp');
    selected = ids;
  }
  for (const file of dto.attachments) {
    if (!file.key.startsWith('assignments/')) {
      throw new BadRequestException('File đề phải nằm trong folder assignments');
    }
  }
  return this.repo.save({
    classId: dto.classId,
    title: dto.title.trim(),
    description: dto.description?.trim() || null,
    dueAt,
    assigneeMode: dto.assigneeMode,
    selectedStudentIds: selected,
    attachments: dto.attachments,
    createdById: user.id,
  });
}
```

Giải thích từng dòng:

- `assertTutorOwns` — cùng ý bài 08: role tutor trên guard là chưa đủ, phải là chủ lớp. Có thể gọi `ClassRepository.findOwnerId`.
- `dueAt <= new Date()` — so giờ server. Bằng đúng mili-giây hiện tại cũng là quá khứ hoặc "ngay lúc này", không nhận. Client ẩn nút không thay được nhánh này.
- `studentIdsOfClass` — một query, rồi so trong bộ nhớ. Lớp gia sư nhỏ, không cần join từng id.
- Mode `selected` mà mảng rỗng — 400. Giao "một nhóm không ai" không phải giao cả lớp; cả lớp phải là mode `all`.
- `outsiders` — id không có trong lớp. Không sửa mảng cho "tiện", báo lỗi để gia sư thấy mình chọn nhầm.
- Mode `all` — `selected` giữ `null`, dù client gửi kèm mảng. Đừng lưu mảng chết.
- `key.startsWith('assignments/')` — đúng prefix bài 07. Key `submissions/...` hoặc key tuyệt đối `https://` bị từ chối. Đây không thay presign: presign đã chặn học sinh xin folder `assignments`; nhánh này chặn gia sư dán key của folder khác vào đề.
- `createdById: user.id` — không lấy từ body.
- `save` — insert. Repository bọc `Repository<AssignmentEntity>`, không QueryBuilder ở service.

`listForClass(classId, user)`: chủ lớp hoặc thành viên mới được xem. Trả các bài của lớp, sắp `dueAt ASC`. Với học sinh, lọc bằng `isAssignee` sau khi tải các bài của lớp (số bài một lớp nhỏ). Đừng lọc `selected` bằng SQL mơ hồ ở bài này; vòng `isAssignee` dùng đúng một luật.

**Kết quả mong đợi:** Chưa cần UI. `POST` hạn hôm qua → 400 "Hạn chót phải ở tương lai". `selectedStudentIds` có id lớp khác → 400 "Có học sinh không thuộc lớp". Key `submissions/a.jpg` → 400.

**Ý nghĩa:** Ba kiểm tra này là biên giới giữa các lớp và giữa các folder file. Thiếu một cái là lộ đề hoặc gắn nhầm bài nộp của học sinh thành đề.

```bash
git add api/src/modules/assignments
git commit -m "bai-11 buoc-4: service tao bai"
```

### Bước 5: Controller

**Mục đích:** Gắn URL, không thêm luật.

```typescript
@Controller('assignments')
export class AssignmentsController {
  constructor(private readonly assignments: AssignmentsService) {}

  @Post()
  @Roles('tutor')
  create(@Body() dto: CreateAssignmentDto, @CurrentUser() user: AuthUser) {
    return this.assignments.create(dto, user);
  }

  @Get('class/:classId')
  list(
    @Param('classId', ParseIntPipe) classId: number,
    @CurrentUser() user: AuthUser,
  ) {
    return this.assignments.listForClass(classId, user);
  }

  @Get(':id')
  detail(@Param('id', ParseIntPipe) id: number, @CurrentUser() user: AuthUser) {
    return this.assignments.detail(id, user);
  }
}
```

Giải thích từng dòng:

- `@Controller('assignments')` — URL `/api/assignments` vì prefix `api`.
- `POST /` — tạo. `@Roles('tutor')` chặn học sinh trước service. Service vẫn kiểm chủ lớp.
- `GET class/:classId` — danh sách của một lớp. Khai báo `class/:classId` **trước** `@Get(':id')`, không thì chuỗi `class` bị `ParseIntPipe` của `:id` từ chối.
- `GET :id` — chi tiết. `detail` với học sinh: `isAssignee` false thì 403, không trả đề của nhóm khác. Gia sư chủ lớp thấy đủ, kể cả `selectedStudentIds`. Học sinh không cần thấy danh sách id bạn khác; `detail` cho student có thể bỏ field đó trước khi trả. Làm vậy trong service, không làm trong controller bằng cách xóa field sau return... service trả DTO đã cắt là sạch hơn. Bản tối thiểu: học sinh không được giao thì 403; được giao thì trả bài, có thể vẫn kèm mảng id. Bài này cắt mảng khi `user.role === 'student'` để khỏi lộ danh sách nhóm.

`PATCH /api/assignments/:id` sửa tiêu đề, mô tả, attachments, mode. Không sửa `classId`. Gia hạn riêng để bài 13. Sửa `dueAt` cả lớp được phép nếu hạn mới vẫn ở tương lai: đó là gia hạn chung, viết trong `update`.

**Kết quả mong đợi:** Cookie chủ lớp, `POST /api/assignments` hợp lệ → `{ data: { id, assigneeMode, dueAt } }`. Học sinh trong lớp, mode `all`, `GET /api/assignments/class/1` thấy bài. Học sinh lớp khác → 403 trên `GET :id`. Mode `selected` không chứa học sinh A: A gọi `GET :id` → 403.

**Ý nghĩa:** Một bài có hai cửa xem. Cửa danh sách và cửa chi tiết đều đi qua `isAssignee` với học sinh, để khỏi sót một route.

```bash
git add api/src/modules/assignments/assignments.controller.ts api/src/modules/assignments/assignments.module.ts
git commit -m "bai-11 buoc-5: controller assignments"
```

### Bước 6: Form giao bài trong tab lớp

**Mục đích:** Gia sư đứng trong lớp, upload đề, chọn cả lớp hoặc vài học sinh, gửi ISO.

Trong tab Bài tập của trang lớp (placeholder bài 05), dialog client:

- Tiêu đề, mô tả.
- Input file nhiều file. Với mỗi file, `uploadFile(file, 'assignments')` từ bài 07, giữ `{ key, name: file.name, contentType: file.type }`. Ảnh thì hiện `publicUrl` để xem trước; lúc POST chỉ gửi `key`, `name`, `contentType`.
- `datetime-local` cho hạn, gửi `new Date(value).toISOString()`.
- Radio "Cả lớp" / "Chọn học sinh". Danh sách checkbox lấy từ API thành viên bài 05. Mode `all` thì không gửi `selectedStudentIds`.

`useMutation` POST `/api/assignments` với `credentials: 'include'`. Lỗi hiện `body.error.message`. Thành công thì `invalidateQueries({ queryKey: ['assignments', classId] })` và đóng dialog.

Danh sách tab: `useQuery` key `['assignments', classId]`, `GET /api/assignments/class/${classId}`. Mỗi dòng: tiêu đề, hạn `toLocaleString('vi-VN', { timeZone: 'Asia/Ho_Chi_Minh' })`, chữ "Cả lớp" hoặc "Một số học sinh". Hạn trong vòng 24 giờ tới thì thêm class chữ đỏ. Thống kê "đã nộp / chưa nộp" chưa có bảng nộp — để bài 12. Bấm một bài sang `/tutor/assignments/[id]`, trang đó hiện đề; màn chấm là bài 13.

**Kết quả mong đợi:** Giao bài cả lớp, thấy trên tab. Giao cho hai học sinh: học sinh thứ ba đăng nhập không thấy bài trong danh sách lớp. Upload hai ảnh, preview hiện, DB lưu key bắt đầu bằng `assignments/`. Chọn hạn hôm qua trên form (nếu trình duyệt cho) thì server trả câu "Hạn chót phải ở tương lai".

**Ý nghĩa:** Form nằm trong tab lớp vì gia sư giao bài khi đang đứng trong lớp, không phải từ một menu tách khỏi ngữ cảnh lớp.

```bash
git add web/src/app/tutor/classes web/src/components/assignments
git commit -m "bai-11 buoc-6: form giao bai"
```

`git tag bai-11` khi các mục dưới đúng.

## Tiêu chí hoàn thành

- [ ] Giao cả lớp và giao một nhóm đều được.
- [ ] Nhiều file đề, preview ảnh, key lưu trong JSONB.
- [ ] `dueAt` quá khứ → 400.
- [ ] Id ngoài lớp trong `selectedStudentIds` → 400.
- [ ] Học sinh không được giao thì không thấy bài ở danh sách và ở chi tiết.

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-11.md`](./tra-loi/bai-11.md).

```bash
git add docs/tra-loi/bai-11.md
git commit -m "bai-11 buoc-7: tra loi cau hoi"
```

1. Vì sao `selectedStudentIds` là JSONB trên `assignments` chứ không phải bảng nối ngay từ đầu? Khi nào bài 24 nên đổi?
2. Mode `all` mà vẫn lưu mảng id thì danh sách đó sẽ sai vào lúc nào?
3. Không kiểm "id thuộc lớp" thì học sinh lớp khác thấy gì, và gia sư lớp này vô tình làm gì?
4. `isAssignee` sẽ được gọi ở những cửa nào từ bài 12 và bài 14, ngoài `GET` chi tiết?
