# Cache trong bộ nhớ (backend)

> **Áp dụng cho:** backend giữ cache trong RAM của process (danh mục từ dịch vụ ngoài, khoá công khai JWKS, trạng thái hỏi gần nhất).
> **Đọc kèm:** `api/http-api.md` (API-11 gọi upstream, API-14 không giữ trạng thái trong process).

Cache trong RAM rẻ và nhanh, nhưng chỉ đúng khi cả app dùng chung một bản, lỗi cũng được ghi nhớ, và điều kiện hết hạn thật sự
có tác dụng. Các bẫy dưới đây đều đã gặp khi đọc code thật.

| Bẫy | Cách làm đúng |
|---|---|
| Lớp cache đăng ký Scoped / Transient | Phải là Singleton; không thì mỗi request một object mới, cache luôn rỗng, khoá cũng vô dụng |
| Khoá kép (kiểm, chờ khoá, kiểm lại) nhưng lần gọi lỗi không được ghi nhớ | Cả hàng request đang chờ lần lượt gọi lại dịch vụ đang chết, người cuối chờ N x timeout. Nhớ "vừa lỗi lúc X", trong ~30 giây sau trả bản cũ |
| Điều kiện "quá N phút thì nạp lại" nằm sau một vế luôn đúng | Hạn N phút thành chết, comment nói một đằng code làm một nẻo. Đọc lại điều kiện xem vế nào thật sự quyết định |
| Khoá lạ (vd `kid` của token) luôn kích nạp lại | Kẻ xấu gửi token bịa là server gọi ra ngoài mỗi request. Giới hạn: khoá lạ chỉ nạp lại nếu lần nạp trước đã cách ~1 phút |
| Cache chỉ trong RAM | Restart là mất; chạy nhiều pod thì mỗi pod một bản. Dấu nào phải đồng bộ (vd admin chặn) thì để trong DB |
| Cache hạn dùng, chỉ làm mới khi có request | Trang quản trị đọc DB có thể hiện số cũ với người lâu không mở app; cần job nền hoặc nút "hỏi lại" nếu admin cần số đúng |

## Mẫu đúng (C#)

```csharp
// Đăng ký: services.AddSingleton<CatalogCache>();
public async Task<IReadOnlyList<Item>> GetAsync(CancellationToken ct)
{
    if (IsFresh() || RecentlyFailed())
    {
        return _cached ?? [];
    }

    await _gate.WaitAsync(ct);
    try
    {
        if (IsFresh() || RecentlyFailed())
        {
            return _cached ?? [];
        }

        var result = await _upstream.ListAsync(ct);
        Remember(result);

        return _cached ?? [];
    }
    finally
    {
        _gate.Release();
    }
}
```

`Remember` ghi `_cached` + `_fetchedAt` khi thành công, ghi `_failedAt` khi lỗi; `RecentlyFailed()` = `_failedAt` cách đây dưới ~30 giây.
