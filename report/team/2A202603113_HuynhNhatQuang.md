# Báo cáo cá nhân — HuynhNhatQuang-2A202603113

## 1. Thông tin thành viên

- Họ tên: Huỳnh Nhật Quang
- MSSV: 2A202603113
- Email:
- Bí danh & vai trò trong nhóm: P5 — Điều phối: giữ giờ theo mốc, kiểm soát đầu ra từng chặng (duyệt cho qua mốc), máy CVAT cho `sequence_05`, tổng hợp `report/team/group_report.md` và 5 slide `ket-qua/present.pdf`.

## 2. Phần việc phụ trách và đóng góp cụ thể

### 2.1 Kiểm soát chặng: duyệt output trước khi cho qua mốc

Mỗi mốc mình soát hai lớp: (1) `python -m labkit --checkpoint <mốc>` cho tên tệp, cột CSV, ngân sách, rò dữ liệu; (2) đọc nội dung, kiểm mỗi kết luận có một con số và các tệp khớp nhau.

| Mốc | Output đã duyệt | Kết quả kiểm soát |
| --- | --- | --- |
| T1 · team (10:40) | `TEAM.md`: 5 thành viên, MSSV, phân máy CVAT seq01–04 cho P1–P4, seq05 cho P5; ghi nhận T1 | Qua `--checkpoint team`. T1 có số: xe đỗ track 1 lệch 1,0 px, xe chạy track 8 (10,7 m/s) lệch 0,3 px → ba nhân chứng đồng ý ở frame 0 |
| T2 · thresholds (11:03) | `track_health_01..04.csv` (41 track), `thresholds.yaml` | Qua `--checkpoint thresholds`. Đủ 6 ngưỡng, mỗi dòng có `# lý do:` kèm tử/mẫu số (40/41, 765/767…); `calib_deg: 0.5` giữ nguyên |
| T3 · flags (11:51) | `flags_01..04.csv`, `audit_log.csv`, `check_report.md` | Qua `--checkpoint flags`; mình commit `chotT2` (88f654f) và gắn tag `lock-d27` lên commit này trước khi xin `sequence_05` |
| T4 · holdout (12:12) | `flags_holdout.csv`: 3 cờ, 3/3 đúng | Xác nhận chạy đúng một lần với `thresholds.yaml` của tag `lock-d27` (không sửa ngưỡng sau tag) |
| T5 · submit | `qc6.csv` (15 dòng = 5 seq × 3 cam), `decision.md`, `group_report.md`, báo cáo cá nhân, `present.pdf` | Soát chéo các tệp, liệt kê lỗi cần sửa trước khi khóa bài (mục 2.3) |

### 2.2 Giữ quỹ và giữ giờ

- Quỹ mở ảnh: dùng **14/30 lượt** (seq01: 4, seq03: 5, seq04: 2, seq05: 3), không track nào quá 3 lượt, không sequence nào quá 10 lượt. Còn 16 lượt dự phòng cho điều kiện Hold của seq03 cam05.
- Mốc cứng phút 80: ngưỡng khóa tại tag `lock-d27` trước khi nhận `sequence_05`.

### 2.3 Lỗi phát hiện khi soát chéo trước khi khóa bài

1. `flags_03.csv`: dòng `yaw_flip` track 2 ghi `correct=no`, trong khi `audit_log.csv` kết luận "cờ đúng, LBL" và `check_report.md` tính 1/1 → precision tổng phải thống nhất 10/11. **Đã sửa** thành `correct=yes`.
2. `audit_log.csv` và `check_report.md` còn hai chỗ chưa điền: `track_id` của lượt seq05 cam01 frame 15 và lý do của P3 khi đánh giá cờ `moving_only` seq03 cam05 là sai. Đã báo P4 và P3 bổ sung.
3. `TEAM.md`: cột "Quỹ lượt tối đa" (giá trị `10`) nằm đúng vị trí cột MSSV nên `labkit --checkpoint submit` đọc nhầm `10` thành MSSV; **đã đổi** thành `10 lượt`.
4. `group_report.md`: còn chưa chọn nhánh và chưa điền số lượt đã dùng → **đã điền** nhánh A và 14/30.

### 2.4 Các mục theo mẫu

- Ngưỡng đã đề xuất và con số làm căn cứ: không phụ trách chốt ngưỡng (P1). Khi duyệt `thresholds.yaml` mình đối chiếu `moving_px: 6.0` với hai nhóm số liệu: nhiễu xe chạy − xe đỗ tối đa 4,48 px ở 11/12 cặp sequence–camera, lỗi seq03 cam05 từ 6,28 px. Ngưỡng 6.0 tách được hai nhóm nhưng chỉ cách nhóm lỗi 0,28 px; hệ quả thấy ở seq03 cam05 frame 10–19 (chênh 5,0 px) nằm dưới ngưỡng nên cờ chỉ phủ frame 0–9.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): không trực tiếp dùng lượt mở ảnh (audit_log không có dòng P5). Cờ mình duyệt kỹ nhất là `calib_step` seq01 cam03 frame 8–19: xe đỗ track 4 lệch 18,9 px, xe chạy track 7 (13,1 m/s) lệch 21,7 px, frame 7 còn 1,2 px → lệch như nhau, không theo tốc độ, bắt đầu đột ngột → **đúng**, calibration cam03 từ frame 8, `SNS`, quyết định Rework đúng đơn vị "cam03 frame 8–19".
- Một lần đổi ý khi thấy số liệu mới: seq03 cam05. Người xem đánh giá cờ `moving_only` sai, ban đầu mình định duyệt Release. Số liệu script cho thấy xe đỗ khớp 1,9 px, xe chạy lệch 12,5 px, bù Δt = +0,20 s thì xe chạy giảm còn 2,4 px, còn cam01/cam03 cùng thời điểm có Δt tốt nhất 0,00–0,02 s. Hai bằng chứng trái chiều nên mình duyệt **Hold** kèm điều kiện mở thêm 1 lượt ở frame 15 có xe chạy, không duyệt Release.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so độ lệch của xe đỗ và xe chạy trên cùng camera, cùng đoạn frame. Calibration: cả hai lệch như nhau (seq01 cam03: 18,7 px đỗ / 20,5 px chạy). Đồng bộ: xe đỗ khớp, xe chạy lệch và lệch giảm về nhiễu khi bù Δt theo vận tốc (seq03 cam05: 1,9 px đỗ / 12,5 px chạy).

## 3. Bằng chứng

- Commit `88f654f` "chotT2" (11:51) do mình đẩy: thêm `ket-qua/audit_log.csv` (12 dòng đầu) và `ket-qua/check_report.md`; tag `lock-d27` trỏ vào commit này.
- `report/team/group_report.md`: tổng hợp ngưỡng, quỹ 14/30, kết quả seq05, quyết định theo đơn vị nhỏ nhất.
- `ket-qua/present.pdf`: 5 slide (ngưỡng và lý do; một cờ đúng/một cờ sai kèm precision 10/11; calibration vs đồng bộ; kết quả seq05 3/3; quyết định và điều kiện).
- Kết quả các lần chạy `labkit --checkpoint` ở mốc team, thresholds, flags, holdout, submit.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa ảnh camera và LiDAR/nhãn. Calibration sai sẽ làm cả xe đỗ lẫn xe chạy lệch như nhau; ở đây xe đỗ khớp nên calibration ổn, chỉ vật đang chuyển động bị lệch theo hướng chạy. Mã `SNS` (chấp nhận `PRC`). Kiểm thêm: độ lệch phải tăng theo tốc độ và giảm khi bù Δt, như seq03 cam05 (12,5 px → 2,4 px khi bù 0,20 s).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Sequence 05 dùng để đo bộ kiểm tra trên dữ liệu chưa từng thấy. Nếu chỉnh ngưỡng sau khi xem kết quả seq05 thì ngưỡng đã "học" theo đáp án, precision đẹp nhưng không phản ánh lô dữ liệu sau. Tag `lock-d27` là bằng chứng ngưỡng có trước kết quả; nhóm khóa ở commit 88f654f và seq05 bắt 3/3 cờ đúng với chính ngưỡng đó.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (a) Đổi ID giữa hai xe (`LBL`): từ một frame, ID của xe này gắn sang xe kia nên vị trí "nhảy" vài mét trong 0,1 s; (b) nối track qua khoảng mất dữ liệu hoặc frame/timestamp bị lệch (`PRC`), hoặc box một frame vẽ sai chỗ (`LBL`). Một lượt mở ảnh: mở frame ngay sau bước nhảy trên camera thấy cả vùng. Nếu cuboid mang ID đó nằm trên một xe khác, còn xe cũ vẫn đứng chỗ cũ với ID khác, thì là đổi ID (như seq03 track 4/6 frame 12, seq05 track 3/8 frame 15). Nếu cuboid vẫn trên đúng xe và chỉ thời gian giữa hai frame bất thường, thì là lỗi quy trình.
