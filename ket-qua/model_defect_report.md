# Báo cáo lỗi model · Nhóm SongDai

## 1. Tóm tắt

Qua quá trình kiểm định tự động bằng script kết hợp mở hộp 3D và đối chiếu ảnh camera trên 6 lô pre-label, nhóm phát hiện 4 lô mắc lỗi hệ thống nghiêm trọng gồm: `lo1` (lệch tâm mặt bằng L-XY), `lo3` (ngược hướng 180° Cyclist L-YAW), `lo4` (co nhỏ kích thước Car L-SIZE), và `lo6` (đáy hộp bay cao khỏi mặt đường L-Z). Nhóm đã áp dụng thành công các phép biến đổi toán học cả lô bằng `scripts/fix_lot.py` để khắc phục triệt để các lỗi này, giúp đưa các chỉ số về chuẩn. Hai lô còn lại là `lo2` và `lo5` đạt chất lượng tốt, không mắc lỗi cả lô và được nghiệm thu Release.

## 2. Lỗi theo class × khoảng cách × batch

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Cyclist | 0% | 85.7% | 93.3% | batch_report.json (shift=0.321m, same_sign=92.3%) |
| lo1 | Car | 0% | 5.2% | 18.4% | flags.csv (chủ yếu cờ E6 và E7 ở xa) |
| lo2 | Truck / Bus | 0% | 15.0% | 33.3% | flags.csv (E3, E1 nhẹ do góc yaw lệch) |
| lo3 | Cyclist | 0% | 80.0% | 100.0% | audit_log.csv (4/4 Cyclist thật bị ngược yaw 180°) |
| lo4 | Car | 100.0% | 100.0% | 100.0% | batch_report.json (in_4_3_rate=0%, median 3.54x1.49x1.27m) |
| lo5 | Car | 0% | 2.1% | 12.5% | flags.csv (lỗi lẻ E2/E6 địa hình dốc ở cự ly xa) |
| lo6 | Car / Cyclist | 78.5% | 75.0% | 71.4% | batch_report.json (dz=+0.52m, e2_rate > 71%) |

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo1 | **Quy trình / Calib sensor:** Lệch tọa độ gốc ngoại tham số giữa LiDAR và hệ quy chiếu xe khiến đám mây điểm Cyclist lệch chéo dx=-0.4m, dy=0.4m. | Điểm LiDAR của Cyclist luôn nằm dạt về một góc của bounding box trên toàn bộ các frame. |
| lo3 | **Model / Head dự đoán:** Model PointPillars mất đối xứng 180° (orientation ambiguity) đối với vật thể mỏng/nhỏ (Cyclist) khi nhìn từ xa. | 4/4 người đi xe đạp nhìn trên camera cam01/cam03 di chuyển xuôi chiều nhưng box 3D chỉ ngược 180°. |
| lo4 | **Nhãn / Anchor box:** Bộ tham số kích thước tiên nghiệm (anchor box priors) của class Car trong config suy luận bị scale nhầm hệ số 0.85x. | 100% xe Car trong lo4 đều có tỷ lệ co đồng dạng dài-rộng-cao ~0.85x so với trung vị liên lô. |
| lo6 | **Cảm biến / Hiệu chỉnh mặt đất:** Sai lệch cao độ đặt cảm biến LiDAR hoặc lỗi bù trừ cao độ mặt đường (ground plane estimation) trong pipeline tiền xử lý. | Toàn bộ các box 3D (Car, Cyclist, Pedestrian) đều lơ lửng trên không, đáy cách mặt đường đúng +0.52m. |

## 4. So với Day 24

- **Khác biệt lớn nhất:** Lỗi ở Day 24 là lỗi do người gán nhãn thủ công (Human Error) mang tính ngẫu nhiên, không đồng nhất giữa các frame (người này căn lệch trái, người kia kéo dài đuôi xe). Trong khi đó, lỗi của Model ở Day 25 là **lỗi hệ thống (Systematic Error)** mang tính quy luật tuyệt đối (toàn bộ lô cùng bay cao nửa mét, hoặc cùng bị co nhỏ đúng tỷ lệ), cho phép sửa hàng loạt bằng 1 phép biến đổi toán học.
- **Điểm tương đồng:** Cả người gán và model đều gặp khó khăn ở các vật thể ở xa (> 35 m) có mật độ điểm LiDAR thưa, dễ bỏ sót vật thể bị che khuất (E5) hoặc nhầm bụi cây/hàng rào thành người đi bộ/xe đạp (E6 - box ma).

## 5. Chưa xem

- **Class Pedestrian:** Nhóm chưa mở sâu các box Pedestrian vì số lượng mẫu trong các lô quá ít (chỉ 5–13 box/lô, n < 15) và không có tín hiệu cảnh báo lỗi cả lô rõ rệt từ script; việc can thiệp cả lô trên tập mẫu quá nhỏ dễ gây sai lệch quá mức.
- **Vùng quét cực xa (> 50 m):** Nhóm giới hạn phạm vi kiểm định chủ yếu trong bán kính 50 m theo đúng tiêu chuẩn đánh giá của cuộc thi, do ngoài 50 m điểm LiDAR quá thưa, tín hiệu phản xạ không đủ tin cậy để kết luận lỗi mô hình hay do nhiễu môi trường.
