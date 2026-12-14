# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 13/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Chuyển đổi Free -> Paid (7 ngày) · hiện 5,1% · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt trong 24h | 34% (4.080 / 12.000) | chưa có mốc | TỰ ĐO | O1 | XÁM |
| BÁO SỚM | L2 | Chuyển đổi Free -> Paid (7 ngày) | 5,1% | ≥ 8% / 5%–<8% / < 5% | TỰ TÍNH | G1 | VÀNG |
| BÁO SỚM | L3 | Chi phí AI nhóm P90 (Heavy User) | 85.000đ (Khối 1) | ≤ 65.000đ / 65.001đ–85.000đ / > 85.000đ | TỰ TÍNH | G2 | VÀNG |
| VẬN HÀNH | O1 | Người dùng hoạt động tuần (WAU cốt lõi) | 37% (Đợt 1 W4) · 20% (Đợt 3 W4) | chưa có mốc | TỰ ĐO | O2 | XÁM |
| VẬN HÀNH | O2 | Giữ chân tháng 1 (M1 Retention) | Chưa có số gia hạn tháng 2 | ≥ 85% / 75%–<85% / < 75% | TỰ TÍNH | G1 | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ LTV / CAC | Chưa đủ số churn tháng | ≥ 3,0 / 2,0–<3,0 / < 2,0 | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G2 | Biên lợi nhuận gộp (Gross Margin) | 71,7% ((99.000−28.000)÷99.000) | ≥ 71% / 65%–<71% / < 65% | TỰ TÍNH | | XANH |

## 5 luật (⏹ = luật ngừng)

1. Luật 1 · L2 ⏹: NẾU L2 < 5% TRONG 2 tuần liên tiếp VÀ ≥ 100 user Free mới/tuần THÌ dừng quảng cáo kéo user Free và siết gói Free còn 1 cuộc họp/tháng KHÔNG THÌ không đổ thêm tiền quảng cáo bù số lượng.
2. Luật 2 · L3 ⏹: NẾU L3 > 85.000đ/tháng TRONG 2 tuần liên tiếp THÌ đóng băng giới hạn 30 giờ/tháng cho gói 99.000đ và tách nhóm dùng nặng sang gói Pro 199.000đ KHÔNG THÌ không giữ gói không giới hạn hoặc tăng giá đồng loạt.
3. Luật 3 · O2 ⏹: NẾU O2 < 75% TRONG 2 cohort tháng liên tiếp VÀ ≥ 30 user trả tiền/cohort THÌ dừng tính năng mới và gọi 10 khách hủy để sửa lỗi cốt lõi KHÔNG THÌ không tung khuyến mãi giảm giá gia hạn.
4. Luật 4 · G1: NẾU G1 < 2,0 TRONG 1 tháng THÌ cắt 50% ngân sách kênh quảng cáo CAC cao nhất và tối ưu onboarding KHÔNG THÌ không mở rộng kênh quảng cáo mới.
5. Luật 5 · G2: NẾU G2 < 65% TRONG 1 tháng THÌ chuyển đổi model LLM/STT rẻ hơn cho tác vụ đơn giản và nén audio KHÔNG THÌ không cắt giảm chất lượng biên bản nhóm trả tiền cốt lõi.

- GUARDRAIL: Khi đẩy L2 lên bằng cách siết tính năng hoặc nhắc nâng cấp, L1 (Kích hoạt trong 24h) không được giảm quá 10% so với trung bình 2 tuần trước; giảm sâu hơn thì không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 (L2 ⏹) có nguy cơ chạy đầu tiên, vì L2 đang ở mức 5,1% (sát ngưỡng Đỏ < 5%) và Đợt 3 sau chiến dịch quảng cáo lớn có retention W4 tụt mạnh xuống 20%.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | Kích hoạt trong 24h (L1) | ≥ 40% tài khoản mới tạo xong 1 biên bản thật | Bảng sự kiện app (`meeting_summary_created`) | FIX: sửa luồng onboarding và ghi âm ngay màn hình đầu |
| Ngày 60 | Chuyển đổi Free -> Paid (L2) | ≥ 8% trong 7 ngày đầu | Đối chiếu bảng user Free và cổng thanh toán | PIVOT: chuyển từ mô hình Freemium sang dùng thử có thẻ 7 ngày |
| Ngày 90 | Tỷ lệ LTV / CAC (G1) | ≥ 3,0 | Báo cáo cohort doanh thu ròng sau AI và chi phí ads | KILL: dừng chi tiền quảng cáo B2C, đóng sản phẩm cá nhân |

- KILL CRITERIA: Đến ngày 13/03/2027 (Ngày 90), nếu tỷ lệ LTV/CAC vẫn < 2,0 sau khi đã FIX onboarding và siết gói Free thì dừng hoàn toàn mảng B2C.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt trong 24h | Đo đủ 2 chu kỳ tuần để chốt mốc Xanh/Vàng/Đỏ | 28/12/2026 |
| O1 · Người dùng hoạt động tuần | Đo đủ 2 chu kỳ tuần để chốt mốc Xanh/Vàng/Đỏ | 28/12/2026 |
| O2 · Giữ chân tháng 1 | Chờ hết tháng thứ 2 của cohort đầu tiên để có số gia hạn | 13/01/2027 |
| G1 · Tỷ lệ LTV / CAC | Cần số Churn tháng thực tế từ O2 | 13/01/2027 |
