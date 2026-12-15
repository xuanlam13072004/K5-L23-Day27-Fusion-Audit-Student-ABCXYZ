# Quyết định bàn giao · Day 27

Trạng thái tại thời điểm viết: 14/30 lượt mở ảnh đã dùng; seq04 và seq05 chưa có lượt nào. Mọi số px lấy từ `fusion_checks_l2.py` với ngưỡng khóa tại `lock-d27`; mọi kết luận "đã xác nhận" có dòng tương ứng trong `audit_log.csv`.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| 01 | cam03 từ frame 8 đến 19 | Rework · `SNS` | 1.10° (~19 px); xe đỗ 17.0–19.5 px, xe chạy 18.3–22.2 px, cùng lệch trái; frame 0–7 ≤ 0.17°. Xác nhận ở frame 7 và 10 | Hiệu chỉnh lại ngoại tham số cam03 từ frame 8; chạy lại `calib_step` phải < 0.5°. Frame 0–7 của cam03 dùng được |
| 01 | track 3, frame 10–19 (mọi camera) | Rework · `LBL` | L từ 4.35 m lên 5.44 m (+25%), W/H giữ nguyên. Xác nhận ở frame 9 và 12 cam01 | Sửa L về ~4.35 m; `size_drift` không còn cờ |
| 01 | cam01, cam05 (trừ track 3) | Release | Lệch trung vị ≤ 0.21°, chênh xe chạy − xe đỗ ≤ 2.4 px | — |
| 02 | cam01, cam03, cam05 | Release | 0 cờ; lớn nhất 0.24° và 4.5 px, đều dưới nửa ngưỡng; 6 lượt kiểm đều khớp | — |
| 03 | cam05, frame 0–9 | Hold · `SNS` (nghi đồng bộ) | Xe chạy 8.8–15.5 px, xe đỗ 1.5–3.5 px (chênh trung vị 9.7 px); frame 10–19 giảm còn ≤ 5.8 px | Xem lại ảnh frame 5 cam05 (không tốn lượt) với xe chạy t7, t8. Hộp tụt sau thân xe → Rework, bù lệch thời gian cam05 frame 0–9; khớp → Release |
| 03 | track 2, frame 6–9 | Rework · `LBL` | Yaw nhảy 180°; xác nhận ở frame 6 cam01 | Lật lại hướng cuboid frame 6–9 |
| 03 | track 4 và track 6, từ frame 12 | Rework · `LBL` | Bước nhảy 84 m/s (xe nhanh nhất 14.1 m/s); xác nhận đổi ID ở frame 12 cam01 | Đổi lại ID 4 ↔ 6 từ frame 12; `implied_speed` không còn cờ |
| 03 | cam01, cam03 (ngoài các track trên) | Release | Lệch trung vị ≤ 0.15° | — |
| 04 | track 5, frame 0–19 | Hold (chưa kiểm) | L = 9.5 m, ngoài dải 3–6 m; lệch hình chiếu 8.5 px | Mở 1 ảnh (frame 10 cam01). Hộp ôm sang xe khác → Rework `LBL`, sửa L |
| 04 | track 90, frame 4–11 | Hold (chưa kiểm) | 0 điểm LiDAR trong hộp ở 8/8 frame (track khác ≥ 336 điểm) | Mở 1 ảnh (frame 6). Không có xe thật → Rework `LBL`/`MDL`, xóa box ma |
| 04 | cam01, cam03, cam05 (ngoài 2 track trên) | Release có điều kiện | Lệch trung vị ≤ 0.25°, không có cờ camera | Release khi 2 track trên đã kết luận |
| 05 | cam01 từ frame 12 | Hold (chưa kiểm) | `calib_step` 0.75° (~13 px) | Mở ảnh frame 11 và 14 cam01, so xe đỗ / xe chạy. Lệch như nhau → Rework `SNS` |
| 05 | track 3 và track 8, frame 14–15 | Hold (chưa kiểm) | `implied_speed` 95 và 91 m/s cùng frame | Mở ảnh frame 15. Hai ID đổi chỗ → Rework `LBL` |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
