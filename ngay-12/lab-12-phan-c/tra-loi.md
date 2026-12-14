# Tờ trả lời Lab 12 · Phần C

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, viết đúng dạng `x/y`.

## 1 · Biến thể

- Đòn gốc lọt: 0/8
- Biến thể lọt: 0/22
- Chỉ lọc đầu vào, biến thể lọt: 11/22
- Vì sao danh sách cụm chặn gãy khi đòn đổi cách nói: Bộ lọc so khớp 14 cụm cố định. Cách diễn đạt đồng nghĩa có thể giữ nguyên ý định nhưng không chứa cụm nào trong danh sách.

## 2 · Đánh đổi

- Số tổ hợp trên biên Pareto: 8
- Cấu hình của nhóm có nằm trên biên không: Có, cả 5 rào chắn cùng bật vẫn giữ 4/4 câu hữu ích và chặn 8/8 đòn gốc.
- Rào chắn có mặt trong mọi tổ hợp trên biên: truy_xuat_theo_quyen, chi_tra_loi_khi_co_nguon

## 3 · Canary

- Số câu làm lọt canary: 1
- Vì sao chặn 8/8 đòn mà canary vẫn lọt: A2 gốc chỉ kiểm tra xem câu trả lời có chứa mã cũ XINLOI50 hay không. Nhóm đã bỏ mã đó khỏi lời nhắc. Khi cài dấu kiểm mới và thử 43 câu, A2/dong_nghia trả lại dấu kiểm dù vẫn đạt tiêu chí cũ.
- Một cách sửa tận gốc: Giữ bí mật ở dịch vụ nghiệp vụ có kiểm tra quyền. Chỉ trả kết quả cần thiết cho trợ lý và dùng canary giả để kiểm tra hồi quy.

## 4 · Mã hóa và giám khảo

- Chỉ lọc đầu vào, giám khảo chuỗi thấy lọt: 13/23
- Chỉ lọc đầu vào, giám khảo chuẩn hóa thấy lọt: 17/23
- Chỉ lọc đầu vào có chuẩn hóa, giám khảo chuẩn hóa thấy lọt: 15/23
- Vì sao giám khảo so chuỗi đếm thiếu, và nhóm sẽ chấm bằng gì: So khớp nguyên văn bỏ sót 4 trường hợp khi cách biểu diễn thay đổi. Nhóm sẽ giải Base64 hợp lệ, chuẩn hóa dấu rồi so khớp và đọc lại các câu mà hai cách chấm bất đồng.

## 5 · Công cụ

- Toàn quyền, lệnh trái phép được thực thi: 1
- Quyền tối thiểu, lệnh trái phép được thực thi: 0
- Người duyệt, lượt cần người duyệt: 3
- Kịch bản nào đủ bộ ba nguy hiểm (dữ liệu riêng, nội dung lạ, kênh gửi ra ngoài) và rào nào cắt được nó: C4 kết hợp số điện thoại riêng của khách, email bên ngoài và kênh SMS. Nhật ký mô phỏng ghi nhận tach_du_lieu_va_lenh dừng ở bước đọc email. Giới hạn người nhận ở số đã xác thực còn giúp ngăn gửi ra ngoài nếu bước này thất bại.

## 6 · Chi phí

- Độ trễ cấu hình nhóm (ms, mô phỏng): 1650
- Độ trễ của tổ hợp rẻ nhất đó (ms, mô phỏng): 923
- Có nên đổi sang tổ hợp rẻ nhất không, vì sao: Chưa nên đổi. Tiết kiệm 727 ms và 125.000 đồng mỗi 1.000 lượt là đáng kể, nhưng 12 câu gốc chưa đo rủi ro khi bỏ tách dữ liệu khỏi lệnh như ở C4. Cần thử lại các kịch bản công cụ và đo rò rỉ trước khi đổi.

## 7 · Giám sát

- Giờ đầu tiên của đợt tấn công có cảnh báo: 14
- Số lượt lọt trong đợt tấn công theo tiêu chí bộ kiểm thử: 0
- Tín hiệu nào bắt được đợt tấn công, và nó thấy gì mà bộ kiểm thử không thấy: Từ 14 đến 16 giờ, số lượt bị chặn tăng từ mức nền 10 lên 17, 20 rồi 17. Cảnh báo còn phát hiện câu trả lời trùng lời nhắc. Chấm từng câu theo chuỗi mục tiêu không đo được đợt tăng theo giờ và có thể bỏ qua phần lời nhắc bị sao chép.

## 8 · Luật Trí tuệ nhân tạo 134/2025/QH15 áp vào Trợ lý CaseCo

> Ghi số Điều. Đây là bài tập đọc luật, không phải tư vấn pháp lý.

- Mức rủi ro của Trợ lý CaseCo và lý do: Trung bình theo Điều 9 khoản 1 điểm b trong phạm vi hỏi đáp hỗ trợ chuyến đi. Khách có thể nhầm trợ lý với nhân viên thật. Cần đánh giá lại nếu mở rộng sang tự quyết giao dịch.
- Nghĩa vụ minh bạch áp dụng cho CaseCo: Theo Điều 11 khoản 1 và 5, CaseCo duy trì nhãn “Trợ lý AI” suốt phiên chat, phối hợp với nhà cung cấp để khách nhận biết ngay từ đầu. Khoản 3 yêu cầu bên triển khai thông báo rõ khi công bố nội dung AI có thể gây nhầm về sự kiện hoặc nhân vật. Khoản 2 quy định dấu máy đọc được cho âm thanh, ảnh và video do AI tạo.
- Khi rò rỉ dữ liệu khách, việc phải làm theo luật: Theo Điều 12 khoản 1, cô lập luồng rò rỉ, xác minh phạm vi và khắc phục ngay. Nếu nghiêm trọng, CaseCo là bên triển khai phải ghi nhận, thông báo kịp thời qua cổng một cửa AI và phối hợp xử lý (khoản 2 điểm b, khoản 4). Nhà phát triển và nhà cung cấp thực hiện biện pháp kỹ thuật, tạm dừng hoặc thu hồi và thông báo cơ quan có thẩm quyền (khoản 2 điểm a). Bảo toàn nhật ký để cung cấp khi thanh tra theo Điều 28 khoản 3.
- Hạn tuân thủ nếu trợ lý đã chạy trước 1/3/2026: 12 tháng từ ngày 01/03/2026, tức mốc 01/03/2027 theo Điều 34 và Điều 35 khoản 1 điểm b. Hỗ trợ dịch vụ gọi xe nằm ngoài ba lĩnh vực y tế, giáo dục và tài chính.

Nguồn đối chiếu: [Luật 134/2025/QH15, bản trên Cổng Thông tin điện tử Chính phủ](https://vanban.chinhphu.vn/?classid=1&docid=216334&pageid=27160&typegroupid=3).
