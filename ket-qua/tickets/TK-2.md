# TK-2 · Sai kích thước xe ô tô hàng loạt (L-SIZE) do co nhỏ tỷ lệ

- **Mã:** TK-2
- **Batch:** lo4
- **Mức:** nang
- **Trạng thái:** mở
- **Kiểu:** L-SIZE
- **Hiện tượng:** 100% xe Car (135 box) trong lô lo4 bị co nhỏ đồng dạng theo cả 3 chiều với tỷ lệ ~0.85x so với kích thước xe thực tế.
- **Bằng chứng:** `batch_report.json` báo `in_4_3_rate_car = 0.0%`, trung vị kích thước Car chỉ đạt 3.54 x 1.49 x 1.27 m (chuẩn tối thiểu dài >= 3.8m, rộng >= 1.7m); `audit_log.csv` các dòng p1, p15, p42 xác nhận trên mây điểm LiDAR phần đầu và đuôi xe bị thòi ra ngoài bounding box.
- **Ví dụ:** Frame s03f52, box Car `pp_id: 31` kích thước 3.55 x 1.55 x 1.25 m và `pp_id: 526` kích thước 3.41 x 1.54 x 1.24 m ôm không hết thân xe thực tế.
- **Tác động:** 135 box Car; kích thước bounding box quá nhỏ sẽ khiến hệ thống tự hành đánh giá sai ranh giới an toàn va chạm, tiềm ẩn nguy cơ quẹt xe khi chuyển làn hoặc bám đuôi.
- **Đề nghị:** Đội model rà soát cấu hình anchor box của detector PointPillars, kiểm tra hệ số chuẩn hóa kích thước (dimension normalization) hoặc scale augmentation bị áp dụng nhầm trong khâu inference cho batch này.
- **Đã làm:** Nhóm đã dùng script `scripts/fix_lot.py` phóng to kích thước Car với hệ số `scale_l=1.156, scale_w=1.168, scale_h=1.175` kèm `--keep-base`, đưa trung vị kích thước về 4.09 x 1.74 x 1.50 m (đưa 57.8% box vào khoảng hợp lý của Bảng 4.3).
