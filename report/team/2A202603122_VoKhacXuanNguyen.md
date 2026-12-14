# Báo cáo cá nhân — Võ Khắc Xuân Nguyên - 2A202603122

## 1. Thông tin thành viên

- Họ tên: Võ Khắc Xuân Nguyên
- MSSV: 2A202603122
- Email: 
- Bí danh & vai trò trong nhóm: P1 · Trưởng guideline (chốt ngưỡng `ket-qua/thresholds.yaml`, ghi lý do từ phân bố); giữ máy CVAT của `sequence_01`

## 2. Phần việc phụ trách và đóng góp cụ thể

- **T1 · Ba nhân chứng (seq01, frame 0):** tạo task CVAT `D27-T045-seq01` từ `labels.json`, đối chiếu điểm LiDAR, ảnh 3 camera và cuboid. Cả ba đồng ý: mỗi box có 364–383 điểm LiDAR, hình chiếu lệch 0,3–3,4 px (< 9 px ≈ 0,5°), xe chạy không lệch hơn xe đỗ (cam05: đỗ 2,1 px, chạy 1,2 px). Ghi trong mục T1 của `TEAM.md`.
- **Ngưỡng đã đề xuất và con số làm căn cứ:** sinh `track_health_01..04.csv` (41 track), so 3 bản ngưỡng của các thành viên bằng cách chạy cả 3 bản trên seq01–04 (cả ba ra cùng 8 cờ), rồi chọn bản có lý do dùng đúng chỉ số mà luật thực sự kiểm. Ví dụ `moving_px: 6.0`: 11/12 cặp sequence-camera có chênh xe chạy − xe đỗ tối đa 4,48 px, còn đoạn lỗi seq03/cam05 nằm ở 6,28–13,79 px; 6,0 nằm trong khe giữa hai nhóm. Một bản khác đặt 5,5 với lý do lấy độ lệch trung vị theo track. Đó là chỉ số khác, nên nhóm không dùng.
- **Một cờ đã xem trên CVAT:** `sequence_01`, frame 10, cam03, cờ `calib_step` (1,10°). Xe đỗ track 4 lệch 18,9 px, xe chạy track 7 (13,1 m/s) lệch 21,7 px, tức lệch như nhau. Frame 7 còn khớp (1,2 px). → **cờ đúng**, lỗi calibration cam03 từ frame 8 (`SNS`). Cũng xem `size_drift` track 3 (frame 12): box dài 5,44 m trong khi cụm điểm LiDAR chỉ 4,35 m → cờ đúng (`LBL`).
- **Một lần đổi ý khi thấy số liệu mới:** lúc đầu tôi giữ `v_max_car_ms: 50` và `moving_speed_ms: 1.0` như mẫu. Khi đo tốc độ theo từng bước frame (không phải tốc độ trung vị của track), 765/767 bước ≤ 14,07 m/s và chỉ 2 bước ở 84,4 m/s. Ngưỡng 50 bỏ trống quá rộng: nhảy ID giữa hai xe cách nhau 3–4 m (30–40 m/s) sẽ lọt. Tôi hạ xuống 30 (≈ 2 lần tốc độ bước bình thường lớn nhất). Tương tự, tôi nâng `moving_speed_ms` lên 3,0 vì xe đỗ có tốc độ nhiễu tới 0,75 m/s, ngưỡng 1,0 quá sát. Trên seq01–04 hai thay đổi này không thêm cờ nào (vẫn 8 cờ).
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** so độ lệch trung vị của **xe đỗ** với **xe chạy** trên cùng camera, cùng đoạn frame. Ở seq01/cam03 frame 8–19: đỗ 18,7 px, chạy 20,5 px → lệch như nhau, không phụ thuộc tốc độ → calibration. Ở seq03/cam05 frame 0–9: đỗ 1,9 px, chạy 12,5 px → chỉ xe chạy lệch → chữ ký đồng bộ.

## 3. Bằng chứng

- `ket-qua/thresholds.yaml`: cả 8 dòng ngưỡng và `# lý do:` (chốt trước tag `lock-d27`).
- `ket-qua/track_health_01..04.csv`: bảng sức khỏe track dùng làm căn cứ ngưỡng.
- `ket-qua/audit_log.csv`: 4 dòng `reviewer = P1` (seq01: frame 7 và 10 cam03 track 4, frame 10 cam03 track 7, frame 12 cam01 track 3).
- `ket-qua/flags_01.csv`: 2 cờ seq01 (`calib_step` cam03, `size_drift` track 3), cả hai `checked=yes`, `correct=yes`.
- `ket-qua/check_report.md`: bảng seq02 sạch so với từng ngưỡng; bảng xe đỗ / xe chạy phân biệt calibration và đồng bộ.
- `TEAM.md`: mục T1 · Ba nhân chứng.
- Trên hold-out `sequence_05`, ngưỡng đã khóa bắt được 3 cờ (`calib_step` cam01 frame 12–19, 0,75°; `implied_speed` track 3 và 8, 95 và 91 m/s), không phải chỉnh ngưỡng.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi đồng bộ thời gian giữa camera và LiDAR/nhãn, không phải calibration. Nếu calibration sai thì xe đỗ cũng phải lệch cùng mức. Xe đỗ khớp chứng tỏ extrinsic đúng, còn độ lệch chỉ xuất hiện khi vật di chuyển, và tăng theo tốc độ (lệch ≈ vận tốc × độ trễ). Mã nguyên nhân `SNS` (cảm biến/timestamp) hoặc `PRC` (khâu ghép dữ liệu theo thời gian). Muốn chắc hơn thì đo thêm ở xe chạy nhanh hơn: độ lệch phải lớn hơn.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để sequence 05 là phép thử độc lập. Nếu chỉnh ngưỡng sau khi thấy cờ của seq05, ngưỡng sẽ được may theo đúng lỗi của seq05 (overfit), và kết quả hold-out không còn đo được bộ kiểm tra có tổng quát hóa sang lô mới hay không. Tag `lock-d27` ghi lại đúng commit chứa ngưỡng, nên coach chấm hold-out tại commit đó.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (a) **Đổi ID**: hai track hoán đổi vị trí với nhau. (b) **Box đặt sai vị trí** ở một frame: người gán nhãn kéo nhầm box hoặc nội suy hỏng, rồi box quay lại chỗ cũ. Một lượt mở ảnh: mở frame ngay sau bước nhảy, chọn đúng `track_id` đó và xem box nằm trên chiếc xe nào. Nếu box nằm trên một chiếc xe khác, đồng thời track của chiếc xe đó nhảy ngược lại cùng lúc và giữ nguyên các frame sau, thì đó là đổi ID. Ví dụ seq03: track 4 và 6, hai xe đỗ, đổi chỗ ở frame 12 và giữ tới frame 19. Nếu box nằm lơ lửng ở chỗ không có xe hoặc không có điểm LiDAR, rồi frame sau trở lại đúng xe, thì đó là box đặt sai một frame (`LBL`).
