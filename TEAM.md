# TEAM · Day 25

- Mã nhóm: SongDai
- Lớp: K5-L2

Mỗi người có một mã vai `P1` … `P5`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân.

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
| 2A202603244 | Hoàng Sỹ Khiêm | P1 | Lead, máy chung (6 lô), giữ CVAT lo1–lo2, script `batch_checks.py` & `fix_lot.py`, tổng hợp & push Git |
| 2A202603270 | Hoàng Thuận Thiên | P2 | Kế hoạch `audit_plan.md`, giữ CVAT lo3–lo4, luật quyết định, điều phối QC ≥ 60 box, `qc.csv`, `decision.md`, `diagnosis.json` |
| 2A202603229 | Phan Hải Đăng | P3 | T1 (`prelabel_report.md`), giữ CVAT lo5–lo6, nhật ký mở box/sửa (`audit_log.csv`, `fix_log.csv`), báo cáo lỗi model, ≥ 3 phiếu lỗi, slide `present.pdf` |

## Chia vòng

**Nhóm 3 người**

| Vòng | P1 | P2 | P3 |
| --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5, lo6 |
| 2 · Mở box và sửa | lo5, lo6 | lo1, lo2 | lo3, lo4 |
| 3 · Xác minh sau sửa | lo3, lo4 | lo5, lo6 | lo1, lo2 |

**Nhóm 4 người**

| Vòng | P1 | P2 | P3 | P4 |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

**Nhóm 5 người**

| Vòng | P1 | P2 | P3 | P4 | P5 |
| --- | --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3 | lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3 | lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3 | lo4 |

| Vai trò | Thành viên |
| --- | --- |
| Phụ trách hướng dẫn: kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc | P2 (Hoàng Thuận Thiên) |
| Phụ trách script: `batch_checks.py`, `fix_lot.py` | P1 (Hoàng Sỹ Khiêm) |
| Phụ trách nhật ký: nhật ký mở box và sửa, ngân sách, báo cáo lỗi model, phiếu lỗi | P3 (Phan Hải Đăng) |
| Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` | P2 (Hoàng Thuận Thiên) |
| Thành viên thứ 5: nhắc giờ, đổi vòng, tên tệp, slide | P3 (Phan Hải Đăng) & P1 (Hoàng Sỹ Khiêm) |

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.
