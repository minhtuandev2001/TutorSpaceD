# Bài 13 – Chấm bài (tiếp)

> Phần này nối [Bài 13 – phần 1](./bai-13-cham-bai.md). API đã ghi điểm. Phần này là trang chấm liên tục.

---

## Phần 2 – Thực hành (tiếp)

### Bước 4: Trang hai cột

**Mục đích:** Trái là danh sách board, phải là bài đang chấm. Ảnh vở xoay và phóng được trong trang, không tải ra ứng dụng khác.

`web/src/app/tutor/assignments/[id]/grade/page.tsx` là client, hoặc một component client do trang server nhúng. Query key `['assignment-board', assignmentId]` gọi `GET` board bài 12.

Cột trái: map các dòng, highlight dòng có `studentId` bằng người đang chấm. Badge theo `status`.

Cột phải khi đã có `submissionId`:

- Ảnh: `<img>` với `style={{ transform: \`rotate(${deg}deg) scale(${zoom})\` }}`. Nút xoay cộng 90. `onWheel` trên khung ảnh đổi `zoom` trong khoảng 1 đến 4, `preventDefault` để khỏi cuộn cả trang. Đây là CSS, không phải thư viện ảnh.
- Input điểm `type="number"` `min={0}` `max={10}` `step={0.1}`.
- `textarea` nhận xét.
- Upload file trả bằng `uploadFile(file, 'grades')`.
- Nút "Lưu" và nút "Lưu và chấm tiếp".

**Kết quả mong đợi:** Mở một bài có ảnh, xoay được, phóng bằng con lăn, ảnh không bắt buộc tải về.

**Ý nghĩa:** Vở chụp nghiêng. Thoát ra app xem ảnh là mất hàng đợi chấm.

```bash
git add web/src/app/tutor/assignments
git commit -m "bai-13 buoc-4: trang cham hai cot"
```

### Bước 5: Hàng đợi và cache

**Mục đích:** Một nút sang bài chưa chấm kế tiếp. Số "đã chấm / tổng" đổi ngay. PATCH lỗi thì số quay lại.

```tsx
const queue = useMemo(
  () => (board ?? []).filter((row) => row.submissionId && row.status !== 'graded').map((row) => row.submissionId as number),
  [board],
);
const [index, setIndex] = useState(0);
const currentId = queue[index] ?? null;

const grade = useMutation({
  mutationFn: async (input: { score: number; feedback: string; confirmEdit: boolean }) => {
    const res = await fetch(`/api/submissions/${currentId}/grade`, {
      method: 'PATCH',
      credentials: 'include',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(input),
    });
    const body = await res.json();
    if (!res.ok) throw new Error(body.error?.message ?? 'Không lưu được điểm');
  },
  onMutate: async () => {
    await queryClient.cancelQueries({ queryKey: ['assignment-board', assignmentId] });
    const previous = queryClient.getQueryData<BoardRow[]>(['assignment-board', assignmentId]);
    queryClient.setQueryData<BoardRow[]>(['assignment-board', assignmentId], (rows) =>
      (rows ?? []).map((row) => (row.submissionId === currentId ? { ...row, status: 'graded' } : row)),
    );
    return { previous };
  },
  onError: (_error, _input, context) => {
    if (context?.previous) queryClient.setQueryData(['assignment-board', assignmentId], context.previous);
  },
  onSuccess: async () => {
    await queryClient.invalidateQueries({ queryKey: ['assignment-board', assignmentId] });
  },
});
```

Giải thích từng dòng:

- `queue` — id bài nộp chưa `graded`, theo thứ tự board. Dòng chưa nộp không có `submissionId` nên không vào hàng. `index` không tăng sau khi lưu: `onMutate` đổi dòng hiện tại thành `graded`, filter bỏ dòng đó, người kế trượt vào đúng `index`. Tăng index thêm một lần sẽ nhảy cóc một học sinh.
- `mutationFn` — PATCH điểm. `confirmEdit` do nút quyết định, không hard-code false cho mọi lần lưu.
- `onMutate` — dừng refetch đang bay để nó khỏi ghi đè cache mình sắp sửa. Giữ `previous`. Đổi đúng dòng `currentId` thành `graded`.
- `return { previous }` — TanStack Query đưa object này vào `onError` làm `context`.
- `onError` — PATCH thất bại thì trả snapshot. Không trả thì tiến độ đứng ở số mới trong khi điểm không lưu.
- `onSuccess` — tải lại board từ server. Optimistic chỉ để số đổi ngay; server vẫn là nguồn sau khi đã 200.

Đếm: `const graded = (board ?? []).filter((row) => row.status === 'graded').length` và `const total = (board ?? []).filter((row) => row.submissionId).length`. Hiện `Đã chấm {graded}/{total}`. Mẫu số là số bài đã nộp, không phải sĩ số lớp. Người chưa nộp không nằm trong hàng đợi chấm.

Form theo `currentId`: `useEffect` reset điểm và nhận xét khi `currentId` đổi. Nếu dòng đã có `score` (sửa lại), điền sẵn.

Nút sửa bài người khác đã chấm gửi `confirmEdit: true`. Nút lưu thường gửi `false`. 409 hiện `error.message`.

**Kết quả mong đợi:** Ba bài đã nộp. Bấm "Lưu và chấm tiếp" ba lần, không về danh sách giữa chừng, tiến độ 1/3 rồi 2/3 rồi 3/3. Tắt mạng ở lần thứ hai: tiến độ không kẹt ở số mới, ô trạng thái trở lại chưa chấm, có câu lỗi. Điểm 8.5 trên form ra 8.5 trong API.

**Ý nghĩa:** Hàng đợi giảm số lần "lưu, ra ngoài, bấm người kế". Optimistic chỉ an toàn khi có đường trả cache.

```bash
git add web/src/app/tutor/assignments
git commit -m "bai-13 buoc-5: cham tiep va cap nhat cache"
```

`git tag bai-13` khi các mục dưới đúng.

## Tiêu chí hoàn thành

- [ ] Chấm ba bài liên tiếp bằng một nút, không reload cả trang.
- [ ] 8.5 lưu numeric và hiện lại là số.
- [ ] File trả ở folder `grades`.
- [ ] Hạn riêng một học sinh đổi `late` của đúng người đó.
- [ ] "Đã chấm x/y" đổi ngay khi lưu, và quay lại khi PATCH lỗi.

## Câu hỏi kiểm tra

Trả lời vào [`docs/tra-loi/bai-13.md`](./tra-loi/bai-13.md).

```bash
git add docs/tra-loi/bai-13.md
git commit -m "bai-13 buoc-6: tra loi cau hoi"
```

1. Vì sao đếm "chưa chấm" bằng `graded_at IS NULL` mà không bằng `score IS NULL`?
2. `numeric(4,1)` tránh lỗi nào của số thực nhị phân khi lưu 8.5? Driver `pg` trả chuỗi thì transformer làm gì?
3. `onMutate` đã sửa cache mà PATCH 409. `onError` phải làm gì với `previous`? Bỏ `onError` thì gia sư thấy gì?
4. Nút "Lưu" thường và nút "Sửa điểm" khác nhau ở field nào? Vì sao không luôn ghi đè?
