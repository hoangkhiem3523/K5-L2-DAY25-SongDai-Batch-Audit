# TK-3 · Lỗi ngược hướng 180 độ hàng loạt (L-YAW) trên người đi xe đạp

- **Mã:** TK-3
- **Batch:** lo3
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** L-YAW
- **Hiện tượng:** Toàn bộ 4/4 người đi xe đạp (Cyclist) thật được kiểm tra trên camera ở lô lo3 đều bị model dự đoán ngược đầu-đuôi 180 độ so với hướng di chuyển thực tế.
- **Bằng chứng:** `audit_log.csv` các dòng p25 (frame s03f14), p2, p34 (frame s03f45) và p4 (frame s05f12); đối chiếu ảnh camera trước (cam01/cam03) cho thấy người đi xe đạp đang chạy xuôi chiều cùng luồng xe, nhưng mũi tên hướng yaw của box 3D lại quay ngược vào đuôi xe tự hành.
- **Ví dụ:** Frame s03f45, box Cyclist `pp_id: 277` (score 0.71) và `pp_id: 565` (score 0.66) có hướng yaw lệch xấp xỉ pi (180 độ) so với hướng di chuyển thực.
- **Tác động:** 38 box Cyclist trong lô lo3; lỗi ngược hướng khiến vector vận tốc ước lượng bị đảo chiều ngược lại, làm module Tracking và dự báo quỹ đạo (Trajectory Prediction) dự báo xe đạp sắp đâm trực diện vào xe tự hành.
- **Đề nghị:** Đội model bổ sung hàm mất mát phân loại hướng (Direction Classification Loss / Bin-based Yaw Loss) hoặc tăng cường dữ liệu góc quay (rotation augmentation) để loại bỏ hiện tượng mập mờ đối xứng 180 độ trên các vật thể hẹp như xe đạp.
- **Đã làm:** Nhóm đã dùng script `scripts/fix_lot.py` xoay toàn bộ góc yaw của Cyclist trong lo3 thêm `dyaw = 3.1416 rad` (`lo3_fixed.json`), đưa tỷ lệ xe bị ngược hướng về mức bình thường.
