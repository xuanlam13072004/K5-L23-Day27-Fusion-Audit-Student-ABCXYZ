# Báo cáo cá nhân — NguyenXuanLam-2A202604051

## 1. Thông tin thành viên

- Họ tên: Nguyễn Xuân Lam
- MSSV: 2A202604051
- Email: 26ai.lamnx@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P1 — Trưởng guideline (chốt ngưỡng `thresholds.yaml` và lý do từ phân bố, viết `check_report.md`), phụ trách máy CVAT `sequence_01`.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:** nhìn phân bố trên cả 41 track của seq01–04 trước khi chọn. Ba ngưỡng tôi đổi so với mặc định:
  - `moving_speed_ms` 1.0 → 3.0: 25 track đứng yên có tốc độ trung vị 0.00–0.75 m/s (chỉ là rung nhãn), 16 track chạy 6.77–13.36 m/s. Mặc định 1.0 chỉ cách track đỗ nhanh nhất 0.25 m/s, còn 3.0 nằm giữa khoảng trống.
  - `yaw_jump_deg` 120 → 90: 40/41 track có bước yaw lớn nhất 0°, còn yaw lật là 180° (seq03 track 2).
  - `v_max_car_ms` 50 → 30: xe nhanh nhất nhảy 14.1 m/s mỗi bước, cụm nhảy ID là 84 m/s.
  - Giữ `calib_deg: 0.5` (tiêu chí lô): 228/240 cặp frame×camera ≤ 0.38°, 12 cặp còn lại đều là seq01 cam03 frame 8–19 ở 1.03–1.16°. Giữ `moving_px: 6.0` vì chênh xe chạy − xe đỗ ở camera sạch tối đa 4.5 px, còn seq03 cam05 là 6.3–13.8 px.
- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):** `calib_step` của `sequence_01` / `cam03` / frame 8–19. Mở frame 7 (track 2) làm mốc thì hộp khớp thân xe. Mở frame 10: hộp xe đỗ track 2 (rộng ~220 px) lệch sang trái ~8% bề ngang, hộp xe chạy track 7 (rộng ~80 px) lệch sang trái ~25% bề ngang. Script đo được 17.7 px và 20.5 px, cùng hướng và cùng cỡ px → **đúng**, lỗi calibration (`SNS`). Cờ thứ hai là `size_drift` track 3: frame 9 hộp khớp, frame 12 hộp dài vượt thân xe cả đầu và đuôi (+25%) → **đúng** (`LBL`).
- **Một lần đổi ý khi thấy số liệu mới:** lần đầu soi frame 10 cam03, tôi ghi "t2 lệch phải 25%, t7 lệch trái 5%", tức là hai xe lệch ngược chiều, không giống dấu hiệu calibration. Đối chiếu với độ lệch có dấu (dx) do script tính, tôi thấy mình đã nhìn nhầm hai xe: xe to ở gần là t2, xe nhỏ ở xa là t7. Xem lại đúng ảnh đó (không tốn thêm lượt) thì cả hai hộp cùng lệch sang trái. Bài học: trước khi ghi kết luận, kiểm `track_id` trong danh sách object của CVAT.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** so độ lệch của xe đỗ với xe chạy trên cùng camera, cùng frame. Ở seq01 cam03 từ frame 8, xe đỗ lệch 17.0–19.5 px và xe chạy lệch 18.3–22.2 px (trung vị theo frame): hai nhóm lệch như nhau và giữ nguyên sau bước nhảy → calibration. Ở seq03 cam05 frame 0–9, xe đỗ chỉ lệch 1.5–3.5 px còn xe chạy lệch 8.8–15.5 px → đồng bộ.

## 3. Bằng chứng

- `ket-qua/track_health_01..04.csv`: chạy `labkit --health` cho 4 sequence.
- `ket-qua/thresholds.yaml`: đủ 6 ngưỡng bắt buộc, mỗi ngưỡng có `# lý do:` kèm số liệu; khóa tại tag `lock-d27` (commit `10e3a83`).
- `ket-qua/audit_log.csv`: 4 lượt P1 ở `sequence_01` (frame 7 và 10 cam03 track 2; frame 9 và 12 cam01 track 3).
- `ket-qua/flags_01.csv`: `checked=yes, correct=yes` cho `calib_step` cam03 và `size_drift` track 3.
- `ket-qua/check_report.md`: bảng precision theo luật, phần giải thích seq02 không có cờ mà ngưỡng không lỏng, bảng px xe đỗ / xe chạy tách calibration và đồng bộ.
- `ket-qua/present.pdf`: phụ trách slide 1 (ngưỡng và lý do).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian** giữa ảnh camera và nhãn/LiDAR. Xe đỗ không di chuyển nên dù ảnh chụp sớm hay muộn hơn nhãn thì hộp vẫn khớp; xe chạy đã đi thêm một đoạn trong khoảng trễ đó nên hộp tụt lại sau thân xe, xe càng nhanh càng lệch. Mã nguyên nhân gốc: **`SNS`**. Ví dụ trong bài: `sequence_03` `cam05` frame 0–9, xe đỗ chỉ lệch 1.5–3.5 px còn xe chạy lệch 8.8–15.5 px.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì `sequence_05` là dữ liệu kiểm tra mà nhóm chưa từng thấy. Nếu xem kết quả seq05 rồi mới chỉnh ngưỡng, ngưỡng sẽ được "ép" cho khớp đúng với seq05, và kết quả trên seq05 không còn cho biết bộ ngưỡng có bắt được lỗi trên dữ liệu mới hay không. Khóa ngưỡng bằng tag `lock-d27` (commit `10e3a83`) trước khi chạy giúp coach kiểm được rằng ngưỡng đã chốt từ seq01–04 và seq05 chỉ chạy đúng một lần.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân: **(1) nhảy ID** — ID của xe bị gán sang một xe khác ở xa giữa hai frame liên tiếp, nên tâm "nhảy" vài mét trong 0,1 s (`LBL`); **(2) đặt sai vị trí cuboid** ở một frame — hộp bị kéo lệch khỏi cụm điểm LiDAR của chính xe đó (`LBL`, hoặc `MDL` nếu do mô hình tiền gán nhãn). Để phân biệt, mở ảnh ở frame ngay sau bước nhảy và xem hộp mang ID đó nằm trên xe nào: nếu hộp nằm trên một xe khác và một track khác cũng nhảy cùng frame thì là nhảy ID; nếu hộp vẫn ở quanh xe cũ nhưng lệch khỏi thân xe / cụm điểm thì là đặt sai vị trí. Trong bài, `sequence_03` track 4 và track 6 cùng nhảy 84 m/s ở frame 11–12, mở frame 12 `cam01` thấy hai ID đổi chỗ cho nhau → nhảy ID.
