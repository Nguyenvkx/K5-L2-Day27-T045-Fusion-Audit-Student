# Báo cáo cá nhân — NguyenXuanKhanh-2A202603075

## 1. Thông tin thành viên

- Họ tên: Nguyễn Xuân Khánh
- MSSV: 2A202603075
- Email: 
- Bí danh & vai trò trong nhóm: P2 — Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp, điền `checked`/`correct` trong `flags_0N.csv`); phụ trách máy CVAT của sequence_02

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ:
  - Mình chạy `python -m labkit --health` cho cả 4 sequence rồi gộp 41 track để đọc phân bố trước khi đề xuất ngưỡng. Ba con số làm căn cứ chính:
    - `moving_speed_ms: 3.0` — 25/41 track có tốc độ 0–0,75 m/s (xe đỗ), 16/41 track có 6,77–13,36 m/s (xe chạy); 3,0 nằm giữa khoảng trống, cách nhóm xe đỗ 2,25 m/s.
    - `size_cv: 0.05` — 38/41 track có `size_cv` = 0, hai track 0,021 (seq03 track 4, 6), một track 0,111 (seq01 track 3); 0,05 nằm trong khoảng trống 0,021–0,111, luật `size_drift` cờ khi kích thước đổi > 2 × 0,05 = 10%.
    - `yaw_jump_deg: 90` — 40/41 track có bước yaw lớn nhất = 0°, riêng seq03 track 2 đạt 180°; xe thật không quay > 90° trong 0,1 s.
  - `calib_deg` giữ 0,5 (tiêu chí lô); `calib_min_frames` và `no_support_frames` giữ 3 vì mỗi sequence chỉ có 20 frame ở 10 Hz.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):
  - Sequence_02 (máy CVAT của mình) có 0 cờ, nên mình không mở thêm lượt ảnh nào ở đó. Mình đã đóng gói và đẩy cuboid seq02 lên CVAT (`build_cvat_task.py` + `push_cvat_labels.py create`) và dùng số đo của script để kiểm tra: độ lệch lớn nhất 0,24° (< 0,5°), chênh xe chạy − xe đỗ tối đa 4,5 px (< 6 px), mọi box có ít nhất 336 điểm LiDAR.
  - Cờ mình điền `checked`/`correct` vào `flags_01.csv` theo nhật ký của P1: **sequence_01 / frame 8–19 / cam03 (`calib_step`, 1,10° ≈ 19 px) — cờ đúng.** Xe đỗ track 4 lệch 18,9 px, xe chạy track 7 (13,1 m/s) lệch 21,7 px: hai nhóm lệch gần như nhau nên không phụ thuộc vận tốc, đây là lỗi calibration của cam03 từ frame 8 (mã `SNS`).
- Một lần đổi ý khi thấy số liệu mới:
  - Ban đầu mình định dùng nguyên ngưỡng mẫu (`moving_speed_ms: 1.0`, `v_max_car_ms: 50`, `yaw_jump_deg: 120`). Sau khi đọc `track_health` và đo bước dịch chuyển giữa hai frame, mình đổi:
    - `moving_speed_ms` 1,0 → 3,0, vì xe đỗ có tốc độ nhiễu tới 0,75 m/s, mẫu 1,0 chỉ cách 0,25 m/s.
    - `v_max_car_ms` 50 → 30, vì 765/767 bước ≤ 14,07 m/s và 2 bước là 84,44–84,46 m/s; 30 ≈ 2 lần tốc độ bước bình thường lớn nhất, vẫn bắt được cả nhảy ID giữa hai xe cách nhau 3 m (3 m / 0,1 s = 30 m/s) mà không tạo cờ giả.
    - `yaw_jump_deg` 120 → 90, vì khoảng trống phân bố là 0–180° nên 90 vẫn bắt được lật hướng không tròn 180°.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:
  - So độ lệch của xe đỗ và xe chạy trên **cùng một camera, cùng đoạn frame**.
  - Calibration (`SNS`): xe đỗ và xe chạy lệch như nhau, lệch bắt đầu từ một frame rồi giữ nguyên. Ví dụ seq01 cam03 từ frame 8: xe đỗ 18,9 px, xe chạy 21,7 px; seq05 cam01 từ frame 12: toàn bộ cuboid lệch ≈ 13 px (0,75°).
  - Đồng bộ (`SNS`/`PRC`): xe đỗ vẫn khớp, chỉ xe chạy lệch. Ví dụ seq03 cam05 frame 0–9: xe đỗ track 3 khớp (1,7 px), xe chạy track 8 (10,6 m/s) lệch 16,3 px, chênh chạy − đỗ 9,7 px; ước độ trễ khoảng 0,20 s. Vì số đo script và đánh giá trực quan trên CVAT trái chiều nên nhóm xếp camera này vào Hold.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/track_health_01..04.csv`: sinh bằng `python -m labkit --health sequence_0N` (41 track tổng cộng).
  - `ket-qua/thresholds.yaml`: ba ngưỡng đã đổi so với mẫu (`moving_speed_ms`, `yaw_jump_deg`, `v_max_car_ms`) cùng lý do từ phân bố; khóa tại tag `lock-d27`.
  - `ket-qua/flags_01..04.csv` và `ket-qua/flags_holdout.csv`: chạy `fusion_checks_l2.py` và điền `checked`/`correct` theo kết luận ghi trong `audit_log.csv`.
  - `ket-qua/audit_log.csv`: không có dòng nào cho sequence_02 (0 cờ, không tốn lượt); tổng nhóm dùng 14/30 lượt.
  - `ket-qua/check_report.md`: số liệu seq02 sạch (0,24°; 4,5 px; ≥ 336 điểm/box) dùng để kiểm xem ngưỡng có quá lỏng không.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là lệch đồng bộ thời gian giữa camera và LiDAR, không phải calibration. Xe đỗ đứng yên nên độ trễ Δt không làm đổi vị trí của nó, còn xe chạy đi thêm v·Δt trong khoảng trễ nên hình chiếu cuboid trượt khỏi thân xe. Nếu là calibration thì xe đỗ cũng phải lệch như xe chạy. Mã nguyên nhân: `SNS` (cảm biến) hoặc `PRC` (quy trình xử lý mốc thời gian). Ví dụ trong dữ liệu: seq03 cam05 frame 0–9, xe đỗ khớp, xe chạy lệch 16,3 px, chênh 9,7 px.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 là tập kiểm tra giữ lại. Nếu nhóm nhìn thấy kết quả trên 05 rồi mới chỉnh ngưỡng thì ngưỡng bị khớp theo dữ liệu đó và con số precision/recall không còn phản ánh bộ kiểm tra hoạt động thế nào trên dữ liệu mới. Tag `lock-d27` chốt đúng phiên bản `thresholds.yaml` lúc đó để coach chấm và đối chiếu.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân: (1) đổi ID giữa hai xe ở gần nhau (LBL), (2) một cuboid nhảy sang vị trí khác trong một frame do gán nhầm hoặc box ma (LBL hoặc MDL). Một lượt mở ảnh ở frame ngay sau bước nhảy, đủ cả hai vị trí: nếu hai track đổi chỗ cho nhau cùng lúc và giữ vị trí mới tới hết sequence thì là đổi ID; nếu chỉ một cuboid rời khỏi cụm điểm LiDAR còn track kia đứng yên thì là box nhảy. Trong dữ liệu của nhóm, seq03 track 4 và 6 (84 m/s, x 23,0 ↔ 31,5 m) là một lần đổi ID.
