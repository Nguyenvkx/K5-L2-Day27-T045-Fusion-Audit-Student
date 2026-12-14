# Bảng đúng/sai của bộ kiểm tra · Day 27 · Nhóm T045

Ngưỡng: `ket-qua/thresholds.yaml` (khóa tại tag `lock-d27`). Cờ: `ket-qua/flags_01..05.csv` (tổng 11 cờ). Nhật ký mở ảnh: `ket-qua/audit_log.csv`.

Cột Đã xem / Đúng / Sai lấy từ kết luận của người xem trên CVAT (`checked`/`correct` trong `flags_0N.csv`, chi tiết ở `audit_log.csv`). Số px, mét và m/s là số đo của script, dùng để đối chiếu.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | cam03, frame 8–19, 1,10° (≈ 19 px); 3 lượt (frame 7 và 10) |
| calib_step | sequence_05 | 1 | 1 | 1 | 0 | 1/1 | cam01, frame 12–19, 0,75° (≈ 13 px); 1 lượt (frame 15) |
| calib_step | sequence_02–04 | 0 | – | – | – | – | không có cờ |
| moving_only | sequence_03 | 1 | 1 | 0 | 1 | 0/1 | cam05, frame 0–9, chạy − đỗ = 9,7 px; người xem đánh giá **sai**, số đo trái chiều (xem mục cuối) |
| moving_only | sequence_01, 02, 04, 05 | 0 | – | – | – | – | không có cờ |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 5 box dài 9,50 m, cụm điểm LiDAR chỉ dài 4,77 m → xe con, box vẽ quá dài |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | track 3, frame 10–19: box 5,44 m, cụm điểm LiDAR vẫn 4,35 m (+25%) |
| size_drift (yaw_flip) | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | track 2, yaw −180° ở frame 4–5 và 10–11, 0° ở frame 6–9 → lật đúng 4 frame |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | track 4 và 6 (hai xe đỗ, x 23,1 m và 31,5 m) đổi vị trí ở frame 12 và giữ tới frame 19 → một lần đổi ID |
| implied_speed | sequence_05 | 2 | 2 | 2 | 0 | 2/2 | track 3 (95 m/s) và track 8 (91 m/s) đổi vị trí ở frame 14→15 và giữ tới frame 19 → một lần đổi ID |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 90 ở y = −9,0 m, ngoài hàng xe đỗ (−5,4 đến −6,6 m), 0 điểm LiDAR trong 8 frame → box ma |
| **Tổng** | | **11** | **11** | **10** | **1** | **10/11** | |

Mỗi luật có ít hơn 3 cờ trên từng sequence nên nhóm xem **tất cả 11 cờ**, dùng **14/30 lượt** (seq01: 4, seq03: 5, seq04: 2, seq05: 3; không track nào quá 3 lượt). Precision 10/11 chỉ đo trên mẫu nhỏ, không nói gì về lỗi bộ kiểm tra có thể bỏ sót.

**Khoảng frame cờ báo khác khoảng lỗi:**
- `implied_speed` chỉ đánh dấu bước nhảy frame 11→12 (seq03) và frame 14→15 (seq05), nhưng hai ID bị đổi giữ nguyên từ thời điểm nhảy tới hết sequence (frame 12–19 và 15–19).
- `size_plausible` đánh dấu cả frame 0–19, và box track 5 dài 9,50 m suốt 20 frame. Khớp với cờ.

## Kết quả trên hold-out (`sequence_05`)

Giữ nguyên `ket-qua/thresholds.yaml` đã khóa tại `lock-d27`, chạy `fusion_checks_l2.py` một lần trên `sequence_05` phát hiện **3 cờ** (dùng **3 lượt** mở ảnh trên CVAT, đều xác nhận đúng):
- **`calib_step` (`cam01`, frame 12–19, 0,75°):** Độ lệch góc vượt ngưỡng `0,5°`, toàn bộ hình chiếu cuboid trên `cam01` lệch đồng loạt khỏi thân xe so với point cloud LiDAR (`SNS`/`CAL`).
- **`implied_speed` (`track 3`: 95 m/s và `track 8`: 91 m/s, frame 14→15):** Hai đối tượng tráo đổi ID cho nhau tại bước chuyển frame 14→15 (~9,1–9,5 m trong 0,1 s, vượt ngưỡng `v_max_car_ms = 30 m/s`) và giữ ID bị tráo đến hết frame 19 (`LBL`).

## Sequence sạch và ngưỡng

`sequence_02` không có cờ nào. Nhóm kiểm lại từng số đo của seq02 so với ngưỡng để xem ngưỡng có quá lỏng không:

| Số đo trên seq02 | Lớn nhất trên seq02 | Ngưỡng | Kết luận |
| --- | --- | --- | --- |
| Độ lệch trung vị theo camera × frame | 0,24° | 0,5° | còn xa ngưỡng |
| Chênh xe chạy − xe đỗ | 4,5 px (cam03 frame 1, chỉ 1 frame) | 6,0 px trong ≥ 3 frame | nằm trong nhiễu của cả 4 sequence (≤ 4,48 px) |
| Đổi kích thước so với 3 frame đầu | 0% | 10% | không có trôi |
| Tốc độ từng bước | 13,6 m/s | 30 m/s | xe thật |
| Điểm LiDAR ít nhất trong box | 336 | < 10 trong ≥ 3 frame | mọi box có điểm |
| Chiều dài box | 4,21–4,63 m | 3,0–6,0 m | hợp lý |

Ngưỡng không quá lỏng: mọi số đo của seq02 nằm ở mức nhiễu chung của cả 4 sequence, và ngưỡng đặt ngay trên mức nhiễu đó (ví dụ chênh xe chạy − xe đỗ nhiễu ≤ 4,5 px, ngưỡng 6,0 px). Nhóm đã **siết ba ngưỡng so với mẫu** để không bỏ sót lỗi nhỏ ở hold-out: `moving_speed_ms` 1,0 → 3,0, `yaw_jump_deg` 120 → 90, `v_max_car_ms` 50 → 30. Trên seq01–04, ba thay đổi này không thêm cờ nào (vẫn 8 cờ), và khi chạy hold-out `sequence_05` đã bắt chính xác toàn bộ 3 cờ lỗi.

## Phân biệt đồng bộ và calibration

Độ lệch trung vị (px) giữa tâm cuboid chiếu lên ảnh và detection 2D, xe đỗ (< 3 m/s) so với xe chạy:

| Camera | Đoạn | Xe đỗ | Xe chạy | Ngoài đoạn (đỗ / chạy) | Kết luận |
| --- | --- | ---: | ---: | --- | --- |
| seq01 cam03 | frame 8–19 | 18,7 px (n = 48) | 20,5 px (n = 37) | frame 0–7: 1,4 / 2,9 px | **Calibration**, người xem xác nhận |
| seq05 cam01 | frame 12–19 | lệch đồng loạt (~13 px) | lệch đồng loạt (~13 px) | frame 0–11: khớp | **Calibration**, người xem xác nhận |
| seq03 cam05 | frame 0–9 | 1,9 px (n = 50) | 12,5 px (n = 35) | frame 10–19: 2,1 / 5,0 px | Người xem đánh giá cờ **sai**; số đo trái chiều, chưa thống nhất |

**seq01 cam03 · calibration (`SNS`).** Xe đỗ track 4 lệch 18,9 px, xe chạy track 7 lệch 21,7 px: hai nhóm lệch như nhau, không phụ thuộc tốc độ. Lệch bắt đầu đột ngột từ frame 8 (frame 7 còn 1,2 px) rồi giữ. 18,7 px ≈ 1,07° với fx = 1000 px, vượt tiêu chí 0,5°. Người xem xác nhận ở frame 7 và 10.

**seq03 cam05 · chưa thống nhất.**
- **Người xem (P3, frame 3):** đánh giá cờ sai. Lý do: `<P3 ghi điều đã thấy trên CVAT>`.
- **Số đo script, trái chiều:**
  - Xe đỗ khớp (1,9 px), xe chạy lệch (12,5 px), cam01 và cam03 cùng thời điểm không có chênh.
  - Dịch mỗi xe chạy theo vận tốc của chính nó thêm Δt rồi chiếu lại: độ lệch xe chạy nhỏ nhất ở Δt = +0,20 s (12,5 → 2,4 px ở frame 0–9) và +0,18 s ở frame 10–19 (5,0 → 1,8 px). Với cam01 và cam03, Δt tốt nhất là 0,00–0,02 s.
  - Chữ ký này khớp với ảnh cam05 lệch thời gian khoảng 0,2 s trên cả 20 frame. Cờ chỉ bắt được frame 0–9 vì ở frame 10–19 độ chênh (5,0 px) dưới ngưỡng 6,0 px.
- **Xử lý:** nhóm giữ kết luận của người xem trong bảng precision và ghi rõ chỗ trái chiều. Cần một lượt xem lại trên seq03 cam05, ví dụ frame 15 với một xe chạy, trước khi đưa camera này vào quyết định ở `qc6.csv`.