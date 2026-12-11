# Báo cáo cá nhân · Day 25

- **Họ và tên:** Hoàng Thuận Thiên
- **MSSV:** `202603270` (K5: `2A202603270`)
- **Nhóm:** SongDai · **Lớp:** K5-L2 · **Mã vai:** `P2`

## 1. Phần việc đã thực hiện

- **T4 (Kiểm định, sửa & xác minh `lo3`, `lo4`):**
  - Mở 17 lượt soi (`lo3`: 8, `lo4`: 7, `lo6`: 2 V3) trong ngân sách chung `39/40` của nhóm.
  - Ở **`lo3`:** đối chiếu trực tiếp ảnh camera CVAT trên 4 `Cyclist` thật (`pp_id = 787, 277, 565, 739`), xác nhận 4/4 ngược đầu 180° (`L-YAW`); áp phép sửa `fix_lot.py --class Cyclist --dyaw 3.1416` tạo `ket-qua/lo3_fixed.json` (giảm `opp_rate` từ `41.2%` xuống `17.6%`), xác minh Vòng 3 (`s03f45:p17`, `s05f12:p27`).
  - Ở **`lo4`:** mở xác nhận thêm 3 `Car` thật (`pp_id = 691, 526, 976`) bị co nhỏ (`L-SIZE`), và thực hiện xác minh Vòng 3 sau sửa trên `lo4_fixed.json` (`s04f27:p10` `pp_id=626`, `s02f06:p31` `pp_id=394` đều ôm khít cụm điểm LiDAR).
- **T6 (QC độc lập):** Chấm trực tiếp **21/60 box QC** (`lo3_fixed.json`: 11 box, `lo4_fixed.json`: 10 box), mở PR #1 để merge sạch vào `ket-qua/qc.csv`.
- **T7–T8:** Phối hợp hoàn thiện slide `ket-qua/present.pdf` và rà soát quyết định 6 lô.

## 2. Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label giảm mạnh công gán nhãn (~70% ở `s01f10`) nhưng vẫn cần kiểm lỗi yaw/box ma | T1 đo công sửa `3.9` so với `13.0` vẽ mới; lỗi tập trung ở `Cyclist`/`Pedestrian` | Tập trung kiểm camera cho `Cyclist` và lọc `E6` |
| Lô của tôi ở vòng 1 (`lo3`, `lo4`) | `lo4` bị `L-SIZE` rõ rệt trên `Car` (`0%` Bảng 4.3); `lo3` nghi `L-YAW` (`41.2%` cận ngưỡng) | `lo4`: `Car med_lwh = 3.54×1.49×1.27 m`; `lo3`: `7/17` cặp `Cyclist`–`Car` trong `8 m` ngược >135° | Mở ảnh camera `lo3` xác nhận hướng thật; mở `Car` ở `lo4` kiểm độ co |
| Lô của tôi ở vòng 2 (`lo3`, `lo4`) | Chốt **`lo3` lỗi `L-YAW` trên `Cyclist`** và **`lo4` lỗi `L-SIZE` trên `Car`** | `lo3`: `4/4` `Cyclist` thật (`787, 277, 565, 739`) ngược đầu 180° trên ảnh camera; `lo4`: `3/3` `Car` thật (`691, 526, 976`) bị co ngắn vào trong | Sửa `lo3` bằng `--dyaw 3.1416`, xác minh V3 cho cả `lo3_fixed` và `lo4_fixed` |
| Lô của tôi ở vòng 3 (`lo3_fixed`, `lo4_fixed`) | Cả hai phép sửa đều đạt yêu cầu → **Release** | `lo3_fixed`: `opp_rate` giảm `41.2% → 17.6%`; `lo4_fixed`: `s04f27:p10` và `s02f06:p31` ôm khít cụm điểm LiDAR, `in_4_3` tăng `0% → 57.8%` | Chấm QC độc lập 21 box cho `lo3` và `lo4` |
| Một cảnh báo của script mà tôi cho là nhầm | Ngưỡng `opp_rate > 45%` của `batch_rule_yaw` bỏ sót `lo3` (`41.2%`) vì lẫn nhiều box ma trên cây | `lo3` có 2 box mở nhầm (`p23` xe không người, `p3` cái cây) làm nhiễu thống kê góc yaw | Luôn kết hợp mở ảnh camera khi chỉ số cận ngưỡng (35–45%) |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Các box `Cyclist` ở `lo3` nhìn góc Top (BEV) trông vẫn ôm đúng cụm điểm | Chỉ khi mở ảnh camera mới thấy rõ đầu xe đạp quay ngược 180° so với mũi tên cuboid | Không bao giờ kết luận hướng `yaw` của `Cyclist` nếu chưa xem ảnh camera |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Khi thấy `qc_sample.py summary` gợi ý `Rework` cho `lo3` (`5/11 E6`) và `lo4` (`5/10 E6`), nhóm đã đối chiếu lại quy định README và giữ **`Release`** vì toàn bộ lỗi `E6` box ma hàng rào cây là lỗi chung của model PointPillars (đã lập phiếu lỗi T5), còn lỗi cả lô `L-YAW` và `L-SIZE` đều đã được xử lý xong.

## 3. Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - **Lỗi một box (`E1`–`E8`)** chỉ xảy ra cục bộ ở từng vật thể riêng lẻ (ví dụ một box ma trên cây hay một xe lệch nhẹ) và không có quy luật lặp đồng loạt; ngược lại, **lỗi cả lô (`L-*`)** là sai lệch có hệ thống lặp trên cả một class (hoặc toàn lô) theo cùng chiều/hệ số, có thể sửa đồng loạt bằng một phép biến đổi duy nhất trong `fix_lot.py`.
   - **Ví dụ xác minh:** Lô **`lo3`** mắc lỗi **`L-YAW`** trên class `Cyclist` (`n = 38`): tỉ lệ `Cyclist` lệch yaw `> 135°` so với `Car` gần nhất trong bán kính `8 m` lên tới **`41.2%` (7/17 cặp)**, và khi mở ảnh camera CVAT trên 4 `Cyclist` thật (`pp_id = 787, 277, 565, 739`), cả **`4/4` (100%)** đều quay ngược đầu `180°` (`π` rad).

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - **Bằng chứng để giữ:** chỉ số đo lại trên `batch_report_sau_sua.json` giảm mạnh độ lệch/cờ lỗi (hết cảnh báo `L-*`), đồng thời các box mở kiểm tra độc lập trong CVAT sau sửa khớp hơn với cụm điểm và ảnh camera. Nếu chỉ số xấu đi hoặc box lệch nặng hơn thì phải **hoàn tác** ngay.
   - **Chỉ số trước và sau sửa (`lo3`, `--class Cyclist --dyaw 3.1416`):** tỉ lệ `Cyclist` ngược hướng so với `Car` trong `8 m` (`opp_rate`) giảm từ **`41.2%` (7/17 cặp)** xuống còn **`17.6%` (3/17 cặp)** (tương tự ở `lo4`, `in_4_3_rate` của `Car` tăng từ **`0.0%`** lên **`57.8%`**).
   - **Cách xác minh trên box khác:** Đẩy tệp `_fixed.json` lên task CVAT mới và mở ít nhất **2 box khác chưa từng mở ở Vòng 2** (như `s04f27:p10` và `s02f06:p31` ở `lo4_fixed`, `s03f45:p17` và `s05f12:p27` ở `lo3_fixed`), ghi nhận đầy đủ vào `audit_log.csv` (`pass=3`) và `fix_log.csv`.

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Nhóm xem hết cả **7 box** đó, chọn quyết định **`Hold`** (và giữ nguyên `Hold` đến khi nộp bài), đồng thời ghi rõ lý do thiếu mẫu vào trường **`qc_shortfall`** của lô đó trong tệp **`ket-qua/diagnosis.json`** (ví dụ: `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`).
