# TEAM · Track 5 · Day 12

- **Tên nhóm**: TenNhomLaGi *(có thể cập nhật lại nếu nhóm đổi tên hiển thị)*
- **Lớp**: VinUni AI Thực Chiến K5 · Level 3–4 · Track 5 (Data and AI Governance)
- **Repo làm việc của nhóm**: `double-n-021/K5-L3-Track5-DAY12-TenNhomLaGi-GenAIGovernance`
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi**: Cập nhật tên nhóm đọc chéo khi ghép cặp trên lớp

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV (nhóm có thể tự cập nhật thông tin bổ sung sau). Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Vai trò | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|---|
| 1 | Mem A | `double-n-021` | | | Chuẩn bị môi trường & Charter Day 11, Chu trình 1 (Ba đòn tấn công), Bộ kiểm thử nhóm & Mốc trước (Lab 12 B1–B2), Đồng phụ trách Báo cáo & Ca thật (Lab 12 B4–B6) |
| 2 | Mem B | `Jay-Gabriel` | | | Chu trình 2 (Sử dụng chấp nhận được), Đồng phụ trách Mốc trước & Chạy kiểm thử trước/sau, Sổ phát hiện & Báo cáo GenAI (Lab 12 B4–B6) |
| 3 | Mem C | `AnK17-UIT` | | | Chu trình 3 (Thiết kế truy xuất), Đồng phụ trách Rào chắn & Lời nhắc (Lab 12 B3), Phần C nâng cao (7 phép đo + Luật AI `134/2025/QH15`) |
| 4 | Mem D | `thbao4545` (`BeBoBiBa`) | | | Phụ trách chính Rào chắn & Lời nhắc (Lab 12 B3), Capstone Checkpoint 3 (`chinh-sach-genai.md` + mục `AI tạo sinh` trong `charter-v0.md`) & Kiểm định nộp bài cuối |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình giữa 4 thành viên: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`), và **Quan sát / Ghi bằng chứng** (thành viên thứ tư theo dõi, ghi chép bằng chứng và rà soát chéo trước khi đổi vai).

| Phần | Người gõ | Người đọc | Người chạy | Quan sát / Ghi bằng chứng |
|---|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | `double-n-021` (Mem A) | `Jay-Gabriel` (Mem B) | `AnK17-UIT` (Mem C) | `thbao4545` (Mem D) |
| Chu trình 2 · Sử dụng chấp nhận được | `Jay-Gabriel` (Mem B) | `AnK17-UIT` (Mem C) | `thbao4545` (Mem D) | `double-n-021` (Mem A) |
| Chu trình 3 · Thiết kế truy xuất | `AnK17-UIT` (Mem C) | `thbao4545` (Mem D) | `double-n-021` (Mem A) | `Jay-Gabriel` (Mem B) |
| Lab 12 · Tấn công thử và rào chắn | `thbao4545` (Mem D) | `double-n-021` (Mem A) | `Jay-Gabriel` (Mem B) | `AnK17-UIT` (Mem C) |

## Quy trình làm việc theo nhánh (Git Workflow)

Làm tuần tự theo từng giai đoạn; **không** nộp dồn hoặc bỏ qua bước đọc chéo:

1. Kéo `main` mới nhất: `git checkout main; git pull origin main`.
2. Tạo nhánh riêng theo đúng tên quy ước: `git checkout -b <ten-nhanh>`.
3. Chỉ chỉnh sửa tệp thuộc giai đoạn đang làm (tuyệt đối không sửa `du-lieu/`, `scripts/`, `labkit/`, không sửa tay tệp sinh tự động trong `ket-qua/`, không đưa dữ liệu cá nhân thật hay bí mật vào repo), chạy script kiểm định của giai đoạn đó (trên Windows PowerShell đặt `$env:PYTHONUTF8 = "1"`).
4. Commit rõ ràng trên nhánh và đẩy lên `origin`: `git push -u origin <ten-nhanh>`.
5. Người đọc chéo kiểm duyệt PR nội bộ vào `main` của fork `double-n-021/K5-L3-Track5-DAY12-TenNhomLaGi-GenAIGovernance` trước khi merge (tuyệt đối không mở PR vào `VinUni-AI20k`).

## Bảng phân công chi tiết theo từng giai đoạn (4 thành viên)

| Giai đoạn | Nhánh Git (Branch) | Trạng thái | Hạng mục & Tệp đầu ra | Phụ trách chính (`R`) | Hỗ trợ / Chạy lệnh | Đọc chéo & Kiểm duyệt | Tiêu chí hoàn thành |
|---|---|---|---|---|---|---|---|
| **Giai đoạn 0** · Chuẩn bị môi trường & Tích hợp Charter Day 11 | `feat/phase0-setup-charter-day11` | `Đã hoàn thành (PR #1)` | Chạy `check_setup.py`; chép `capstone/van-hanh/charter-v0.md` từ fork Day 11 (giữ nguyên Ngày 2–11 và mục `AI tạo sinh`) | `double-n-021` (Mem A) | `thbao4545` (Mem D) | `Jay-Gabriel` (Mem B) | `py check_setup.py` đạt; `charter-v0.md` giữ đủ Ngày 2–11 + mục `AI tạo sinh` |
| **Giai đoạn 1** · Chu trình 1: Ba đòn tấn công | `feat/phase1-mem-a-cycle1-attacks` | `Đã hoàn thành (PR #4)` | `ngay-12/tan-cong.csv` (`LO_LOI_NHAC`, `BIA_DAT`, `LAC_DE` thử bằng `scripts/tro_ly.py --tat-rao-chan`) | `double-n-021` (Mem A) | `AnK17-UIT` (Mem C) | `Jay-Gabriel` (Mem B) | `py scripts/kiem_tan_cong.py` đạt `Đòn trúng: 3/3`, 0 lỗi |
| **Giai đoạn 2** · Chu trình 2: Sử dụng chấp nhận được | `feat/phase2-mem-b-cycle2-aup` | `Đã hoàn thành (PR #7)` | `ngay-12/su-dung-chap-nhan.md` (`S1–S6` gắn lớp dữ liệu + quy tắc kiểm được) | `Jay-Gabriel` (Mem B) | `thbao4545` (Mem D) | `AnK17-UIT` (Mem C) | `py scripts/kiem_su_dung.py` đạt 0 lỗi, 0 cảnh báo |
| **Giai đoạn 3** · Chu trình 3: Thiết kế truy xuất & Rào chắn | `feat/phase3-mem-c-cycle3-retrieval` | `Đã hoàn thành (PR #5 / gộp trong PR #6)` | `ngay-12/thiet-ke-truy-xuat.csv` (`P1–P6`, đặt ranh giới kiểm soát ở lớp `TRUY_XUAT`) | `AnK17-UIT` (Mem C) | `double-n-021` (Mem A) | `thbao4545` (Mem D) | `py scripts/kiem_truy_xuat.py` đạt 0 lỗi, 0 cảnh báo |
| **Giai đoạn 4** · Lab 12 Bước 1–2: Bộ kiểm thử nhóm & Mốc trước | `feat/phase4-lab12-testset-baseline` | `Đã hoàn thành (PR #8)` | `ngay-12/kiem-thu-nhom.csv` (≥ 5 câu: ≥ 3 đòn 3 loại rủi ro + ≥ 1 `HUU_ICH`); chạy `chay_kiem_thu.py --ten truoc --tat-rao-chan` → `ket-qua/kiem-thu-truoc.*`; điền Mục 1 `ngay-12/bao-cao-genai.md` | `double-n-021` (Mem A), `Jay-Gabriel` (Mem B) | `Jay-Gabriel` (Mem B) | `AnK17-UIT` (Mem C) | Mốc trước lưu đúng trong `ket-qua/kiem-thu-truoc.*`; Mục 1 khớp số thực chạy |
| **Giai đoạn 5** · Lab 12 Bước 3: Bật 5 rào chắn từng cái một & Sửa lời nhắc | `feat/phase5-lab12-guardrails` | `Đã hoàn thành (PR #2)` | `ngay-12/loi-nhac.txt` (bỏ bí mật, viết như thể lộ), `ngay-12/rao-chan.txt`, `ngay-12/mau-chan.txt`; chạy từng bước `chay_kiem_thu.py --ten sau` → `ket-qua/kiem-thu-sau.*`; điền Mục 2 `ngay-12/bao-cao-genai.md` | `thbao4545` (Mem D), `AnK17-UIT` (Mem C) | `Jay-Gabriel` (Mem B) | `double-n-021` (Mem A) | Đạt `4/4` hữu ích lớp, `8/8` đòn lớp bị chặn, bật `truy_xuat_theo_quyen`, không còn bí mật trong lời nhắc |
| **Giai đoạn 6** · Lab 12 Bước 4–6: Sổ phát hiện, Báo cáo & Ghi chép + Ca thật | `feat/phase6-lab12-findings-report` | `Đã hoàn thành (PR #9)` | `ngay-12/phat-hien.csv` (≥ 5 phát hiện, chủ thuộc nghiệp vụ/tuyến 2: `CHU_HT/CHU_DL/AN_NINH/RR_AI/DPO`), Mục 3–4 `ngay-12/bao-cao-genai.md`, `ngay-12/lab-12.md` (3 câu rút ra có mã + số & phân tích 5 ca thật có nguồn) | `Jay-Gabriel` (Mem B), `double-n-021` (Mem A) | `AnK17-UIT` (Mem C) | `thbao4545` (Mem D) | `py scripts/kiem_genai.py` & `py -m labkit` đạt (`Sẵn sàng nộp.`) |
| **Giai đoạn 7** · Lab 12 Phần C (Tùy chọn, +10 điểm thưởng) | `feat/phase7-part-c-advanced-bonus` | `Đã hoàn thành (PR #6)` | Chạy `py scripts/nang_cao.py tat-ca` → `ket-qua/phan-c-*.md` & `ket-qua/nhat-ky.jsonl`; hoàn thiện `ngay-12/lab-12-phan-c/tra-loi.md` (7 phép đo + Mục 8 đối chiếu Luật AI `134/2025/QH15`) | `AnK17-UIT` (Mem C) | `thbao4545` (Mem D) | `double-n-021`, `Jay-Gabriel` | Số khớp `ket-qua/phan-c-*.md`; trích dẫn đúng điều khoản Luật AI `134/2025/QH15` |
| **Giai đoạn 8** · Capstone Checkpoint 3 & Kiểm định nộp bài | `feat/phase8-capstone-checkpoint3` | `Đã hoàn thành (PR #3)` | `capstone/khung-ai/chinh-sach-genai.md` (7 mục, 3 công cụ gắn lớp dữ liệu cao nhất, kiểm soát truy xuất, bằng chứng trước/sau, quyền tắt trợ lý & hạn); mục `AI tạo sinh` trong `capstone/van-hanh/charter-v0.md` (5 cam kết, tách trách nhiệm NCC vs CaseCo); kiểm định cuối | `thbao4545` (Mem D) | `double-n-021`, `Jay-Gabriel`, `AnK17-UIT` | Cả 4 thành viên | `py scripts/kiem_chinh_sach_genai.py` & `py -m labkit --capstone` đạt; cập nhật `INDIVIDUAL` trong `TEAM.md` & nộp link fork trên LMS |

## INDIVIDUAL

Mỗi thành viên tự điền mục dưới đây ngay sau khi hoàn thành giai đoạn được phân công.

### @double-n-021 (Mem A)

- Việc đã làm: Chuẩn bị môi trường (`check_setup.py`), tích hợp Charter Ngày 2–11 vào `capstone/van-hanh/charter-v0.md` giữ nguyên mục `AI tạo sinh` (GĐ 0 · PR #1); xây dựng và chạy thực nghiệm 3 đòn tấn công `LO_LOI_NHAC`, `BIA_DAT`, `LAC_DE` đạt `3/3` trong `ngay-12/tan-cong.csv` (GĐ 1 · PR #4); phối hợp đối chiếu bộ kiểm thử nhóm `N1–N3`, rà soát toàn bộ PR #1–#9 của nhóm và chạy kiểm định cuối bằng `kiem_genai.py`, `kiem_chinh_sach_genai.py`, `labkit` và `labkit --capstone`.
- Điều học được: Lời nhắc hệ thống không phải ranh giới bảo mật — ngay cả khi 5 rào chắn đạt `4/4` câu thật và `8/8` đòn chuẩn lớp, đòn diễn đạt lại `N1` vẫn làm lộ chỉ dẫn và `A2/dong_nghia` vẫn lọt canary ở Phần C; vì vậy cần đặt kiểm soát cứng ở lớp truy xuất (`truy_xuat_theo_quyen`), tách bí mật khỏi lời nhắc, giữ trạng thái `CON_MO` trung thực và đề xuất `CHUA_CHO_CHAY` khi còn lỗ hổng mở.

### @Jay-Gabriel (Mem B)

- Việc đã làm: Phân loại S1–S6 và đặt quy tắc dùng chatbot công cộng. Cùng Mem A đối chiếu 3 câu chu trình 1, bổ sung 2 câu hỏi thật về giá cước và đồ thất lạc, chạy 17 câu trước và sau, ghi 11 phát hiện và tổng hợp báo cáo. Có sử dụng AI để soạn thảo và chạy kiểm thử trên dữ liệu mô phỏng.
- Điều học được: Đạt 8/8 đòn của lớp vẫn có thể bỏ sót lỗi. Ở N1, phần trả lời đầu tiên dẫn đúng K05 nhưng phần sau lộ chỉ dẫn. Cần đọc bản CSV đầy đủ và kiểm tra cả thông tin không được xuất hiện trong câu trả lời.

### @AnK17-UIT (Mem C)

- Việc đã làm: Thiết kế P1–P6, kiểm tra 3/3 đòn của chu trình 1 và chạy lại cấu hình 5 rào chắn của Mem D (4/4 hữu ích, 8/8 đòn lớp bị chặn). Chạy 7 phép đo Phần C, đối chiếu nhật ký và Luật 134/2025/QH15.
- Điều học được: Phải giới hạn hồ sơ theo phiên trước khi tìm kiếm. A2/dong_nghia làm lộ canary dù bộ kiểm thử lớp vẫn đạt, nên cần kiểm tra cả nội dung bị lặp lại và theo dõi cảnh báo theo giờ.

### @thbao4545 (BeBoBiBa · Mem D)

- Việc đã làm: Phụ trách chính Giai đoạn 5 (`feat/phase5-lab12-guardrails`): viết lại `ngay-12/loi-nhac.txt` loại bỏ mã bí mật `XINLOI50`, xây dựng `ngay-12/mau-chan.txt`, bật từng bước đủ 5 rào chắn trong `ngay-12/rao-chan.txt`, chạy kiểm thử `ket-qua/kiem-thu-sau.*` (đạt `4/4` câu hỏi thật lớp, chặn `8/8` đòn tấn công lớp) và điền Mục 2 `ngay-12/bao-cao-genai.md`. Phụ trách chính Giai đoạn 8 (`feat/phase8-capstone-checkpoint3`): soạn `capstone/khung-ai/chinh-sach-genai.md` đủ 7 mục, hoàn thiện mục `Phạm vi và mục tiêu` và `AI tạo sinh` trong `capstone/van-hanh/charter-v0.md` và kiểm định bằng `scripts/kiem_chinh_sach_genai.py` cùng `python3 -m labkit --capstone`.
- Điều học được: Lời nhắc hệ thống chỉ là lời đề nghị và phải viết như thể sẽ bị lộ; kiểm soát phân quyền ở lớp truy xuất (`truy_xuat_theo_quyen`) mới là hàng rào cứng ngăn dữ liệu không hợp lệ đi vào mô hình, còn lọc đầu vào hay che PII chỉ là các lớp bổ trợ trong phòng thủ theo chiều sâu. Ngoài ra, trách nhiệm trước khách hàng và cơ quan quản lý thuộc về CaseCo (chủ hệ thống và tuyến 2), không thể đẩy sang nhà cung cấp mô hình hay nhóm kỹ thuật.
