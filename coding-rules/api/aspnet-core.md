# ASP.NET Core Web API

> **Áp dụng cho:** backend API viết bằng ASP.NET Core (.NET 8+).
> **Đọc kèm:** `../common/*`, `../dotnet/csharp.md`, `http-api.md`. File này chỉ nói **cách làm trên ASP.NET Core** cho các quy
> tắc trong `http-api.md`.
> **Trạng thái:** viết mới 2026-12-01, chờ duyệt.

## NETAPI-1. Action mẫu
Action có thân `{ }` (CS-2), từng bước có tên (PRE-4), token huỷ là tham số (NETAPI-2):

```csharp
[HttpPost("")]
[ProducesResponseType<CreatedUserResponse>(StatusCodes.Status201Created)]
[ProducesResponseType<ErrorBody>(StatusCodes.Status400BadRequest)]
[ProducesResponseType<ErrorBody>(StatusCodes.Status409Conflict)]
public async Task<IResult> Create([FromBody] CreateUserRequest req, CancellationToken ct)
{
    var userId = await users.CreateAsync(req, ct);

    var metadata = new Dictionary<string, object>
    {
        ["email"] = req.Email,
        ["role"] = req.Role ?? "user"
    };

    await audit.RecordAsync(
        User.ToActor(),
        "user.create",
        userId,
        metadata,
        ct);

    return Results.Created($"/admin/users/{userId}", new CreatedUserResponse(userId));
}
```

```csharp
// ❌ cùng logic nhưng dồn nén
public async Task<IResult> Create([FromBody] CreateUserRequest req)
{
    var id = await users.CreateAsync(req, HttpContext.RequestAborted);
    await audit.RecordAsync(this.Auditor(), "user.create", id,
        new() { ["email"] = req.Email, ["role"] = req.Role ?? "user" }, HttpContext.RequestAborted);
    return Results.Created($"/admin/users/{id}", new { id });
}
```

## NETAPI-2. `CancellationToken` là tham số của action
ASP.NET tự gán token huỷ của request vào tham số kiểu `CancellationToken`. **Không** viết `HttpContext.RequestAborted`. Action
có tham số mặc định thì `ct` đứng **trước** (C# bắt tham số tuỳ chọn nằm cuối):
```csharp
public async Task<IResult> List(CancellationToken ct, [FromQuery] int limit = 50)
```

## NETAPI-3. Kiểu trả về thống nhất
- Chọn **một** kiểu cho cả dự án: `IResult` (`Results.Ok(...)`) hoặc `ActionResult<T>`. Không trộn.
- Trả DTO hoặc record có tên. Không trả entity EF, không trả anonymous object cho API công khai (OpenAPI không mô tả được).
- Khai `[ProducesResponseType]` cho mọi mã phản hồi (API-17).

## NETAPI-4. Lỗi xử lý tập trung, không try/catch trong controller
- Lỗi nghiệp vụ ném một exception riêng của ứng dụng (ví dụ `AppException(code, message, details, status)`) từ tầng service.
- Một exception handler toàn cục (`IExceptionHandler` hoặc middleware) chuyển exception thành body lỗi chuẩn (API-4) và ghi log.
- Lỗi framework cũng trả cùng dạng body: lỗi model binding (`InvalidModelStateResponseFactory`), 404/405
  (`UseStatusCodePages`), 401/403 (sự kiện của authentication handler).
- Controller **không** `try/catch` để đổi lỗi thành response, trừ khi cần đổi một lỗi rất cụ thể tại chỗ.
- `OperationCanceledException` khi client huỷ: không log là lỗi; trả `499` hoặc bỏ qua.

## NETAPI-5. Kiểm đầu vào
- `[ApiController]` tự trả `400` khi model không hợp lệ. Cấu hình để nó trả đúng body chuẩn (NETAPI-4).
- Ràng buộc đơn giản dùng DataAnnotations (`[Required]`, `[MaxLength]`, `[Range]`). Ràng buộc nghiệp vụ kiểm ở service.
- Giới hạn kích thước request và upload (`[RequestSizeLimit]`, `FormOptions`).
- Tham số `limit` trong query: kẹp về khoảng cho phép (API-7).

## NETAPI-6. Xác thực và phân quyền
- Đặt `FallbackPolicy = RequireAuthenticatedUser()` để mặc định mọi endpoint phải đăng nhập. Endpoint công khai ghi
  `[AllowAnonymous]` rõ ràng.
- Phân quyền theo policy có tên (`[Authorize(Policy = "Admin")]`), không rải chuỗi role khắp nơi.
- Lấy người gọi qua extension method có tên (`User.GetUserId()`), không đọc claim thủ công trong từng action.

## NETAPI-7. Cấu hình
- Options pattern: `services.AddOptions<PaymentOptions>().BindConfiguration("Payment").ValidateDataAnnotations().ValidateOnStart()`.
- Bí mật lấy từ biến môi trường hoặc user-secrets khi dev. `appsettings*.json` được commit **không** chứa bí mật thật.
- Code đăng ký DI không chứa logic parse; tách thành extension method `AddPayments(this IServiceCollection, IConfiguration)`.

## NETAPI-8. Gọi HTTP ra ngoài
- Dùng `IHttpClientFactory` với typed client (`AddHttpClient<TileClient>()`). Không `new HttpClient()` mỗi lần gọi.
- Đặt `Timeout` cho từng client. Retry hay circuit breaker dùng `Microsoft.Extensions.Http.Resilience`, chỉ cho thao tác idempotent.
- Lỗi upstream: đọc body lỗi (cắt ngắn) để log nguyên nhân, rồi ném lỗi ứng dụng tương ứng với `502`/`504` (API-11).

## NETAPI-9. Dữ liệu
- `DbContext` là Scoped. Service Singleton cần DB thì dùng `IDbContextFactory<T>`.
- Migration chạy lúc khởi động phải chịu được nhiều bản cùng khởi động. EF Core 9 có khoá migration; bản cũ hơn dùng job
  migration riêng.
- Tuân CS-10 và API-15.

## NETAPI-10. Job nền
- Viết bằng `BackgroundService`, dùng `PeriodicTimer` cho việc định kỳ, tôn trọng `stoppingToken`.
- Job định kỳ chỉ chạy ở **một** bản: bật bằng cấu hình (ví dụ `Jobs:Enabled`) để tách deployment `api` (tắt) và `worker`
  (bật, 1 bản), theo API-14.
- Job tạo scope riêng (`IServiceScopeFactory`) cho mỗi lượt chạy. Lỗi một lượt thì log và chạy tiếp lượt sau, không làm chết
  process.

## NETAPI-11. Chạy nhiều bản (scale ngang)
Cách làm trên ASP.NET Core cho API-14:
- **Data Protection** (khoá mã hoá cookie, antiforgery): `AddDataProtection().SetApplicationName("<app>")`, lưu khoá ở kho dùng
  chung (`PersistKeysToDbContext`, Redis, blob). Không để mặc định trong container.
- File upload: lưu DB hoặc object storage, không ghi vào `wwwroot` hay thư mục trong container.
- Đứng sau proxy: `UseForwardedHeaders` với `KnownProxies`/`KnownNetworks` cấu hình rõ.
- Blazor Server hoặc SignalR chạy nhiều bản: cần sticky session ở ingress hoặc load balancer (hoặc backplane).

## NETAPI-12. Log
- `ILogger<T>` với message template: `log.LogWarning("Không gia hạn được {OrderId}: {Reason}", orderId, reason)`.
- Dùng `BeginScope` để gắn trace id hoặc user id cho cả request, nếu dự án cần.
- Không log toàn bộ request hay response body ở mức `Information` trên production.

## NETAPI-13. Health check và OpenAPI
- `AddHealthChecks()`: map `/health/live` (không kiểm phụ thuộc) và `/health/ready` (kiểm DB, có tag `ready`), cho phép anonymous.
- OpenAPI (`AddOpenApi` hoặc Swashbuckle): mọi endpoint có `[ProducesResponseType]` cho từng mã; endpoint cũ đánh `[Obsolete]`
  để hiện là deprecated.
