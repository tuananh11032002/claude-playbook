# Kỹ thuật chung (mọi ngôn ngữ, mọi nền tảng)

> **Áp dụng cho:** mọi dự án. **Đọc kèm:** [`presentation.md`](presentation.md). Cách trình bày code thì `presentation.md` thắng.

## ENG-1. Nguyên tắc cốt lõi
1. **Đúng trước:** code phải chạy đúng rồi mới tính tới trình bày.
2. **Đơn giản trước:** chọn cách đơn giản nhất đáp ứng yêu cầu.
3. **Dễ đọc:** người khác đọc và bảo trì được.
4. **Nhất quán:** theo quy ước và kiến trúc sẵn có của dự án.
5. **Thay đổi tối thiểu:** chỉ sửa cái cần cho task.
6. **Không làm quá:** không thêm abstraction, layer, pattern hay độ phức tạp không cần.
7. **Bảo trì được:** nghĩ tới debug, test, mở rộng sau này.

## ENG-2. Khi nào được refactor
Chỉ refactor khi có **ít nhất một** lợi ích thật:
- dễ đọc hơn hoặc bớt phức tạp thừa;
- bỏ logic trùng lặp đáng dùng chung;
- sửa lỗi hoặc hành vi sai tiềm ẩn;
- nhanh hơn, có số đo hoặc lý do rõ;
- giảm phụ thuộc chéo;
- dễ test hơn đáng kể;
- dễ bảo trì hơn mà không thêm phức tạp.

**Không** refactor khi:
- code đã rõ ràng;
- chỉ đổi cú pháp này sang cú pháp khác;
- bản ngắn hơn nhưng không dễ hiểu hơn;
- phải thêm helper hay biến **vô nghĩa** (biến có tên theo bước nghiệp vụ là bắt buộc, xem PRE-4);
- thêm abstraction cho thứ chỉ dùng một lần mà không có lợi ích thật;
- chỉ vì sở thích cá nhân.

**Không cải thiện thật thì không refactor.**

**Ngoại lệ định dạng:** trong **task tính năng**, không định dạng lại code ngoài chỗ đang sửa, để diff dễ review. Định dạng lại
code cũ theo `presentation.md` thì **làm trong commit riêng, chỉ đổi cách viết, khi được giao rõ**.

## ENG-3. Dễ đọc và cấu trúc
- Mỗi hàm một trách nhiệm logic. Tránh hàm quá dài, nhưng không chẻ logic đơn giản thành nhiều hàm.
- **Tách helper chỉ khi nó mang một khái niệm nghiệp vụ** (`IsUniqueViolation`, `CalculateRenewalDays`), không tách chỉ vì code dài.
- Tránh biến tạm **vô nghĩa**, kiểu `x = y` rồi dùng đúng một lần mà không thêm nghĩa. Biến đặt tên theo bước nghiệp vụ thì bắt
  buộc dùng (PRE-4).
- Tránh điều kiện lồng sâu. Ưu tiên thoát sớm (early return) khi nó làm code dễ đọc hơn.
- Comment giải thích **vì sao**: quy tắc nghiệp vụ, quyết định không hiển nhiên, ràng buộc kỹ thuật. Không viết comment lặp lại
  điều code đã nói.
- Ưu tiên code thẳng thắn, không viết kiểu "khéo" hay dồn nén.
- **Không giới hạn số dòng của hàm.** Độ dài một **dòng** thì giới hạn theo PRE-2.

## ENG-4. Xử lý lỗi (mọi ngôn ngữ)
- Chỉ bắt lỗi khi có cách xử lý thật: phục hồi, chuyển đổi lỗi, hoặc ghi log ở biên.
- **Cấm khối bắt lỗi rỗng.** Cố ý bỏ qua thì phải bắt **đúng loại lỗi** và ghi comment lý do.
- Tránh bắt lỗi chung chung (mọi exception). Bắt đúng loại mình xử lý.
- Không biến lỗi bất ngờ thành kết quả "thành công" hoặc giá trị mặc định. Fallback có chủ ý thì phải ghi comment lý do tại chỗ.
- Ném lại thì giữ lỗi gốc (stack trace, inner exception).
- Không dùng exception cho luồng điều khiển bình thường.
- Không nuốt tín hiệu **huỷ** (cancellation): người dùng huỷ thì phải để nó lan ra.

## ENG-5. Hiệu năng
- Tối ưu dựa trên **số đo**, không dựa trên phỏng đoán. Không tối ưu sớm.
- Tránh cấp phát, serialize lặp và query thừa. Để ý bộ nhớ khi xử lý dữ liệu lớn.
- Để ý đồng thời và thread-safety. Không chặn thread trong code bất đồng bộ.
- Không thêm cache, song song, batching hay chạy nền khi chưa hiểu đánh đổi (tính nhất quán, làm mất hiệu lực, thứ tự).
- Không hy sinh tính đúng hay tính dễ đọc vì hiệu năng khi không có lý do rõ.

## ENG-6. Kiến trúc
- Giữ ranh giới module và layer sẵn có. Không tạo phụ thuộc vòng.
- Áp SOLID thực dụng, không máy móc.
- Không tạo interface cho mọi class. Interface chỉ có ở chỗ cần thay thế được: lưu trữ, dịch vụ ngoài, test double.
- Không đưa design pattern vào chỉ vì có sẵn. Tránh generic framework và base class thừa. Ưu tiên composition.
- Không thiết kế lại kiến trúc trong một task không liên quan.
- Không thêm thư viện hay công nghệ mới (ORM, framework, cache…) khi chưa được duyệt.

## ENG-7. Log và quan sát
- Ghi log ở đúng biên. Không ghi trùng một lỗi ở nhiều layer.
- Log có ngữ cảnh (id, người dùng, đối tượng) nhưng **không chứa dữ liệu nhạy cảm**: token, mật khẩu, key, dữ liệu cá nhân.
- Dùng structured logging (template + tham số), không nối chuỗi.
- Phân biệt lỗi nghiệp vụ dự kiến (cảnh báo) với lỗi hệ thống bất ngờ (lỗi).
- Hành vi khi lỗi phải đoán trước được.

## ENG-8. Bảo mật
- Không hardcode credential, API key, token, mật khẩu, **kể cả trong file cấu hình môi trường dev được commit**.
- Kiểm và làm sạch input chưa tin cậy. Kiểm quyền ở đúng biên. Theo nguyên tắc quyền tối thiểu.
- Không lộ thông tin nhạy cảm qua response hay log.
- Để ý injection (SQL, lệnh, đường dẫn), lỗi phân quyền, deserialize không an toàn.
- Không làm yếu cơ chế bảo mật để code cho dễ.

## ENG-9. Test
- Đổi hành vi thì thêm hoặc sửa test: cả ca thành công lẫn thất bại, ca biên, ca huỷ khi liên quan.
- Tránh test chỉ kiểm chi tiết cài đặt bên trong.
- Không sửa hay xoá test hiện có chỉ để build qua.
- **Chưa chạy thì không được nói test đã qua.**
- Sửa tính năng cũ thì giữ hành vi cũ tương thích, trừ khi yêu cầu nói khác.

## ENG-10. Phạm vi thay đổi và tương thích ngược
- Hiểu cài đặt hiện tại trước khi sửa. Không sửa file không liên quan.
- Không đổi tên API public, cột DB, field dữ liệu trao đổi khi không có yêu cầu rõ.
- Tránh breaking change trừ khi được yêu cầu. Giữ quy tắc nghiệp vụ hiện có.
- Không âm thầm đổi giá trị mặc định hay hành vi lỗi.
- Xem lại diff cuối để bắt thay đổi vô tình.

## ENG-11. Quy trình mỗi task
**Trước khi code:** hiểu yêu cầu → đọc code liên quan → nắm quy ước và phụ thuộc → chọn giải pháp nhỏ nhất → lường tác dụng phụ
và vấn đề tương thích → làm các bước bắt buộc của dự án (tài liệu, ticket…).

**Trong khi code:** thay đổi tập trung, theo quy ước sẵn có, xử lý lỗi và huỷ đúng, trình bày theo `presentation.md`.

**Sau khi code:**
1. Đọc lại code đã sửa.
2. Bỏ code thừa.
3. Kiểm null và async.
4. Xem lại bảo mật và xử lý lỗi.
5. Build và chạy test.
6. Xem diff cuối.
7. Làm các bước kết thúc bắt buộc của dự án.

## ENG-12. Definition of Done
Task xong khi đủ các điều sau:
- chức năng đúng yêu cầu;
- theo kiến trúc sẵn có;
- trình bày đúng `presentation.md`;
- không thêm phức tạp thừa;
- xử lý lỗi và huỷ đúng;
- không sửa code không liên quan;
- build và test **đã thực sự chạy**;
- không có regression đã biết;
- đủ Definition of Done riêng của dự án.

Đạt rồi thì dừng, không refactor tiếp.

## ENG-13. Mẫu báo cáo của agent AI
Báo cáo bằng **tiếng Việt** (trừ khi dự án quy định khác), ngắn gọn:
- **Thay đổi:** làm gì, file quan trọng nào.
- **Quyết định kỹ thuật:** lý do của các quyết định không hiển nhiên, đánh đổi.
- **Kiểm chứng:** kết quả build/test **thật**. Nói rõ phần nào chưa kiểm được.
- **Vấn đề còn lại:** chỉ nêu rủi ro thật. Không có thì ghi "không có vấn đề đáng kể". Mỗi lỗi nêu ra phải ghi **nguồn gốc** (có
  sẵn trong code hay do agent gây ra) và **mức chắc chắn** (đã kiểm chứng hay suy đoán).

Không đưa thêm đề xuất refactor khi code đã đạt.

---

**Nguyên tắc cuối:** viết code như thể người khác sẽ bảo trì nó trong 5 năm. Ưu tiên cách nhàm chán, dễ đoán, thẳng thắn.
