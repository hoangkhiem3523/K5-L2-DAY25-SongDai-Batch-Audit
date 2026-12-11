# Pre-label có tiết kiệm công không · Nhóm SongDai

Frame Day 24 đã đo: s01f10 · bản CSV sau khi sửa: `local/t1_final.csv` (r2_L1_K2) · lệnh: `python scripts/prelabel.py cost …`

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa | 9 | 2 | 3 | 2 | 3.9 |
| pre-label → Day 24 v1 | 11 | 0 | 3 | 1 | 1.9 |
| bản bạn sửa → Day 24 v1 | 10 | 2 | 1 | 0 | 1.3 |

Vẽ mới toàn bộ tốn 1 × số box = 13.0 công. Sửa pre-label tiết kiệm được: **70.0%** công sức (chi phí sửa 3.9 so với 13.0 vẽ mới).

Một lỗi `checks.py` bắt được: Lỗi ngược hướng yaw (`E1` / `yaw_diff > 90°`) trên Cyclist `9453` và Pedestrian `9459` · Một lỗi nó bỏ sót: Bỏ sót vật thể thực tế bị khuất (`E5`), không phát hiện được thiếu Bus và Truck ở làn xa khi mật độ điểm LiDAR thưa.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| s01f10 | 9447 | Car | 0.94 | Khoảng cách gần (x=3.2m, y=-5.0m), cụm điểm LiDAR dày đặc phủ rõ 2 mặt, kích thước (4.23x1.68x1.42m) chuẩn theo Bảng 4.3 và yaw chuẩn. |
| s01f10 | 9448 | Car | 0.91 | Xe đi cùng chiều ở khoảng cách trung bình (y=-23.9m), tâm box khớp tâm điểm LiDAR, cao độ đáy box z-h/2 khớp mặt đường. |
| s01f10 | 9451 | Car | 0.88 | Xe phía trước (y=21.4m), không bị che khuất (occluded=0), hướng di chuyển thẳng hàng với luồng giao thông. |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| s01f10 | 9453 | Cyclist | 0.52 | Bị ngược hướng (yaw = 1.38 rad bị lệch gần 180° so với hướng di chuyển thực tế, phải sửa yaw về 4.67 rad). |
| s01f10 | 9459 | Pedestrian | 0.46 | Lệch góc quay yaw nghiêm trọng và tâm box bị lệch so với cụm điểm người đi bộ; score thấp. |
| s01f10 | 9460 | Cyclist | 0.38 | Box ma (E6) ở rìa vùng quét (x=-17.3m, y=-7.5m), thực chất là cụm nhiễu mặt đất/vật cản ven đường, bản chuẩn đã xóa bỏ. |

Tôi tin model ở **class Car trong cự ly gần đến trung bình (< 30 m) và không bị che khuất** vì tín hiệu phản xạ LiDAR đủ dày đặc để định hình khối 3D rõ nét, tỷ lệ giữ nguyên đạt trên 80%. Không tin model ở **vật thể nhỏ (Pedestrian, Cyclist) hoặc cự ly xa (> 35 m)** vì mật độ điểm LiDAR thưa dễ gây đoán sai hướng yaw hoặc tạo box ma từ nhiễu.
