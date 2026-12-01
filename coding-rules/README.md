# Bộ quy tắc viết code — dùng chung nhiều dự án

Bộ quy tắc chia theo **nền tảng**. Dự án nào, nền tảng nào thì đọc đúng phần của mình. File ở đây **không chứa đặc thù của dự
án nào**. Đặc thù dự án ghi trong `CLAUDE.md` hoặc file quy tắc riêng của dự án đó.

## Đọc file nào

| Đang làm | Đọc |
|---|---|
| **Mọi dự án, mọi ngôn ngữ** | [`common/engineering.md`](common/engineering.md) + [`common/presentation.md`](common/presentation.md) + [`common/presentation-2.md`](common/presentation-2.md) |
| Code C# / .NET (thư viện, worker, API, app) | + [`dotnet/csharp.md`](dotnet/csharp.md) |
| Backend HTTP API (mọi ngôn ngữ) | + [`api/http-api.md`](api/http-api.md) |
| Backend HTTP API bằng ASP.NET Core | + [`api/http-api.md`](api/http-api.md) + [`api/aspnet-core.md`](api/aspnet-core.md) |
| Android (Kotlin) | *chưa có, thêm `android/kotlin.md` theo mẫu bên dưới* |
| iOS (Swift) | *chưa có, thêm `ios/swift.md`* |
| Web frontend (TypeScript) | *chưa có, thêm `web/typescript.md`* |

Ví dụ: một dự án ASP.NET Core Web API đọc 3 file `common/*` + `dotnet/csharp.md` + `api/http-api.md` + `api/aspnet-core.md`.

Bản trong playbook là bản dùng cho dự án mới. Dự án nào đã chép một bản vào repo riêng thì khi đổi quy tắc ở đó, chép lại về
đây (và ngược lại) để hai bản không lệch nhau.

## Thứ tự ưu tiên khi hai quy tắc trái nhau

1. **Quy tắc riêng của dự án** (`CLAUDE.md`, file quy tắc của dự án): quy trình, tài liệu, công cụ, đặc thù nghiệp vụ.
2. **File nền tảng cụ thể** (`api/aspnet-core.md` > `api/http-api.md`, `dotnet/csharp.md`).
3. **`common/presentation.md` + `presentation-2.md`**: thắng `common/engineering.md` ở mọi chuyện về **cách trình bày code**.
4. **`common/engineering.md`**.

## Dự án dùng bộ này thế nào

Trong `CLAUDE.md` của dự án, thêm:

```markdown
## Quy tắc viết code
Đọc trước khi code: `<đường-dẫn>/coding-rules/README.md`, rồi đọc các file nền tảng: common/*, dotnet/csharp.md, api/http-api.md,
api/aspnet-core.md. Đặc thù dự án: <file quy tắc riêng>. Trái nhau thì quy tắc dự án thắng.
```

Không sửa file trong `coding-rules/` để chứa đặc thù một dự án. Nếu cần thì ghi đè trong file của dự án.

## Mã quy tắc

| Tiền tố | File |
|---|---|
| `ENG-` | `common/engineering.md` |
| `PRE-` | `common/presentation.md` (PRE-1…5) + `common/presentation-2.md` (PRE-6…13) |
| `CS-` | `dotnet/csharp.md` |
| `API-` | `api/http-api.md` |
| `NETAPI-` | `api/aspnet-core.md` |

Review code thì dẫn mã quy tắc, ví dụ: *"vi phạm PRE-4: await lồng trong đối số"*.

## Thêm quy tắc hoặc thêm nền tảng

- Quy tắc mới đặt vào **file hẹp nhất** áp được: chỉ C# → `dotnet/`; mọi ngôn ngữ → `common/`.
- Mỗi quy tắc gồm: **mã, phát biểu ngắn, lý do, ví dụ ❌/✅**.
- Ví dụ dùng tên chung (Order, User, Trip, Product). **Không** dùng tên class, đường dẫn hay dữ liệu của dự án cụ thể.
- Nền tảng mới: tạo thư mục `<nen-tang>/`, file mở đầu bằng "Áp dụng cho" và "Đọc kèm", rồi thêm một dòng vào bảng "Đọc file nào".
- Đổi hay bỏ quy tắc đã duyệt thì ghi vào [`CHANGELOG.md`](CHANGELOG.md).
