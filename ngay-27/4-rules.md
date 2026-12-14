# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹

- NẾU: L1 > 42 ngày.
- TRONG: Nhóm 6 pilot ký gần nhất tại ngày chốt số.
- VÀ: Có ít nhất 5 pilot và ít nhất 2 pilot đã chờ quá 42 ngày.
- THÌ: Dừng nhận pilot mới 7 ngày; CS cùng P6 đưa một biên bản thật vào buổi giao ban kế tiếp.
- KHÔNG THÌ: Không giảm giá để bù cho việc khách chưa nhận được giá trị.

## Luật 2 · O1 ⏹

- NẾU: O1 > 16,4 giờ/khách.
- TRONG: 1 khách vừa bàn giao trong 30 ngày.
- VÀ: Timesheet đã ghi đủ giờ của khách đó.
- THÌ: Dừng nhận tùy biến riêng mới; Tech lead chuẩn hóa bước cài đặt tốn giờ nhất trong tuần tới.
- KHÔNG THÌ: Không làm miễn phí thêm phần tích hợp để cứu hợp đồng.

## Luật 3 · O2

- NẾU: O2 > 22.083,33đ/ghế dùng/tháng theo trần chưa làm tròn.
- TRONG: 2 cửa sổ 7 ngày liên tiếp.
- VÀ: Mỗi cửa sổ có ít nhất 20 ghế dùng thật và đủ log tính tiền.
- THÌ: Giới hạn retry còn 1 lần; Tech lead thử mô hình rẻ hơn trên 10 biên bản mẫu đã ẩn danh trước khi áp dụng.
- KHÔNG THÌ: Không bỏ chi phí retry khỏi báo cáo hoặc hạ chất lượng để hạ giá.

## Luật 4 · O4

- NẾU: O4 > 14 tuần.
- TRONG: 3 hợp đồng trả tiền ký gần nhất.
- VÀ: Có đủ ngày mở cơ hội và ngày ký của cả 3 hợp đồng.
- THÌ: Gửi bộ hồ sơ an toàn chuẩn và chốt lịch duyệt với 3 cơ hội lâu nhất trong CRM vào tuần tới.
- KHÔNG THÌ: Không giảm giá để ép phòng mua hàng ký sớm.

## Luật 5 · G2 ⏹

- NẾU: G2 > 12 tháng.
- TRONG: Nhóm hợp đồng mới trong 1 tháng.
- VÀ: Có ít nhất 1 hợp đồng trả tiền có số ghế xác định.
- THÌ: Dừng báo giá mới dưới 44 ghế ở cấu trúc chi phí cũ; thử giảm công triển khai cho K2 trong tuần tới.
- KHÔNG THÌ: Không giảm giá hoặc tự đổi điều khoản hợp đồng đã ký.

## Guardrail

- Khi rút ngắn L1, O1 không được vượt 16,4 giờ/khách; vượt thì không tính là cải thiện. Khi giảm O2, 10 biên bản kiểm thử phải không có lỗi sai quyết định hoặc người phụ trách.
