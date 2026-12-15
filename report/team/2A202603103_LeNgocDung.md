# Báo cáo cá nhân · Day 28

- MSSV: 2A202603103
- Họ và tên: Lê Ngọc Dũng
- Mã nhóm và vai trò: NHOM044 · P1 Trưởng đánh giá

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T2 | Tái lập v1 và v2 theo giao thức công bố (BEV IoU ≥ 0,3, tham lam, không xét class, gộp tử/mẫu số), theo sequence và gộp; thử `--consecutive-idsw` và 6 ngưỡng IoU 0,1–0,7 | `ket-qua/metrics_repro.md` |
| T3 | Cắt recall theo 9 nhóm lát (khoảng cách, class, số điểm LiDAR, vị trí trong sequence, khoảng đứt, tốc độ, độ dài track, đoạn mất cung LiDAR, sequence); phân rã TP mất v1 → v2; phép thử khoảng đứt; recall có trọng số chuyển cho P4 | `ket-qua/slices.md` |
| T4 | Phân loại episode #1–8 của mẫu NHOM044; phản biện #33–40 của Nguyễn Bảo Khánh | `ket-qua/triage.json` (qua Trưởng phân loại) |
| T5 | Kiểm `fixes.csv` cùng Trưởng phân loại: 30/30 dòng hợp lệ theo thứ tự, ID mới sau tách (30019, 30020) đúng, căn cứ LiDAR từng thao tác | `ket-qua/fixes.csv`, mục căn cứ trong `report/team/group_report.md` |

## Kiểm chứng và điều đã học

**Kết quả đã kiểm.** Số tái lập khớp 8/8 số công bố: recall v1 83,4% (5683/6816), v2 79,8% (5438/6816), IDSW 49 → 94, Frag 207 → 225. Cách kiểm: chạy lại `python -m evalkit --metrics all` có và không có `--v1` ở 6 ngưỡng IoU, rồi so dòng GỘP với bảng. Mức giảm recall giữ ở 3,5–4,2 điểm ở mọi ngưỡng.

**Điều đã học 1: một chỉ số gộp che mất lỗi.** Recall gộp chỉ giảm 3,6 điểm, nhưng class 5 (cỡ trung vị 0,8×0,8×1,7 m) giảm từ 84,5% xuống 44,3% (441 → 231/522), chiếm 210/245 TP mất. Bỏ class 5 thì v2 chỉ kém v1 0,6 điểm. v1 và v2 dùng chung một bộ nhãn, nên phần giảm này không thể do nhãn như đội mô hình kết luận.

**Điều đã học 2: kiểm cảm biến trước khi kết luận lỗi nhãn.** Lúc đầu tôi xếp các hộp nhãn 0 điểm là ứng viên xóa nhãn. Khi phản biện episode của Khánh, đếm ô góc rỗng trong `bev_points.json` cho thấy 4/5 sequence có một đoạn 13–15 frame mất cả một cung điểm, và 528/649 hộp 0 điểm nằm trong các đoạn đó. Đó là vật thật bị mất điểm (SNS), không được xóa. Tôi đã sửa `slices.md` và báo Trưởng sửa nhãn. Các thao tác xóa trong `fixes.csv` đều nằm ngoài các đoạn này (0/40 hộp).

**Dùng công cụ AI.** Có dùng Claude (được coach cho phép) để viết script gom bảng từ evalkit và soát `fixes.csv`, chỉ trên số tổng hợp. Cách kiểm lại: mọi số gộp được đối chiếu với output gốc của `python -m evalkit`; các nhận định theo lát được kiểm bằng phép cắt chéo (ví dụ bỏ class 5 rồi tính lại).
