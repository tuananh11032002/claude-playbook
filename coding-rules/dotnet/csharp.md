# C# / .NET

> **Áp dụng cho:** mọi code C# (thư viện, worker, API, app). **Đọc kèm:** `../common/engineering.md`,
> `../common/presentation.md`. Viết API thì đọc thêm `../api/http-api.md` + `../api/aspnet-core.md`.

## CS-1. Ngoặc kiểu Allman
`{` và `}` nằm trên dòng riêng (quy ước .NET). Kết hợp PRE-6: không viết khối trên một dòng. Ngoại lệ được phép: auto-property
`{ get; set; }`, object/collection initializer ngắn vừa một dòng.

## CS-2. Thành viên `=>` (expression-bodied)
Chỉ dùng `=>` khi thân là **một biểu thức ngắn, không `await`, vừa một dòng**: property, `ToString`, ánh xạ ngắn, hàm chuyển
tiếp Task (CS-3). Có `await`, có nhiều bước, hoặc phải xuống dòng thì dùng thân `{ }`.

```csharp
// ✅
public bool IsExpired => ExpiresAt <= DateTimeOffset.UtcNow;

// ❌ có await, thân xuống dòng
public async Task<Order?> FindAsync(string id, CancellationToken ct) =>
    Map(await db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct));
```

## CS-3. Async / await
- Không dùng `.Result`, `.Wait()`, `.GetAwaiter().GetResult()`. Không dùng `ContinueWith` cho logic thường.
  Nếu bắt buộc chạy async trong ngữ cảnh đồng bộ (ví dụ code khởi động cũ), phải ghi comment lý do.
- Đặt tên hàm async có hậu tố `Async`.
- Được trả thẳng Task, không cần `async`/`await`, khi hàm chỉ chuyển tiếp lời gọi. **Trừ khi** trong hàm có `using`, `try` hoặc
  `catch`: lúc đó phải `await`.
  ```csharp
  // ✅ chỉ chuyển tiếp
  public Task<User?> GetAsync(string id, CancellationToken ct) => repo.GetAsync(id, ct);

  // ❌ db bị dispose khi query còn đang chạy
  public Task<User?> GetAsync(string id, CancellationToken ct)
  {
      using var db = factory.CreateDbContext();
      return db.Users.FindAsync([id], ct).AsTask();
  }
  ```
- `CancellationToken` nhận qua **tham số** (đặt tên `ct` hoặc `cancellationToken`, thống nhất trong dự án), truyền xuống mọi
  lời gọi async.
- Không `async void`, trừ event handler.
- Không dùng `Thread.Sleep` trong code async; dùng `await Task.Delay(…, ct)`.

## CS-4. Exception
- Bắt đúng loại: `catch (DbUpdateException)`, `catch (HttpRequestException)`. Tránh `catch (Exception)`, và **cấm** `catch { }` rỗng.
- Dùng exception filter để không nuốt huỷ:
  ```csharp
  catch (Exception ex) when (!ct.IsCancellationRequested)
  ```
- Ném lại bằng `throw;`. Không viết `throw ex;` vì mất stack trace. Bọc lỗi thì truyền `innerException`.
- Bỏ qua lỗi có chủ ý thì phải bắt đúng loại và ghi lý do:
  ```csharp
  // ❌ nuốt MỌI lỗi, trong khi ý đồ chỉ là bỏ qua trùng khoá
  catch { }

  // ✅
  catch (DbUpdateException ex) when (IsUniqueViolation(ex))
  {
      // Hai request cùng ghi một bản ghi: bản kia đã ghi rồi, coi như thành công.
  }
  ```

## CS-5. Collection và LINQ
- Chọn kiểu hợp với cách dùng: `Dictionary`/`HashSet` để tra cứu, `List` để duyệt. Trả về `IReadOnlyList<T>` khi không cho sửa.
- Không duyệt một `IEnumerable` nhiều lần (gọi `Count()` rồi `foreach`). Cần dùng lại thì `ToList()` một lần.
- Dùng vòng lặp khi rõ hơn LINQ. Không viết LINQ chỉ để trông "functional".
- Trình bày theo PRE-9.

## CS-6. Dependency Injection
- Inject qua constructor. Ưu tiên **primary constructor** (C# 12+). Nếu dùng constructor thường thì mỗi dòng một phép gán field.
  ```csharp
  // ❌
  _orders = orders; _payments = payments; _log = log;
  ```
- Lifetime đúng: không inject service Scoped (ví dụ `DbContext`) vào Singleton. Singleton cần DB thì dùng `IDbContextFactory`
  hoặc `IServiceScopeFactory`.
- Không dùng Service Locator: không gọi `GetRequiredService` trong code nghiệp vụ.
- Code đăng ký DI không chứa logic parse hay mapping. Tách ra extension method có tên rõ.
- Cấu hình dùng **Options pattern** (`IOptions<T>` hoặc class options đăng ký singleton), kiểm giá trị khi khởi động.

## CS-7. Nullability
- Bật `<Nullable>enable</Nullable>`. Tôn trọng chú thích nullable.
- Tránh toán tử `!` (null-forgiving). Nếu dùng thì ghi comment vì sao chắc chắn không null.
- Không kiểm null cho thứ mà kiểu dữ liệu đã đảm bảo khác null.
- Dùng `is null` / `is not null`, không dùng `== null`.

## CS-8. Pattern matching
`is null`, `is not null`, `is Order order` thì giữ. Gộp nhiều điều kiện vào một pattern (`is not { } x || …`,
`is Result.Ok { Value: var v }` lồng sâu) thì tách thành biến có tên và các `if` riêng.

```csharp
// ❌
if (item.ExpiresAt is not { } current || renewal.ValidUntil <= current) return Unchanged;

// ✅
var currentExpiry = item.ExpiresAt;
if (currentExpiry is null) return Unchanged;
if (renewal.ValidUntil <= currentExpiry) return Unchanged;
```

## CS-9. Kiểu dữ liệu
- DTO và giá trị bất biến dùng `record`. Record có trên ~4 tham số thì mỗi tham số một dòng.
- `switch` expression: mỗi nhánh một dòng.
- Thời gian dùng `DateTimeOffset` (UTC), không dùng `DateTime.Now`. Code cần test thời gian thì inject `TimeProvider`.
- Tiền tệ dùng `decimal` hoặc `long` theo đơn vị nhỏ nhất, không dùng `double`.

## CS-10. EF Core (khi dự án dùng EF Core)
- Query chỉ đọc thì dùng `AsNoTracking()`. Chỉ lấy cột cần bằng `Select` projection.
- SQL tay dùng `FromSql($"…")` hoặc `SqlQuery` có tham số. **Cấm** nối chuỗi vào `FromSqlRaw` hoặc `ExecuteSqlRaw`.
- Tránh N+1: `Include` có chủ đích, hoặc projection.
- Cập nhật hay xoá hàng loạt dùng `ExecuteUpdateAsync` / `ExecuteDeleteAsync`.
- Migration theo kiểu expand/contract: chỉ thêm, không xoá hay đổi tên cột trong cùng một lần deploy (xem API-15).
- Concurrency: dùng concurrency token (rowversion/revision) cho bản ghi có thể bị sửa đồng thời.

## CS-11. Công cụ
- `.editorconfig` bật những gì Roslyn kiểm được, gồm:
  - `csharp_new_line_before_open_brace = all`
  - `csharp_prefer_braces = when_multiline`
  - `csharp_style_expression_bodied_methods = when_on_single_line`
  - `dotnet_style_prefer_is_null_check_over_reference_equality_method = true`

  Cảnh báo khi build: `EnforceCodeStyleInBuild`.
- **Lưu ý:** `dotnet format whitespace` **không** sửa được PRE-6. Nó bỏ qua `catch { …; }` mà lại bung `{ get; set; }` thành nhiều
  dòng. Phần đó phải sửa tay.
