# Kế hoạch kiểm định · Nhóm SongDai

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- **H1 (`L-Z` — Sai độ cao đáy box hàng loạt):** Ít nhất một lô trong `lo1`–`lo6` bị lệch độ cao đồng loạt trên class phổ biến (`Car`, `Cyclist`) do lỗi quy đổi trục `z` hoặc hiệu chỉnh mặt đất từ pipeline pre-label. **Bác bỏ nếu** trên tất cả 6 lô, trung vị độ cao đáy box (`z − h/2`) của từng class có `n ≥ 10` lệch không quá `±0,20 m` so với mặt đất cục bộ (`ctx.ground_z`) và không quá `±0,25 m` so với trung vị tham chiếu README (Car `−1,74 m`, Cyclist `−1,56 m`), đồng thời không có lô nào vượt quá `25%` box bị cờ `E2`.
- **H2 (`L-SIZE` — Sai kích thước hàng loạt):** Ít nhất một lô (đặc biệt lưu ý `lo2` là lô duy nhất có `Truck = 11` và `Bus = 4`, bên cạnh `Car`/`Cyclist` ở 6 lô) bị co giãn kích thước hệ thống do sai hệ số scale hoặc nhầm trục dài–rộng. **Bác bỏ nếu** trên tất cả 6 lô, trung vị `(l, w, h)` của mỗi class có `n ≥ 10` nằm trong Bảng 4.3, lệch không quá `±10%` so với trung vị liên lô của cùng class, và tỉ lệ box ngoài Bảng 4.3 (`E3`) nhỏ hơn `20%`.
- **H3 (`L-XY` — Lệch vị trí tâm trên mặt bằng hàng loạt):** Ít nhất một lô có độ lệch dịch chuyển ngang `(dx, dy)` đồng loạt giữa tâm box 3D và cụm điểm LiDAR bên trong box (`ctx.points_in`) do sai biến đổi tọa độ/calib. **Bác bỏ nếu** trên tất cả 6 lô, độ lệch trung vị theo trục `x` hoặc `y` giữa tâm box và tâm điểm LiDAR bên trong nhỏ hơn `0,25 m`, và tỉ lệ box lệch tâm `> 0,30 m` (`E7`) nhỏ hơn `25%`.
- **H4 (`L-YAW` — Ngược hướng hàng loạt):** Một lô có mật độ `Cyclist` cao (`lo1 = 69`, `lo6 = 59`, `lo5 = 49`) hoặc `Car` bị ngược đầu–đuôi hệ thống (lệch yaw ≈ `π` / `180°`) do khác quy ước góc yaw giữa model và hệ trục VF. **Bác bỏ nếu** trên tất cả 6 lô, tỉ lệ `Cyclist` lệch yaw `> 135°` so với `Car` gần nhất trong bán kính `8 m` (`ctx.neighbors`) nhỏ hơn `30%`, hoặc khi mở ảnh camera xác nhận ≥ 2 box nghi ngờ đều quay đúng hướng di chuyển thực tế.

## 2. Thống kê sẽ tính (script)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
|---|---|---|---|
| Trung vị đáy box (`z − h/2`) & độ lệch so với mặt đất quanh box (`ctx.ground_z`) | Car, Cyclist, Pedestrian, Truck, Bus | Đáy tham chiếu README & mặt đất `ctx.ground_z` | `|Δz| > 0,25 m` hoặc `> 30%` box vi phạm `E2` (`n ≥ 10`) |
| Trung vị `(dài, rộng, cao)` & tỉ lệ box nằm trong Bảng 4.3 | Car, Cyclist, Pedestrian, Truck, Bus | Bảng 4.3 & trung vị liên lô | Ngoài Bảng 4.3 `> 25%` hoặc hệ số tỉ lệ lệch `> 12%` so với liên lô (`n ≥ 10`) |
| Độ lệch trung vị `(dx, dy)` giữa tâm box và tâm điểm LiDAR bên trong (`ctx.points_in`) | Car, Cyclist, Truck, Bus | Tâm đám mây điểm thực tế trong box | `|med(dx)|` hoặc `|med(dy)| > 0,25 m` hoặc `> 30%` box lệch `> 0,3 m` (`n ≥ 10`) |
| Tỉ lệ `Cyclist` quay ngược (lệch yaw `> 135°`) so với `Car` gần nhất trong `8 m` (`ctx.neighbors`) | Cyclist (đối chiếu Car) | Hướng xe cùng làn & ảnh camera CVAT | `> 35%` cặp có `n ≥ 8` (bắt buộc mở ≥ 2 ảnh camera xác nhận) |
| Tỉ lệ box bị cảnh báo theo từng mã lỗi `E1–E8` & so sánh liên lô | Tất cả class | Phân bố 5 lô còn lại | Cao hơn trung vị 5 lô còn lại tối thiểu `+20` điểm % (tránh nhầm lỗi chung của model) |

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 3 | 2 | 1 | 6 |
| lo2 | 0 | 4 | 2 | 2 | 8 |
| lo3 | 0 | 3 | 2 | 1 | 6 |
| lo4 | 0 | 3 | 2 | 2 | 7 |
| lo5 | 0 | 3 | 2 | 1 | 6 |
| lo6 | 0 | 3 | 2 | 2 | 7 |
| **Cộng** | **0** | **19** | **12** | **9** | **40** |

Cách rút box: Dùng seed cố định `SongDai`. Với lô bị script cảnh báo: mở tối đa `3` box bị cảnh báo nặng nhất (trải đều các frame khác nhau, ưu tiên trong bán kính `50 m`) ở Vòng 2 (riêng `lo2` có thêm `Truck`/`Bus` nên cấp `4` lượt V2). Với lô không bị cảnh báo: mở ngẫu nhiên `2` box ở Vòng 2 để kiểm tra chéo tránh bỏ sót. Ở Vòng 3: mở `2` box khác (chưa mở ở Vòng 2) sau khi sửa để xác minh. `9` lượt dự phòng chỉ dùng khi có bằng chứng mâu thuẫn hoặc cần xác nhận thêm ảnh camera cho `L-YAW`. (T1 chỉ chạy trên 1 frame Day 24 nên `T1 đã mở = 0`; QC ở T6 không tính vào ngân sách 40.)

## 4. Khi nào dừng, khi nào kết luận

- Script cảnh báo một batch: mở tối đa `3` box ở các frame khác nhau (xem cả góc nhìn bên/BEV và ảnh camera với lỗi yaw/class). Nếu cả `3/3` (hoặc `≥ 2/3` cùng hướng lệch khớp số đo script) xác nhận cùng một lỗi hệ thống → **dừng mở thêm**, áp phép sửa cả lô bằng `scripts/fix_lot.py`, rồi mở `2` box khác ở Vòng 3 để xác minh.
- Coi batch không có lỗi hàng loạt (`L-NONE`) khi: script không có cảnh báo vượt ngưỡng (hoặc mức lệch tương đương 5 lô còn lại — lỗi chung của model), và vẫn mở ngẫu nhiên `2` box (không trùng frame) để xác nhận không có lỗi lặp bị script bỏ sót.
- Kết luận là lỗi hàng loạt (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`, `L-OTHER`) khi thỏa **đồng thời 3 điều kiện**: (1) script chỉ ra độ lệch nhất quán trên cả một class đủ mẫu (`n ≥ 10`) và rõ hơn hẳn các lô còn lại; (2) ít nhất `2–3` box mở trực tiếp trong CVAT (có kiểm tra góc nhìn bên/camera khi cần) xác nhận cùng một chiều/kiểu lỗi; (3) phép sửa cả lô làm cải thiện rõ rệt chỉ số trên `batch_report_sau_sua.json` và xác minh Vòng 3 đạt yêu cầu. Nếu bằng chứng chỉ nằm trên quá ít box hoặc mơ hồ → dừng ở mức **Hold**, không gán bừa lỗi cả lô.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

- thay đổi 16:05: điều chỉnh phân bổ lượt soi giữa 6 lô (lo1: 9, lo2: 3, lo3: 10, lo4: 10, lo5: 2, lo6: 5; tổng 39/40 ≤ 40) vì gặp nhiều box ma E6 trên hàng rào cây khi mở lo1/lo3/lo4, phát hiện thêm lỗi L-YAW ở lo3 qua ảnh camera, và giảm lượt ở 2 lô sạch lo2/lo5.
