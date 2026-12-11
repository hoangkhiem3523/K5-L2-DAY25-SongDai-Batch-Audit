# TK-1 · Sai độ cao đáy box hàng loạt (L-Z) làm box bay lơ lửng trên mặt đường

- **Mã:** TK-1
- **Batch:** lo6
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** L-Z
- **Hiện tượng:** Toàn bộ 192 box 3D (Car, Cyclist, Pedestrian) trong lô lo6 bị dịch chuyển cao độ đáy z-h/2 lên phía trên trung bình +0.52m so với mặt đường thực tế.
- **Bằng chứng:** `batch_report.json` báo `median_dz_car = +0.518m`, `e2_rate = 77.8%`; `audit_log.csv` các dòng p3, p10, p11 ở frame s01f43 xác nhận trực quan trên góc nhìn Side view điểm LiDAR bánh xe và mặt đường nằm tụt hẳn xuống dưới đáy hộp.
- **Ví dụ:** Frame s01f43, box Car `pp_id: 185` (score 0.97) và `pp_id: 857` (score 0.93) có đáy box ở cao độ z-h/2=-1.23m trong khi cao độ mặt đất cục bộ là -1.75m.
- **Tác động:** 192 box thuộc toàn bộ các class; nếu Release mà không sửa, các thuật toán dự báo quỹ đạo và lập kế hoạch di chuyển của xe tự hành sẽ coi đây là chướng ngại vật bay trên không, dẫn đến phanh gấp nguy hiểm hoặc bỏ qua va chạm gầm xe.
- **Đề nghị:** Đội model kiểm tra lại khâu hiệu chỉnh độ cao cảm biến LiDAR (calib extrinsic Z) và module ước lượng mặt đất phẳng (Ground Plane Estimation/RANSAC) trong pipeline tiền xử lý khi trích xuất dữ liệu cho batch này.
- **Đã làm:** Nhóm đã dùng script `scripts/fix_lot.py` tịnh tiến toàn bộ lô xuống `dz = -0.52m`, đưa trung vị đáy box Car về đúng -1.75m (chạm khít mặt đường, tỷ lệ cờ E2 giảm xuống mức an toàn).
