# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp ký hợp đồng năm, trả theo số ghế đã mua.
- Ai dùng: Nhân viên dùng biên bản trong họp giao ban; người dùng khác người duyệt mua.
- Chạm người dùng cuối: Không có trung gian phân phối; Harbor Docs cung cấp sản phẩm trực tiếp cho nhân viên của khách doanh nghiệp.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Tôi chọn B2B vì doanh nghiệp trả tiền, nhân viên sử dụng và Harbor Docs phục vụ họ trực tiếp qua sản phẩm, không qua đối tác phân phối.

## Bộ chỉ số của mô hình: đo được hay chưa

Chưa có deck Day 27 trong repo nên tôi chưa xác nhận danh sách dưới đây khớp đầy đủ slide B2B. Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| L1 · Thời gian tới giá trị đầu tiên | Đo được hôm nay | Khối 2: ngày ký tới biên bản dùng trong giao ban; ca chưa đạt phải giữ số ngày đang chờ. |
| L2 · Tỷ lệ ghế dùng hằng tuần | Đo được hôm nay | Khối 2: tỷ lệ của từng pilot; cần log để xác nhận hành vi dùng thật. |
| O1 · Giờ triển khai mỗi khách | Chưa đo được, làm được trong 2 tuần | Khối 1 chỉ có dự toán 24 giờ; cần timesheet thực tế. |
| O2 · Chi phí AI mỗi ghế đang dùng | Chưa đo được, làm được trong 2 tuần | Khối 1 chỉ có mức 30.000đ; cần log chi phí và số ghế dùng thật. |
| O3 · Rơi ở an toàn/mua hàng | Đo được hôm nay | Khối 2: 2 cơ hội chết trên 7 cơ hội đã tới bước này. |
| O4 · Chu kỳ bán | Chưa đo được, làm được trong 2 tuần | Khối 1 chỉ có bình quân 14 tuần; cần ngày mở và ký từng cơ hội trong CRM. |
| G1 · Pilot chuyển hợp đồng | Đo được hôm nay | Khối 2: 2 hợp đồng trên 5 pilot đã kết thúc. |
| G2 · Hoàn vốn CAC và triển khai | Chưa đo được, làm được trong 2 tuần | Có thể dự phóng từ Khối 1 và số ghế Khối 2; cần chi phí từng khách để xác nhận thực tế. |
| MRR/ARR | Đo được hôm nay | Khối 2 có 160 ghế; Khối 1 có giá 120.000đ/ghế/tháng, suy ra MRR 19,2 triệu và ARR 230,4 triệu nếu không chiết khấu. |
| Độ phủ phễu | Đo được hôm nay | Khối 2: 9 cơ hội / chỉ tiêu 3 hợp đồng = 3 lần; chưa có xác suất theo giai đoạn. |
| Giữ chân khách, NRR và mở rộng ghế | Chưa đo được, làm được trong 2 tuần | Lập báo cáo ghế và doanh thu đầu/cuối kỳ; chưa kết luận gia hạn hợp đồng năm từ tháng đầu. |
