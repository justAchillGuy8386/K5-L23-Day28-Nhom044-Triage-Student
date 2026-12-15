# Báo cáo gửi đội mô hình — Nhóm Nhom044

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Tái lập khớp 100% số công bố cho thấy mức giảm recall v1 → v2 (−3,6 điểm; có trọng số −5,4 điểm) và IDSW tăng gần gấp đôi (49 → 94) **chủ yếu do lỗi mô hình (MDL)**, đặc biệt v2 tụt 40,2 điểm ở class 5 trên cùng bộ nhãn, bác bỏ kết luận “nguyên nhân là nhãn”. Nhóm kiến nghị **Rework** mô hình v2 trước khi phát hành, đồng thời **Rework cục bộ** lỗi nhãn (`sequence_01, 04, 05`) và sửa lệch đồng bộ quy trình sau khoảng đứt tại `sequence_03`.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683/6816), v2 = 79,8% (5438/6816). Chênh lệch = −3,6 điểm phần trăm (mất ròng 245 TP; 0 hộp v2 khớp mà v1 bỏ sót).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số | Ghi chú phân bố mẫu 40 (`NHOM044`) |
| --- | ---: | ---: | --- |
| MDL | 15 (37,5%) | 40 | Cả 5 sequence (`6 id`, `5 size`, `2 miss`, `1 cls`, `1 fp`) |
| LBL | 10 (25,0%) | 40 | Dồn ở `seq_01` (6), `seq_05` (3), `seq_04` (1) (`4 cls`, `2 yaw`, `1 size`, `1 id`, `1 fp`, `1 miss`) |
| SNS | 10 (25,0%) | 40 | Cả 5 sequence (`7 miss`, `3 id`; chủ yếu xa ≥ 50 m / < 8 điểm) |
| PRC | 5 (12,5%) | 40 | 100% ở `seq_03` quanh khoảng đứt frame 21 (`2 miss`, `2 fp`, `1 id`) |

**Giới hạn quy phần suy giảm recall:** **Chưa đủ chứng cứ để quy trực tiếp tỷ lệ % suy giảm recall v1 → v2 từ tỉ trọng 15/10/10/5 của mẫu**, vì mẫu 40 ưu tiên tối đa 24 episode lỗi cấu trúc (`id, cls, yaw, size`) rồi mới lấy `miss/fp` ≥ 3 frame từ 1009 episode của riêng v2. Tuy nhiên, so cùng hộp và frame trên toàn bộ 6816 hộp nhãn (`slices.md`) cho thấy 210/245 TP mất (86%) nằm ở class 5 dù v1 và v2 dùng chung bộ nhãn, xác nhận phần suy giảm recall v1 → v2 chủ yếu thuộc `MDL` (kèm giả định bộ nhãn không đổi giữa hai lần chấm).

## Căn cứ sửa nhãn

Đã nộp 30/30 thao tác trong `ket-qua/fixes.csv` (tag `fixes-d28`, trên `seq_01`: 16, `seq_05`: 9, `seq_04`: 5), hoàn toàn dựa trên bằng chứng LiDAR, không sửa theo dự đoán v2:
- **#1–#8 (`delete_label`, 8 thao tác):** xóa 40/40 hộp nhãn có **0 điểm LiDAR** (không có cụm điểm vật thể trên BEV).
- **#9–#14 (`set_size`, 6 thao tác):** chuẩn hóa `l, w, h` theo cụm điểm LiDAR ổn định cho các track nhảy diện tích `l×w` lớn **3,96–7,53 m²** giữa 2 frame liền kề.
- **#15–#17 (`set_class`, 3 thao tác):** chỉnh về `class 1` khi kích thước cụm điểm LiDAR khớp xe con (~4,2–4,5 × 1,8 m) nhưng gán nhầm class suốt track.
- **#18–#22 (`merge` 3, `split` 2 trên `seq_01`):** nối track đứt ID (`#18`) và tách–ghép lại 2 track bị tráo ID tại frame 38 (`#19–#22`) theo quỹ đạo và hình dạng LiDAR liên tục.
- **#23–#30 (`set_yaw`, 8 thao tác):** xoay lại 8 frame bị lật hướng **176,9°–179,9°** ngược chiều di chuyển thực tế và các frame liền kề (`seq_05` frame 32–34; `seq_01` frame 23–27).
- **Chất lượng nhãn khôi phục:** chờ điểm tổng hợp từ coach sau khi chấm tag `fixes-d28`. Lỗi thiếu nhãn mới (`fp` không có track nhãn) không thuộc 6 lệnh hỗ trợ nên chuyển sang khuyến nghị hậu kiểm.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | **MDL** (bỏ sót class 5, tăng IDSW, sai kích thước class 3) | Class 5 tụt 84,5% → 44,3% (−40,2 điểm, 210/245 TP mất) kể cả khi 30–99 điểm (95,6% → 22,5%) và ≥ 100 điểm (96,8% → 33,9%); IDSW 49 → 94; class 3 sinh 30 episode `size` mới (v1: 0); 15/40 mẫu là `MDL`. | Đội mô hình kiểm tra lại detector class 5, bộ hồi quy kích thước class 3 và cơ chế liên kết tracker v2; chưa phát hành. | **P0 (Cao nhất)** |
| 2 | **PRC** (lệch đồng bộ sau khoảng đứt `seq_03`) | 5/5 episode `PRC` dồn tại `seq_03`; ngay sau khoảng đứt frame 21 có 33/35 (f22) và 23/24 (f23) track bỏ sót ở cả v1 lẫn v2, trung vị 0 điểm trong hộp nhãn, 34/36 dự đoán v2 là `fp`. | Đội dữ liệu/quy trình kiểm tra timestamp đồng bộ nhãn–LiDAR quanh khoảng đứt `seq_03` f21 và hiệu chỉnh lại trước khi chấm chuẩn. | **P1 (Cao)** |
| 3 | **LBL** (nhãn rỗng, nhảy size/yaw, sai class/ID) | 10/40 mẫu là `LBL` (`seq_01`: 6, `seq_05`: 3, `seq_04`: 1); 30 thao tác trong `fixes.csv` (40/40 hộp xóa có 0 điểm; 8 frame lật 177–180°); toàn tập còn 649/6816 hộp 0 điểm và các `fp` thiếu nhãn. | Áp dụng 30 sửa nhãn đã xác minh; bổ sung QC rà hộp 0 điểm, độ nhảy kích thước/hướng và bổ sung nhãn thiếu tại `seq_01, 04, 05`. | **P1 (Cao)** |
| 4 | **SNS** (suy hao LiDAR ở xa / ít điểm) | Recall `< 8 điểm` thấp ở cả hai bản: 8,2% (73/888) vs 8,0% (71/888); `≥ 50 m`: 74,5% vs 74,4% (Δ −0,1); 10/40 mẫu là `SNS`. | Tách báo cáo đánh giá theo ngưỡng mật độ điểm/khoảng cách (≥ 8 điểm, < 50 m) để tránh trộn giới hạn cảm biến vào điểm mô hình. | **P2 (Trung bình)** |

## Recall có trọng số theo class

**Bộ trọng số dương (dùng chung cho v1 và v2, cùng giao thức BEV IoU ≥ 0,3, tham lam, không xét class):** `class 1 = 1`, `class 2 = 1`, `class 3 = 1`, `class 4 = 2`, `class 5 = 2`.  
**Lý do chọn:** Theo kích thước trung vị đối chiếu hướng dẫn cuboid Ngày 24, `class 5` (0,8 × 0,8 × 1,7 m, người đi bộ) và `class 4` (2,3 × 0,8 × 1,4 m, xe hai bánh) là nhóm người tham gia giao thông dễ tổn thương (VRU), bỏ sót gây rủi ro an toàn cao hơn phương tiện có vỏ bảo vệ (`class 1–3`) nên gắn trọng số 2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số | Recall thường |
| --- | ---: | ---: | ---: | ---: |
| v1 | 7231 | 8658 | 83,5% | 83,4% (5683/6816) |
| v2 | 6762 | 8658 | 78,1% | 79,8% (5438/6816) |

*(Tử/mẫu số từng class v1 → v2: cls 1 `3808→3787/4597`, cls 2 `202→202/222`, cls 3 `125→125/155`, cls 4 `1107→1093/1320`, cls 5 `441→231/522`.)*

**So với recall thường:** Recall có trọng số giảm **5,4 điểm phần trăm** (83,5% → 78,1%, mất 469/8658 đơn vị trọng số), nặng hơn **1,8 điểm** (gấp 1,5 lần) so với mức giảm **3,6 điểm** của recall thường (83,4% → 79,8%) vì 91,4% TP mất (224/245) rơi vào hai class trọng số 2. **IDSW (báo riêng, không gộp vào recall):** tăng gần gấp đôi — mặc định **49 → 94** (+45 lần), liền kề (`--consecutive-idsw`) **27 → 51** (+24 lần); tăng ở class 1 (39 → 66), class 4 (2 → 11), class 5 (0 → 7).

## Quyết định: Rework mô hình v2 & Rework cục bộ nhãn/quy trình — điều kiện: xem `ket-qua/decision.md`

Chi tiết trong `ket-qua/decision.md`.
