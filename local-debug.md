# Chạy và debug backend trên máy dev

Đọc trước khi bấm Run/F5 một backend lạ, hoặc khi người dùng xin script để test. Bài học thật: cấu hình Development của dự án trỏ
thẳng DB và dịch vụ PRODUCTION; bấm F5 là app chạy migration + job nền lên prod.

## Trước khi bấm F5

| Kiểm | Vì sao |
|---|---|
| `appsettings.Development.json` (hoặc `.env`) trỏ DB nào, dịch vụ ngoài nào | Có khi là IP của prod |
| App có tự chạy migration lúc khởi động không | Có thì F5 = đổi schema DB đang trỏ tới |
| Job nền nào chạy định kỳ (thu hồi, xoá tài khoản, dọn log) | Chạy song song với server thật, trên cùng DB, bằng code mới |
| Bản nào đang chạy ở cổng đó | Bản cũ còn sống thì request đi nhầm bản |

## Profile an toàn (Visual Studio: `Properties/launchSettings.json`)

| Thứ | Cách |
|---|---|
| DB | Postgres / SQL chạy Docker trên máy (compose riêng, cổng lạ để không đụng cái khác); DB trống thì migration tự tạo bảng |
| Dịch vụ ngoài | Trỏ bản staging, không trỏ prod |
| Xác thực | Authority trùng nơi lấy token (issuer phải khớp) |
| Job nguy hiểm | Tắt qua biến môi trường (vd `Jobs__X__IntervalMinutes=0`) |
| `launchBrowser` | `false`: hết hộp thoại "Unable to attach to browser" |
| Thứ tự | Đặt profile an toàn ĐẦU TIÊN, đổi tên profile nguy hiểm (vd `CANH-BAO-db-prod`): IDE không thấy tên đã chọn thì rơi về profile đầu |

Ghi đè bằng biến môi trường trong profile, không sửa file cấu hình chung.

## Bộ test kèm theo (để trong repo, vd `local-debug/`)

| File | Dùng |
|---|---|
| `docker-compose.yml` | DB riêng; `down -v` để làm lại từ đầu |
| `*.http` | Visual Studio bấm "Send request" từng khối; khối lấy token đặt `# @name login`, các khối sau dùng `{{login.response.body.$.access_token}}` |
| `*.postman_collection.json` | Import thẳng vào Postman, biến ở cấp collection |
| `test-*.ps1` | Chạy cả luồng, `-Pause` dừng từng bước để soi breakpoint |

Không ghi cứng mật khẩu: đọc biến môi trường hoặc hỏi lúc chạy.

## Postman

| Bẫy | Đúng |
|---|---|
| URL lấy token dùng `{{baseUrl}}` của API | API chạy local không có máy chủ đăng nhập. Tách biến riêng (vd `kcUrl`) |
| Script lưu token đặt ở "Before request" của collection | Đặt ở **Post-response** của request lấy token: `pm.collectionVariables.set('token', pm.response.json().access_token)` |
| Mỗi request tự gắn header | Authorization cấp collection: Bearer `{{token}}` |
| API key thật ở Initial value | Chỉ để ở Current value (không đồng bộ lên cloud) |

## Kiểm chạy được khi bản của người dùng đang mở

Build ra thư mục tạm (`dotnet build -o <tạm>`) rồi chạy `dotnet <app>.dll --urls http://localhost:<cổng khác>` với cùng biến môi
trường của profile. Không tắt process của người dùng.
