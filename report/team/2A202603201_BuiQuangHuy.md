# Báo cáo cá nhân · Day 28

- MSSV: 2A202603201
- Họ và tên: Bùi Quang Huy
- Mã nhóm và vai trò: NHOM044 · P2 Trưởng phân loại

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| T1 | Cài môi trường, giải nén `student_pack/`, chạy `python check_setup.py` (“Sẵn sàng.”) | — |
| T4 | Phân loại episode #9–16 của mẫu `NHOM044` (4 `id`, 3 `size`, 1 `yaw`): 3 MDL, 3 SNS, 2 LBL; 8/8 `evidence` có số | `ket-qua/triage.json` |
| T4 | Phản biện chéo 5 episode #1–8 của Lê Ngọc Dũng | `ket-qua/triage.json` |
| T4 | Rà lại các episode `size` sau khi bảng chéo loại lỗi × nguyên nhân cho thấy 6/6 đều là MDL; kết quả 5 MDL, 1 LBL | `ket-qua/triage.json` |
| T5 | Kiểm `fixes.csv` cùng Trưởng đánh giá: 30/30 dòng hợp lệ theo thứ tự, ID mới sau tách track (30019, 30020) đúng, mỗi thao tác có căn cứ LiDAR | `ket-qua/fixes.csv` |
| T6 | Cung cấp phần phân bố nguyên nhân gốc của mẫu 40 (15 MDL, 10 LBL, 10 SNS, 5 PRC) cho báo cáo nhóm | `report/team/group_report.md` |

## Kiểm chứng và điều đã học

**Kết quả đã kiểm.** Kết quả chia ba phần:

- **Nhập bản hợp nhất.** Khi nhập `ket-qua/triage.json` vào `error_triage.html` với mã `NHOM044`, trang báo “Đã nhập 40 episode mới. Trùng khớp 0. Bỏ qua 0 dòng ngoài mẫu hoặc sai định dạng”. Dòng trạng thái hiện “Đã gán 40/40, có số trong bằng chứng 40/40”, phân bố LBL 10 · MDL 15 · SNS 10 · PRC 5.
- **Rà 6 episode `size`.**
  - Ở 5/6 episode, nhãn khớp đám mây điểm ở chính frame lỗi. Tỉ lệ chiều dài so với nhãn là v1 0,95–1,09×, v2 0,59–0,68×, nên giữ MDL.
  - Ở 1/6 episode, nhãn lớn hơn đám mây điểm 1,40–1,48× và v1 đoán trùng v2, nên đổi sang LBL.
- **Kiểm 2 episode `yaw`.** Ở cả hai, nhãn lệch 178–180° so với hướng chuyển động thật của xe, còn v1 và v2 đi đúng hướng. Như vậy nhãn bị lật 180° thật, giữ LBL.

**Cách kiểm.**

- **Bản hợp nhất.** Nhập tệp bằng nút “Nhập triage.json” ở thẻ 3 và đọc cảnh báo trùng. Đối chiếu dòng trạng thái với `ket-qua/sample40.json`, rồi xuất lại `triage.json` từ trang.
- **Episode `size`.** Với mỗi episode, làm ba phép so:
  - kích thước nhãn theo từng frame của cả track;
  - nhãn ở frame lỗi so với độ trải của điểm BEV trong hộp;
  - tỉ lệ chiều dài v1/nhãn và v2/nhãn ở từng frame.
- **Episode `yaw`.** So yaw nhãn với hướng di chuyển của track giữa hai frame liền kề, đã bù chuyển động xe thu.

**Điều đã học.** Không thể dùng riêng con số “nhảy kích thước nhãn” để chuyển mã sang LBL. Có 4/6 episode `size` có l×w nhãn nhảy hơn 3 m², nhưng chỉ 1 episode có nhãn sai ở frame lỗi. Ba episode còn lại nhảy ở frame xa xe (ít điểm) hoặc ở frame không phải frame lỗi, và v2 vẫn co chiều dài khoảng 0,6× ngay cả ở các frame nhãn ổn định. Nếu áp ngưỡng này thì 4 episode bị đổi sang LBL, tức lại gán hàng loạt theo một con số. Phép đo phân biệt được hai trường hợp là so nhãn với đám mây điểm, lấy v1 làm đối chứng, ngay ở frame lỗi. v1 và v2 dùng chung bộ nhãn: v1 khớp nhãn thì nhãn đáng tin; v1 sai giống v2 thì xét nhãn hoặc dữ liệu.

**Dùng công cụ AI.** Có dùng Claude để viết script so kích thước và hướng nhãn với đám mây điểm, v1 và v2. Script chạy trên máy nhóm; báo cáo chỉ ghi số tổng hợp. Cách kiểm lại: mở từng episode trong trình xem BEV của `error_triage.html`, kéo thanh frame trước và sau episode, đối chiếu hộp nhãn với điểm LiDAR và hướng dự đoán.
