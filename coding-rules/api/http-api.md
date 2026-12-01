# Backend HTTP API (mọi ngôn ngữ)

> **Áp dụng cho:** mọi backend cung cấp HTTP/JSON API cho app mobile, web, hoặc service khác.
> **Đọc kèm:** `../common/*`, file ngôn ngữ, và file framework (ví dụ `aspnet-core.md`).
> **Trạng thái:** viết mới 2026-12-01, chờ duyệt.

## API-1. Endpoint chỉ lo việc HTTP
Endpoint làm đúng 4 việc: **nhận và kiểm đầu vào → gọi service nghiệp vụ → ghi audit (nếu có) → trả mã HTTP và body**. Logic
nghiệp vụ, truy cập DB, gọi dịch vụ ngoài thì nằm ở tầng service.

## API-2. URL và phương thức
- Danh từ số nhiều, chữ thường, nối bằng gạch ngang: `/orders`, `/orders/{id}/items`, `/push-tokens`.
- Phương thức đúng nghĩa:

  | Phương thức | Dùng để |
  |---|---|
  | `GET` | đọc, không đổi dữ liệu |
  | `POST` | tạo, hoặc thực hiện hành động |
  | `PUT` | thay toàn bộ |
  | `PATCH` | sửa một phần |
  | `DELETE` | xoá |

- Hành động không phải CRUD thì dùng `POST /orders/{id}/cancel`. Không đặt động từ vào resource chính (`/getOrders`).
- Tên field JSON thống nhất một kiểu trong toàn API: `camelCase`.
- Id trong URL là id công khai. Không lộ id nội bộ tăng dần khi id đó cho phép đoán ra dữ liệu của người khác.

## API-3. Mã HTTP

| Tình huống | Mã |
|---|---|
| Đọc hoặc cập nhật thành công | `200` |
| Tạo mới (kèm header `Location`) | `201` |
| Thành công, không có body | `204` |
| Đầu vào sai định dạng hoặc thiếu | `400` |
| Chưa đăng nhập, token hỏng hoặc hết hạn | `401` |
| Đã đăng nhập nhưng không có quyền | `403` |
| Không tồn tại, **hoặc không thuộc về người gọi** (không tiết lộ là có tồn tại) | `404` |
| Trùng hoặc xung đột trạng thái nghiệp vụ | `409` |
| Bản ghi đã bị người khác sửa (`If-Match`/revision lệch) | `412` |
| Vượt giới hạn tần suất (kèm `Retry-After`) | `429` |
| Lỗi không lường trước của chính server | `500` |
| Dịch vụ phụ thuộc trả lỗi hoặc không gọi được | `502` |
| Tạm không phục vụ (bảo trì, quá tải) | `503` |
| Dịch vụ phụ thuộc quá thời gian | `504` |

Không trả `200` kèm `{ "success": false }`. Lỗi thì phải dùng mã lỗi.

## API-4. Định dạng lỗi thống nhất
Mọi lỗi, kể cả lỗi framework tự sinh như validation, 404 route hay 405, trả **cùng một dạng** body:
```json
{
  "code": "ORDER_ALREADY_PAID",
  "message": "Đơn hàng đã thanh toán.",
  "traceId": "00-4bf9…",
  "details": { "orderId": "A123" }
}
```
- `code`: mã máy, viết HOA_GẠCH_DƯỚI, **ổn định**. Client rẽ nhánh theo `code`, không theo `message`.
- `message`: câu cho người đọc, theo ngôn ngữ người dùng cuối.
- `traceId`: để đối chiếu log.
- `details`: ngữ cảnh thêm (field lỗi, id liên quan). Không chứa dữ liệu nhạy cảm.
- Mỗi `code` có trong **danh mục mã lỗi** của dự án, có test kiểm danh mục khớp code.
- Không trả stack trace hay thông báo exception nội bộ cho client.

## API-5. Kiểm đầu vào
- Kiểm ở biên (endpoint hoặc validator) trước khi vào nghiệp vụ. Lỗi thì `400`, `details` chỉ ra field.
- Giới hạn mọi thứ do client gửi: độ dài chuỗi, kích thước file, số phần tử, khoảng giá trị (`limit` ≤ max).
- Không tin dữ liệu định danh từ body hay query cho việc phân quyền. Người gọi là ai thì **lấy từ token**.

## API-6. Xác thực và phân quyền
- Mặc định **mọi endpoint cần đăng nhập**. Endpoint công khai phải đánh dấu rõ.
- Kiểm quyền theo vai trò ở endpoint, và kiểm **quyền sở hữu** (resource thuộc người gọi) ở service.
- Resource của người khác thì trả `404` thay vì `403`, để không lộ là resource đó tồn tại.

## API-7. Danh sách và phân trang
- Endpoint trả danh sách **luôn có giới hạn**: `limit` có mặc định và có trần (ví dụ mặc định 50, tối đa 200).
- Dữ liệu tăng liên tục (log, lịch sử) thì phân trang bằng cursor hoặc `before`/`after` theo thời gian, thay cho offset.
- Thứ tự sắp xếp phải xác định: luôn có khoá phụ (`createdAt`, rồi `id`).

## API-8. Idempotency và đồng thời
- `GET`, `PUT`, `DELETE` phải idempotent: gọi lại nhiều lần cho cùng kết quả.
- `POST` gây hậu quả tiền bạc hoặc không đảo ngược được (thanh toán, cấp phép) thì nhận header `Idempotency-Key`, hoặc tự chống
  trùng bằng khoá nghiệp vụ duy nhất.
- Callback hay webhook từ bên thứ ba (cổng thanh toán…) có thể đến **nhiều lần**. Xử lý phải chịu được gọi lặp.
- Sửa bản ghi có thể bị sửa đồng thời: dùng revision/ETag, client gửi `If-Match`, lệch thì `412`.

## API-9. Tương thích và phiên bản
- App mobile bản cũ vẫn chạy nhiều tháng. Thay đổi API phải **chỉ thêm**: thêm field, thêm endpoint, thêm giá trị enum mà client
  cũ bỏ qua được.
- **Không** đổi tên, xoá, hay đổi kiểu field; **không** đổi nghĩa `code` lỗi đã phát hành.
- Bắt buộc phá vỡ thì làm endpoint hoặc phiên bản mới, đánh dấu bản cũ là deprecated (OpenAPI + header `Deprecation`), có thời
  hạn gỡ.

## API-10. Thời gian, tiền, định danh
- Thời gian trong JSON dùng ISO 8601 **kèm múi giờ**, lưu và trả UTC: `2026-12-01T03:00:00Z`. Client hoặc trang admin tự đổi sang
  giờ địa phương để hiển thị.
- Tiền dùng số nguyên theo đơn vị nhỏ nhất (VND), có trường đơn vị tiền tệ nếu có nhiều loại.
- Enum trả dạng chuỗi (`"paid"`), không trả số.

## API-11. Gọi dịch vụ phụ thuộc (upstream)
- Mọi lời gọi ra ngoài có **timeout** rõ và truyền **token huỷ** của request.
- Chỉ retry thao tác idempotent, có giới hạn số lần và backoff.
- Upstream lỗi thì trả `502`, `503` hoặc `504` theo API-3 kèm `code` của dự án. **Ghi log nguyên nhân thật** (mã, body đã cắt ngắn).
  **Không** chuyển nguyên body lỗi của upstream cho client.
- Upstream từ chối vì dữ liệu của người dùng (4xx có lý do) thì chuyển thành lỗi `4xx` của mình kèm lý do dễ hiểu.
- Fallback (dùng cache hay danh sách rỗng khi upstream chết) chỉ khi có chủ ý, phải ghi comment và log cảnh báo.

## API-12. Log, nhật ký và quan sát
- Mỗi request có **trace id**, trả trong body lỗi (và header nếu dự án dùng).
- Log có cấu trúc: phương thức, đường dẫn mẫu (route template, không phải URL đầy đủ), mã, thời gian, người gọi (id, không email).
- **Không log**: token, mật khẩu, key, body chứa dữ liệu cá nhân. Cần log body thì che các field bí mật.
- API quan trọng (đăng nhập, thanh toán, cấp phép, thao tác admin) ghi **nhật ký nghiệp vụ / audit**: ai, làm gì, trên đối tượng
  nào, kết quả, lý do lỗi.
- Có metrics cơ bản: số request, tỷ lệ lỗi theo mã, độ trễ.

## API-13. Health check
- `/health/live`: process còn sống, **không** kiểm phụ thuộc. Dùng cho restart.
- `/health/ready`: sẵn sàng nhận traffic, có kiểm DB và phụ thuộc bắt buộc. Dùng cho load balancer và rolling update.
- Health check không cần đăng nhập, không lộ thông tin cấu hình.

## API-14. Không giữ trạng thái trong process (để scale ngang)
API phải chạy được **nhiều bản cùng lúc** sau load balancer, và bản nào chết cũng không mất gì:
- Không lưu file người dùng hay dữ liệu lâu dài trên đĩa của container. Lưu vào DB hoặc object storage (S3 hay tương đương).
- Không giữ trạng thái chia sẻ trong RAM (session, khoá ký, bộ đếm rate-limit cần chính xác, cấu hình sửa lúc chạy). Đưa ra DB
  hoặc kho dùng chung. Cache trong RAM chỉ cho dữ liệu chấp nhận lệch ngắn hạn, có thời hạn.
- Khoá mã hoá cookie hay token (data protection, signing key) lưu ở kho dùng chung, không sinh riêng từng bản.
- Job nền định kỳ: **chỉ một bản chạy** (tách worker riêng, hoặc có khoá phân tán), không để mọi bản cùng chạy.
- Cấu hình thay đổi lúc chạy phải được **mọi bản** nạp lại (đọc định kỳ theo revision hoặc nhận thông báo).
- Đứng sau proxy thì tin header `X-Forwarded-*` **chỉ từ proxy đã biết** (để lấy IP thật cho rate-limit và log).

## API-15. Thay đổi DB khi deploy
Deploy kiểu rolling (bản cũ và mới cùng chạy một lúc) hoặc rollback code đều yêu cầu migration **tương thích ngược**:
1. **Expand:** thêm cột hoặc bảng mới (nullable hoặc có default), code mới ghi cả hai nơi nếu cần.
2. Deploy code mới, chạy ổn.
3. **Contract:** xoá cột hoặc bảng cũ ở một lần deploy **sau**.

Không đổi tên hay xoá cột trong cùng lần deploy với code dùng tên mới. Nhiều bản cùng khởi động phải không chạy migration chồng
nhau (dùng khoá migration hoặc job migration riêng).

## API-16. Bảo mật vận hành
- Bí mật (chuỗi kết nối, key, client secret) lấy từ biến môi trường hoặc secret store. **Không** commit vào repo, kể cả file
  cấu hình dev.
- Endpoint đăng nhập, OTP, gửi mail hay tốn tài nguyên có **rate limit**.
- CORS liệt kê origin cụ thể, không dùng `*` cho API có đăng nhập.
- Upload: kiểm loại file theo nội dung (không chỉ theo đuôi), giới hạn kích thước, không phục vụ lại file người dùng với
  content-type do người dùng khai.

## API-17. Tài liệu API
- Có OpenAPI cho mọi endpoint, khai **mọi** mã phản hồi kể cả lỗi (`400`, `401`, `404`, `409`, `502`…) và schema body.
- Endpoint deprecated phải được đánh dấu trong OpenAPI.
- Danh mục mã lỗi (API-4) là tài liệu cho client, cập nhật cùng lúc với code.

## API-18. Test API
- Mỗi endpoint có test cho: thành công, đầu vào sai (`400`), không đăng nhập (`401`), không có quyền hoặc không sở hữu
  (`403`/`404`), và lỗi nghiệp vụ chính (`409`…).
- Test kiểm **mã HTTP + `code` lỗi**, không kiểm câu `message`.
- Upstream lỗi được giả lập để kiểm mã `502`/`504` và log nguyên nhân.
