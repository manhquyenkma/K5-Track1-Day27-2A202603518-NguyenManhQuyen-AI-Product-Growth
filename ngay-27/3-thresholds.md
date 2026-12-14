# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt trong 24h | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Chưa có dữ liệu lịch sử nội bộ cho app Keeply nên cần đo 2 tuần đầu để lấy baseline. |
| L2 | Chuyển đổi Free -> Paid (7 ngày) | ≥ 8% | 5% – < 8% | < 5% | TỰ TÍNH: xem phép tính L2 | Dưới 5% thì chi phí AI cho nhóm Free (2.500đ/người) đội vào CAC thực tế làm vỡ mục tiêu hoàn vốn 6 tháng. |
| L3 | Chi phí AI nhóm P90 (Heavy User) | ≤ 65.000đ | 65.001đ – 85.000đ | > 85.000đ | TỰ TÍNH: xem phép tính L3 | Vượt 85.000đ/tháng thì lãi gộp nhóm này giảm dưới 14.000đ và có nguy cơ lỗ trực tiếp trên từng user. |
| O1 | Người dùng hoạt động tuần (WAU cốt lõi) | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Nhịp họp của từng nhóm khách cá nhân khác nhau nên cần 2 chu kỳ đo thực tế trước khi chốt ngưỡng. |
| O2 | Giữ chân tháng 1 (M1 Retention) | ≥ 85% | 75% – < 85% | < 75% | TỰ TÍNH: xem phép tính O2 | Để đạt LTV/CAC ≥ 3 với CAC 420.000đ, thời gian ở lại trung bình phải đạt 17,75 tháng nên giữ chân tháng đầu không thể tụt sâu. |
| G1 | Tỷ lệ LTV / CAC | ≥ 3,0 | 2,0 – < 3,0 | < 2,0 | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty trong Khối 1 quy định LTV/CAC ≥ 3,0 để đảm bảo hiệu quả tăng trưởng. |
| G2 | Biên lợi nhuận gộp (Gross Margin) | ≥ 71% | 65% – < 71% | < 65% | TỰ TÍNH: xem phép tính G2 | Dưới 71% thì lãi gộp mỗi user/tháng thấp hơn 70.000đ, không kịp hoàn vốn CAC 420.000đ trong 6 tháng. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### L2

- Lãi gộp mỗi user trả tiền/tháng = 99.000 − 28.000 = 71.000đ/tháng.
- Tổng lãi gộp trong 6 tháng (mục tiêu hoàn vốn) = 71.000 × 6 = 426.000đ.
- CAC quảng cáo đã là 420.000đ, nên nếu cộng thêm chi phí AI nhóm Free (2.500đ/user/tháng) thì tổng chi phí thu hút phải giữ gần mức 450.000đ (tức chi phí Free ≤ 30.000đ cho mỗi user Paid, tương ứng tối đa 12 user Free cho 1 user Paid).
- Tỷ lệ chuyển đổi tối thiểu để giữ chi phí Free ≤ 30.000đ/user Paid = 1 ÷ (12 + 1) ≈ 7,7% (làm tròn mốc Xanh ≥ 8%).
- Nếu chuyển đổi < 5% (tức ≥ 19 user Free cho 1 user Paid), chi phí Free ≥ 19 × 2.500 = 47.500đ, đẩy CAC thực tế lên ≥ 467.500đ (> 426.000đ lãi gộp 6 tháng) → Đỏ.

### L3

- Giá gói tháng = 99.000đ.
- Nếu chi phí AI nhóm P90 = 85.000đ/tháng (Khối 1), lãi gộp nhóm này = 99.000 − 85.000 = 14.000đ/tháng (biên gộp chỉ còn 14.000 ÷ 99.000 ≈ 14,1%).
- Nếu vượt 85.000đ/tháng, nhóm P90 tiến sát điểm hòa vốn (99.000đ) và kéo tụt biên gộp chung → Đỏ (> 85.000đ).
- Mức an toàn (Xanh) ≤ 65.000đ để giữ lãi gộp nhóm dùng nặng ≥ 34.000đ/tháng (≥ 34%).

### O2

- Để LTV/CAC ≥ 3 với CAC = 420.000đ → LTV tối thiểu = 3 × 420.000 = 1.260.000đ.
- Với lãi gộp 71.000đ/tháng, thời gian ở lại trung bình tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng.
- Tỷ lệ rời bỏ (churn) trung bình tháng tối đa = 1 ÷ 17,75 ≈ 5,63%/tháng (tương ứng retention dài hạn ~94,4%/tháng).
- Do tháng đầu (M1) thường có tỷ lệ rơi rụng cao hơn các tháng sau, đặt mốc Xanh ≥ 85%, Vàng 75% – < 85%, Đỏ < 75% để kịp cảnh báo trước khi LTV tụt dưới 3× CAC.

### G1

- Từ Khối 1: mục tiêu công ty là LTV/CAC ≥ 3, với CAC = 420.000đ → LTV tối thiểu = 3 × 420.000 = 1.260.000đ.
- Do đó Xanh ≥ 3,0; Vàng 2,0 – < 3,0; Đỏ < 2,0.

### G2

- Lãi gộp hiện tại theo Khối 1 = 99.000 − 28.000 = 71.000đ/tháng → Biên gộp = 71.000 ÷ 99.000 ≈ 71,7%.
- Để hoàn vốn CAC 420.000đ trong ≤ 6 tháng, lãi gộp tối thiểu mỗi tháng = 420.000 ÷ 6 = 70.000đ/tháng.
- Biên gộp tối thiểu tương ứng = 70.000 ÷ 99.000 ≈ 70,7% → Xanh ≥ 71%, Vàng 65% – < 71%, Đỏ < 65%.
