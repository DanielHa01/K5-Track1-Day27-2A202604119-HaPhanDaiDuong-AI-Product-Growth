# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Harbor Docs
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Độ trễ giá trị đầu tiên lớn nhất · hiện 67 ngày · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Độ trễ giá trị đầu tiên lớn nhất | max(18;25;41;52;67;46 đang chờ) = 67 ngày | ≤21 / >21–42 / >42 ngày | TỰ TÍNH L1 | G1 · 2–6 tuần | ĐỎ |
| BÁO SỚM | L2 | Ghế dùng tuần bình quân pilot | (71+64+55+38+22+15)/6 = 44,17% | chưa có mốc | TỰ ĐO · 28/12/2026 | G1 · 2–6 tuần | XÁM |
| VẬN HÀNH | O1 | Giờ triển khai mỗi khách | Chưa có giờ thực tế | ≤14,4 / >14,4–16,4 / >16,4 giờ | TỰ TÍNH O1 | G2 · 1–4 tuần | XÁM |
| VẬN HÀNH | O2 | Chi phí AI dự phóng/ghế dùng/tháng | Chưa có log 7 ngày | ≤20.000 / >20.000–22.083,33 / >22.083,33đ | TỰ TÍNH O2 | G2 · 1–4 tuần | XÁM |
| VẬN HÀNH | O3 | Rơi ở an toàn/mua hàng | 2/7 = 28,57%; còn cơ hội đang chờ | chưa có mốc | TỰ ĐO · 28/12/2026 | G1 · 2–6 tuần | XÁM |
| VẬN HÀNH | O4 | Chu kỳ bán trung vị | Thiếu ngày mở/ký; 14 tuần Khối 1 chỉ là bình quân nền | ≤12 / >12–14 / >14 tuần | TỰ TÍNH O4 | G1 · 2–6 tuần | XÁM |
| KẾT QUẢ | G1 | Pilot chuyển hợp đồng | 2/5 = 40%; loại P6 đang chạy | chưa có mốc | TỰ ĐO · 28/12/2026 | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn dự phóng lớn nhất | max(47/10,8;47/3,6) = 13,06 tháng; chi phí triệu đồng theo Khối 1 | ≤10 / >10–12 / >12 tháng | TỰ TÍNH G2 | — | ĐỎ |

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. ⏹ NẾU L1 >42 ngày TRONG 6 pilot gần nhất VÀ mẫu ≥5, có ≥2 ca quá 42 ngày THÌ dừng pilot mới 7 ngày, hỗ trợ P6 dùng biên bản trong giao ban; KHÔNG THÌ không giảm giá để bù thiếu giá trị.
2. ⏹ NẾU O1 >16,4 giờ TRONG 1 khách bàn giao/30 ngày VÀ đủ timesheet THÌ dừng tùy biến mới, chuẩn hóa cài đặt; KHÔNG THÌ không miễn phí thêm tích hợp.
3. NẾU O2 >22.083,33đ (trần chưa làm tròn) TRONG 2 cửa sổ 7 ngày VÀ mỗi cửa sổ ≥20 ghế, đủ log THÌ giới hạn retry 1 lần, thử mô hình rẻ trên 10 biên bản; KHÔNG THÌ không giấu chi phí hoặc hạ chất lượng.
4. NẾU O4 >14 tuần TRONG 3 hợp đồng gần nhất VÀ đủ ngày mở/ký THÌ gửi hồ sơ an toàn, chốt lịch duyệt với 3 cơ hội lâu nhất; KHÔNG THÌ không giảm giá ép ký.
5. ⏹ NẾU G2 >12 tháng TRONG hợp đồng mới/tháng VÀ có ≥1 hợp đồng xác định số ghế THÌ dừng báo giá mới dưới 44 ghế, giảm công triển khai K2; KHÔNG THÌ không giảm giá hoặc đổi điều khoản đã ký.

- GUARDRAIL: Khi rút ngắn L1, O1 không được vượt 16,4 giờ/khách; vượt thì không tính là cải thiện. Khi giảm O2, 10 biên bản kiểm thử phải không có lỗi sai quyết định hoặc người phụ trách.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, ưu tiên xử lý giá trị: mẫu 6 pilot, P4=52, P5=67 và P6 đang chờ 46 ngày đều >42. Luật 5 cũng đủ điều kiện do K2 có 40 ghế, dự phóng 13,06 >12 tháng; luật 2–4 chưa đủ dữ liệu.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 · 13/01/2027 | Số pilot có nguyên nhân chậm được khách xác nhận | ≥ 5/6 pilot trong nhóm hiện tại | Biên bản phỏng vấn có xác nhận, lưu trong CRM trước cổng | FIX một lần: CS phỏng vấn nốt và sửa checklist trong 7 ngày |
| Ngày 60 · 12/02/2027 | L1 của nhóm pilot ký sau khi sửa onboarding | ≤ 42 ngày, nhóm có ≥ 5 pilot | Log ngày ký và lần dùng biên bản thật; ca đang chờ vẫn tính tuổi | PIVOT sang một phân khúc có quy trình họp đơn giản hơn |
| Ngày 90 · 14/03/2027 | G2 của hợp đồng mới trong 30 ngày trước cổng | ≤ 12 tháng, có ≥ 1 hợp đồng | Hợp đồng và bảng tính hoàn vốn cùng giả định Khối 1 | KILL cấu trúc chào bán hiện tại, dừng chi CAC cho gói này |

- KILL CRITERIA: Đến 14/03/2027, nếu G2 của nhóm hợp đồng mới 30 ngày vẫn >12 tháng hoặc không có hợp đồng mới để kiểm chứng, tôi dừng cấu trúc chào bán hiện tại và chi CAC cho gói này.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Ghế dùng tuần | Log sự kiện dùng thật và 2 tuần đo để chốt mốc; hiện đã có 44,17% từ đề | 28/12/2026 |
| O1 · Giờ triển khai | Timesheet thực tế từng khách; không lấy dự toán 24 giờ làm số tháng đầu | 28/12/2026 |
| O2 · Chi phí AI | Log 7 ngày gồm retry/lỗi tính tiền và ghế dùng; không lấy mức 30.000đ của Khối 1 làm số thực đo | 28/12/2026 |
| O3 · Rơi ở an toàn/mua hàng | Trạng thái CRM và lý do rơi qua 2 tuần để có mốc; 2/7 chưa phải xác suất cuối | 28/12/2026 |
| O4 · Chu kỳ bán | Xuất ngày mở/ký từ CRM; nếu chưa đủ 3 hợp đồng thì tiếp tục XÁM | 28/12/2026 |
| G1 · Pilot chuyển hợp đồng | Đối soát pilot kết thúc, hợp đồng qua 2 tuần; nếu chưa có thêm mẫu thì chưa chốt mốc | 28/12/2026 |
