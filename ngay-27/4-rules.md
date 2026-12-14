# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L2 ⏹
- NẾU: L2 < 5%
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ít nhất 100 người dùng Free mới
- THÌ: Dừng toàn bộ chiến dịch quảng cáo trả phí kéo user Free và cắt giảm gói miễn phí xuống còn tối đa 1 cuộc họp/tháng
- KHÔNG THÌ: Không đổ thêm tiền quảng cáo để bù số lượng user trả tiền mới

## Luật 2 · L3 ⏹
- NẾU: L3 > 85.000đ/tháng
- TRONG: 2 tuần liên tiếp (quy đổi theo tốc độ tiêu thụ tháng)
- THÌ: Đóng băng giới hạn phút ghi âm/xử lý AI ở mức 30 giờ/tháng cho gói 99.000đ và tách nhóm dùng trên 30 giờ sang gói Pro giá 199.000đ
- KHÔNG THÌ: Không giữ nguyên gói không giới hạn hoặc tăng giá đồng loạt cho tất cả user bình thường

## Luật 3 · O2 ⏹
- NẾU: O2 < 75%
- TRONG: 2 cohort tháng liên tiếp
- VÀ: mỗi cohort có ít nhất 30 người dùng trả tiền
- THÌ: Dừng toàn bộ tính năng mới trong sprint tới, gọi trực tiếp cho 10 khách vừa hủy gia hạn để tìm nguyên nhân và sửa lỗi cốt lõi
- KHÔNG THÌ: Không tung khuyến mãi giảm giá gia hạn để giữ chân khách bằng mọi giá

## Luật 4 · G1
- NẾU: G1 < 2,0
- TRONG: 1 tháng (tính theo cohort mới nhất đủ dữ liệu)
- THÌ: Cắt 50% ngân sách kênh quảng cáo có CAC cao nhất và chuyển sang tối ưu luồng onboarding nâng tỷ lệ chuyển đổi Free -> Paid
- KHÔNG THÌ: Không mở rộng thêm kênh quảng cáo mới khi kinh tế đơn vị chưa đạt chuẩn

## Luật 5 · G2
- NẾU: G2 < 65%
- TRONG: 1 tháng
- THÌ: Đàm phán lại hoặc chuyển đổi model LLM/STT rẻ hơn cho các tác vụ tóm tắt đơn giản và bật cơ chế nén audio trước khi gửi API
- KHÔNG THÌ: Không cắt giảm chất lượng biên bản họp của nhóm khách hàng trả tiền cốt lõi

## Guardrail

- Khi đẩy tỷ lệ chuyển đổi Free -> Paid (L2) lên bằng cách siết tính năng hoặc nhắc nâng cấp, tỷ lệ Kích hoạt trong 24h (L1) không được giảm quá 10% so với mức trung bình 2 tuần trước đó; nếu giảm sâu hơn thì thay đổi đó không tính là thắng.
