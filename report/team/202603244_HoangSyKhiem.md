# Báo cáo cá nhân · Day 25

- **Họ và tên:** Hoàng Sỹ Khiêm
- **MSSV:** `202603244` (K5: `2A202603244`)
- **Nhóm:** SongDai · **Lớp:** K5-L2 · **Mã vai:** `P1`

## 1. Phần việc đã thực hiện

- **Chuẩn bị & T2 (Kế hoạch):** Khởi tạo repo public `K5-L2-DAY25-SongDai-Batch-Audit`, thiết lập máy chung giữ đủ 6 lô `lo1`–`lo6`, điền `TEAM.md`, tạo task CVAT gốc `lo1` (Task 59) và `lo2` (Task 60), hoàn thiện và push `ket-qua/audit_plan.md` trước hạn 15:00 (`bdb9ed9`).
- **T3 (Script đo cả lô):** Mở rộng `src/batch_checks.py` với đủ 4 quy tắc cả lô (`batch_rule_base`, `batch_rule_size`, `batch_rule_xy`, `batch_rule_yaw`), xử lý cảnh báo nhầm do tự che khuất LiDAR và cỡ mẫu nhỏ, xuất `ket-qua/batch_report.json`, `ket-qua/flags.csv`, viết `ket-qua/script_note.md`.
- **T4 (Kiểm định, sửa & xác minh `lo1`, `lo2`):** Mở 12 box (`lo1`: 9, `lo2`: 3), phát hiện `lo1` bị dịch ngang toàn lô (`L-XY`) qua 2 xe `Car` (`s01f29:p20` `pp_id=405`, `p33` `pp_id=978` thừa đầu/lệch trái 30–40 cm), tối ưu và áp phép sửa `--dx -0.4 --dy 0.4` tạo `ket-qua/lo1_fixed.json`, xác minh Vòng 3 trên `D25-SONGDAI-lo1-fixed` (Task 61: `s03f21:p7` ôm khít); xác nhận `lo2` sạch (`L-NONE`).
- **T6 (QC & Khóa bài):** Rút mẫu QC 60 box (`seed = SongDai`), trực tiếp chấm 18 box (`lo1`: 9, `lo2`: 9), tổng hợp `decision.md`, `diagnosis.json`, vượt qua `labkit --checkpoint lock` và push tag `lock-d25` (`8e6c4b1`).

## 2. Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label tiết kiệm công rõ rệt nhưng vẫn có lỗi lẻ cần lọc | P3 đo trên frame Day 24: `prelabel.py cost` xác nhận chi phí sửa thấp hơn gán mới | Dùng ngưỡng tin cậy & đối chiếu với lỗi model ở T5 |
| Lô của tôi ở vòng 1 (`lo1`, `lo2`) | `lo1` nghi `L-XY` (Cyclist lệch `0.321 m`, cùng dấu `92.3%`); `lo2` sạch (`L-NONE`) | `lo1`: `median_dxy_cyclist = [-0.213, +0.240] m`; `lo2`: `Car 4.39×1.83×1.56 m`, `dz=+0.079 m`, `E6=0%` | Mở 3 box nghi ngờ ở `lo1` và 3 box đại diện (Car/Truck/Bus) ở `lo2` |
| Lô của tôi ở vòng 2 (`lo1`, `lo2`) | Chốt `lo1` lỗi **`L-XY` cả lô** (`--dx -0.4 --dy 0.4`); `lo2` **`L-NONE`** | 5 box `Cyclist` đầu ở `lo1` đều là box ma trên hàng rào cây (`E6`), nhưng 2 `Car` thật (`pp_id=405, 978`) cùng bị thừa đầu/lệch trái 30–40 cm; `lo2` `Car` ôm khít, chỉ có lỗi lẻ nhẹ trên `Truck`/`Bus` | Chạy `fix_lot.py --dx -0.4 --dy 0.4` tạo `lo1_fixed.json` và đẩy lên Task 61 để xác minh V3 |
| Lô của tôi ở vòng 3 (`lo1_fixed`) | Phép sửa `lo1` đạt yêu cầu, hết lệch `L-XY` → **Release** | `s03f21:p7` (`pp_id=91`) ôm khít chuẩn; `shift_cyclist` giảm từ `0.321 m` → `0.021 m`; QC `5/5` xe thật ở `lo1` đều `OK` | Ghi lỗi `E6` box ma hàng rào cây vào báo cáo lỗi model T5 |
| Một cảnh báo của script mà tôi cho là nhầm | Bản đầu `batch_rule_xy` báo nhầm `L-XY` trên `Car` ở `lo1, lo2, lo6`; bản `n ≥ 10` báo nhầm `L-Z`/`L-SIZE` trên `Pedestrian` ở `lo5` | `Car` bị tự che khuất LiDAR nên điểm dồn về phía ego (IQR rộng `−1.30` đến `+0.48 m`, cùng dấu chỉ `50–57%`); `lo5 Pedestrian` chỉ có `n = 10` | Thêm điều kiện cùng dấu `≥ 72%` trong `batch_rule_xy` và nâng `n ≥ 15` |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Các box `Cyclist` score cao ở `lo1` (`pp_id=78, 335`) ban đầu tưởng là xe đạp thật | Khi đối chiếu ảnh camera và góc Top trên CVAT mới thấy nguyên dãy là hàng rào cây (`E6`), từ đó chuyển sang mở `Car` thật (`405, 978`) để chốt chính xác `L-XY` | Luôn kiểm tra ảnh camera song song với LiDAR thay vì chỉ tin `pp_score` |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Đã đổi quyết định từ việc chỉ sửa riêng `Cyclist` ở `lo1` sang sửa **toàn bộ lô `lo1` (`ALL`)** sau khi mở `Car` (`pp_id=405, 978`) xác nhận cả `Car` cũng bị dịch ngang đúng vector `(-0.4, +0.4) m`.

## 3. Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - **Lỗi một box (`E1`–`E8`)** là sai sót đơn lẻ, rời rạc trên từng vật (ví dụ 1 box ma `E6` hay 1 xe bị lệch yaw nhẹ), xảy ra ở mọi model và không sửa được bằng một phép biến đổi chung; còn **lỗi cả lô (`L-*`)** là cùng một kiểu lệch có hệ thống, lặp nhất quán theo cùng chiều/tỉ lệ trên cả một class (hoặc toàn lô) có cỡ mẫu đủ lớn và rõ hơn hẳn các lô còn lại của cùng model, thường khắc phục được bằng một phép biến đổi duy nhất (`fix_lot.py`).
   - **Ví dụ xác minh:** Lô **`lo1`** mắc lỗi **`L-XY`** — trên `n = 65` box `Cyclist` (trong bán kính `50 m`), độ lệch trung vị giữa tâm điểm LiDAR và tâm box là `median_dxy = [-0.213, +0.240] m` (`shift = 0.321 m`) với tỉ lệ cùng dấu **`81.5%` trục `x` và `92.3%` trục `y`** (gấp >10 lần các lô sạch `lo3`–`lo6` vốn chỉ `0.005–0.042 m`), được xác nhận trực tiếp trên 2 `Car` (`s01f29:p20` `pp_id=405` và `s01f29:p33` `pp_id=978`) đều lệch đầu/trái 30–40 cm.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - **Bằng chứng để giữ phép sửa:** (1) chỉ số thống kê cả lô trên `batch_report_sau_sua.json` cải thiện rõ rệt (hết cờ `L-*` và không làm phát sinh lỗi mới hay tăng tổng cờ box), và (2) kiểm tra trực quan trên CVAT xác nhận các box thật ôm khít hơn. Nếu chỉ số xấu đi hoặc box bị lệch nặng hơn thì phải **hoàn tác** ngay.
   - **Chỉ số trước và sau sửa (`lo1`, `--dx -0.4 --dy 0.4`):** `shift_cyclist` giảm từ **`0.321 m` xuống `0.021 m`** (hết cờ `lo1: L-XY`), tổng số cờ box toàn bộ giảm từ **`516` xuống `507`**.
   - **Cách xác minh trên box khác:** Đẩy `ket-qua/lo1_fixed.json` lên một task CVAT riêng (`D25-SONGDAI-lo1-fixed`), chọn mở tối thiểu **2 box mới chưa từng mở ở Vòng 2** trên các frame khác (nhóm mở `s03f21:p7` `pp_id=91` và `s01f59:p41` `pp_id=419`), ghi vào `audit_log.csv` (`pass=3`) và `fix_log.csv` (`rechecked`), xác nhận `p7` ôm khít chuẩn trên góc Top và Side.

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Vì lô có **dưới 8 box** trong bán kính 50 m, nhóm phải xem hết cả **7 box** đó, bắt buộc chọn quyết định **`Hold`** (và giữ nguyên `Hold` cho tới lúc nộp bài), đồng thời ghi lý do thiếu mẫu vào trường **`qc_shortfall`** của lô đó trong tệp **`ket-qua/diagnosis.json`** (ví dụ: `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`).
