# Trình bày code (mọi ngôn ngữ)

> **Áp dụng cho:** mọi ngôn ngữ (C#, Kotlin, Swift, TypeScript, Java…). Ví dụ viết bằng C#; ngôn ngữ khác áp cùng ý.
> **Đọc kèm:** [`engineering.md`](engineering.md). Cách trình bày thì file này thắng.

**Mục tiêu:** người review đọc **từ trên xuống, mỗi dòng một việc**, không phải gỡ biểu thức lồng nhau.

## PRE-1. Mỗi dòng một câu lệnh
```csharp
// ❌
order.Status = paid; order.PaidAt = now; order.UpdatedAt = now;

// ✅
order.Status = paid;
order.PaidAt = now;
order.UpdatedAt = now;
```

## PRE-2. Dòng tối đa 120 ký tự
Áp cho cả code lẫn comment. Dòng dài thì ngắt theo PRE-5, không đẩy ngang. Đây là giới hạn độ dài **dòng**; số dòng của hàm
không giới hạn.

## PRE-3. Thoáng, dễ scan, nhưng không chia nhỏ quá mức
Thứ tự thường gặp trong một hàm: **lấy đầu vào → gọi nghiệp vụ → ghi log/audit → trả kết quả**. Code chia thành **từng cụm
2–5 dòng cùng một ý**, giữa các cụm có **một** dòng trống, để mắt lướt dọc là thấy từng bước.

**Có dòng trống:**
- sau mỗi khối nhiều dòng (`}` của `if`, `try/catch`, `using`, `foreach`, initializer). Ngoại lệ: dòng kế tiếp là `}`, `else`,
  `catch` hoặc `finally`;
- trước mỗi khối nhiều dòng, nếu phía trên là một cụm khác;
- trước và sau mỗi `if` hay câu thoát sớm (`return`, `throw`) đứng giữa hàm;
- trước `return` cuối hàm (trừ hàm chỉ có 1–2 dòng);
- giữa phần chuẩn bị dữ liệu và lời gọi chính.

**Đứng sát nhau (không chen dòng trống):**
- các câu thoát sớm liên tiếp cùng kiểm đầu vào;
- các phép gán cho cùng một đối tượng;
- khai báo biến và dòng dùng nó ngay khi cả hai cùng một ý.

**Không:**
- chèn dòng trống giữa mọi dòng;
- 2 dòng trống liên tiếp;
- dòng trống ngay sau `{` hoặc ngay trước `}`;
- tách hàm, tách biến chỉ để code trông thưa (ENG-3).

```csharp
// ❌ đúng logic nhưng dính chùm, khó scan
public async Task<PaymentResult> ChargeAsync(string orderId, long amount, string? idempotencyKey = null,
                                             CancellationToken ct = default)
{
    using var req = new HttpRequestMessage(HttpMethod.Post, "/payments")
    {
        Content = JsonContent.Create(new { orderId, amount }),
    };
    if (!string.IsNullOrWhiteSpace(idempotencyKey)) req.Headers.Add("Idempotency-Key", idempotencyKey);
    try
    {
        using var resp = await http.SendAsync(req, ct);
        if (resp.IsSuccessStatusCode) return await PaidAsync(resp, ct);
        var rejected = await ReadRejectionAsync(resp, ct);
        if (rejected.Code == CardExpiredCode) return PaymentResult.CardExpired;
        return Classify(rejected);
    }
    catch (Exception ex) when (IsTransportFailure(ex, ct))   // mất kết nối/timeout → lỗi gateway, không nổ 500
    {
        log.LogWarning(ex, "Thanh toán {OrderId} lỗi: {Reason}", orderId, Describe(ex));
        return PaymentResult.GatewayError;
    }
}

// ✅
public async Task<PaymentResult> ChargeAsync(
    string orderId,
    long amount,
    string? idempotencyKey = null,
    CancellationToken ct = default)
{
    var body = new { orderId, amount };

    using var request = new HttpRequestMessage(HttpMethod.Post, "/payments")
    {
        Content = JsonContent.Create(body),
    };

    // Idempotency-Key đổi theo từng request, khác header mặc định của HttpClient.
    if (!string.IsNullOrWhiteSpace(idempotencyKey))
    {
        request.Headers.Add("Idempotency-Key", idempotencyKey);
    }

    try
    {
        using var response = await http.SendAsync(request, ct);

        if (response.IsSuccessStatusCode) return await PaidAsync(response, ct);

        var rejection = await ReadRejectionAsync(response, ct);

        if (rejection.Code == CardExpiredCode) return PaymentResult.CardExpired;

        return Classify(rejection);
    }
    catch (Exception ex) when (IsTransportFailure(ex, ct))
    {
        // Mất kết nối/timeout → lỗi gateway (502), không nổ 500.
        log.LogWarning(ex, "Thanh toán {OrderId} lỗi: {Reason}", orderId, Describe(ex));

        return PaymentResult.GatewayError;
    }
}
```
Bản ✅ không thêm hàm mới nào. Chỉ thêm dòng trống, ngoặc, tên đầy đủ (`request`, `response`) và chữ ký mỗi tham số một dòng.

## PRE-4. Không lồng lời gọi hay `await` trong đối số. Biến có tên là BẮT BUỘC
Gán kết quả vào **biến có tên theo bước nghiệp vụ** rồi mới truyền đi hoặc trả về, **kể cả khi biến chỉ dùng một lần**. Mục
đích là đặt tên cho từng bước. Không đặt tên vô nghĩa như `result`, `tmp`, `data`, `res`. Quy tắc này thắng "tránh biến tạm"
ở ENG-3.

```csharp
// ❌
return Ok(await trips.ListAsync(User.GetUserId(), limit, ct));

// ✅
var userId = User.GetUserId();

var userTrips = await trips.ListAsync(userId, limit, ct);

return Ok(userTrips);
```

## PRE-5. Lời gọi và khai báo nhiều tham số: vừa 1 dòng, hoặc mỗi tham số 1 dòng
Áp cho cả **lời gọi** lẫn **chữ ký hàm, constructor, record**. Không ngắt kiểu "3 tham số dòng đầu, 2 tham số dòng sau, căn
theo ngoặc". Xuống dòng thì mỗi tham số một dòng, thụt 4 khoảng (ví dụ ở PRE-3). Object, map hay danh sách truyền vào hàm thì
**tạo biến trước**.

```csharp
// ❌
await audit.RecordAsync(actor, "user.create", id,
    new() { ["email"] = req.Email, ["role"] = req.Role ?? "user" }, ct);

// ✅
var metadata = new Dictionary<string, object>
{
    ["email"] = req.Email,
    ["role"] = req.Role ?? "user"
};

await audit.RecordAsync(
    actor,
    "user.create",
    id,
    metadata,
    ct);
```


Tiếp: PRE-6…PRE-13 ở [`presentation-2.md`](presentation-2.md).
