# Báo cáo cá nhân — NguyenBinhAnh-2A202604063

## 1. Thông tin thành viên

- Họ tên: Nguyễn Bình Anh
- MSSV: 2A202604063
- Email: 26ai.anhnb2@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P2 — Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp), phụ trách máy CVAT `sequence_02`.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **CVAT và dữ liệu vào:** nâng cấp và xác minh CVAT v2.85.0, đẩy task `D27-ABCXYZ-seq02` với 10 track của `data/sequence_02/labels.json` lên server. Mỗi sequence chỉ nằm trên một máy, nên `sequence_02` là máy của tôi và các lượt mở ảnh của nó đều do tôi thực hiện.
- **Ngưỡng đã đề xuất và con số làm căn cứ:** bộ ngưỡng do P1 chốt trong `ket-qua/thresholds.yaml`; tôi là người chạy nó trên dữ liệu thật để xác nhận không có cờ nào bị bỏ sót hoặc sinh thừa. Hai con số tôi kiểm trực tiếp: `moving_px: 6.0` và `calib_deg: 0.5`. Với `sequence_02` (sequence sạch, 0 cờ), chênh lệch xe chạy − xe đỗ lớn nhất chỉ 4.5 px ở `cam03` frame 1 và độ lệch góc lớn nhất 0.24° ở `cam05` frame 1 — cả hai đều dưới nửa ngưỡng, nên con số 0 cờ là do dữ liệu sạch chứ không phải do ngưỡng lỏng.
- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):** `sequence_02` / frame 10 / `track_id = 8` / `cam03` — residual 18.7 px, cao nhất của sequence. Xem xong kết luận **không phải lỗi**: cuboid 3D khớp cụm điểm LiDAR (4.51 × 1.78 × 1.47 m) và hình chiếu 2D khớp thân xe xanh; chiếc xe nằm sát mép dưới khung hình nên bị cắt, và 18.7 px là hiệu ứng cắt mép ảnh chứ không phải lỗi cảm biến. Cùng hướng đó, frame 8 `cam01` chỉ 12.8 px và hình chiếu vẫn khớp mép dưới trái. Hai mốc xe đỗ (`track 1` frame 7 `cam05`, `track 2` frame 19 `cam01`) khớp khít cả 3D lẫn 2D, xác nhận calibration của `sequence_02` ổn định. Từ sáu lượt này tôi đề xuất **Release cả 3 camera cho `sequence_02`**.
- **Một lần đổi ý khi thấy số liệu mới:** ban đầu tôi coi 18.7 px của `track 8` là nghi vấn cảm biến (nó là residual cao nhất sequence, gần gấp ba trung vị 0.4–4.1 px của các camera sạch). Nhưng khi so cùng frame với point cloud và với hai mốc xe đỗ, độ lệch không lặp lại ở xe đứng yên và biến mất khi tính lại phần bị cắt khung, nên tôi hạ từ "nghi lỗi" xuống "hiệu ứng mép ảnh".
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** so độ lệch hình chiếu giữa nhóm **xe đỗ** và nhóm **xe chạy** trên cùng camera. Calibration lệch thì cả xe đỗ lẫn xe chạy lệch như nhau và lệch giữ nguyên sau một bước nhảy; đồng bộ lệch thì xe đỗ vẫn khớp còn xe chạy lệch tăng theo vận tốc. Tại `sequence_02` tôi có đủ cả hai nhóm: `track 10` (xe chạy) frame 12 `cam05` là 8.7 px trong khi xe đỗ cùng camera chỉ vài px, và vì xe chạy vẫn khớp thân xe cùng lúc các xe đỗ khớp, tôi loại cả lỗi đồng bộ lẫn lỗi calibration.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/flags_01..04.csv`: chạy `python scripts/fusion_checks_l2.py` cho cả bốn sequence với `ket-qua/thresholds.yaml`, giữ đúng tên tệp. Kết quả lần lượt **2, 0, 4, 2 cờ** (tổng 8 cờ): `flags_01.csv` có `calib_step` và `size_drift`, `flags_02.csv` chỉ có header, `flags_03.csv` có `moving_only`, `yaw_flip` (nằm trong `size_drift`) và 2 cờ `implied_speed`, `flags_04.csv` có `size_plausible` và `no_support`.
  - `ket-qua/audit_log.csv`: 6 dòng của P2 cho `sequence_02` (track 8 ×2, track 10 ×2, track 1, track 2), mỗi dòng đủ `track_id`, `reason`, `finding`. Cả nhóm đã dùng 10/30 lượt, `sequence_02` dùng 6.
  - `ket-qua/flags_holdout.csv`: chốt tag `lock-d27` tại commit `10e3a83` (không sửa `thresholds.yaml` sau đó), rồi chạy `fusion_checks_l2.py` trên `data/sequence_05` **đúng một lần** → 3 cờ.
  - `python -m labkit --checkpoint holdout`: đã qua mốc T4 sau khi chạy hold-out.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian** giữa ảnh camera và nhãn/LiDAR. Xe đỗ không đổi vị trí theo thời gian nên vẫn khớp, còn xe chạy đã đi thêm một đoạn trong khoảng trễ nên hộp chiếu tụt lại sau thân xe, và độ lệch tăng theo tốc độ. Mã nguyên nhân gốc: **`SNS`** (cũng chấp nhận **`PRC`** vì lệch đồng bộ có thể do khâu xử lý dữ liệu). Kiểm nhanh bằng số: ở `sequence_03` `cam05` frame 0–9, xe đỗ chỉ 1.5–3.5 px còn xe chạy 8.8–15.5 px.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ tính khách quan của tập hold-out. Nếu xem kết quả `sequence_05` rồi mới chỉnh ngưỡng thì ngưỡng bị khớp ép vào chính tập kiểm tra, và số cờ đo được không còn phản ánh khả năng phát hiện lỗi trên dữ liệu mới. Vì vậy tôi tạo tag `lock-d27` tại `10e3a83` và đẩy lên remote trước khi giải nén/chạm vào `sequence_05`, rồi chỉ chạy đúng một lần.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là **(1) nhảy ID** — track ID gán sang một xe khác ở vị trí xa hơn giữa hai frame liên tiếp, hoặc **(2) tâm cuboid bị đặt sai/nhảy bất thường** do người gán nhãn hay mô hình tiền gán nhãn (`LBL`/`MDL`). Một lượt mở ảnh tại đúng frame xảy ra bước nhảy, xem cả ID lẫn vị trí box trên camera và point cloud, đủ để phân biệt: nếu box nhảy sang hẳn chiếc xe khác thì là nhảy ID, còn nếu box vẫn quanh xe cũ nhưng bị kéo lệch khỏi cụm điểm LiDAR thì là lỗi đặt box. Trường hợp thật trong hold-out: `sequence_05` có `implied_speed` 95 m/s ở track 3 và 91 m/s ở track 8, cùng frame 14–15, nên nghi hai track tráo ID cho nhau.
