# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: T045
- Nhánh thực hiện: A (Cơ bản: chỉ chỉnh ngưỡng)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27`: xem `ket-qua/thresholds.yaml`
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`
- Quỹ lượt mở ảnh đã dùng: `14 / 30` lượt (chi tiết trong `ket-qua/audit_log.csv`)

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

| Luật | Đối tượng / Camera | Khoảng frame | Giá trị đo | Kết quả kiểm tra | Nguyên nhân gốc |
| --- | --- | --- | --- | --- | --- |
| `calib_step` | `cam01` | `12–19` | `0.75 deg` (`~13 px`) | Đúng (`checked=yes, correct=yes`) — toàn bộ hình chiếu cuboid lệch đồng loạt khỏi thân xe so với LiDAR | `SNS` |
| `implied_speed` | `track 3` | `14–15` | `95 m/s` | Đúng (`checked=yes, correct=yes`) — bước nhảy tốc độ vượt ngưỡng `30 m/s`, tráo ID với `track 8` từ frame `15–19` | `LBL` |
| `implied_speed` | `track 8` | `14–15` | `91 m/s` | Đúng (`checked=yes, correct=yes`) — bước nhảy tốc độ vượt ngưỡng `30 m/s`, tráo ID với `track 3` từ frame `15–19` | `LBL` |

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

- Release:
  - Toàn bộ sequence_02 (cam01, cam03, cam05 và mọi track): 0 cờ lỗi, độ lệch calibration lớn nhất 0,24 deg (< 0,5 deg), chênh chạy − đỗ tối đa 4,5 px (1 frame) → đủ điều kiện phát hành ngay.
  - Các camera đạt chuẩn của sequence_01 (cam01, cam05), sequence_03 (cam01, cam03), sequence_04 (cam01, cam03, cam05), sequence_05 (cam03, cam05): độ lệch < 0,5 deg và 0 cờ camera → đạt chuẩn phần sensor, phát hành sau khi hoàn tất Rework các track/camera lỗi trong cùng sequence.
- Rework (xử lý đúng đơn vị nhỏ nhất có bằng chứng):
  - sequence_01 · cam03 (frame 8–19): mã SNS — lệch extrinsic 1,10 deg (18,7 px xe đỗ, 20,5 px xe chạy). Điều kiện: hiệu chỉnh lại extrinsic cam03 từ frame 8–19 để độ lệch trung vị < 0,5 deg.
  - sequence_01 · track 3 (frame 10–19): mã LBL — chiều dài box trôi +25% (5,44 m so với cụm LiDAR 4,35 m). Điều kiện: chỉnh lại kích thước cuboid track 3 về 4,35 m ± 10%.
  - sequence_03 · track 2 (frame 6–9): mã LBL — hướng yaw lật ngược 180 deg (-180 deg → 0 deg) trong 4 frame. Điều kiện: xoay lại hướng yaw của track 2 về -180 deg ở frame 6–9 (< 90 deg).
  - sequence_03 · track 4 & track 6 (frame 12–19): mã LBL — tốc độ nhảy 84 m/s tại frame 11→12, hai xe đỗ đổi ID. Điều kiện: gán trả đúng ID gốc từ frame 12–19 (v < 30 m/s).
  - sequence_04 · track 5 (frame 0–19): mã LBL — chiều dài box 9,50 m trong khi cụm điểm LiDAR xe con dài 4,77 m. Điều kiện: thu gọn chiều dài cuboid về 4,77 m ± 10%.
  - sequence_04 · track 90 (frame 4–11): mã LBL / MDL — box ma ngoài hàng xe đỗ (y = -9,0 m) có 0 điểm LiDAR trong 8 frame. Điều kiện: xóa bỏ cuboid ma track 90 (≥ 10 điểm LiDAR/box).
  - sequence_05 · cam01 (frame 12–19): mã SNS — lệch extrinsic 0,75 deg (~13 px). Điều kiện: hiệu chỉnh lại extrinsic cam01 từ frame 12–19 để độ lệch trung vị < 0,5 deg.
  - sequence_05 · track 3 & track 8 (frame 15–19): mã LBL — tốc độ nhảy 95 m/s và 91 m/s tại frame 14→15, hai xe tráo ID. Điều kiện: gán trả đúng ID gốc từ frame 15–19 (v < 30 m/s).
- Hold:
  - sequence_03 · cam05 (frame 0–9): mã SNS / PRC — chênh chạy − đỗ 9,7 px (12,5 px vs 1,9 px, khớp độ trễ Δt = +0,20 s), chưa thống nhất giữa đánh giá người xem và số đo script. Điều kiện: cần mở thêm 1 lượt ảnh trên cam05 tại frame 15 (có xe chạy) để xác nhận độ trễ ~0,20 s trước khi quyết định Rework hay Release.

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nếu có làm phần cộng điểm Xưởng tính năng CVAT: xem `ket-qua/cvat_features.md` và mã trong `ket-qua/tinh-nang/`.
