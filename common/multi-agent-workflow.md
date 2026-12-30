# Làm việc nhiều agent song song

Việc lớn tách được thì đừng giao một agent làm tuần tự. Người dùng đã nhiều lần hỏi "sao chỉ 1 agent làm?". Mỗi agent một nhánh và một worktree, từ main ổn định; lead gộp.

## Mô hình

```
main (build xanh, test xanh)
  |-- feat/viec-a  (worktree riêng, agent A)
  |-- feat/viec-b  (worktree riêng, agent B)
  |-- feat/viec-c  (worktree riêng, agent C)
lead: xem báo cáo -> chấm -> merge --no-ff từng nhánh -> build + full test
```

## Trước khi chia

| Bước | Làm |
|---|---|
| 1 | Build + test xanh, commit baseline (git init nếu chưa có) |
| 2 | `.gitignore` bỏ bin, obj, dist, dữ liệu sinh ra |
| 3 | Lead TỰ tạo worktree + nhánh (tránh nhiều agent tạo cùng lúc), đặt ngoài thư mục chính, trên ổ còn trống |
| 4 | Viết file đọc nhanh 1 trang (`templates/agent-quick-doc.md`) nếu chưa có |
| 5 | Rà danh sách việc tồn, giao luôn mọi việc chạy song song được; việc phụ thuộc vẫn tách được phần chuẩn bị |

## Luật cho agent

| Luật | Chi tiết |
|---|---|
| Git | Commit trên nhánh mình; KHÔNG push, KHÔNG merge |
| Phạm vi | Chỉ sửa vùng được giao; đụng file dùng chung thì ghi "SHARED EDITS" |
| File dùng chung | Registry lệnh chỉ thêm 1 dòng cuối; migration theo "area" riêng; tài liệu API viết file riêng cho từng việc |
| Cần thứ ở vùng khác | Ghi vào "SHARED REQUESTS", không tự sửa |
| Test | Theo chỗ sửa; bộ đầy đủ 1 lần cuối |
| Build khi app của người dùng đang mở | Build ở worktree của mình, không tắt app của người dùng |

## Báo cáo của agent (dưới 300 chữ)

| Mục | Nội dung |
|---|---|
| Commit | Hash trên nhánh |
| Kết quả | SỐ ĐO THẬT (thời gian, MB, số test), không nói chung chung |
| Quyết định thiết kế bạn có thể veto | Liệt kê để lead bác nếu không hợp |
| SHARED EDITS | File chung đã sửa |
| SHARED REQUESTS | Việc cần lead / agent khác làm |
| Chưa kiểm | Nói thật phần không test được |
| Ảnh quan trọng | Đường dẫn, không dán cả loạt |

Không kể lại quá trình.

## Lead chấm và gộp

| Việc | Cách |
|---|---|
| Chấm | PASS hoặc CHƯA PASS theo `ui/review-checklist.md` / tiêu chí đã giao |
| CHƯA PASS | Gửi danh sách ĐÁNH SỐ "phải sửa" cho CHÍNH agent đó (SendMessage): nó còn ngữ cảnh nên rẻ hơn agent mới |
| Lỗi chặn hay gặp | Crash, sai ký tự (font, ligature), nút bị xuống dòng |
| Gộp | `git merge --no-ff` từng nhánh, thứ tự ít xung đột trước; build + chạy FULL test sau mỗi lần gộp |
| Xung đột cả file | Thường do CRLF/LF; xem `windows/pitfalls.md` |
| Xung đột add/add với trang giữ chỗ | Giữ bản của nhánh tính năng |
| Sau khi gộp | Kiểm `git diff -- *.csproj` (IDE có thể âm thầm sửa); xoá worktree (mỗi cái ~1 GB bin/obj) |
| Refactor trình bày cả repo | Chia theo tầng / thư mục KHÔNG chồng file (api, application-1..3, infra-1..2, tests-1..2), mỗi phần một commit "không đổi hành vi". Nghiệm thu: build 0 lỗi, không thêm cảnh báo, SỐ TEST BẰNG trước. Ghi phần chưa làm (đổi hành vi) thành task riêng |
| Đổi lớn xuyên suốt (đổi tên) | Chỉ làm khi KHÔNG còn agent nào đang chạy |

## Chọn model và dùng lại agent

| Việc | Model |
|---|---|
| Mặc định, việc nhỏ và vừa | Sonnet |
| Engine, kiến trúc, đổi tên toàn bộ, việc khó | Mạnh nhất |
| Việc tiếp theo cùng khu vực | SendMessage cho agent cũ, không tạo mới. Ngoại lệ: agent đã dùng quá khoảng 450 nghìn token thì thay agent mới, giao bằng file danh sách việc (agent ngữ cảnh quá dài hay báo đã sửa mà chưa sửa) |
| Việc nhỏ cùng khu vực | Gom vào 1 agent |

Agent bị dừng vì hết phiên đăng nhập không phải lỗi code; gọi chạy tiếp.

## Dây chuyền dài, sửa nhiều lượt (bài học dựng video 35 phút, 3 nhóm agent, 21/12/2026)

| Luật | Vì sao |
|---|---|
| **Kiểm phần dùng chung trước khi chia việc** (thư viện, tài sản, mẫu): soi độc lập ĐẠT rồi mới cho các nhóm làm | Sửa phần chung khi các nhóm đang làm thì mỗi lần sửa sinh lỗi mới, và phải soi lại toàn bộ |
| Soi trên bản rẻ (ảnh tĩnh, bản nháp) trước khi chạy bước đắt (xuất video mất 3 giờ) | Lỗi lộ ra sau bước đắt thì phải trả lại toàn bộ chi phí |
| Người soi độc lập với người làm. Lỗi ghi thành FILE: mã chỗ lỗi, tọa độ, muốn thấy gì. Soi lại đúng các chỗ đã sửa | Giao bằng lời thì agent sửa thiếu; người tự chấm bài mình hay cho qua |
| Báo cáo có câu "chưa kiểm" hay "chưa mở ảnh" thì tính là CHƯA XONG | Nhiều báo cáo "đã sửa" mà chưa ai nhìn kết quả |
| Lỗi lặp ở nhiều nhóm thì sửa một lần ở phần chung, và thêm kiểm tra tự động nếu máy bắt được | Vá riêng từng nhóm làm các nhóm lệch nhau; kiểm tra tự động rẻ hơn agent soi |
| Việc nặng (xuất video, build lớn) do lead chạy nền, từng việc một; agent chỉ chạy bước nhẹ | Máy ít RAM: nhiều agent cùng chạy việc nặng thì cả máy treo |
| Lead đọc lại nguồn gốc (đặc tả, kịch bản) trước khi ra lệnh thêm thứ mới | Một lệnh thêm sai (thêm nhân vật đã chết vào cảnh) mất một lượt sửa |
| Học được luật mới thì ghi ngay vào file quy trình chung của dự án, không đợi xong việc | Agent của lần sau chỉ đọc file chung, không đọc file giao việc riêng của lần trước |

## Người duyệt xem bản rẻ trước bước đắt (bài học video 30/12/2026)

- Đưa người quyết định (user) bản RẺ nhất đủ để chê: kịch bản, bản nghe, demo 60–90 giây nháp. Chỉ khi họ duyệt mới làm bước tốn công (thu giọng cả bài, dựng, render). Lần trước dựng xong mới đưa kịch bản, bị bỏ: mất ~3 ngày công.
- AI / hội đồng AI chỉ soát lỗi đo được (logic, luật, kỹ thuật) hoặc góp ý kèm bản đưa user. Không làm cổng hay / dở: AI chấm "ĐẠT" 3 bản liền trong 14 phút, user vẫn chê.
- Một file gốc; bản dịch / bản đọc cho user do cùng agent xuất lại mỗi vòng. Sửa tay 2 nơi song song là ghi đè nhau.
- Đo bằng máy ngay khi có bản (đếm chữ ra phút theo tốc độ đo thật), đừng đợi dựng xong mới biết dài.
- Đầu vào (nhân vật, tài sản) phải sẵn trước khi demo; thiếu thì làm đầu vào trước, đừng dựng rồi nằm chờ.
- Ghi thành 1 file luồng chung (các bước + mỗi dự án khác ở đâu), các thẻ việc chỉ trỏ tới.

## Kiểm tra khi agent mới chạy

Chờ thông báo hoàn thành, không dò kết quả liên tục. Đừng tự làm lại phần đã giao.
