# Báo cáo cá nhân · Day 28

- MSSV: `2A202603101`
- Họ và tên: Nguyễn Xuân Anh
- Mã nhóm và vai trò: `NHOM044` · P4 · Trưởng báo cáo

## Việc đã thực hiện

- **T1 (0–10′):** Cài đặt môi trường, giải nén `student_pack/` và xác minh bằng `python check_setup.py` (“Sẵn sàng.”); mở `error_triage.html` với mã nhóm `NHOM044`.
- **T2–T3 (10–45′):** Chọn bộ trọng số dương theo class (VRU `class 4–5 = 2`, `class 1–3 = 1`) và tự chạy `evalkit` tính, đối chiếu độc lập **Recall có trọng số theo class** cùng IDSW báo riêng cho cả v1 và v2, cập nhật vào `report/team/group_report.md`.
- **T4 (45–90′):** Phân loại 8 episode (#25–#32 trong `ket-qua/sample40.json`), gửi thông tin các episode `LBL` có bằng chứng LiDAR sang P3, phản biện chéo 5 episode của P3 (#17–#24) và chuyển phần `triage.json` sang P2 hợp nhất đủ 40/40 (`ket-qua/triage.json`).
- **T6 (110–135′):** Tổng hợp và hoàn thiện báo cáo một trang `report/team/group_report.md`, bảng quyết định kèm điều kiện `ket-qua/decision.md` và bộ 5 slide trình bày `ket-qua/present.pdf` (chỉ dùng số liệu tổng hợp, không chèn ảnh BEV/bản đồ nhiệt).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm và cách kiểm:** Tự chạy script gọi `evalkit.load_seq`, `evalkit.match_all` (BEV IoU ≥ 0,3, tham lam, không xét class) và `evalkit.summarize` trên 5 sequence để kiểm chứng độc lập bảng recall theo class và recall có trọng số từ `ket-qua/slices.md`. Kết quả khớp hoàn toàn: Recall thường v1 = 83,4% (5683/6816) → v2 = 79,8% (5438/6816, −3,6 điểm), trong khi Recall có trọng số VRU giảm từ **83,5% (7231/8658)** xuống **78,1% (6762/8658, −5,4 điểm)**; IDSW báo riêng tăng gần gấp đôi (49 → 94 mặc định; 27 → 51 liền kề). Ngoài ra đối chiếu tổng hợp 30 thao tác trong `ket-qua/fixes.csv` xác nhận 40/40 hộp `delete_label` có 0 điểm LiDAR và 8/8 frame `set_yaw` bị lật 176,9°–179,9°.
- **Điều đã học:** Một chỉ số tổng hợp duy nhất như recall gộp (−3,6 điểm) dễ che giấu rủi ro an toàn nghiêm trọng khi đối tượng dễ tổn thương (`class 5`, chỉ chiếm 7,7% hộp nhãn) tụt 40,2 điểm và gánh tới 86% (210/245) số TP bị mất. Bên cạnh đó, cần phân biệt rõ phân bố nguyên nhân trong mẫu ưu tiên lỗi v2 (15 MDL, 10 LBL, 10 SNS, 5 PRC) với việc quy phần chênh lệch v1 → v2 để giữ lập luận trung thực và nêu đúng giới hạn suy luận.
