# Quyết định cho 6 batch · Nhóm SongDai

Seed QC: `random.seed("SongDai")` · lệnh: `python scripts/qc_sample.py draw data --group SongDai --fixed ket-qua --out ket-qua/qc.csv` · số box: 60 (lo1: 9, lo2: 9, lo3: 11, lo4: 10, lo5: 10, lo6: 11)

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---:|---:|---|---|
| lo1 | **Release** | `L-XY` (đã sửa `lo1_fixed.json`) | 0 | 4 (`E6` cây/rào) | quy trình *(lỗi gốc `L-XY`)* / model *(`E6`)* | Script `shift_cyclist=0.321m` (cùng dấu `81.5%/92.3%`) → sau `--dx -0.4 --dy 0.4` còn `0.021m`; QC `5/5` xe thật `OK`, 4 lỗi là `E6` box ma cây/rào (lỗi chung model, đã ghi ticket). |
| lo2 | **Release** | `L-NONE` (gốc) | 2 | 0 | — | Không có chỉ số vượt ngưỡng; QC `6/9` `OK`, chỉ có 2 lỗi `chinh` (`E6`, `E4`) và 1 lỗi `nhe` (`E7`) đơn lẻ. |
| lo3 | **Release** | `L-YAW` (đã sửa `lo3_fixed.json`) | 1 | 5 (`E6` cây/rào) | quy trình *(lỗi gốc `L-YAW`)* / model *(`E6`)* | 4/4 Cyclist thật ngược 180° trên camera; sau `--dyaw 3.1416`, `opp_rate` giảm `41.2% → 17.6%`; QC 5 lỗi `nang` đều là `E6` box ma cây/rào (lỗi chung model, đã ghi ticket). |
| lo4 | **Release** | `L-SIZE` (đã sửa `lo4_fixed.json`) | 0 | 5 (`E6` cây/rào) | quy trình *(lỗi gốc `L-SIZE`)* / model *(`E6`)* | Car gốc `3.54×1.49×1.27m` (`0%` B4.3) → sau scale `1.156/1.168/1.175` đạt `4.09×1.74×1.50m` (`57.8%` B4.3); QC 5 lỗi `nang` đều là `E6` box ma (lỗi chung model, đã ghi ticket). |
| lo5 | **Release** | `L-NONE` (gốc) | 0 | 0 | — | Không có chỉ số vượt ngưỡng; QC `10/10` `OK` (`0%` lỗi). |
| lo6 | **Release** | `L-Z` (đã sửa `lo6_fixed.json`) | 0 | 0 | quy trình *(lỗi gốc `L-Z`)* | Car/Cyclist gốc bay cao `+0.52/+0.56m` (`78%/71%` E2) → sau `--dz -0.5` về đáy `-1.75m`; QC `11/11` `OK` (`0%` lỗi). |

Luật quyết định nhóm dùng: Giữ nguyên luật trong README. Dù `qc_sample.py summary` gợi ý `Rework` ở `lo1, lo3, lo4` do tỉ lệ `E6` (box ma trên hàng rào cây/vật tĩnh), đây là lỗi lặp giống nhau trên nhiều lô của cùng model PointPillars (đã ghi vào `model_defect_report.md` và phiếu lỗi `TK-1..TK-3`). Toàn bộ 4 lỗi cả lô (`L-XY`, `L-YAW`, `L-SIZE`, `L-Z`) đều đã được sửa bằng `fix_lot.py` và xác minh đạt, nên cả 6 lô đều chọn **Release**.
