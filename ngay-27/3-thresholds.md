# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Độ trễ giá trị đầu tiên lớn nhất | ≤ 21 ngày | > 21 đến 42 ngày | > 42 ngày | TỰ TÍNH: xem phép tính L1 | Tôi giữ thời gian xử lý pilot trong phần runway còn lại sau hai chu kỳ bán và dự phòng. |
| L2 | Ghế hoạt động tuần bình quân pilot | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Chưa có chuẩn nội bộ; không lấy tỷ lệ ghế dùng làm tỷ lệ ghế trả tiền. |
| O1 | Giờ triển khai mỗi khách | ≤ 14,4 giờ | > 14,4 đến 16,4 giờ | > 16,4 giờ | TỰ TÍNH: xem phép tính O1 | Khách 40 ghế chỉ đạt hoàn vốn 12 tháng nếu giảm công triển khai hoặc đổi kinh tế đơn vị. |
| O2 | Chi phí AI dự phóng mỗi ghế dùng/tháng | ≤ 20.000đ | > 20.000 đến 22.083,33đ | > 22.083,33đ | TỰ TÍNH: xem phép tính O2 | Giới hạn chi phí được suy từ khách 40 ghế dùng đủ và mục tiêu hoàn vốn 12 tháng. |
| O3 | Tỷ lệ rơi ở an toàn/mua hàng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Mẫu ít và còn cơ hội chưa ngã ngũ nên tôi chưa gắn mốc ngành. |
| O4 | Chu kỳ bán trung vị | ≤ 12 tuần | > 12 đến 14 tuần | > 14 tuần | TỰ TÍNH: xem phép tính O4 | Chu kỳ kéo dài làm mất cơ hội chạy hai vòng bán trước khi hết tiền. |
| G1 | Pilot chuyển hợp đồng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Tôi cần mẫu pilot kết thúc có cùng định nghĩa trước khi chốt mốc. |
| G2 | Hoàn vốn dự phóng lớn nhất ở khách mới | ≤ 10 tháng | > 10 đến 12 tháng | > 12 tháng | TỰ TÍNH: xem phép tính G2 | Lấy khách hoàn vốn chậm nhất để hợp đồng lớn không che khách bán lỗ mục tiêu. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### L1

- Khối 1: runway 9 tháng, chu kỳ bán 14 tuần. Tôi quy ước 1 tháng = 30,33 ngày, nên 9 tháng ≈ 39 tuần.
- Giả định quản trị: dành 2 chu kỳ bán và giữ 5 tuần dự phòng; ngân sách xử lý pilot = 39 − 2 × 14 − 5 = 6 tuần = 42 ngày.
- Tôi đặt xanh ở nửa ngân sách: 42 ÷ 2 = 21 ngày; vàng > 21 đến 42; đỏ > 42. Đây là lựa chọn quản trị, không phải benchmark ngành.
- Đo số ngày lớn nhất trong 6 pilot ký gần nhất: ca đạt dùng ngày tới giá trị đầu tiên; ca chưa đạt dùng tuổi chờ tới ngày chốt số. Không loại ca chưa đạt để làm đẹp số.

### O1

- Khối 1: doanh thu khách 40 ghế = 40 × 120.000 = 4.800.000đ/tháng.
- Khi dùng đủ ghế, chi phí AI = 40 × 30.000 = 1.200.000đ; lãi sau AI = 4.800.000 − 1.200.000 = 3.600.000đ/tháng.
- Trần công triển khai để hoàn vốn 12 tháng = 12 × 3.600.000 − 35.000.000 = 8.200.000đ.
- Đơn giá công quy đổi = 12.000.000 ÷ 24 = 500.000đ/giờ; trần giờ = 8.200.000 ÷ 500.000 = 16,4 giờ.
- Tôi dành 1.000.000đ dự phòng: (8.200.000 − 1.000.000) ÷ 500.000 = 14,4 giờ cho mức xanh; vàng đến 16,4; đỏ vượt trần.

### O2

- Giữ nguyên CAC và triển khai Khối 1: 35.000.000 + 12.000.000 = 47.000.000đ/khách.
- Lãi cần mỗi tháng = 47.000.000 ÷ 12 ≈ 3.916.666,67đ.
- Chi phí AI tối đa mỗi ghế khi 40 ghế đều dùng = 120.000 − 47.000.000 ÷ (12 × 40) ≈ 22.083,33đ/tháng.
- Tôi chọn xanh ≤ 20.000đ để giữ khoảng đệm 22.083,33 − 20.000 = 2.083,33đ; vàng đến trần; đỏ vượt trần. Khi so sánh dùng trần chưa làm tròn.
- Cảnh báo sớm: lấy chi phí 7 ngày gần nhất / số ghế dùng thật trong 7 ngày × 30/7, gồm retry và các lệnh gọi lỗi có tính tiền. Đây là dự phóng, không chờ hóa đơn cuối tháng.
- Mức 30.000đ trong Khối 1 đã vượt trần ở kịch bản này. O1 và O2 là hai cách sửa thay thế khi giữ các biến khác cố định, không cộng hai khoản tiết kiệm vào cùng phép tính.

### O4

- Dùng ngân sách L1: 39 − 6 tuần pilot − 5 tuần dự phòng = 28 tuần cho hai vòng bán.
- Trần một vòng = 28 ÷ 2 = 14 tuần; tôi đặt xanh = 14 − 2 = 12 tuần để có thêm 2 tuần đệm, vàng đến 14, đỏ > 14.
- Giả định các ngân sách thời gian nối tiếp là bảo thủ; chu kỳ bán thực tế có thể chồng lấn pilot. Không tự cộng thời gian pilot hai lần vào ngày ký trong CRM.

### G2

- Khối 1: hoàn vốn theo lãi sau AI, chưa tính các chi phí khác; đây là dự phóng lạc quan, không phải dòng tiền thực tế.
- Với N ghế đều trả tiền và đều dùng: lãi tháng = N × (120.000 − 30.000) = N × 90.000đ.
- Hoàn vốn = 47.000.000 ÷ (N × 90.000) tháng; khách 40 ghế = 47.000.000 ÷ 3.600.000 ≈ 13,06 tháng, vượt 12 tháng.
- Muốn ≤ 12 tháng: N ≥ 47.000.000 ÷ (12 × 90.000) ≈ 43,52, làm tròn lên 44 ghế.
- Xanh ≤ 10 tháng là mức đệm tôi chọn: 12 − 2 = 10 tháng, tương ứng ít nhất 53 ghế; vàng > 10 đến 12, đỏ > 12.
