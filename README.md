# Claude Playbook

Sổ tay kinh nghiệm để Claude đọc ở đầu mỗi dự án mới, khỏi phải nhắc lại từ đầu. Chia thư mục theo **nền tảng**: dự án nào,
nền tảng nào thì chỉ mở thư mục của mình + `common/`. Mỗi file ngắn (dưới ~150 dòng).

## Gắn vào dự án mới (dán vào CLAUDE.md của dự án)

```
## Playbook kinh nghiệm
Đọc <đường dẫn tới claude-playbook>\README.md trước; chỉ mở thư mục của nền tảng đang làm + common/.
Đầu việc luôn đọc user-preferences.md (rất ngắn). Đặc thù dự án ghi trong CLAUDE.md của dự án; trái nhau thì dự án thắng.
```

## Nền tảng nào đọc gì

| Đang làm | Đọc |
|---|---|
| **Mọi việc** | `user-preferences.md` |
| **Mọi dự án có code** | `common/engineering.md` + `common/presentation.md` + `common/presentation-2.md` |
| Có giao diện (web, máy tính, điện thoại) | + `ui/` |
| C# / .NET | + `dotnet/csharp.md`; Blazor thêm `dotnet/blazor.md` |
| Backend HTTP API (mọi ngôn ngữ) | + `api/http-api.md` + `api/local-debug.md` |
| Backend ASP.NET Core | + `api/http-api.md` + `api/aspnet-core.md` + `dotnet/csharp.md` |
| Android | + `android/` (*quy tắc code Kotlin chưa có, thêm `android/kotlin.md`*) |
| iOS, web frontend | *chưa có, tạo `ios/`, `web/` theo mẫu bên dưới* |
| Làm việc trên máy Windows | + `windows/` |

## Mục lục từng thư mục

**`common/` — mọi dự án**

| File | Đọc khi |
|---|---|
| `engineering.md` (ENG-) | Viết / sửa / review code: quy tắc kỹ thuật chung |
| `presentation.md` (PRE-1..5), `presentation-2.md` (PRE-6..13) | Cách trình bày code: dòng, khoảng trắng, tham số, if, ba ngôi, chain, tên, comment, test |
| `coding-style.md` | Tóm tắt 1 trang quy tắc dễ đọc + quy ước phụ trợ |
| `rules-changelog.md` | Lịch sử đổi quy tắc (ENG / PRE / CS / API / NETAPI) |
| `help-writing.md` | Viết hướng dẫn, bài học, tài liệu cho người đọc |
| `feature-proposals.md` | Đề xuất tính năng mới cho người dùng |
| `release-and-versioning.md` | Giao bản mới: đánh số x.y.z, CHANGELOG, tag |
| `multi-agent-workflow.md` | Chia việc cho nhiều agent, gộp nhánh, chấm kết quả |
| `token-optimization.md` | Muốn tốn ít token hơn (index code, lọc log, chọn model) |
| `misc-lessons.md` | Bài học lẻ chưa có chỗ riêng (đổi tên dự án, push lần đầu, Docker, Excel) |

**`ui/` — mọi giao diện**

| File | Đọc khi |
|---|---|
| `design-principles.md` | Thiết kế / làm lại giao diện: quy trình, chống rối mắt, dễ thao tác, màu, cài đặt, lớp nổi |
| `review-checklist.md` | Chấm một màn hình PASS / CHƯA PASS (mã G/Q/T/L/M) |
| `ux-behaviors.md` | Hành vi chuẩn: tải dần, bàn phím, thông báo, trạng thái, mất kết nối |
| `screenshot-review.md` | Tự động chụp giao diện để chấm (Playwright) |

**`api/` — backend HTTP**

| File | Đọc khi |
|---|---|
| `http-api.md` (API-) | Thiết kế / viết endpoint: URL, mã HTTP, lỗi, phân trang, idempotency, upstream, scale ngang |
| `aspnet-core.md` (NETAPI-) | Viết API bằng ASP.NET Core |
| `local-debug.md` | Chạy / debug backend trên máy, profile an toàn, bộ `.http` + Postman, trước khi bấm F5 |
| `in-memory-cache.md` | Viết cache trong bộ nhớ: Singleton, khoá, lỗi, nhiều pod |

**`dotnet/`** — `csharp.md` (CS-): quy tắc C#. `blazor.md`: Blazor Server / app .NET kiểu desktop.

**`android/`** — `dev-notes.md`: build / cài / thử app Android, bẫy adb, máy ảo, quyền hệ thống.

**`windows/`** — `pitfalls.md`: git, CRLF, PowerShell, ổ đĩa. `offline-packaging.md`: đóng gói app chạy trên máy không có Internet.

**`templates/`, `scripts/`** — mẫu giao việc agent, mẫu "đọc nhanh 1 trang", mẫu CLAUDE.md, script build + test chỉ in lỗi.

## Quy tắc code: ưu tiên khi trái nhau

1. Quy tắc riêng của dự án (`CLAUDE.md`, file quy tắc của dự án).
2. File nền tảng cụ thể (`api/aspnet-core.md` > `api/http-api.md`, `dotnet/csharp.md`).
3. `common/presentation*.md`: thắng `common/engineering.md` ở mọi chuyện về cách trình bày code.
4. `common/engineering.md`.

Review code thì dẫn mã quy tắc, ví dụ: *"vi phạm PRE-4: await lồng trong đối số"*. Tiền tố: `ENG-` engineering, `PRE-`
presentation, `CS-` csharp, `API-` http-api, `NETAPI-` aspnet-core.

## Thêm bài học, quy tắc, nền tảng

| Thứ | Quy ước |
|---|---|
| Đặt ở đâu | Thư mục **hẹp nhất** áp được: chỉ C# → `dotnet/`; mọi ngôn ngữ → `common/`; không vừa file nào → `common/misc-lessons.md` |
| Quy tắc code | Gồm: mã, phát biểu ngắn, lý do, ví dụ ❌/✅. Đổi hay bỏ quy tắc đã duyệt thì ghi `common/rules-changelog.md` |
| Nền tảng mới | Tạo thư mục `<nen-tang>/`, file mở đầu bằng "Áp dụng cho" và "Đọc kèm", thêm dòng vào bảng "Nền tảng nào đọc gì" |
| Độ dài | File vượt ~150 dòng thì tách |
| Tên file | Tiếng Anh |
| Nội dung | Tiếng Việt có dấu, dễ đọc, bảng khi so sánh |
| Sơ đồ | Chỉ ASCII (`-`, `/`, `\`, `^`, `<-`); cấm ký tự vẽ khung và mũi tên Unicode |
| Ví dụ | Tên chung (Order, User, Trip, Product), không dùng tên class / dữ liệu của dự án cụ thể |
| Riêng tư | Không tên công ty, tên đăng nhập, email, IP, đường dẫn nội bộ, mật khẩu |
| Bản chép trong dự án | Dự án nào chép quy tắc vào repo riêng: đổi ở đó thì chép lại về đây (và ngược lại) để không lệch |
