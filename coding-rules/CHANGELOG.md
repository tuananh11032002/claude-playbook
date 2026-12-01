# Nhật ký thay đổi bộ quy tắc

Mới nhất ở trên cùng.

## 2026-12-01 (2)
- **PRE-3** viết lại thành "Thoáng, dễ scan, nhưng không chia nhỏ quá mức": cụm 2–5 dòng, dòng trống quanh khối, `if` và
  `return`; liệt kê chỗ phải có dòng trống, chỗ phải đứng sát, chỗ cấm; kèm ví dụ ❌/✅. Nguồn: người dùng, từ một hàm tạo
  license dính chùm.
- **PRE-5** mở rộng sang chữ ký hàm, constructor, record: mỗi tham số một dòng, không căn theo ngoặc.

## 2026-12-01
- Tạo bộ quy tắc chia theo nền tảng: `common/engineering.md`, `common/presentation.md`, `dotnet/csharp.md`, `api/http-api.md`,
  `api/aspnet-core.md`.
- Nguồn:
  - Bộ "Practical Code Quality & Engineering Standards", đã duyệt kèm sửa: biến tạm có tên là bắt buộc; ngoại lệ định dạng;
    giới hạn độ dài dòng chứ không giới hạn độ dài hàm; bỏ async chỉ khi không có using/try; báo cáo ghi nguồn gốc lỗi.
  - Bộ quy tắc trình bày R1–R17, đã duyệt.
  - Quy tắc API viết mới (`api/*`), **chờ duyệt**.
- Đang bổ sung thêm quy tắc qua các case refactor thực tế.
