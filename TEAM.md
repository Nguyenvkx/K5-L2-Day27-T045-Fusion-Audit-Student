# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): T045
- Lớp / Level: L2
- Nhánh thực hiện: A (Cơ bản: chỉ chỉnh ngưỡng)
- Repo nhóm: `K5-L2-DAY27-T045-FusionAudit`

## Thành viên

Nhóm 5 người. Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Võ Khắc Xuân Nguyên    | 2A202603122  |    | P1      | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Nguyễn Xuân Khánh    | 2A202603075  |   | P2      | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp, điền `checked`/`correct` trong `flags_0N.csv`) |
|   3 | Nguyễn Viết Minh Hoành    | 2A202603281  |    | P3      | Trưởng nhật ký (người duy nhất ghi `audit_log.csv`, giữ quỹ 30 lượt) |
|   4 | Vũ Việt Anh    | 2A202603214  |    | P4      | Trưởng QC (`qc6.csv`, `decision.md`, kiểm mỗi nhận định có một con số) |
|   5 | Huỳnh Nhật Quang    | 2A202603113  |    | P5      | Điều phối (giữ giờ theo mốc, 5 slide `present.pdf`, `group_report.md`) |

## Phân máy CVAT

Một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký (P3) là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

| Sequence | Máy CVAT của | Quỹ lượt tối đa |
| --- | --- | ---: |
| sequence_01 | P1 | 10 lượt |
| sequence_02 | P2 | 10 lượt |
| sequence_03 | P3 | 10 lượt |
| sequence_04 | P4 | 10 lượt |
| sequence_05 (hold-out, sau `lock-d27`) | P5 | phần quỹ còn lại |

Tổng cả nhóm tối đa 30 lượt; tối đa 3 lượt mỗi track.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 1 (cách 9,9 m, bên phải; 371 điểm LiDAR; lệch 1,0 px cam01, 1,4 px cam05)
- Xe chạy track: 8 (10,7 m/s, cách 17,5 m; 376 điểm LiDAR; lệch 0,3 px cam01, 1,2 px cam03)
- Nhân chứng đang bất đồng (nếu có): không. Ở frame 0 cả ba đồng ý trên cam01/03/05 (trung vị ≤ 2,1 px, < 9 px ≈ 0,5°), xe chạy không lệch hơn xe đỗ.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
