# Báo cáo cá nhân · Day 28

- MSSV: 2A202603191
- Họ và tên: Nguyễn Bảo Khánh
- Mã nhóm và vai trò: NHOM044 · P5 Điều phối (trưởng nhóm)

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T1 | Điền mã nhóm `NHOM044`, MSSV, vai P1–P5, cách chia 40 episode (8 episode/người) và vòng phản biện chéo. Chạy `python check_setup.py` (“Sẵn sàng.”). Báo nhóm cách xử lý lỗi `UnicodeEncodeError` trên terminal Windows (`python -X utf8`) | `TEAM.md` |
| T4 | Chạy `python -m evalkit --sample NHOM044`: mẫu 40 trên 1009 episode của v2, IoU 0,3 | `ket-qua/sample40.json` |
| T4 | Phân loại episode #33–40 (7 `miss`, 1 `fp`): 3 MDL, 3 SNS, 2 PRC, 8/8 `evidence` có số. Phản biện 5 episode #25–32 của Nguyễn Xuân Anh | `ket-qua/triage.json` |
| T4 | Hợp nhất 5 phần `triage.json` của cả nhóm thành bản 40 mục theo thứ tự trong `sample40.json`. Kiểm không thiếu, không trùng, mã hợp lệ, 40/40 `evidence` có số | `ket-qua/triage.json` |
| T5 | Kiểm cấu trúc `fixes.csv` trước khi nộp (đúng tiêu đề mẫu, 30/30 thao tác, đủ cột), rồi tạo và push tag `fixes-d28` | tag `fixes-d28` (commit `20dc1b6`) |
| Cả buổi | Giữ mốc giờ, quản lý repo và tag, nhắc quy định dữ liệu. Báo nhóm rủi ro repo nộp đang là fork public trong khi hồ sơ có số liệu theo episode | `TEAM.md`, lịch sử commit |
| T6 | Đối chiếu danh sách tệp với `SUBMISSION.md`, tạo và push tag `nop-d28` | tag `nop-d28` |

## Kiểm chứng và điều đã học

**Kết quả đã kiểm.** Bản `triage.json` hợp nhất có đủ 40/40 episode của mẫu `NHOM044`, không trùng, không có episode ngoài mẫu, và 40/40 `evidence` có số.

**Cách kiểm.** Dùng script đối chiếu từng mã `ep` với `ket-qua/sample40.json`. Sau đó lập bảng chéo giữa loại lỗi (`miss`, `fp`, `id`, `cls`, `yaw`, `size`) và mã nguyên nhân. Bảng chéo cho thấy 6/6 episode `size` đều bị gán MDL. Đây là dấu hiệu gán hàng loạt theo loại lỗi, và RUBRIC trừ điểm trường hợp này. Nhóm rà lại từng episode theo một câu hỏi: kích thước hộp **nhãn** có ổn định giữa các frame không. Kết quả là 1 episode được đổi sang LBL, còn 5 episode giữ MDL. Phân bố cuối cùng là 15 MDL, 10 LBL, 10 SNS, 5 PRC.

**Điều đã học.** Đủ 40/40 mục và đủ số trong `evidence` chưa có nghĩa là phân loại tốt. Mỗi người chỉ thấy 8 episode của mình nên không nhận ra mẫu gán lặp lại. Mẫu này chỉ lộ ra khi xem gộp cả 40 episode theo loại lỗi. Vì vậy bước hợp nhất cần thêm một phép kiểm phân bố mã theo loại lỗi, chứ không chỉ kiểm định dạng.

**Dùng công cụ AI.** Có dùng Claude để viết script hợp nhất và kiểm `triage.json`, `fixes.csv`. Script chỉ đọc cấu trúc tệp và số đếm tổng hợp, không đưa nội dung `evidence` hay số liệu từng hộp ra ngoài. Cách kiểm lại: so số mục và thứ tự với `sample40.json`, và đếm lại phân bố mã sau khi nhóm rà các episode `size`.
