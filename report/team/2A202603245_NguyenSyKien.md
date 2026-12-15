# Báo cáo cá nhân · Day 28

- MSSV: `2A202603245`
- Họ và tên: Nguyễn Sỹ Kiên
- Mã nhóm và vai trò: `NHOM044` · P3 · Trưởng sửa nhãn

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T1 | Cài đặt môi trường, giải nén `student_pack/` và xác minh bằng `python check_setup.py` (“Sẵn sàng.”); khởi chạy `error_triage.html` với mã nhóm `NHOM044` | `TEAM.md` |
| T4 | Phân loại 8 episode (#17–#24 trong `ket-qua/sample40.json`: 6 `MDL`, 2 `LBL`), mỗi bằng chứng có số liệu đo và đối chiếu v1/v2; phản biện chéo 5 episode của P2 (#9–#16); gom danh sách các track `LBL` cho chặng T5 | `ket-qua/triage.json` (qua Trưởng phân loại) |
| T5 | Dẫn chặng sửa nhãn: tổng hợp lỗi nhãn có bằng chứng LiDAR, lập và kiểm định đủ 30/30 thao tác hợp lệ (`8 delete_label`, `6 set_size`, `3 set_class`, `3 merge`, `2 split`, `8 set_yaw`), phối hợp P1 và P2 soát thứ tự áp dụng và ID mới sau tách (`30019`, `30020`), xuất bàn giao cho P5 gắn tag `fixes-d28` | `ket-qua/fixes.csv` (tag `fixes-d28`) |
| T6 | Rà soát bằng chứng LiDAR cho 30 thao tác sửa nhãn và khuyến nghị hậu kiểm (thiếu nhãn mới `fp` không thuộc 6 lệnh hỗ trợ, cụm hộp trùng cần đối chiếu ảnh) để đưa vào báo cáo nhóm; hoàn thiện báo cáo cá nhân | `report/team/group_report.md`, `report/team/2A202603245_NguyenSyKien.md` |

## Kiểm chứng và điều đã học

**Kết quả đã kiểm và cách kiểm.** Tự kiểm định tuần tự toàn bộ 30 thao tác trong `ket-qua/fixes.csv` theo đúng quy tắc kiểm của `error_triage.html` (xác nhận 30/30 dòng hợp lệ, 0 lỗi, ID mới sau `split` ở dòng 19–20 khớp `30019`/`30020` cho dòng `merge` 21–22), đồng thời kiểm chứng độc lập bằng chứng LiDAR/BEV và động học bù ego mà không căn theo dự đoán v2:
- **8 thao tác `delete_label` (40 hộp nhãn 0 điểm 3D):** kiểm mật độ điểm BEV trong cung `±5°` và số track 0-điểm khác trong `±15°` ở từng frame cho thấy cả 40/40 hộp nằm ngoài vùng mất cung cảm biến (`1–175` điểm BEV trong cung `±5°`, `0` track 0-điểm khác lân cận; `5/8` track có `1–27` điểm LiDAR xuyên thẳng ra phía sau hộp ở `r > d + 3 m`; cả 8 track có dịch chuyển bù ego `0,00 m` và kích thước cố định suốt 5 frame). Ngược lại, một track 0 điểm trong mẫu `LBL` nằm trọn trong cung mù LiDAR (`0` điểm trong cả cung `±5°`) đã được giữ lại, không xóa.
- **6 `set_size`, 3 `set_class`, 5 `split`/`merge` và 8 `set_yaw`:** kích thước và class được chuẩn hóa theo độ trải cụm điểm BEV và frame ổn định nội tại của track; 8 frame `set_yaw` hiệu chỉnh góc lật `176,9°–179,9°` ngược hướng vận tốc đã bù ego; cụm `split`/`merge` gỡ cặp tráo ID giúp loại bước nhảy `7,57 m` và bước giật lùi `+0,84 m` thành quỹ đạo mượt (`3,97` và `3,08 m/frame`).

**Điều đã học 1: Phân biệt hộp nhãn ma (`LBL`) với mất cung cảm biến (`SNS`) trước khi xóa nhãn.** Toàn bộ 5 sequence có 649/6816 hộp nhãn 0 điểm, nhưng phần lớn (528/649 hộp) nằm trong các đoạn mất cung LiDAR nên là vật thật bị mất tín hiệu. Nếu chỉ dựa vào điều kiện “0 điểm trong hộp” sẽ xóa nhầm rất nhiều nhãn đúng; cần kiểm thêm điểm trong cả cung `±5°` và điểm xuyên phía sau hộp.

**Điều đã học 2: Căn cứ LiDAR giúp tránh thiên lệch “sửa nhãn cho khớp mô hình”.** Ở mẫu đánh giá v2, cả 30/30 episode `size` của `class 3` đều do v2 co chiều dài còn `~0,61×` (v1: 0/30), trong khi đám mây điểm BEV khớp nhãn gốc. Kiểm trực tiếp độ trải điểm BEV, hướng vận tốc bù ego và đối chiếu song song v1 giúp tách rõ lỗi nhãn thật sự khỏi hồi quy của mô hình v2.

