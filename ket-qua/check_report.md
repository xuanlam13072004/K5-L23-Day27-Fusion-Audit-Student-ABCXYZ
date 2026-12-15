# Bảng đúng/sai của bộ kiểm tra · Day 27

> Cột "Cờ báo" và số px lấy từ `fusion_checks_l2.py` với `ket-qua/thresholds.yaml`. Cột "Đã xem / Đúng / Sai / Precision" điền sau khi mở ảnh trong CVAT, khớp với `audit_log.csv`.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03 frame 8–19, trung vị 1.10° (~19 px). Đã mở CVAT (Task 2 `D27-ABCXYZ-seq01`): so frame 7 với 8 và 10, cam01/cam05 chuyển động mượt trong khi toàn bộ hộp chiếu trên cam03 (kể cả xe ở xa phía bên phải) **dời đột ngột sang trái** ngay tại frame 8 và giữ nguyên độ lệch đến frame 19 → lỗi calibration thật (`SNS`), `correct=yes` |
| moving_only | 03 | 1 | 0 | 0 | 0 | chưa xem | cam05 frame 0–9, xe chạy − xe đỗ trung vị 9.7 px |
| size_plausible | 04 | 1 | 0 | 0 | 0 | chưa xem | track 5, l = 9.50 m (dải hợp lý 3.0–6.0 m), cả 20 frame |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | track 3 frame 10–19. Frame 9 cuboid khớp khít LiDAR: L=4.35 W=1.92 H=1.54 m. Từ frame 10 (kiểm lại frame 12): L nhảy lên 5.44 m (+1.09 m) trong khi W/H giữ nguyên, để lại khoảng trống không có điểm LiDAR ở đầu/đuôi hộp trên góc nhìn Top và Side → lỗi nhãn kích thước thật (`LBL`), `correct=yes` |
| yaw_flip | 03 | 1 | 0 | 0 | 0 | chưa xem | track 2 lật hướng 180°, frame 6–9 |
| implied_speed | 03 | 2 | 0 | 0 | 0 | chưa xem | track 4 và track 6, 84 m/s giữa frame 11–12, nghi đổi ID cho nhau |
| no_support | 04 | 1 | 0 | 0 | 0 | chưa xem | track 90, < 10 điểm LiDAR ở frame 4–11 (thực tế 0 điểm) |

Tổng: 8 cờ trên 4 sequence (seq01: 2, seq02: 0, seq03: 4, seq04: 2). Mỗi luật có ≤ 2 cờ nên nhóm xem tất cả. Đã xem 2/8, cả 2 đều đúng → precision tạm thời 2/2. Còn lại seq03 (4 cờ) và seq04 (2 cờ) chờ soi.

## Sequence sạch và điều chỉnh ngưỡng

- `sequence_02` không có cờ nào. Kiểm lại xem ngưỡng có quá lỏng không: chênh xe chạy − xe đỗ lớn nhất của seq02 là 4.5 px (cam03 frame 1), dưới `moving_px` 6.0 nhưng chỉ ở 1 frame lẻ; độ lệch theo góc lớn nhất 0.24° (cam05 frame 1), dưới nửa ngưỡng 0.5°; mọi track có kích thước lệch 0%, yaw lệch 0°, bước nhảy ≤ 13.6 m/s, ≥ 336 điểm LiDAR. Kết luận: không có tín hiệu nào nằm sát ngưỡng, nên số 0 cờ không phải do ngưỡng lỏng. Nhóm dùng 1 lượt mở ảnh ở seq02 cam03 frame 1 (track 7) để xác nhận.
- Điều chỉnh so với mặc định (lý do chi tiết trong `thresholds.yaml`): `moving_speed_ms` 1.0 → 3.0 (track đỗ nhanh nhất 0.75 m/s, quá sát 1.0); `yaw_jump_deg` 120 → 90; `v_max_car_ms` 50 → 30. Ba thay đổi này không làm thêm hay bớt cờ nào trên seq01–04, chỉ để ngưỡng cách xa nhiễu hơn trước khi chạy seq05.

## Phân biệt đồng bộ và calibration

| Sequence · camera | Xe đỗ (track · px) | Xe chạy (track · px) | Kết luận |
| --- | --- | --- | --- |
| seq01 · cam03 | track 2: 0.8–5.0 px ở frame 0–7 → 12.6–19.7 px ở frame 8–19 | track 7 (13.1 m/s): 0.9–4.1 px ở frame 0–7 → 19.8–23.6 px ở frame 8–19 | Cả hai nhóm cùng nhảy ~13–19 px từ frame 8 rồi giữ nguyên → **calibration** (calib_step), không phụ thuộc tốc độ. Đã xác nhận trên CVAT |
| seq03 · cam05 | track 4: 0.5–4.9 px; track 6: 0.7–3.4 px (cả 20 frame) | track 7 (11.5 m/s): 8.8–18.4 px ở frame 0–9, còn 3.6–7.3 px ở frame 10–19 | Xe đỗ khớp, chỉ xe chạy lệch → **đồng bộ thời gian** (moving_only) |
| Đối chứng: seq01 cam01, cam05; seq02 mọi cam | trung vị 0.4–4.1 px | trung vị 0.6–5.7 px | Không lệch |

Trung vị theo frame của cả camera: seq01 cam03 xe đỗ 17.0–19.5 px, xe chạy 18.3–22.2 px (frame 8–19); seq03 cam05 xe đỗ 1.5–3.5 px, xe chạy 8.8–15.5 px (frame 0–9).

Hướng dời của hộp trên ảnh (đã ghi sau khi mở ảnh): seq01 cam03 dời **cùng chiều sang trái** cho mọi xe, kể cả xe ở xa → đúng dấu hiệu calibration; không thấy hộp tụt sau thân xe chạy.

Chú ý cho P4: seq03 track 10 trên cam05 có độ lệch 58–108 px ở frame 0–4 (xe nhanh 12.9 m/s gần mép ảnh, CVAT bỏ qua méo ống kính). Cần xem có tính là cùng lỗi đồng bộ không trước khi kết luận.
