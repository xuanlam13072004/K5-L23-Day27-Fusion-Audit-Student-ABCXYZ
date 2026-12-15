# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): ABCXYZ
- Lớp / Level: L2
- Nhánh thực hiện: A
- Repo nhóm: `K5-L2-DAY27-ABCXYZ-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Xuân Lam | 2A202604051 | 26ai.lamnx@vinuni.edu.vn | P1      | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Nguyễn Bình Anh | 2A202604063 | 26ai.anhnb2@vinuni.edu.vn | P2      | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Lê Quang Vinh | 2A202604059 | 26ai.vinhlq@vinuni.edu.vn | P3      | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt; kiêm Điều phối) |
|   4 | Nguyễn Tuấn Minh | 2A202603349 | 26ai.minhnt@vinuni.edu.vn | P4      | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 1, 2, 3, 4, 5, 6 (tốc độ trung vị 0.36–0.58 m/s)
- Xe chạy track: 7, 8, 9, 10 (tốc độ trung vị 6.77–13.36 m/s)
- Nhân chứng đang bất đồng (nếu có): Không có (tại frame 0, điểm LiDAR, cuboid 3D và hình chiếu trên 3 camera đều khớp; các lỗi ở `sequence_01` chỉ xuất hiện từ frame 8 trở đi).

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
