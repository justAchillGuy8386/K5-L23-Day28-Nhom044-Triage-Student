# Báo cáo gửi đội mô hình — Nhóm Nhom044

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

…

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683/6816), v2 = 79,8% (5438/6816). Chênh lệch = −3,6 điểm phần trăm (mất ròng 245 TP; 0 hộp v2 khớp mà v1 bỏ sót).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | | |
| LBL | | |
| SNS | | |
| PRC | | |

Nếu ước lượng phần chênh lệch recall theo nguyên nhân, ghi cách so cùng hộp và frame giữa hai bản, cách xử lý mẫu ưu tiên loại lỗi và giả định còn lại. Ghi “chưa đủ chứng cứ để quy phần chênh lệch” khi dữ liệu chỉ hỗ trợ mô tả mẫu v2.

## Căn cứ sửa nhãn

Ghi số thứ tự thao tác trong `fixes.csv`, lý do và phép đo LiDAR đã kiểm. Ghi phần chất lượng nhãn khôi phục khi coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

## Recall có trọng số theo class

**Bộ trọng số dương (dùng chung cho v1 và v2, cùng giao thức BEV IoU ≥ 0,3, tham lam, không xét class):** `class 1 = 1`, `class 2 = 1`, `class 3 = 1`, `class 4 = 2`, `class 5 = 2`.  
**Lý do chọn:** Theo kích thước trung vị đối chiếu hướng dẫn cuboid Ngày 24, `class 5` (0,8 × 0,8 × 1,7 m, người đi bộ) và `class 4` (2,3 × 0,8 × 1,4 m, xe hai bánh) là nhóm người tham gia giao thông dễ tổn thương (VRU), bỏ sót gây rủi ro an toàn cao hơn phương tiện có vỏ bảo vệ (`class 1–3`) nên gắn trọng số 2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số | Recall thường |
| --- | --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% | 83,4% (5683/6816) |
| v2 | 6762 | 8658 | 78,1% | 79,8% (5438/6816) |

*(Tử/mẫu số từng class v1 → v2: cls 1 `3808→3787/4597`, cls 2 `202→202/222`, cls 3 `125→125/155`, cls 4 `1107→1093/1320`, cls 5 `441→231/522`.)*

**So với recall thường:** Recall có trọng số giảm **5,4 điểm phần trăm** (83,5% → 78,1%, mất 469/8658 đơn vị trọng số), nặng hơn **1,8 điểm** (gấp 1,5 lần) so với mức giảm **3,6 điểm** của recall thường (83,4% → 79,8%). Nguyên nhân là 91,4% số TP bị mất (224/245) rơi đúng vào hai class trọng số 2 — riêng `class 5` mất 210/245 TP (recall tụt 84,5% → 44,3%, −40,2 điểm) nhưng chỉ chiếm 7,7% tổng hộp nhãn nên recall thường che mất mức độ nghiêm trọng.

**IDSW (báo riêng theo số lần đổi ID, không gộp vào recall):** tăng gần gấp đôi theo cả hai cách đếm — mặc định **49 → 94** (+45 lần), chỉ đếm frame liền kề (`--consecutive-idsw`) **27 → 51** (+24 lần); tăng rõ ở cả `class 1` (39 → 66), `class 4` (2 → 11) và `class 5` (0 → 7).

## Quyết định: Release / Hold / Rework — điều kiện: …

Chi tiết trong `ket-qua/decision.md`.
