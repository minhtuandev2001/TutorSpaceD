# Bài 01 – Khởi tạo dự án

**Mục tiêu:** dựng hai ứng dụng chạy cạnh nhau, chưa có database (database là bài 02):

```
  Trình duyệt
       │  http://localhost:3000          (trang Next.js)
       │  http://localhost:3000/api/...  (cùng origin)
       ▼
  web/  Next.js 15  ──rewrite /api/:path*──►  api/  NestJS 11 (ESM)
  cổng 3000                                  cổng 3001, prefix /api
  không đụng database                        ValidationPipe toàn cục
```

- **`web/`:** giao diện. App Router, Tailwind, shadcn/ui. Không giữ mật khẩu database, không giữ `JWT_SECRET`.
- **`api/`:** backend NestJS, package ESM (`"type": "module"`). Mọi luật nghiệp vụ các bài sau nằm ở đây.

Bài này chia hai file vì phần thực hành dài:

- File này: lý thuyết, bước 1 đến bước 4 (công cụ và `web/`).
- [bai-01-khoi-tao-du-an01.md](./bai-01-khoi-tao-du-an01.md): bước 5 đến hết (`api/`, rewrite, CI, câu hỏi).

---

## Phần 1 – Lý thuyết

### 1.1. Hai process, hai việc

TutorSpaceD không phải một project Next.js "ôm" hết. Sau bài này repo có hai chương trình Node chạy độc lập:

| | `web/` | `api/` |
| --- | --- | --- |
| Framework | Next.js 15, App Router | NestJS 11 |
| Cổng dev | 3000 | 3001 |
| Việc của nó | Vẽ trang, form, layout | HTTP API, về sau là SQL, auth, hàng đợi, Socket.io |
| Được đụng database? | Không | Có, từ bài 02 |

> Web chỉ vẽ và chuyển `/api/*` sang Nest. Mọi luật nghiệp vụ nằm trong Nest — process chạy lâu, không phải hàm gắn vào vòng đời của trang.

Hai cổng vì hai process. Cổng 3000 là trang. Cổng 3001 là API. Gộp một cổng thì bạn không biết request chết ở UI hay ở backend.

### 1.2. Vì sao không viết API bằng Route Handler của Next.js?

Route Handler (file `route.ts` trong App Router) gắn API vào vòng đời request của framework UI. Với TutorSpaceD điều đó vướng ở ba chỗ, và cả ba sẽ xuất hiện trong các bài sau:

- **Socket.io** cần bọc server HTTP tùy chỉnh và giữ kết nối mở. Route Handler không phải chỗ đứng của một WebSocket server.
- **Worker BullMQ** (email, sinh buổi học) là process chạy nền, không gắn với một request trang.
- **Auth và database** bị trộn với component. Một file vừa render JSX vừa mở SQL thì rất khó review "ai được sửa lớp này".

Nest tách sẵn module, controller, guard, pipe. Học khung đó từ bài đầu thì không phải bóc API ra khỏi Next sau khi sản phẩm đã phình.

### 1.3. ESM: `"type": "module"` và đuôi `.js`

API dùng **ES module**, không dùng CommonJS (`require`). Trong `api/package.json` có `"type": "module"`. Hệ quả bạn sẽ gặp suốt khóa học:

- Node đọc mọi file `.js` (kể cả thư mục `dist/` sau khi build) bằng `import` / `export`.
- `tsconfig` của Nest để `"module": "nodenext"` và `"moduleResolution": "nodenext"`. TypeScript **không sửa** chuỗi import khi biên dịch. Đường dẫn bạn viết là đường dẫn Node sẽ mở lúc chạy.
- Import **file nội bộ** phải ghi đuôi `.js`, kể cả khi file nguồn là `.ts`: `import { AppModule } from './app.module.js'`. Sau build, file thật là `dist/app.module.js`. Node ở chế độ ESM **không đoán đuôi**. Viết `'./app.module'` thì lúc chạy báo `ERR_MODULE_NOT_FOUND`.
- Import **package** (`@nestjs/common`, `typeorm`…) không thêm đuôi. Đó là tên gói, không phải file trong `src/`.
- **Top-level await** hợp lệ: `await bootstrap();` viết thẳng ngoài hàm, vì file là ES module.

> TypeScript đủ thông minh để, khi kiểm tra kiểu, hiểu `./app.module.js` ứng với `app.module.ts`. Bạn viết đuôi của file **sau khi build**.

`web/` là project Next.js riêng. Next có cách đóng gói của nó. Quy ước đuôi `.js` ở bài này áp cho `api/`, không áp cho import trong `web/src`.

### 1.4. Rewrite: trình duyệt nói chuyện với một origin

Cookie httpOnly (bài 03) gắn với **host** đã đặt nó. Nếu trang ở `localhost:3000` mà JavaScript gọi thẳng `localhost:3001`, đó là hai origin: CORS, và cookie không tự đi theo cách bạn tưởng.

Cách làm của dự án:

```
Trình duyệt  →  http://localhost:3000/api/health
Next rewrite →  http://localhost:3001/api/health
```

Prefix toàn cục của Nest cũng là `api`. URL công khai và URL Nest **trùng path**. Rewrite chỉ đổi host, không đổi đường dẫn. Vì response đi qua Next, trình duyệt thấy cookie thuộc host của trang.

`API_INTERNAL_URL` là địa chỉ Nest mà **process Next** dùng (rewrite, và từ bài 03 là `fetch` trong Server Component). Biến này không có tiền tố `NEXT_PUBLIC_`, nên không bị đóng vào bundle trình duyệt. `NEXT_PUBLIC_WS_URL` thì có tiền tố đó: Socket.io sau này **không** đi qua rewrite, trình duyệt phải biết host API.

### 1.5. ValidationPipe bật từ bài đầu

Mọi body JSON các bài sau đi qua một pipe toàn cục:

- `whitelist: true` — field không khai báo trong DTO bị bỏ.
- `forbidNonWhitelisted: true` — field lạ làm request bị từ chối, không âm thầm bỏ qua.
- `transform: true` — ép kiểu theo DTO (chuỗi query `"3"` có thể thành số khi DTO khai báo số).

Bật ngay từ bài 01 để không có giai đoạn "API nhận đại object". Bài 03 viết DTO đăng ký thì pipe này đã đứng sẵn.

### 1.6. CI build cả hai app

GitHub Actions chạy lint và build `web/` rồi `api/`. API hỏng mà job UI vẫn xanh là CI nói dối: sản phẩm là hai process. Hai lệnh, cùng một workflow.

---

## Phần 2 – Thực hành

Đứng ở **gốc repo** `TutorSpaceD` (folder đã có `docs/`). Bạn cần hai terminal khi chạy app: một cho `web/`, một cho `api/`. Dừng process bằng **Ctrl+C**.

Tự gõ lệnh và code. Đọc giải thích trước khi gõ dòng tiếp theo.

---

### Bước 1: Kiểm tra công cụ

**Mục đích:** chắc máy có Node 20 trở lên và Git, trước khi scaffold hai project.

```bash
node -v
git --version
```

Giải thích từng tham số:

- **`node`**
  Chương trình Node.js, runtime sẽ chạy cả Next.js lẫn NestJS. Không có Node thì `npx` ở các bước sau không chạy được.

- **`-v`**
  Cờ in số phiên bản đang cài. Dòng in ra phải là `v20` hoặc cao hơn. Next.js 15 và NestJS 11 đều cần Node hiện đại; Node 18 sẽ lỗi lúc cài hoặc lúc build, và lỗi đó khó đọc hơn là một dòng version sai ngay từ đầu.

- **`git`**
  Chương trình Git. Mỗi bước của bài có một commit, để bạn quay lại đúng chỗ khi bước sau làm hỏng.

- **`--version`**
  In phiên bản Git. Chỉ cần lệnh chạy được và in một số phiên bản. Không cần một bản Git cụ thể cho các bài này.

**Kết quả mong đợi:** dòng đầu dạng `v20.x` hoặc `v22.x`. Dòng sau dạng `git version 2.x`.

**Ý nghĩa:** hai công cụ này là nền. Thiếu một trong hai thì dừng lại cài, đừng scaffold rồi mới phát hiện.

```bash
git add docs/bai-01-khoi-tao-du-an.md docs/tra-loi/bai-01.md
git commit -m "bai-01 buoc-1: them tai lieu bai khoi tao"
```

(Nếu bạn chưa muốn commit tài liệu ở bước này, vẫn đọc tiếp. Các bước sau commit code bạn tạo.)

---

### Bước 2: Tạo frontend Next.js

**Mục đích:** sinh project `web/` bằng TypeScript, Tailwind, App Router, mã nguồn nằm trong `src/`.

Từ gốc `TutorSpaceD`:

```bash
npx create-next-app@latest web --ts --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm --no-turbopack
```

Giải thích từng tham số:

- **`npx`**
  Chạy một gói npm ngay, không cần `npm install -g` trước. Gói được tải về cache rồi thực thi. Lần sau cùng phiên bản sẽ nhanh hơn vì cache còn.

- **`create-next-app@latest`**
  Bộ tạo dự án Next.js, lấy bản mới nhất trên registry. `@latest` tránh tình trạng máy bạn còn một bản CLI cũ tạo ra cấu trúc Pages Router.

- **`web`**
  Tên folder được tạo. UI đứng cạnh `docs/` và, ở bước 5, cạnh `api/`. Không để Next chiếm gốc repo, vì gốc còn `docker-compose.yml` (bài 02) và workflow CI.

- **`--ts`**
  Scaffold bằng TypeScript. Cả `web/` và `api/` dùng một ngôn ngữ, để kiểu `role` hay kiểu DTO không bị viết hai kiểu khác nhau khi bạn đọc code hai bên.

- **`--tailwind`**
  Bật Tailwind CSS ngay trong scaffold. Bài này chốt style một lần; các màn sau chỉ thêm class, không cài lại hệ thống CSS.

- **`--eslint`**
  Gắn ESLint. CI ở cuối bài chạy `npm run lint`. Không có ESLint thì job đó không có lệnh để chạy.

- **`--app`**
  Dùng App Router: thư mục `src/app/`, file `page.tsx`, `layout.tsx`. Khóa học không dùng Pages Router (`pages/`).

- **`--src-dir`**
  Đặt mã trong `web/src/` thay vì rải `app/` ở gốc `web/`. `package.json` và `next.config.ts` ở gốc `web/`; code giao diện nằm một chỗ, dễ đối chiếu với `api/src/`.

- **`--import-alias`** và **`"@/*"`**
  Khai báo alias. `@/components/ui/button` trỏ vào `web/src/components/ui/button`. Import dài `../../components/...` dễ gãy khi bạn chuyển file sang folder khác.

- **`--use-npm`**
  Cài dependency bằng npm, cùng họ với `api/`. Trộn yarn ở web và npm ở api thì lockfile và CI lệch nhau.

- **`--no-turbopack`**
  Dev server dùng bundler mặc định của bản scaffold này, không bật Turbopack. Một đường chạy ổn định cho cả khóa học; đổi bundler giữa chừng làm log lỗi khác đi, khó đối chiếu với bài.

**Kết quả mong đợi:** folder `web/` với `package.json`, `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/globals.css`. Lệnh kết thúc không báo lỗi đỏ.

**Ý nghĩa:** `web/` là một package Node riêng, có `node_modules` riêng. Nó không import được file trong `api/src`. Ranh giới đó là cố ý: UI không mở database.

```bash
git add web
git commit -m "bai-01 buoc-2: tao web bang create-next-app"
```

`web/node_modules/` và `web/.next/` không vào commit nhờ `.gitignore` ở gốc repo. Kiểm tra bằng `git show --stat HEAD`: không có dòng `node_modules`.

---

### Bước 3: Nền tối, chữ Geist

**Mục đích:** chốt mặt giao diện trước khi viết tính năng. Mọi trang sau kế thừa nền và font từ layout gốc.

Mở `web/src/app/layout.tsx`. `create-next-app` đã gắn font Geist. Giữ phần import font. Thêm class nền tối lên thẻ `<body>`. Phần còn lại của file (metadata, thẻ `<html>`) giữ như scaffold vừa sinh. Thân `<body>` trông như sau:

```tsx
<body className={`${geistSans.variable} ${geistMono.variable} antialiased bg-black text-neutral-100`}>
  {children}
</body>
```

Nếu tên biến font trong file của bạn khác `geistSans` / `geistMono`, dùng đúng tên biến mà scaffold đã khai báo. Đừng đổi sang font khác.

Giải thích từng dòng:

- **`<body className={...}>`**
  Mọi trang trong App Router được bọc bởi layout gốc, nên class ở `<body>` áp cho toàn bộ ứng dụng. Đặt nền ở từng `page.tsx` thì trang mới hay quên, và lúc chuyển trang sẽ nháy màu.

- **`${geistSans.variable} ${geistMono.variable}`**
  Hai biến CSS mà `next/font` tạo ra. Geist là font mặc định của scaffold, hỗ trợ tiếng Việt, đúng hướng giao diện tối giản của dự án. Geist Mono dành cho mã lớp, mã tham gia, và các chỗ cần chữ đều độ rộng.

- **`antialiased`**
  Class Tailwind bật khử răng cưa cho chữ. Trên nền đen, chữ không khử răng cưa bị xám và gồ. Đây là class có sẵn, không phải CSS bạn tự viết.

- **`bg-black text-neutral-100`**
  Nền đen, chữ gần trắng. `neutral-100` dịu hơn trắng tinh `#fff`, đỡ chói khi đọc danh sách lớp. Các bài sau dùng cùng cặp này, không sơn lại giữa chừng.

- **`{children}`**
  Chỗ Next nhét nội dung của từng trang. Xóa dòng này thì mọi route trắng. Layout chỉ bọc, không thay thế trang con.

Mở `web/src/app/globals.css`. Giữ các chỉ thị Tailwind (`@import "tailwindcss"` hoặc `@tailwind` tùy bản scaffold). Không thêm framework CSS thứ hai.

Sửa `web/src/app/page.tsx` thành một trang tối giản để bạn thấy nền đã ăn. Tự gõ:

```tsx
export default function HomePage() {
  return (
    <main className="mx-auto flex min-h-screen max-w-lg flex-col justify-center gap-3 px-6">
      <p className="text-sm text-neutral-400">TutorSpaceD</p>
      <h1 className="text-3xl font-semibold tracking-tight">Gia sư và lớp học</h1>
      <p className="text-neutral-300">
        Giao diện ở cổng 3000. API sẽ ở cổng 3001, bước sau.
      </p>
    </main>
  );
}
```

Giải thích từng dòng:

- **`export default function HomePage()`**
  App Router coi default export của `page.tsx` là UI của route `/`. Tên hàm không quan trọng với Next; đặt `HomePage` để bạn đọc file biết đây là trang chủ, không phải một component con.

- **`<main className="mx-auto ...">`**
  `mx-auto` và `max-w-lg` canh cột hẹp giữa màn hình, đúng kiểu trang giới thiệu. `min-h-screen` kéo nền đen xuống hết viewport; thiếu nó thì phần dưới màn hình có thể lộ màu nền của trình duyệt.

- **`flex flex-col justify-center gap-3 px-6`**
  Xếp dọc, căn giữa theo chiều dọc, khoảng cách đều giữa ba dòng chữ, và chừa mép ngang trên điện thoại. Đây là layout của riêng trang chủ, không nhét vào `layout.tsx` vì các trang sau (đăng nhập, danh sách lớp) căn khác.

- **`<p className="text-sm text-neutral-400">TutorSpaceD</p>`**
  Dòng nhỏ, màu nhạt hơn tiêu đề, đóng vai nhãn sản phẩm. `text-neutral-400` vẫn đọc được trên nền đen; đừng dùng `text-neutral-700` vì gần như mất chữ.

- **`<h1 className="text-3xl font-semibold tracking-tight">`**
  Tiêu đề một lần trên trang. `tracking-tight` kéo chữ lại một chút, hợp font Geist ở cỡ lớn. Không dùng `h1` cho từng thẻ lớp ở các bài sau; mỗi trang một `h1`.

- **Đoạn `<p>` cuối**
  Nhắc bạn hai cổng, để khi mở trình duyệt không tưởng trang này đã là API. Câu chữ hiển thị cho người học, không phải cho người dùng cuối của sản phẩm. Bạn được đổi câu, miễn là trang vẫn nền tối.

Chạy:

```bash
cd web
npm run dev
```

**Kết quả mong đợi:** terminal in `Local: http://localhost:3000`. Mở URL đó thấy nền đen, chữ sáng, font Geist. Ctrl+C khi xem xong nếu bạn cần terminal; hoặc để nguyên và dùng terminal khác cho các bước sau.

**Ý nghĩa:** layout gốc là chỗ duy nhất quyết định nền và font. Trang con chỉ lo nội dung. Bài 03 thêm form đăng nhập thì không phải chọn lại màu.

```bash
cd ..
git add web/src
git commit -m "bai-01 buoc-3: nen toi va font geist"
```

`cd ..` đưa bạn về gốc repo trước khi commit, để đường dẫn `web/src` đúng. Nếu bạn vẫn đứng trong `web/`, thì `git add src` cũng được, miễn là Git root là TutorSpaceD chứ không phải một repo lồng trong `web/`.

---

### Bước 4: Cài shadcn/ui

**Mục đích:** copy sáu component sẽ dùng lại ở form, thẻ lớp, và hộp thoại. Chúng nằm trong repo, không phải dependency đóng hộp.

Trong `web/`:

```bash
cd web
npx shadcn@latest init
npx shadcn@latest add button card input label dialog badge
```

Khi `init` hỏi, chọn style **Neutral** và **CSS variables**. Các câu hỏi khác (đường dẫn `src/components`, alias `@`) nhận đúng gợi ý mà CLI đưa, vì chúng khớp `--src-dir` và alias ở bước 2.

Giải thích từng tham số:

- **`npx shadcn@latest`**
  CLI shadcn/ui, bản mới nhất. Nó không những cài npm package; nó **ghi file** vào `src/components/ui/`. Bạn sở hữu file đó và sửa được. Khác Ant Design hay MUI: những thư viện đó nằm trong `node_modules`, muốn đổi nút thì viết đè CSS của họ.

- **`init`**
  Tạo `web/components.json` và bổ sung biến màu vào CSS. Các lệnh `add` sau đọc `components.json` để biết file đặt ở đâu. Chạy `add` khi chưa `init` thì CLI không biết gốc project.

- **`add`**
  Copy mã từng component vào `src/components/ui/`. Mỗi tên phía sau là một file. Bạn có thể thêm component khác ở bài sau bằng cùng lệnh `add`.

- **`button` `card` `input` `label` `dialog` `badge`**
  Đồ dùng của các màn sắp tới: nút và ô nhập (đăng ký), thẻ (danh sách lớp), nhãn form, cửa sổ tạo lớp, nhãn trạng thái. Cài một lần ở bài 01 để bài 03 không bị ngắt quãng bởi việc chọn thư viện UI.

Sửa `web/src/app/page.tsx`, thêm import và một nút dưới đoạn mô tả. Giữ nguyên phần còn lại của trang:

```tsx
import { Button } from '@/components/ui/button';

export default function HomePage() {
  return (
    <main className="mx-auto flex min-h-screen max-w-lg flex-col justify-center gap-3 px-6">
      <p className="text-sm text-neutral-400">TutorSpaceD</p>
      <h1 className="text-3xl font-semibold tracking-tight">Gia sư và lớp học</h1>
      <p className="text-neutral-300">
        Giao diện ở cổng 3000. API sẽ ở cổng 3001, bước sau.
      </p>
      <Button>Vào học</Button>
    </main>
  );
}
```

Giải thích từng dòng mới:

- **`import { Button } from '@/components/ui/button'`**
  Alias `@/` trỏ vào `web/src`, nên đường dẫn này là file CLI vừa copy. Nếu import từ một package tên `shadcn` thì bạn đã hiểu sai mô hình: không có package đó. Component là source trong repo.

- **`<Button>Vào học</Button>`**
  Nút mặc định của shadcn. Nó đã có style riêng (nền sáng, chữ tối, bo góc). Đặt trên nền đen của trang để bạn thấy component và trang cùng một hệ, không phải một nút trình duyệt trần. Bài 03 sẽ gắn `onClick` và `type="submit"`. Bây giờ nút chưa cần làm gì.

`npm run dev` vẫn chạy thì lưu file là trang tự tải lại. Nếu đã tắt, `npm run dev` lại trong `web/`.

**Kết quả mong đợi:** trang chủ nền đen, có nút "Vào học" theo style shadcn (không phải nút xám mặc định của trình duyệt). Trong `web/src/components/ui/` có `button.tsx`, `card.tsx`, `input.tsx`, `label.tsx`, `dialog.tsx`, `badge.tsx`.

**Ý nghĩa:** UI kit của dự án là mã bạn đọc được. Khi bài sau cần nút nguy hiểm (xóa lớp), bạn sửa variant trong file `button.tsx` hoặc dùng variant có sẵn, không fork cả một thư viện.

```bash
cd ..
git add web
git commit -m "bai-01 buoc-4: cai shadcn button card input label dialog badge"
```

---

**Tiếp theo:** NestJS, đuôi `.js`, rewrite `/api`, và CI nằm ở [bai-01-khoi-tao-du-an01.md](./bai-01-khoi-tao-du-an01.md).
