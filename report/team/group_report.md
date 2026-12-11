# Báo cáo nhóm · Day 25 · Nhóm SongDai (K5-L2)

- **Thành viên:** `P1` Hoàng Sỹ Khiêm (`202603244`) · `P2` Hoàng Thuận Thiên (`202603270`) · `P3` Phan Hải Đăng (`202603229`)
- **Repo:** `K5-L2-DAY25-SongDai-Batch-Audit`

## 1. Tóm tắt kết quả từng chặng & Dẫn chứng

1. **T1 · Đo mốc đối chiếu (`ket-qua/prelabel_report.md`):** Trên frame Day 24 `s01f10`, công sửa pre-label là **`3.9`** so với **`13.0`** vẽ mới từ đầu (**tiết kiệm `70.0%` công**). Model đáng tin ở `Car` cự ly `< 30 m` (score ≥ 0.88), nhưng yếu ở `Cyclist`/`Pedestrian` (ngược yaw `E1`, box ma `E6`).
2. **T2 · Kế hoạch & Ngân sách (`ket-qua/audit_plan.md`):** Push đúng hạn trước **15:00** (`bdb9ed9`) với 4 giả thuyết bác bỏ được (`L-Z`, `L-SIZE`, `L-XY`, `L-YAW`) và phân bổ 40 lượt soi. Tổng lượt soi thực tế trong `ket-qua/audit_log.csv`: **`39 / 40`** (`P1: 12`, `P2: 17`, `P3: 10`; còn dư 1 lượt), đã ghi dòng `thay đổi` đầy đủ ở mục 5.
3. **T3 · Script đo cả lô (`src/batch_checks.py`, `ket-qua/batch_report.json`, `ket-qua/script_note.md`):** Cài đặt 4 quy tắc cả lô (`batch_rule_base`, `batch_rule_size`, `batch_rule_xy`, `batch_rule_yaw`), xử lý cảnh báo nhầm do tự che khuất LiDAR (yêu cầu cùng dấu `≥ 72%`) và mẫu nhỏ (`n ≥ 15`). Script bắt đúng `lo1: L-XY`, `lo4: L-SIZE`, `lo6: L-Z` và cảnh báo `lo3` cận ngưỡng `L-YAW` (`41.2%`) để kiểm tra camera.
4. **T4 · Chẩn đoán, sửa cả lô & xác minh (`ket-qua/fix_log.csv`, `ket-qua/lo{1,3,4,6}_fixed.json`, `ket-qua/batch_report_sau_sua.json`):**
   - Tổng số cờ box toàn 6 lô giảm từ **`516` → `398`** sau 4 phép sửa:

| Lô | Lỗi cả lô | Phạm vi | Phép sửa (`fix_lot.py`) | Trước sửa | Sau sửa | Quyết định |
|---|---|---|---|---|---|---|
| **`lo1`** | `L-XY` | `ALL` (220 box) | `--dx -0.4 --dy 0.4` | `shift_cyclist=0.321m` (`81.5%/92.3%`); `Car 405, 978` lệch 30–40 cm | `shift_cyclist=0.021m`; V3 `p7` ôm khít; QC `5/5` xe thật `OK` | **Release** |
| **`lo2`** | `L-NONE` | — | Không sửa | `Car 4.39×1.83×1.56m`, `dz=+0.079m`, `E6=0%` | QC `6/9` `OK`, chỉ có lỗi lẻ | **Release** |
| **`lo3`** | `L-YAW` | `Cyclist` (38 box) | `--class Cyclist --dyaw 3.1416` | `opp_rate=41.2%` (`7/17`); camera `4/4` `Cyclist` thật ngược 180° | `opp_rate=17.6%` (`3/17`); hết ngược hướng | **Release** |
| **`lo4`** | `L-SIZE` | `Car` (135 box) | `--class Car --scale-l 1.156 --scale-w 1.168 --scale-h 1.175 --keep-base` | `Car 3.54×1.49×1.27m`, `in_4_3=0.0%` | `Car 4.09×1.74×1.50m`, `in_4_3=57.8%`; V3 `p10, p31` ôm khít | **Release** |
| **`lo5`** | `L-NONE` | — | Không sửa | `Car/Cyclist` bình thường (`dz=+0.143/+0.026m`) | QC `10/10` `OK` | **Release** |
| **`lo6`** | `L-Z` | `ALL` (192 box) | `--dz -0.5` | `Car/Cyclist` bay cao `+0.518/+0.555m` (`E2 78%/71%`) | Đáy `Car` về `-1.75m`; QC `11/11` `OK` | **Release** |

5. **T5 · Báo cáo lỗi model & Phiếu lỗi (`ket-qua/model_defect_report.md`, `ket-qua/tickets/TK-1.md`–`TK-3.md`):** Lập bảng lỗi `class × khoảng cách × lô`, đối chiếu với điểm yếu Day 24 và xuất 3 phiếu lỗi chi tiết (box ma `E6` trên hàng rào cây/cột, sai hướng/kích thước vật nhỏ ở cự ly xa, lệch nhẹ ở `Truck`/`Bus`).
6. **T6 · QC độc lập & Quyết định (`ket-qua/qc.csv`, `ket-qua/decision.md`, `ket-qua/diagnosis.json`):** Rút mẫu độc lập **60 box** (`seed = SongDai`, mỗi lô `9–11` box). Cả 4 lỗi cả lô (`lo1, lo3, lo4, lo6`) đều đã sửa xong và xác minh đạt; các lỗi `E6` còn lại trong mẫu QC (`lo1: 4/9`, `lo3: 5/11`, `lo4: 5/10`) là lỗi chung của model PointPillars trên hàng rào cây (đã lập ticket T5), nên theo đúng luật README cả 6 lô đều chọn **Release**. Khóa bài thành công tại tag **`lock-d25`** (`8e6c4b1`).
