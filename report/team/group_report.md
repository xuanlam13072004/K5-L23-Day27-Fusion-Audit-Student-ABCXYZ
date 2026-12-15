# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: ABCXYZ (lớp L2)
- Nhánh thực hiện: A (chỉ chỉnh ngưỡng, không thêm luật)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md). P1 Nguyễn Xuân Lam (ngưỡng, `check_report.md`, máy seq01), P2 Nguyễn Bình Anh (chạy lệnh, hold-out, máy seq02), P3 Lê Quang Vinh (nhật ký, điều phối, máy seq03), P4 Nguyễn Tuấn Minh (QC, quyết định, máy seq04).

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27` (commit `10e3a83`): xem `ket-qua/thresholds.yaml`. Chọn từ phân bố của 41 track trên seq01–04. Đổi so với mặc định: `moving_speed_ms` 1.0 → 3.0 (xe đỗ ≤ 0.75 m/s, xe chạy ≥ 6.77 m/s), `yaw_jump_deg` 120 → 90 (track sạch 0°, yaw lật 180°), `v_max_car_ms` 50 → 30 (xe nhanh nhất 14.1 m/s, nhảy ID 84 m/s). Giữ `calib_deg: 0.5` (tiêu chí lô) và `moving_px: 6.0` (camera sạch ≤ 4.5 px, lỗi đồng bộ 6.3–13.8 px).
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`. Bộ luật báo 8 cờ trên seq01–04 (seq01: 2, seq02: 0, seq03: 4, seq04: 2).

  | Luật | Cờ | Precision (đúng/đã xem) |
  | --- | ---: | --- |
  | calib_step (seq01 cam03 frame 8–19) | 1 | 1/1 |
  | size_drift (seq01 track 3 frame 10–19) | 1 | 1/1 |
  | yaw_flip (seq03 track 2 frame 6–9) | 1 | 1/1 |
  | implied_speed (seq03 track 4 và 6, frame 11–12) | 2 | 2/2 |
  | moving_only (seq03 cam05 frame 0–9) | 1 | đã xem 1, chưa kết luận |
  | size_plausible (seq04 track 5) | 1 | chưa xem |
  | no_support (seq04 track 90) | 1 | chưa xem |

- Calibration và đồng bộ: seq01 cam03 từ frame 8 có xe đỗ lệch 17.0–19.5 px và xe chạy lệch 18.3–22.2 px, cùng hướng sang trái, giữ nguyên đến frame 19 → calibration. seq03 cam05 frame 0–9 có xe đỗ lệch 1.5–3.5 px, xe chạy lệch 8.8–15.5 px → dấu hiệu đồng bộ (chờ xác nhận bằng mắt).
- seq02 không có cờ. P2 dùng 6 lượt kiểm ở 3 camera, đều khớp; các tín hiệu lớn nhất (4.5 px, 0.24°) đều dưới nửa ngưỡng → seq02 sạch, ngưỡng không lỏng.
- Quỹ lượt mở ảnh đã dùng: `14 / 30` lượt (seq01: 4, seq02: 6, seq03: 4, seq04: 0, seq05: 0; chi tiết trong `ket-qua/audit_log.csv`).

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27` (P2 chạy một lần, không sửa ngưỡng):

| Cờ | Camera / track | Frame | Giá trị | Nhận định ban đầu |
| --- | --- | --- | --- | --- |
| calib_step | cam01 | 12–19 | 0.75° (~13 px) | Nghi lệch calibration cam01 từ frame 12 |
| implied_speed | track 3 | 14–15 | 95 m/s | Nghi track 3 và 8 đổi ID cho nhau |
| implied_speed | track 8 | 14–15 | 91 m/s | Cùng frame với track 3 |

Trạng thái: 3 cờ, chưa mở ảnh xác nhận (0 lượt ở seq05).

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

| Đơn vị | Quyết định | Bằng chứng chính | Điều kiện |
| --- | --- | --- | --- |
| seq01 cam03 từ frame 8 | Rework · `SNS` | 1.10° (~19 px), xe đỗ và xe chạy cùng lệch trái | Hiệu chỉnh lại ngoại tham số cam03; `calib_step` < 0.5° |
| seq01 track 3, frame 10–19 | Rework · `LBL` | L 4.35 → 5.44 m (+25%) | Sửa L về ~4.35 m |
| seq01 cam01, cam05 (trừ track 3) | Release | ≤ 0.21°, chênh xe chạy − xe đỗ ≤ 2.4 px | — |
| seq02 cả 3 camera | Release | 0 cờ, 6 lượt kiểm đều khớp | — |
| seq03 cam05, frame 0–9 | Hold · `SNS` | xe chạy 8.8–15.5 px, xe đỗ 1.5–3.5 px | Xem lại ảnh frame 5 cam05 (xe chạy t7, t8) |
| seq03 track 2, frame 6–9 | Rework · `LBL` | yaw lật 180° | Lật lại hướng cuboid |
| seq03 track 4 và 6, từ frame 12 | Rework · `LBL` | 84 m/s, đổi ID | Đổi lại ID 4 ↔ 6 |
| seq03 cam01, cam03 (ngoài các track trên) | Release | ≤ 0.15° | — |
| seq04 track 5 và track 90 | Hold (chưa kiểm) | L = 9.5 m; 0 điểm LiDAR ở 8/8 frame | Mở 1 ảnh cho mỗi track |
| seq05 cam01 từ frame 12; track 3 và 8 frame 14–15 | Hold (chưa kiểm) | 0.75° (~13 px); 95 và 91 m/s | Mở ảnh frame 11/14 cam01 và frame 15 |

Tóm lại: 4 đơn vị Rework, 3 Release, còn lại Hold kèm điều kiện mở lại. Không có quyết định nào ở mức "cả sequence" trừ seq02 (sạch hoàn toàn).

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nhóm không làm phần cộng điểm Xưởng tính năng CVAT.
- Còn lại trước khi nộp: `ket-qua/present.pdf` (5 slide) và Exit ticket trong báo cáo cá nhân của từng người.
