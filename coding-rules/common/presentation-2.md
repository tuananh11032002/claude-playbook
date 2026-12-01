# Trình bày code, phần 2 (mọi ngôn ngữ)

> **Áp dụng cho:** như [`presentation.md`](presentation.md) (PRE-1…PRE-5). File này gồm PRE-6…PRE-13.
> **Đọc kèm:** [`presentation.md`](presentation.md), [`engineering.md`](engineering.md). Cách trình bày thì hai file này thắng.

## PRE-6. Khối lệnh không viết trên 1 dòng
Ngôn ngữ dùng ngoặc `{ }` thì không viết `try { …; }`, `catch { …; }`, `else { a; b; }`, `x => { a; b; }` trên một dòng. Kiểu đặt
ngoặc (xuống dòng hay cùng dòng) theo quy ước của ngôn ngữ, xem file nền tảng.

```csharp
// ❌
try { return await cache.GetAsync(key, ct); }
catch (TimeoutException) { return Array.Empty<Product>(); }

// ✅
try
{
    return await cache.GetAsync(key, ct);
}
catch (TimeoutException)
{
    return Array.Empty<Product>();
}
```

## PRE-7. `if`
- **Được** viết 1 dòng, không ngoặc, chỉ khi là câu thoát sớm (guard): `return`, `throw`, `continue`, `break`.
- Mọi trường hợp khác phải có ngoặc nhiều dòng.
- Có `else` thì **cả hai nhánh** phải có ngoặc.

```csharp
// ✅ guard
if (order is null) return NotFound();

// ❌
if (existing is null) db.Orders.Add(order);
else { existing.Status = order.Status; existing.Total = order.Total; }

// ✅
if (existing is null)
{
    db.Orders.Add(order);
}
else
{
    existing.Status = order.Status;
    existing.Total = order.Total;
}
```

## PRE-8. Không lồng toán tử ba ngôi
Một toán tử ba ngôi đơn thì được. Lồng nhau thì đổi thành `if` hoặc `switch`.

```csharp
// ❌
return string.IsNullOrEmpty(value) ? null : value.Length <= max ? value : value[..max];

// ✅
if (string.IsNullOrEmpty(value)) return null;
if (value.Length <= max) return value;

return value[..max];
```

## PRE-9. Chuỗi gọi (LINQ, stream, chain)
Có 1 toán tử thì được viết 1 dòng. Từ 2 toán tử trở lên thì mỗi toán tử 1 dòng. Không đặt lời gọi async hay chuỗi gọi dài trong
header của `for`/`foreach`/`if`.

```csharp
// ❌
foreach (var item in (await repo.ListByUserAsync(userId, ct)).Where(i => i.RevokedAt is null))

// ✅
var userItems = await repo.ListByUserAsync(userId, ct);
var activeItems = userItems.Where(item => item.RevokedAt is null);

foreach (var item in activeItems)
```

## PRE-10. Tên đủ nghĩa
- Không viết tắt 1–2 chữ cái cho biến, tham số: `o` → `order`, `u` → `user`, `cfg` → `config`.
- Tên dành riêng phải giữ đúng nghĩa: `ex` / `e` / `err` **chỉ** dùng cho lỗi. Bản ghi đọc từ DB để cập nhật thì đặt `existing`.
- Tham số lambda 1 chữ cái **chỉ** khi lambda chỉ truy cập một thuộc tính: `x => x.Id`. Lambda có điều kiện hay nhiều bước thì
  đặt tên đầy đủ.
- Boolean đặt dạng câu hỏi: `isActive`, `hasLicense`, `canRetry`.

## PRE-11. Comment
- Đặt comment **trên dòng riêng, phía trên** đoạn code nó giải thích. Không đặt comment dài sau code trên cùng dòng.
- Ngoại lệ: chú thích rất ngắn (dưới ~30 ký tự), thẳng cột, trong bảng hằng số hoặc enum.
- Comment giải thích **vì sao**, không kể lại code làm gì.

## PRE-12. Test
- Tách **Arrange / Act / Assert** bằng dòng trống.
- Mỗi giá trị kiểm một lệnh assert riêng. Không gộp vào tuple hay object để so một lần, vì khi lỗi sẽ không biết giá trị nào sai.
- Tên test mô tả hành vi: `Revoked_license_cannot_be_activated`.

```csharp
// ❌
Assert.Equal((3L, 45), (applied, trial.Days));

// ✅
Assert.Equal(3L, applied);
Assert.Equal(45, trial.Days);
```

## PRE-13. Mỗi file một kiểu chính
Class, service, repository, entity lớn: mỗi cái một file, tên file trùng tên kiểu. DTO hoặc record nhỏ chỉ phục vụ một kiểu thì
được ở chung file với kiểu đó. File cũ đang gom nhiều kiểu thì tách dần khi đụng tới.
