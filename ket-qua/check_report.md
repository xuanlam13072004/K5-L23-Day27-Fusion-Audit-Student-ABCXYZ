# Bảng đúng/sai của bộ kiểm tra · Day 27

> Cột "Cờ báo" và số px lấy từ `fusion_checks_l2.py` với `ket-qua/thresholds.yaml`. Cột "Đã xem / Đúng / Sai / Precision" khớp với `audit_log.csv` và cột `checked/correct` trong `flags_0N.csv`. Quỹ đã dùng: 14/30 lượt (seq01: 4, seq02: 6, seq03: 4, seq04: 0).

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03 frame 8–19, trung vị 1.10° (~19 px). Mở CVAT (task `D27-ABCXYZ-seq01`): frame 7 cam03 hộp khớp; từ frame 8, toàn bộ hộp chiếu trên cam03 (kể cả xe ở xa bên phải) **dời đột ngột sang trái** và giữ nguyên đến frame 19, trong khi cam01/cam05 vẫn khớp. Ở frame 10: xe đỗ t2 lệch 17.7 px, xe chạy t7 lệch 20.5 px, cùng hướng → lỗi calibration thật (`SNS`) |
| moving_only | 03 | 1 | 1 | – | – | chưa kết luận (0/1 có kết luận) | cam05 frame 0–9, xe chạy − xe đỗ trung vị 9.7 px. Lượt f5 cam05 gắn track 10, nhưng ở frame 5 hộp track 10 nằm gần hết ngoài mép trái ảnh (x −366…277), nên "box khớp" chưa đủ làm bằng chứng. Cần xem lại cùng ảnh f5 cam05 (không tốn lượt) ở xe chạy t7 (10.6 px), t8 (21.5 px) so với xe đỗ t1/t3/t4/t5/t6 (1.4–4.8 px) |
| size_plausible | 04 | 1 | 0 | 0 | 0 | chưa xem | track 5, l = 9.50 m (dải hợp lý 3.0–6.0 m), cả 20 frame |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | track 3 frame 10–19 (dài thêm 25% so với 3 frame đầu). Frame 9 cuboid khớp khít LiDAR và thân xe: L=4.35 W=1.92 H=1.54 m. Từ frame 10 (xem ở frame 12): L nhảy lên 5.44 m (+1.09 m), W/H giữ nguyên; hộp dài vượt thân xe cả đầu và đuôi, để lại khoảng trống không có điểm LiDAR → lỗi nhãn kích thước (`LBL`) |
| yaw_flip (nằm trong size_drift) | 03 | 1 | 1 | 1 | 0 | 1/1 | track 2 lật hướng 180°, frame 6–9; mở f6 cam01: cuboid lật 180° từ frame 5 sang 6 |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | track 4 và track 6, 84 m/s giữa frame 11–12; mở f12 cam01: hai ID đổi chỗ cho nhau (ID swap) |
| no_support | 04 | 1 | 0 | 0 | 0 | chưa xem | track 90, < 10 điểm LiDAR ở frame 4–11 (thực tế 0 điểm) |

Tổng: 8 cờ trên 4 sequence (seq01: 2, seq02: 0, seq03: 4, seq04: 2). Mỗi luật có ≤ 2 cờ nên nhóm xem tất cả. Đã xem 6/8: 5 đúng, 0 sai, 1 chưa kết luận (moving_only seq03) → precision tạm thời 5/5 trên các cờ đã có kết luận. Còn 2 cờ seq04 (size_plausible t5, no_support t90) chờ P4 soi.

## Sequence sạch và điều chỉnh ngưỡng

- `sequence_02` không có cờ nào. Kiểm lại xem ngưỡng có quá lỏng không: chênh xe chạy − xe đỗ lớn nhất của seq02 là 4.5 px (cam03 frame 1), dưới `moving_px` 6.0 nhưng chỉ ở 1 frame lẻ; độ lệch theo góc lớn nhất 0.24° (cam05 frame 1), dưới nửa ngưỡng 0.5°; mọi track có kích thước lệch 0%, yaw lệch 0°, bước nhảy ≤ 13.6 m/s, ≥ 336 điểm LiDAR. Kết luận: không có tín hiệu nào nằm sát ngưỡng, nên số 0 cờ không phải do ngưỡng lỏng. P2 dùng 6 lượt ở seq02 (cam01, cam03, cam05; xe đỗ t1, t2 và xe chạy t8, t10, gồm cả frame có độ lệch riêng lẻ cao nhất 18.7 px ở t8 f10 cam03): cả 6 lượt cuboid khớp LiDAR và hình chiếu khớp thân xe; 18.7 px là do xe sát mép dưới bị cắt khung. Kết luận seq02 sạch, ngưỡng không cần siết.
- Điều chỉnh so với mặc định (lý do chi tiết trong `thresholds.yaml`): `moving_speed_ms` 1.0 → 3.0 (track đỗ nhanh nhất 0.75 m/s, quá sát 1.0); `yaw_jump_deg` 120 → 90; `v_max_car_ms` 50 → 30. Ba thay đổi này không làm thêm hay bớt cờ nào trên seq01–04, chỉ để ngưỡng cách xa nhiễu hơn trước khi chạy seq05.

## Phân biệt đồng bộ và calibration

| Sequence · camera | Xe đỗ (track · px) | Xe chạy (track · px) | Kết luận |
| --- | --- | --- | --- |
| seq01 · cam03 | track 2: 0.8–5.0 px ở frame 0–7 → 12.6–19.7 px ở frame 8–19 | track 7 (13.1 m/s): 0.9–4.1 px ở frame 0–7 → 19.8–23.6 px ở frame 8–19 | Cả hai nhóm cùng nhảy ~13–19 px từ frame 8 rồi giữ nguyên → **calibration** (calib_step), không phụ thuộc tốc độ. Đã xác nhận trên CVAT |
| seq03 · cam05 | track 4: 0.5–4.9 px; track 6: 0.7–3.4 px (cả 20 frame) | track 7 (11.5 m/s): 8.8–18.4 px ở frame 0–9, còn 3.6–7.3 px ở frame 10–19 | Xe đỗ khớp, chỉ xe chạy lệch → **đồng bộ thời gian** (moving_only) |
| Đối chứng: seq01 cam01, cam05; seq02 mọi cam | trung vị 0.4–4.1 px | trung vị 0.6–5.7 px | Không lệch |

Trung vị theo frame của cả camera: seq01 cam03 xe đỗ 17.0–19.5 px, xe chạy 18.3–22.2 px (frame 8–19); seq03 cam05 xe đỗ 1.5–3.5 px, xe chạy 8.8–15.5 px (frame 0–9).

Mắt thấy (seq01 cam03): ở frame 7 hộp khớp thân xe; từ frame 8 mọi hộp trên cam03 dời **cùng chiều sang trái**, kể cả xe ở xa; ở frame 10 hộp xe đỗ t2 (rộng ~220 px) lệch ~8% bề ngang, hộp xe chạy t7 (rộng ~80 px) lệch ~25% bề ngang. Cùng hướng, cùng cỡ px (dx −17.7 và −20.5 px; 7/8 hộp trên cam03 frame 10 lệch trái 12–29 px), không thấy hộp tụt sau thân xe chạy → calibration. seq03 cam05: chờ P3 xem lại frame 5.

Chú ý cho P4: seq03 track 10 trên cam05 có độ lệch 58–108 px ở frame 0–4 (xe nhanh 12.9 m/s gần mép ảnh, CVAT bỏ qua méo ống kính). Cần xem có tính là cùng lỗi đồng bộ không trước khi kết luận.
