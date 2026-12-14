# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | `cam03` (frame 8–19) | Rework | `SNS`: lệch extrinsic `1.10 deg` (`18.7 px` xe đỗ, `20.5 px` xe chạy, vượt ngưỡng `0.5 deg`) | Hiệu chỉnh lại extrinsic `cam03` từ frame 8–19 để độ lệch trung vị `< 0.5 deg` |
| sequence_01 | `track 3` (frame 10–19) | Rework | `LBL`: chiều dài box trôi `+25%` (`5.44 m` so với cụm điểm LiDAR `4.35 m`, vượt ngưỡng `10%`) | Chỉnh lại kích thước cuboid `track 3` ở frame 10–19 về `4.35 m ± 10%` |
| sequence_01 | `cam01`, `cam05` và các track còn lại | Release | `0` cờ lỗi, độ lệch calibration `< 0.5 deg` | Phần đạt chuẩn được phát hành; toàn bộ sequence chỉ phát hành sau khi xong rework `cam03` và `track 3` |
| sequence_02 | Cả sequence (`sequence_02`) | Release | `0` cờ lỗi; lệch lớn nhất `0.24 deg`, chênh chạy–đỗ `4.5 px` (1 frame), ít nhất `336` điểm LiDAR/box | Phát hành trực tiếp, toàn bộ chỉ số đạt ngưỡng `thresholds.yaml` |
| sequence_03 | `cam05` (frame 0–9) | Hold | `SNS` / `PRC`: chênh chạy − đỗ `9.7 px` (`12.5 px` vs `1.9 px`, khớp độ trễ `Δt = +0.20 s`), chưa thống nhất kết luận | Cần mở thêm `1` lượt ảnh trên `cam05` tại frame `15` (có xe chạy) để xác nhận độ trễ `~0.20 s` trước khi Rework hoặc Release |
| sequence_03 | `track 2` (frame 6–9) | Rework | `LBL`: hướng `yaw` lật ngược `180 deg` (`-180 deg → 0 deg`) trong `4` frame | Xoay lại hướng `yaw` của `track 2` về `-180 deg` ở frame 6–9 (bước nhảy hướng `< 90 deg`) |
| sequence_03 | `track 4` và `track 6` (frame 12–19) | Rework | `LBL`: tốc độ nhảy `84 m/s` tại frame `11→12` (`> 30 m/s`), hai xe đỗ đổi ID | Gán trả đúng ID gốc cho `track 4` và `track 6` từ frame 12–19 để tốc độ từng bước `< 30 m/s` |
| sequence_04 | `track 5` (frame 0–19) | Rework | `LBL`: chiều dài box `9.50 m` trong khi cụm điểm LiDAR xe con dài `4.77 m` (`> 6.0 m`) | Thu gọn chiều dài cuboid `track 5` về `4.77 m ± 10%` trên cả `20` frame |
| sequence_04 | `track 90` (frame 4–11) | Rework | `LBL` / `MDL`: box ma ngoài hàng xe đỗ (`y = -9.0 m`) có `0` điểm LiDAR trong `8` frame (`< 10` điểm) | Xóa bỏ cuboid ma `track 90` ở frame 4–11 (mọi box hợp lệ phải có `≥ 10` điểm LiDAR) |
| sequence_04 | `cam01`, `cam03`, `cam05` | Release | `0` cờ lỗi cảm biến/đồng bộ trên cả `20` frame | Phần sensor đạt chuẩn; phát hành sequence sau khi xong rework `track 5` và `track 90` |
| sequence_05 | `cam01` (frame 12–19) | Rework | `SNS`: lệch extrinsic `0.75 deg` (`~13 px`, vượt ngưỡng `0.5 deg`) | Hiệu chỉnh lại extrinsic `cam01` từ frame 12–19 để độ lệch trung vị `< 0.5 deg` |
| sequence_05 | `track 3` và `track 8` (frame 15–19) | Rework | `LBL`: tốc độ nhảy `95 m/s` và `91 m/s` tại frame `14→15` (`> 30 m/s`), hai xe tráo ID | Gán trả đúng ID gốc cho `track 3` và `track 8` từ frame 15–19 để tốc độ từng bước `< 30 m/s` |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.