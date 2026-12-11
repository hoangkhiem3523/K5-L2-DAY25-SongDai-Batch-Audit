# Báo cáo cá nhân · Day 25

- **Họ và tên:** Phan Hải Đăng
- **MSSV:** `202603229` (K5: `2A202603229`)
- **Nhóm:** SongDai · **Lớp:** K5-L2 · **Mã vai:** `P3`

## 1. Phần việc đã thực hiện

- **T1 (Đo mốc đối chiếu):** Thực hiện đo chi phí sửa pre-label trên frame Day 24 `s01f10`, chạy 3 lệnh `prelabel.py cost` (công sửa `3.9` so với `13.0` vẽ mới → tiết kiệm `70.0%`), phân tích 3 box tin và 3 box không tin trong `ket-qua/prelabel_report.md` (`eb726a8`).
- **T4 (Kiểm định & sửa `lo4`, `lo5`, `lo6`):**
  - Mở 10 lượt soi (`lo5`: 2, `lo6`: 3, `lo3`: 2, `lo4`: 3) trong ngân sách chung `39/40`.
  - Xác nhận **`lo5` sạch (`L-NONE`)** (`s01f18:p6`, `s01f40:p35` ôm sát điểm và đúng độ cao).
  - Xác nhận **`lo4` lỗi `L-SIZE` trên `Car`** (`s02f06:p1`, `s03f52:p15`, `p42` bị co nhỏ ngoài Bảng 4.3) và chạy `fix_lot.py --class Car --scale-l 1.156 --scale-w 1.168 --scale-h 1.175 --keep-base` tạo `ket-qua/lo4_fixed.json` (`055ff9d`).
  - Xác nhận **`lo6` lỗi `L-Z`** (`s01f43:p3, p10, p11` đáy hộp bay cao `+0.52 m` khỏi mặt đường) và chạy `fix_lot.py --dz -0.5` tạo `ket-qua/lo6_fixed.json` (`12409c7`).
- **T5 (Báo cáo lỗi model & Phiếu lỗi):** Hoàn thiện `ket-qua/model_defect_report.md` (bảng `class × khoảng cách × lô`, đối chiếu điểm yếu Day 24) và 3 phiếu lỗi `ket-qua/tickets/TK-1.md`, `TK-2.md`, `TK-3.md` (`769ebd2`).
- **T6 (QC độc lập):** Chấm trực tiếp **21/60 box QC** (`lo5`: 10 box, `lo6_fixed.json`: 11 box — 21/21 `OK`), push hoàn chỉnh `ket-qua/qc.csv` (`3f0b6c9`).

## 2. Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu (`s01f10`) | Sửa pre-label tiết kiệm **70.0%** công (`3.9` so với `13.0` vẽ mới) | `Car` gần/trung bình (<30 m, score ≥0.88) giữ nguyên >80%; lỗi tập trung ở `Cyclist` ngược yaw (`9453`), `Pedestrian` (`9459`) và box ma `E6` (`9460`) | Chú ý lọc box ma `E6` và kiểm yaw `Cyclist` khi kiểm 6 lô Day 25 |
| Lô của tôi ở vòng 1 (`lo5`, `lo6`) | `lo6` lỗi **`L-Z`** rõ rệt (Car `+0.518 m`, Cyclist `+0.555 m`); `lo5` sạch (`L-NONE`) | `lo6`: `e2_rate = 77.8%` (Car) và `71.4%` (Cyclist); `lo5`: `Car/Cyclist` `dz` chỉ `+0.143/+0.026 m` | Mở 3 box góc nhìn bên ở `lo6` và 2 box ngẫu nhiên ở `lo5` |
| Lô của tôi ở vòng 2 (`lo4`, `lo5`, `lo6`) | Chốt **`lo6` `L-Z` (`--dz -0.5`)**, **`lo4` `L-SIZE` (`scale 1.156/1.168/1.175`)**, **`lo5` `L-NONE`** | `lo6` (`s01f43:p3, p10, p11`) đáy hộp lơ lửng trên lốp xe `+0.52 m`; `lo4` (`p1, p15, p42`) `Car` dài chỉ `3.09–3.55 m`; `lo5` ôm sát mặt đường | Tạo `lo4_fixed.json`, `lo6_fixed.json` và chạy lại `batch_checks.py --fixed` |
| Lô của tôi ở vòng 3 (`lo6_fixed`) | `lo6_fixed` hết bay cao, đáy `Car` về `-1.75 m` → **Release** | Sau `--dz -0.5`, cờ `lo6: L-Z` biến mất hoàn toàn; kiểm tra QC `11/11` box ở `lo6_fixed` và `10/10` ở `lo5` đều `OK` | Hoàn thiện báo cáo lỗi model T5 và 3 phiếu lỗi `TK-1..TK-3` |
| Một cảnh báo của script mà tôi cho là nhầm | Bản thử đầu báo `lo5` lỗi `L-Z`/`L-SIZE` trên `Pedestrian` (`n = 10`) | `Pedestrian` dài `0.98 m` chỉ lệch nhẹ so với `0.90 m` và xuất hiện tương tự ở mọi lô PointPillars (`0.84–0.98 m`) | Nâng ngưỡng cỡ mẫu `n ≥ 15` và kiểm chéo liên lô để tránh báo oan |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Box `Car` ở `lo4` (`s03f52:p15`, `score` cao) nhìn thoáng qua vẫn nằm trên xe | Khi đo kích thước và nhìn sát đầu–đuôi xe thấy hộp bị co ngắn chỉ còn `3.55 m`, cắt mất phần cản trước/sau | Dùng `fix_lot.py --keep-base` để khôi phục kích thước mà không làm trôi đáy hộp |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Đã nhận ra cần phối hợp phân công chặt hơn giữa `P2` và `P3` ở Vòng 2 (tránh mở trùng `lo4:s03f52:p42`), giúp tiết kiệm ngân sách lượt soi cho các lô khó hơn.

## 3. Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - **Lỗi một box (`E1`–`E8`)** là lỗi đơn lẻ trên từng đối tượng cụ thể (như 1 box ma `E6` hay 1 vật bị che khuất `E5`), còn **lỗi cả lô (`L-*`)** là lỗi hệ thống lặp nhất quán trên hàng loạt box của cùng class hoặc toàn lô (lệch rõ so với mặt đất/Bảng 4.3/các lô còn lại) và khắc phục được bằng một phép biến đổi chung (`fix_lot.py`).
   - **Ví dụ xác minh:** Lô **`lo6`** mắc lỗi **`L-Z`**: trung vị độ lệch đáy box so với mặt đất cục bộ `ctx.ground_z` đạt **`+0.518 m` trên `Car` (`n = 117`, `e2_rate = 77.8%`)** và **`+0.555 m` trên `Cyclist` (`n = 56`, `e2_rate = 71.4%`)**, cao hơn hẳn các lô sạch (`+0.05` đến `+0.14 m`) và được xác nhận trực quan 3/3 box (`s01f43:p3, p10, p11`) lơ lửng trên mặt đường.

2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - **Bằng chứng để giữ phép sửa:** chỉ số trong `batch_report_sau_sua.json` cải thiện rõ rệt (hết cờ `L-*`, giảm tổng số cờ box) và các box mới mở trong CVAT sau sửa khớp sát thực tế hơn; nếu chỉ số hoặc hình học trên CVAT xấu đi thì phải **hoàn tác** ngay.
   - **Chỉ số trước và sau sửa (`lo6`, `--dz -0.5`):** trung vị đáy box `Car` chuyển từ **`−1.23 m`** về **`−1.75 m`** (khớp đáy chuẩn VF `−1.74 m`), cờ `lo6: L-Z` biến mất, tổng cờ box toàn 6 lô giảm từ **`457` xuống `398`**.
   - **Cách xác minh trên box khác:** Đẩy `ket-qua/lo6_fixed.json` vào task CVAT mới, mở kiểm tra tối thiểu **2 box mới chưa từng mở ở Vòng 2** trên các frame khác (nhìn góc Side xác nhận đáy hộp chạm đúng mặt đường), ghi vào `audit_log.csv` (`pass=3`) và `fix_log.csv`, sau đó đối chiếu thêm qua mẫu QC độc lập (`11/11` box `lo6_fixed` đều `OK`).

3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Do lô có **dưới 8 box** trong bán kính 50 m, nhóm phải xem hết toàn bộ **7 box**, bắt buộc chọn quyết định **`Hold`** (giữ `Hold` cho đến lúc nộp bài), và ghi lý do thiếu mẫu vào trường **`qc_shortfall`** của lô đó trong **`ket-qua/diagnosis.json`** (ví dụ: `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`).
