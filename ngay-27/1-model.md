# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Khách hàng cá nhân tự cài app và tự bấm thanh toán gói tháng 99.000đ trên cổng thanh toán (App Store / Google Play / Stripe).
- Ai dùng: Chính khách hàng cá nhân đó mở app ghi âm cuộc họp và đọc biên bản hằng ngày/hằng tuần (cùng một người với người trả tiền).
- Chạm người dùng cuối: Không có trung gian, vì Keeply phân phối trực tiếp app đến tay người dùng cá nhân, sở hữu trực tiếp dữ liệu sự kiện trong app và thông tin thanh toán.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến trực tiếp từ người dùng cá nhân tự thanh toán gói 99.000đ/tháng, người dùng thật là chính họ, và chúng tôi chạm trực tiếp họ qua app Keeply mà không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Tỷ lệ kích hoạt (Activation: tạo xong biên bản đầu tiên trong 24h) | Đo được hôm nay | Bảng sự kiện trong app (event `meeting_summary_created` theo `user_id` mới) |
| Tỷ lệ chuyển đổi Free -> Paid | Đo được hôm nay | Đối chiếu bảng người dùng gói Free và cổng thanh toán (Stripe/IAP) |
| Tỷ lệ giữ chân tháng 1 (M1 Retention) | Đo được hôm nay | Cohort người dùng trả tiền trên bảng sự kiện và hóa đơn gia hạn tháng 2 |
| Tỷ lệ rời bỏ hàng tháng (Monthly Churn) | Đo được hôm nay | Cổng thanh toán (số user hủy gia hạn / tổng user trả tiền đầu kỳ) |
| Chi phí AI trung bình mỗi user trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng) và hóa đơn API nhà cung cấp LLM/STT chia cho số user trả tiền |
| Chi phí AI của nhóm 10% dùng nặng nhất (P90 Heavy User) | Đo được hôm nay | Khối 1 (85.000đ/tháng) và log token/phút ghi âm theo từng `user_id` |
| Chi phí AI mỗi user miễn phí | Đo được hôm nay | Khối 1 (2.500đ/tháng) và log API gắn nhãn tier `free` |
| CAC (chi phí thu hút mỗi user trả tiền) | Đo được hôm nay | Khối 1 (420.000đ) và báo cáo chi tiêu quảng cáo chia cho số user trả tiền mới |
| Biên lợi nhuận gộp (Gross Margin) | Đo được hôm nay | Tính từ giá gói 99.000đ và chi phí AI trung bình từ Khối 1 |
| Thời gian hoàn vốn CAC (CAC Payback) | Chưa đo được, làm được trong 2 tuần | Cần ghép bảng doanh thu ròng sau chi phí AI theo cohort với chi phí quảng cáo |
| Tỷ lệ giới thiệu tự nhiên (Organic Referral Rate) | Chưa biết cách đo | Chưa gắn mã giới thiệu hoặc khảo sát nguồn biết đến app khi đăng ký |
