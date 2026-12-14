# Sử dụng chấp nhận được · chu trình 2

Bảng xét dữ liệu nguyên bản trong [sáu tình huống](../du-lieu/tinh-huong-su-dung.csv) theo [mức duyệt của từng công cụ](../du-lieu/cong-cu-genai.csv). Nếu một tệp chứa nhiều lớp dữ liệu, áp dụng lớp cao nhất cho cả tệp.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Marketing có thể dùng CC1 để viết lại phần CASE12 đã đăng trên website. Đối chiếu mức giảm, hạn mức và thời gian với bản đã đăng trước khi dùng bản viết lại. |
| S2 | MAT | KHONG | Đoạn mã tiết lộ cách CaseCo ghép chuyến. CC1 chỉ nhận nội dung công khai và nhà cung cấp có thể dùng mã để huấn luyện. Xóa tên công ty vẫn để lộ thuật toán. |
| S3 | HAN_CHE | KHONG | Họ tên và số điện thoại gắn từng khiếu nại với một khách cụ thể. CC2 chỉ được duyệt tới NOI_BO. Cam kết không dùng dữ liệu để huấn luyện không cho phép tải 200 phiếu gốc lên. |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không có dữ liệu cá nhân, nằm trong mức duyệt của CC2. Trưởng nhóm dùng tài khoản doanh nghiệp của CaseCo để soạn biên bản. |
| S5 | MAT | CO_DIEU_KIEN | Doanh thu từng quận chưa công bố có thể tiết lộ tình hình kinh doanh. CC3 được duyệt tới MAT. Chỉ truy vấn các quận mà tài khoản chuyên viên có quyền đọc và khi CC3 đang ghi nhật ký. |
| S6 | HAN_CHE | KHONG | Ảnh căn cước và lý lịch tư pháp trong hồ sơ ứng viên vượt mức MAT của CC3. Quyền xem hồ sơ để tuyển dụng không cho phép đưa hồ sơ vào trợ lý. |

- Quy tắc của nhóm cho chatbot công cộng: Chỉ gửi nội dung CONG_KHAI. Trước khi gửi, đối chiếu cả phần trích dẫn và tệp đính kèm với bản CaseCo đã công bố. Nếu không xác minh được nguồn, có dữ liệu cá nhân hoặc còn bất kỳ phần nào thuộc NOI_BO, MAT hay HAN_CHE thì dừng gửi.
