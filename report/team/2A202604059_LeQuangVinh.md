# Báo cáo cá nhân — LeQuangVinh-2A202604059

## 1. Thông tin thành viên

- Họ tên: Lê Quang Vinh
- MSSV: 2A202604059
- Email: 26ai.vinhlq@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký (`ket-qua/audit_log.csv`, giữ quỹ 30 lượt mở ảnh) kiêm Điều phối (`TEAM.md`, `report/team/group_report.md`, ghép slide `ket-qua/present.pdf`), phụ trách máy CVAT `sequence_03`.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Phối hợp cùng P1 rà soát bộ ngưỡng trong `ket-qua/thresholds.yaml` trên 41 track của `sequence_01..04`; tiêu biểu `moving_px: 6.0` (tách cụm sạch ≤ 4.5 px khỏi `sequence_03` `cam05` frame 0–9 ở 6.3–13.8 px) và `yaw_jump_deg: 90` (tách 40/41 track có bước nhảy 0° khỏi track 2 `sequence_03` lật 180°).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03` / frame 5→6 / `track_id = 2` / CVAT 3D (`cam01`) — **cờ `yaw_flip` đúng**, vì quan sát hướng `Cuboid orientation` cho thấy hộp của track 2 bị lật ngược 180° từ frame 5 sang frame 6; ngoài ra ở frame 11→12, `track_id = 4` và `track_id = 6` (`implied_speed` 84 m/s) nhảy đổi ID cho nhau.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu dự kiến giữ mặc định `moving_speed_ms: 1.0` và `yaw_jump_deg: 120`, nhưng khi xem `track_health_01..04.csv` thấy xe đỗ chỉ dao động ≤ 0.75 m/s còn xe chạy ≥ 6.77 m/s, và các track sạch có bước yaw = 0°, nên đồng thuận đặt `moving_speed_ms: 3.0` và `yaw_jump_deg: 90` để nằm rõ giữa hai cụm.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu giữa nhóm **xe đỗ** và nhóm **xe chạy** trên cùng camera và cùng khoảng frame. Lệch calibration làm cả xe đỗ và xe chạy lệch một khoảng tương đương nhau (bước nhảy theo frame rồi giữ nguyên), còn lệch đồng bộ thì xe đỗ vẫn khớp ảnh trong khi xe chạy bị lệch và độ lệch tăng theo vận tốc.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`):
  - `TEAM.md`: hoàn thiện thông tin nhóm `ABCXYZ` (L2, nhánh A), bảng 4 thành viên (`P1`–`P4`) và ghi nhận T1 (frame 0 `sequence_01`).
  - `ket-qua/audit_log.csv` & `ket-qua/flags_03.csv`: khởi tạo và ghi nhật ký các lượt mở ảnh CVAT của nhóm (hiện 14/30 lượt: `seq01` 4 lượt, `seq02` 6 lượt, `seq03` 4 lượt), giữ đúng hạn mức ≤ 30 lượt cả nhóm, ≤ 10 lượt/sequence, ≤ 3 lượt/track.
  - `report/team/group_report.md` và `ket-qua/present.pdf`: phối hợp hoàn thiện báo cáo nhóm và xuất bộ 5 slide trình bày (`ket-qua/present.pdf`) đầy đủ số liệu từ T1–T5.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian** (timestamp giữa ảnh camera và nhãn/LiDAR không khớp) vì xe đứng yên không đổi vị trí theo thời gian nên vẫn khớp, còn xe đang chạy đã di chuyển thêm một đoạn trong khoảng trễ đó nên hộp chiếu bị lệch khỏi thân xe. Mã nguyên nhân gốc: **`SNS`** hoặc **`PRC`**.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ tính khách quan của tập kiểm tra (`hold-out`): nếu xem kết quả trên `sequence_05` rồi mới chỉnh ngưỡng thì ngưỡng bị khớp ép (overfit) vào dữ liệu kiểm tra, không còn đánh giá đúng khả năng phát hiện lỗi thực tế của bộ kiểm tra trên dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là **(1) nhảy ID (`ID swap`)** — track ID bị gán nhảy sang một xe khác ở vị trí xa hơn giữa hai frame liên tiếp, hoặc **(2) tâm cuboid bị đặt sai/nhảy vị trí bất thường** do người gán nhãn hoặc mô hình tiền gán nhãn (`LBL`/`MDL`). Một lượt mở ảnh tại frame xảy ra bước nhảy (kèm xem ID và vị trí box trên camera/point cloud) sẽ phân biệt được ngay: nếu box nhảy sang một chiếc xe khác hẳn thì là `ID swap`, còn nếu vẫn quanh xe cũ nhưng box bị kéo lệch/đặt sai vị trí so với cụm điểm LiDAR thì là lỗi đặt box.
