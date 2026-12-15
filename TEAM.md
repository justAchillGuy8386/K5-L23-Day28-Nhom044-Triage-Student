# Thành viên và phân công · Day 28

- Tên nhóm: Nhom044
- Mã nhóm dùng cho evalkit và giao diện: `NHOM044`

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
| Nguyễn Bảo Khánh | 2A202603191 | P5 · Điều phối (trưởng nhóm) | Giữ giờ, `check_setup.py`, quản lý repo, commit + tag `fixes-d28` / `nop-d28`, giữ quy tắc bảo mật; T3 làm 2 lát thời gian (khoảng đứt dữ liệu, vị trí trong sequence); T4 phân loại episode 33–40; phần nâng cao A (`cvat_features.md`) |
| Lê Ngọc Dũng | 2A202603103 | P1 · Trưởng đánh giá | T2 `metrics_repro.md` (v1, v2, gộp + theo sequence, tử/mẫu số, giải thích chênh lệch bằng `--iou`, `--consecutive-idsw`); T3 `slices.md` (lát khoảng cách, class, ít điểm LiDAR, tổng hợp); T4 phân loại episode 1–8 |
| Bùi Quang Huy | 2A202603201 | P2 · Trưởng phân loại | T4 giữ `triage.json`, `sample40.json`; phân loại episode 9–16; nhập bản của cả nhóm, xử lý cảnh báo trùng, kiểm “Đã gán 40/40”, “có số 40/40”; gửi lúc phút 90 |
| Nguyễn Sỹ Kiên | 2A202603245 | P3 · Trưởng sửa nhãn | T4 phân loại episode 17–24 và gom danh sách track LBL; T5 giữ `fixes.csv` (≤ 30 thao tác, mỗi thao tác có số điểm LiDAR làm căn cứ) |
| Nguyễn Xuân Anh | 2A202603101 | P4 · Trưởng báo cáo | T2–T3 tính recall có trọng số theo class (v1 và v2, cùng bộ trọng số); T4 phân loại episode 25–32; T6 giữ `group_report.md`, `decision.md`, `present.pdf` (5 slide) |

| Mã | Vai trò | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2–T3 (10–45′) | Chạy `evalkit`, giữ `metrics_repro.md` và `slices.md`; mọi số đều có tử số và mẫu số |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`, `present.pdf` |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag, giữ quy tắc bảo mật dữ liệu |

Trưởng đánh giá dẫn cả T2 và T3. Nhóm 5 người có Điều phối riêng. Nhóm 4 người giao Trưởng sửa nhãn kiêm Điều phối. Ở T4, chia 40 episode cho cả nhóm và phản biện chéo ít nhất 5 episode của người khác mỗi người.

## Chia 40 episode ở T4 và phản biện chéo

Số thứ tự theo `ket-qua/sample40.json` (mẫu của mã `NHOM044`). Mỗi người phản biện 5 episode của người kế tiếp.

| Người phân loại | Episode | Người phản biện (5 episode) |
| --- | --- | --- |
| Lê Ngọc Dũng | 1–8 | Bùi Quang Huy |
| Bùi Quang Huy | 9–16 | Nguyễn Sỹ Kiên |
| Nguyễn Sỹ Kiên | 17–24 | Nguyễn Xuân Anh |
| Nguyễn Xuân Anh | 25–32 | Nguyễn Bảo Khánh |
| Nguyễn Bảo Khánh | 33–40 | Lê Ngọc Dũng |

Điền tệp này trước phút 10. Dùng mã nhóm 2–24 ký tự gồm chữ in hoa không dấu, số, dấu - hoặc _. Giữ nguyên mã đến lúc nộp. Từng thành viên ghi phần đóng góp và điều đã học vào [mẫu báo cáo cá nhân](templates/individual_report.md).
