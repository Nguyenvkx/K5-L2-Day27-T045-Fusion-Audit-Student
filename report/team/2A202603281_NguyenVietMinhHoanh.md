# Báo cáo cá nhân — Nguyễn Viết Minh Hoành — 2A202603281

## 1. Thông tin thành viên

- Họ tên: Nguyễn Viết Minh Hoành.
- MSSV: 2A202603281.
- Nhóm / lớp: T045 / L2.
- Bí danh: P3.
- Vai trò theo `TEAM.md`: Trưởng nhật ký, quản lý ngân sách mở ảnh; phụ trách máy CVAT của `sequence_03`.
- Email: mihhoang307@gmail.com

## 2. Phần việc phụ trách và đóng góp cụ thể

### 2.1. Phạm vi phụ trách

Phần việc của tôi là kiểm chứng các nghi vấn trên `sequence_03`, cung cấp kết quả cho người tổng hợp cờ và người phụ trách QC, đồng thời giữ nhật ký mở ảnh theo phân công P3. Tôi sử dụng bộ ngưỡng đã được nhóm thống nhất, không tự điều chỉnh ngưỡng theo kết quả của một sequence.

`track_health_03.csv` có 10 track, mỗi track xuất hiện trong 20 frame. Bộ kiểm tra xuất 4 cờ: một cờ `moving_only` trên `cam05`, một cờ `yaw_flip` ở track 2 và hai cờ `implied_speed` ở track 4 và track 6. Nhật ký hiện có 5 lượt mang bí danh P3, đều thuộc sequence 03.

### 2.2. Ngưỡng sử dụng và căn cứ đánh giá

Tôi đối chiếu các ngưỡng liên quan đến phần mình phụ trách với số liệu của nhóm. Việc chốt ngưỡng chung thuộc vai trò P1; tôi không nhận phần chốt ngưỡng là đóng góp riêng của mình.

| Ngưỡng đã thống nhất | Căn cứ trong hồ sơ | Ý nghĩa khi kiểm sequence 03 |
| --- | --- | --- |
| `moving_speed_ms: 3.0` | Trên 4 sequence thực hành, 25/41 track có tốc độ trung vị 0–0,75 m/s; 16/41 track đạt 6,77–13,36 m/s | Tách nhóm xe đỗ và xe chạy để so độ lệch hình chiếu |
| `moving_px: 6.0` | Theo phần lý do ngưỡng, chênh lệch nền ở 11/12 cặp sequence–camera tối đa 4,48 px; seq03/cam05 có 10 frame liên tục đạt 6,28–13,79 px | Chọn các đoạn có chênh lệch xe chạy so với xe đỗ đáng kiểm tra |
| `yaw_jump_deg: 90` | Track 2 của sequence 03 có bước nhảy yaw lớn nhất 180°, trong khi 40/41 track thực hành có giá trị 0° | Gắn cờ đoạn hướng cuboid thay đổi bất thường |
| `v_max_car_ms: 30` | Có 765/767 bước chuyển trên tập thực hành không vượt 14,07 m/s; hai bước còn lại khoảng 84,44–84,46 m/s | Phát hiện bước nhảy vị trí của track 4 và track 6 |

Tiêu chí calibration được giữ nguyên ở `calib_deg: 0.5`. Các giá trị trên là số đo hoặc giải thích trong hồ sơ số liệu, không phải số ước lượng trực tiếp bằng mắt trên ảnh.

### 2.3. Các lượt kiểm chứng trên sequence 03

Các quan sát dưới đây được tổng hợp từ những dòng `reviewer=P3` trong nhật ký hiện có.

| Frame / camera / track | Mục đích kiểm | Bằng chứng được ghi nhận | Trạng thái kết luận |
| --- | --- | --- | --- |
| Frame 3 / cam05 / track 3 | Dùng xe đỗ làm đối chứng cho cờ đồng bộ | Nhật ký ghi xe đỗ khớp ảnh; script đo 3,3 px tại frame 3, trung vị track này trong frame 0–9 là 1,7 px | Làm mốc so sánh với xe chạy |
| Frame 3 / cam05 / track 8 | Kiểm xe chạy trong đoạn `moving_only` | Xe chạy có tốc độ trung vị 10,6 m/s; script đo lệch 16,3 px tại frame 3. CSV ghi cờ sai nhưng nhật ký chưa có mô tả quan sát giải thích đánh giá này | Chưa thống nhất; cần bổ sung quan sát trước khi kết luận nguyên nhân |
| Frame 7 / cam01 / track 2 | Kiểm cờ `yaw_flip`, đoạn frame 6–9 | Nhật ký ghi yaw −180° ở frame 4–5 và 10–11, nhưng 0° ở frame 6–9; bảng sức khỏe ghi bước nhảy lớn nhất 180° | Nhật ký và báo cáo kiểm tra ghi cờ đúng; `flags_03.csv` lại ghi `correct=no`, cần đối chiếu lại |
| Frame 12 / cam01 / track 4 | Kiểm bước nhảy vị trí frame 11→12 | Nhật ký ghi track 4 chuyển từ x khoảng 23,0 m sang 31,5 m, tới vị trí của track 6 và giữ đến hết sequence | Cờ đúng theo cả CSV và nhật ký; dấu hiệu đổi ID |
| Frame 12 / cam01 / track 6 | Kiểm đối tượng còn lại của cặp nghi đổi ID | Nhật ký ghi track 6 chuyển từ x khoảng 31,5 m sang 23,1 m, tới vị trí trước đó của track 4 | Cờ đúng theo cả CSV và nhật ký; cùng một sự kiện đổi ID với track 4 |

Một cờ có bằng chứng nhất quán là `implied_speed` của track 4 tại bước chuyển frame 11→12. Giá trị khoảng 84 m/s vượt ngưỡng 30 m/s. Đối chiếu thêm track 6 cho thấy hai xe đỗ đổi vị trí gắn ID cho nhau, nên nguyên nhân phù hợp là nhầm ID, mã `LBL`. Hai dòng cờ tương ứng hai track nhưng mô tả cùng một sự kiện đổi ID.

Khoảng frame do luật báo là 11–12, nơi xuất hiện bước nhảy; khoảng cần sửa ID theo nhật ký và quyết định nhóm là frame 12–19. Tôi cần phân biệt thời điểm phát hiện với toàn bộ đoạn nhãn bị ảnh hưởng.

### 2.4. Đối chiếu kết luận và bài học khi số liệu chưa thống nhất

Tại thời điểm tổng hợp, cả 4 cờ trong `flags_03.csv` đều có `checked=yes`: hai cờ `implied_speed` được ghi đúng, còn `moving_only` và `yaw_flip` được ghi sai. Nếu chỉ tính theo CSV, precision của sequence 03 là **2/4**. Tuy nhiên, `check_report.md` và nhật ký ghi `yaw_flip` là đúng, tương ứng **3/4** nếu áp dụng kết luận đó.

Với `cam05`, đánh giá ban đầu được lưu là cờ sai, nhưng số liệu tổng hợp trong frame 0–9 cho thấy xe đỗ lệch trung vị 1,9 px và xe chạy lệch 12,5 px. Báo cáo kiểm tra còn ghi phép thử dịch thời gian +0,20 s làm độ lệch xe chạy giảm từ 12,5 px xuống 2,4 px. Đây là kết quả phân tích trong báo cáo nhóm, không phải phép đo riêng tôi nhận là mình đã thực hiện.

Điểm tôi điều chỉnh trong cách đánh giá là không xem nhãn “cờ sai” đã lưu là kết luận đủ chắc để Release camera. Khi số đo và đánh giá người xem trái chiều, tôi giữ trạng thái cần kiểm lại và cung cấp rõ cả hai phía bằng chứng. Hồ sơ chưa ghi đủ lý do quan sát ban đầu, nên tôi không bổ sung một diễn biến hay lý do chủ quan không có căn cứ.

### 2.5. Dấu hiệu phân biệt calibration và đồng bộ tôi tin nhất

Dấu hiệu có giá trị nhất là so sánh xe đỗ và xe chạy trên cùng camera, cùng đoạn frame. Calibration sai thường làm cả hai nhóm cùng lệch; đồng bộ sai thường khiến xe đỗ vẫn khớp trong khi xe chạy lệch, và độ lệch thay đổi theo chuyển động. Chỉ nhìn một xe đang chạy bị lệch chưa đủ phân biệt hai nguyên nhân.

Trường hợp sequence 03/cam05 có chữ ký số liệu nghiêng về đồng bộ, nhưng kết luận người xem chưa được giải thích đầy đủ. Vì vậy, tôi giữ nhận định là **nghi vấn đồng bộ cần xác minh**, không trình bày độ trễ khoảng 0,20 s như một lỗi đã được cá nhân xác nhận chắc chắn.

### 2.6. Ngân sách và thông tin bàn giao cho QC

Nhật ký ghi 5 lượt P3 trên sequence 03, tương ứng track 3, 8, 2, 4 và 6, mỗi track 1 lượt. Phần này nằm trong giới hạn 10 lượt/sequence và 3 lượt/track. Toàn bộ nhật ký hiện có 14/30 lượt; lượt của reviewer khác không được tính là đóng góp xem ảnh của tôi.

Thông tin bàn giao cho người phụ trách QC:

- **Track 4 và track 6:** Rework ID ở frame 12–19, mã `LBL`; kiểm lại tính liên tục của từng đối tượng và tốc độ sau sửa.
- **Track 2:** hồ sơ QC đang yêu cầu Rework yaw ở frame 6–9, nhưng phải thống nhất lại kết luận `correct` giữa CSV và nhật ký trước khi chốt báo cáo precision.
- **Cam05:** giữ Hold theo quyết định hiện có; cần kiểm thêm một xe chạy tại frame 15, ghi cụ thể quan sát và đối chiếu giả thuyết trễ thời gian. Cờ hiện chỉ bao phủ frame 0–9; chưa đủ căn cứ coi phần frame 10–19 là đã được xác nhận sạch.

## 3. Bằng chứng

| Tệp | Vị trí đối chiếu |
| --- | --- |
| [TEAM.md](../../TEAM.md) | Dòng thành viên P3 và phân máy CVAT cho sequence 03 |
| [track_health_03.csv](../../ket-qua/track_health_03.csv) | 10 track; track 2 có `max_yaw_jump_deg=180`; track 8 có `speed_ms=10.6` |
| [thresholds.yaml](../../ket-qua/thresholds.yaml) | Các ngưỡng phân nhóm chuyển động, chênh lệch px, bước nhảy yaw và tốc độ |
| [flags_03.csv](../../ket-qua/flags_03.csv) | Toàn bộ 4 cờ; trạng thái `checked`/`correct` đang lưu |
| [audit_log.csv](../../ket-qua/audit_log.csv) | 5 dòng mang bí danh P3; trên bản hiện tại là các dòng 6–10, tính cả dòng tiêu đề |
| [check_report.md](../../ket-qua/check_report.md) | Bảng precision, bảng xe đỗ/xe chạy, phần chưa thống nhất của seq03/cam05 |
| [qc6.csv](../../ket-qua/qc6.csv) | Ba dòng `sequence_03`, đặc biệt quyết định Hold của cam05 |
| [decision.md](../../ket-qua/decision.md) | Phạm vi Hold cam05 và Rework track 2, 4, 6 |

Báo cáo được hỗ trợ soạn thảo bằng AI từ mã và số liệu văn bản trong repo. Các con số được đối chiếu với CSV, file ngưỡng và nhật ký; không đưa ảnh camera vào công cụ. Những nội dung quan sát còn thiếu hoặc mâu thuẫn được ghi rõ để người thực hiện kiểm lại, không được tự tạo thêm.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**

   Nhiều khả năng là lệch đồng bộ thời gian giữa camera và LiDAR/nhãn, mã `SNS` hoặc `PRC`. Xe đỗ ít thay đổi vị trí nên vẫn khớp, còn xe chạy đã dịch chuyển trong khoảng trễ nên hình chiếu lệch khỏi thân xe. Cần đối chiếu nhiều track, frame và quan hệ giữa độ lệch với chuyển động để loại trừ lỗi nhãn hoặc ghép detection sai; chỉ riêng số 10 px chưa đủ kết luận chắc chắn.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**

   Sequence 05 là tập kiểm tra giữ lại, dùng đánh giá khả năng áp dụng bộ kiểm tra lên dữ liệu chưa dùng để chọn ngưỡng. Khóa bằng tag `lock-d27` trước khi chạy giúp tránh điều chỉnh theo kết quả kiểm tra và giữ bằng chứng về đúng bộ ngưỡng đã sử dụng. Nếu xem kết quả rồi sửa ngưỡng, đánh giá hold-out sẽ bị thiên lệch. Theo quy định lab, sequence 05 chỉ chạy một lần với ngưỡng đã khóa.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**

   Hai nguyên nhân có thể là **đổi ID giữa hai xe**, khiến cùng một track chuyển sang đối tượng khác, hoặc **gán sai vị trí cuboid ở một frame** trong khi đối tượng vẫn là xe cũ. Tôi chọn mở frame bắt đầu có bước nhảy trên camera nhìn rõ xe, đối chiếu LiDAR, ảnh và các track lân cận; dùng lại frame trước nếu đã mở, hoặc kết hợp tọa độ và ID từ số liệu frame trước. Hai track đổi chỗ cho nhau là bằng chứng nghiêng về đổi ID; một cuboid lệch khỏi chính xe đó mà không có track đối ứng nghiêng về sai vị trí nhãn. Nếu một lượt chưa đủ bằng chứng thì ghi chưa xác nhận và đề nghị kiểm thêm, thay vì đoán nguyên nhân.
