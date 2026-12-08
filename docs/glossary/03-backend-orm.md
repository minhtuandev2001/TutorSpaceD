# 03 — Backend: NestJS, TypeORM & kiến trúc code

> Mục lục: [Module & Controller](#1) • [Guard, Pipe, Filter](#2) • [ORM](#3) • [Entity](#4) • [Repository](#5) • [QueryBuilder](#6) • [Migration](#7) • [Service Layer](#8) • [DTO & Validation](#9) • [BullMQ & Redis](#10)

Backend là ứng dụng **NestJS** trong folder `api/`. Next.js (`web/`) không có Route Handler nghiệp vụ và không kết nối database.

**ESM:** `api/package.json` có `"type": "module"`, `tsconfig` dùng `nodenext`. Import file trong dự án phải có đuôi `.js` (`import { X } from './x.js'`), dù nguồn là `.ts`. Import từ `node_modules` không thêm đuôi.

## 1. Module & Controller {#1}

Nest gom một phân hệ thành **module**: khai báo controller nào, service nào, entity nào được phép inject.

```
api/src/modules/classes/
├── classes.module.ts
├── classes.controller.ts      ← HTTP
├── classes.service.ts         ← luật nghiệp vụ
├── class.repository.ts        ← SQL
├── dto/create-class.dto.ts
└── entities/class.entity.ts
```

Controller map URL + method. Prefix toàn cục là `api` (đặt trong `main.ts`), nên method dưới đây là `GET /api/classes`.

```typescript
@Controller('classes')
@UseGuards(JwtAuthGuard, RolesGuard)
export class ClassesController {
  constructor(private readonly classes: ClassesService) {}

  @Get()
  findAll(@CurrentUser() user: AuthUser) {
    return this.classes.findAllFor(user);
  }

  @Post()
  @Roles('tutor')
  create(@Body() dto: CreateClassDto, @CurrentUser() user: AuthUser) {
    return this.classes.create(dto, user.id);
  }
}
```

Giá trị `return` đi qua interceptor và thành `{ data: ... }`. Controller không gọi `Response.json` tay.

## 2. Guard, Pipe, Filter {#2}

Ba cổng của Nest, mỗi cổng một việc:

| Cổng | Chạy khi nào | Việc trong dự án |
|---|---|---|
| **Pipe** (`ValidationPipe`) | Trước khi vào method | DTO sai → 400. Field lạ bị loại (`whitelist`) |
| **Guard** | Trước controller | `JwtAuthGuard`: chưa đăng nhập → 401. `RolesGuard`: sai vai trò → 403 |
| **Exception filter** | Khi có lỗi | Mọi lỗi thành `{ error: { message, code } }` |

**Guard không thay service.** `RolesGuard` chỉ trả lời "có phải gia sư không". "Có phải gia sư **của lớp này** không" nằm trong service.

Route công khai (`/auth/login`, `/health`) gắn `@Public()` để guard toàn cục bỏ qua.

**Middleware của Next** (`web/src/middleware.ts`) chỉ redirect trang `/tutor`, `/student` khi thiếu cookie. Nó không phải nơi kiểm tra quyền API.

## 3. ORM {#3}

**ORM (Object-Relational Mapping)** = viết class TypeScript cho bảng, thay vì viết SQL rời ở mọi nơi. "Bảng users" thành `UserEntity`.

**Dự án dùng TypeORM 0.3**, đăng ký bằng `TypeOrmModule.forRoot` trong `AppModule`. `synchronize: false`. Truy vấn phức tạp đi qua QueryBuilder trong repository (mục 6).

## 4. Entity {#4}

Class mô tả **1 bảng**. Mỗi thuộc tính = 1 cột:

```typescript
@Entity({ name: 'classes' })
export class ClassEntity {
  @PrimaryGeneratedColumn() id: number;

  @Column({ type: 'varchar', length: 120 })
  name: string;

  @Column({ type: 'varchar', length: 20 })  // token màu: blue, cyan...
  color: string;

  @ManyToOne(() => UserEntity, (u) => u.classes)
  @JoinColumn({ name: 'teacher_id' })
  teacher: UserEntity;

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;
}
```

**Trong dự án:** `ClassEntity` là bảng `classes` — tên, màu, gia sư chủ nhiệm. Entity để trong module sở hữu nó; `TypeOrmModule.forFeature([ClassEntity])` để repository được inject.

## 5. Repository {#5}

Nơi **duy nhất** được viết QueryBuilder cho một bảng. Nest inject repository TypeORM vào class của mình — không kế thừa `@EntityRepository` (API đã bỏ).

```typescript
@Injectable()
export class ClassRepository {
  constructor(
    @InjectRepository(ClassEntity)
    private readonly repo: Repository<ClassEntity>,
  ) {}

  findMyClasses(teacherId: number) {
    return this.repo
      .createQueryBuilder('c')
      .where('c.teacherId = :id', { id: teacherId })
      .orderBy('c.createdAt', 'DESC')
      .getMany();
  }
}
```

Service nói *cần gì* ("lớp của thầy Minh"). Repository quyết định *lấy thế nào*. Đổi SQL không phải sửa service.

## 6. QueryBuilder {#6}

TypeORM ghép câu SQL từng mảnh — dùng khi `find()` không đủ (nhiều JOIN, điều kiện động, COUNT, CASE).

```typescript
this.repo.createQueryBuilder('s')              // 's' là bí danh bảng sessions
  .leftJoinAndMapOne('s.class', ClassEntity, 'c', 'c.id = s.classId')
  .where('s.startsAt BETWEEN :from AND :to', { from, to })   // :from là tham số — chống SQL injection
  .orderBy('s.startsAt', 'ASC')
  .getMany();
```

| Tình huống | Dùng |
|---|---|
| CRUD đơn giản | `repo.find()`, `findOne()` |
| JOIN nhiều bảng + điều kiện động + hàm SQL | **QueryBuilder** |

Luôn truyền giá trị qua `:param`. Không nối chuỗi SQL.

## 7. Migration {#7}

File mô tả thay đổi cấu trúc DB. CLI dùng `DataSource` riêng, không chạy qua server Nest:

```bash
# trong folder api/
npx typeorm migration:generate -d src/database/data-source.ts src/database/migrations/AddClassTable
npx typeorm migration:run -d src/database/data-source.ts
```

`data-source.ts` và `TypeOrmModule.forRoot` đọc **cùng** `DATABASE_URL` và cùng danh sách entity. Lệch hai nơi là migration sinh sai.

Migration là "git cho database": xem được ai sửa gì, rollback được khi sai.

## 8. Service {#8}

Luật nghiệp vụ nằm giữa controller và repository: "học sinh có thuộc lớp này không?", "hạn chót có ở tương lai không?", gọi vài repository, xếp job, bắn thông báo.

```
Controller (HTTP) → Service (luật) → Repository (SQL)
```

Service không biết status HTTP chi tiết — nó ném `ForbiddenException`, `ConflictException`. Filter dịch thành JSON. Nhờ vậy service test được bằng cách gọi hàm, không cần bật HTTP.

## 9. DTO & Validation {#9}

**DTO** là class mô tả body/query. **class-validator** gắn rule lên từng field. `ValidationPipe` chạy trước controller.

```typescript
export class CreateClassDto {
  @IsString()
  @MinLength(1)
  @MaxLength(120)
  name: string;

  @IsIn(['blue', 'cyan', 'amber', 'red', 'green', 'purple', 'pink', 'gray'])
  color: string;
}
```

Sai → 400, body không vào service. `whitelist: true` bỏ field không khai báo; `forbidNonWhitelisted: true` thì field lạ là lỗi (chặn client gửi `role`, `teacherId` để tự nâng quyền).

Form trên Next vẫn dùng **zod** (báo lỗi khi đang gõ). Hai schema không sinh từ một file — API mới là lớp phòng thủ thật. Đổi rule thì sửa DTO, đừng chỉ sửa zod.

## 10. BullMQ & Redis {#10}

**Redis** = kho trong RAM cho hàng đợi. **BullMQ** (gói `@nestjs/bullmq`) = xếp việc "chạy sau" hoặc chạy định giờ.

Trong API:

```typescript
@Injectable()
export class MailProducer {
  constructor(@InjectQueue('mail') private readonly mail: Queue) {}
}

@Processor('mail')
export class MailProcessor extends WorkerHost {
  async process(job: Job) { /* gửi email */ }
}
```

Process worker là Nest `ApplicationContext` (`api/src/worker.ts`), không dùng file `.mjs` ngoài framework. Dev: `npm run start:worker`. Production: container `worker` trên VPS, cùng image với API, lệnh khác.

**Trong dự án:**
- Job lặp: 30 phút trước buổi học → email nhắc.
- Job một lần: kết thúc buổi → xuất ảnh bảng trắng, upload R2.

Gửi email mất 1–2 giây. Xếp queue rồi trả response ngay; việc chạy nền, có retry.
