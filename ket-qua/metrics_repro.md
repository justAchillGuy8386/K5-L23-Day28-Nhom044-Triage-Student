# Tái lập số liệu — Nhóm Nhom044

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all --v1 --consecutive-idsw
python -m evalkit --metrics all --consecutive-idsw
python -m evalkit --metrics all --iou 0.1 --v1
python -m evalkit --metrics all --iou 0.1
python -m evalkit --metrics all --iou 0.2 --v1
python -m evalkit --metrics all --iou 0.2
python -m evalkit --metrics all --iou 0.4 --v1
python -m evalkit --metrics all --iou 0.4
python -m evalkit --metrics all --iou 0.5 --v1
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --iou 0.7 --v1
python -m evalkit --metrics all --iou 0.7
```

Bảng dưới được gom từ kết quả các lệnh trên (cùng hàm `load_seq`, `match_all`, `count_seq`, `summarize` của evalkit); số gộp ở mọi ngưỡng đã đối chiếu với dòng GỘP của lệnh tương ứng.

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0,0 điểm | TP 5683 / hộp nhãn 6816 | Khớp số công bố (sai khác ≤ làm tròn 0,1 điểm) |
| Recall | v2 | 79,8% | 79,8% | 0,0 điểm | TP 5438 / hộp nhãn 6816 | Khớp số công bố (sai khác ≤ làm tròn 0,1 điểm) |
| Precision | v1 | 96,8% | 96,8% | 0,0 điểm | TP 5683 / hộp dự đoán 5869 | Khớp số công bố (sai khác ≤ làm tròn 0,1 điểm) |
| Precision | v2 | 95,9% | 95,9% | 0,0 điểm | TP 5438 / hộp dự đoán 5673 | Khớp số công bố (sai khác ≤ làm tròn 0,1 điểm) |
| IDSW | v1 | 49 | 49 | +0 | đếm sự kiện: đổi pred ID giữa hai lần khớp của cùng track nhãn | Khớp |
| IDSW | v2 | 94 | 94 | +0 | đếm sự kiện: đổi pred ID giữa hai lần khớp của cùng track nhãn | Khớp |
| Frag | v1 | 207 | 207 | +0 | đếm sự kiện: Σ(số đoạn khớp liên tiếp − 1) trên mỗi track nhãn | Khớp |
| Frag | v2 | 225 | 225 | +0 | đếm sự kiện: Σ(số đoạn khớp liên tiếp − 1) trên mỗi track nhãn | Khớp |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |
| **Gộp** | 6816 | 5869 | 5683 | 83,4% (5683/6816) | 96,8% (5683/5869) | 49 | 207 |

So với số công bố theo sequence: khớp hết.

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |
| **Gộp** | 6816 | 5673 | 5438 | 79,8% (5438/6816) | 95,9% (5438/5673) | 94 | 225 |

So với số công bố theo sequence: khớp hết.

## Chênh lệch v1 → v2 theo sequence

| Sequence | Recall v1 | Recall v2 | Δ recall | TP mất (v1 − v2) | IDSW v1 → v2 | Frag v1 → v2 |
| --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 86,1% | 81,2% | -4,9 điểm | 81 | 18 → 25 | 57 → 62 |
| sequence_02 | 91,5% | 86,3% | -5,2 điểm | 56 | 0 → 11 | 26 → 32 |
| sequence_03 | 75,2% | 71,4% | -3,8 điểm | 44 | 12 → 22 | 33 → 34 |
| sequence_04 | 78,1% | 75,3% | -2,7 điểm | 39 | 10 → 20 | 50 → 54 |
| sequence_05 | 85,8% | 84,2% | -1,7 điểm | 25 | 9 → 16 | 41 → 43 |
| **Gộp** | 83,4% | 79,8% | -3,6 điểm | 245 | 49 → 94 | 207 → 225 |

Sequence giảm mạnh nhất: **sequence_02** (mất 56 TP, chiếm 23% tổng 245 TP mất). Nếu một sequence chiếm phần lớn mức giảm, kiểm khoảng đứt dữ liệu và nhãn của sequence đó trước khi kết luận lỗi mô hình.

## Độ nhạy theo ngưỡng IoU (gộp 5 sequence)

| IoU | Recall v1 (a/b) | Recall v2 (a/b) | Δ recall | Precision v1 | Precision v2 |
| --- | --- | --- | --- | --- | --- |
| 0,1 | 83,7% (5704/6816) | 80,1% (5459/6816) | -3,6 điểm | 97,2% | 96,2% |
| 0,2 | 83,6% (5695/6816) | 80,0% (5450/6816) | -3,6 điểm | 97,0% | 96,1% |
| 0,3 | 83,4% (5683/6816) | 79,8% (5438/6816) | -3,6 điểm | 96,8% | 95,9% |
| 0,4 | 83,1% (5664/6816) | 79,5% (5422/6816) | -3,6 điểm | 96,5% | 95,6% |
| 0,5 | 82,1% (5598/6816) | 78,6% (5359/6816) | -3,5 điểm | 95,4% | 94,5% |
| 0,7 | 70,3% (4792/6816) | 66,2% (4509/6816) | -4,2 điểm | 81,6% | 79,5% |

v2 có recall thấp hơn v1 ở mọi ngưỡng từ 0,1 đến 0,7; mức giảm dao động 3,5–4,2 điểm. Kết luận "v2 giảm recall" không phụ thuộc ngưỡng; độ lớn mức giảm thì có.

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3 (giống công bố: {'iou_bev': 0.3, 'matching': 'greedy theo IoU giảm dần', 'class_agnostic': True, 'pooling': 'cộng tử số và mẫu số qua 5 sequence', 'id_switch': 'trên mỗi track nhãn, pred ID của lần khớp khác pred ID của lần khớp trước', 'fragmentation': 'số đoạn khớp liên tiếp trừ 1, cộng trên các track nhãn'})
- Cách khớp: tham lam theo IoU, cặp IoU cao nhất nhận trước, mỗi hộp khớp tối đa một lần, từng frame
- Có xét class không: không (class-agnostic)
- Cách gộp sequence: cộng TP, số hộp nhãn, số hộp dự đoán, IDSW, Frag của 5 sequence rồi mới chia
- IDSW: trên mỗi track nhãn, đếm lần pred ID của lần khớp hiện tại khác lần khớp gần nhất trước đó
- Frag: trên mỗi track nhãn có ít nhất một lần khớp, (số đoạn khớp liên tiếp − 1)

## Phép thử đổi một yếu tố

| Phép thử | IDSW v1 | IDSW v2 | Recall v1 | Recall v2 |
| --- | --- | --- | --- | --- |
| Mặc định (đếm mọi lần đổi ID) | 49 | 94 | 83,4% | 79,8% |
| `--consecutive-idsw` (chỉ frame liền kề) | 27 | 51 | 83,4% | 79,8% |

Mọi số gộp đã khớp hoặc được giải thích bằng một phép thử ở trên.

## Ghi chú của P1

- **Tái lập khớp hoàn toàn** cả 8 số gộp với giao thức công bố (BEV IoU ≥ 0,3, tham lam, không xét class, cộng tử/mẫu số). Recall v1 83,4% (5683/6816), v2 79,8% (5438/6816): giảm 3,6 điểm = 245 TP trên cùng 6816 hộp nhãn. Precision v1 96,8% (5683/5869), v2 95,9% (5438/5673).
- **Mức giảm không nhạy với ngưỡng IoU**: 3,5–4,2 điểm ở mọi ngưỡng 0,1–0,7. Ở IoU 0,7 cả hai bản đều giảm mạnh (70,3% và 66,2%), nên độ khớp vị trí của cả hai bản chỉ ở mức vừa.
- **IDSW gần gấp đôi theo mọi cách đếm**: mặc định 49 → 94; chỉ đếm frame liền kề (`--consecutive-idsw`) 27 → 51. Tăng ở mọi sequence, rõ nhất sequence_02 (0 → 11). Theo class nhãn: class 1 39 → 66, class 4 2 → 11, class 5 0 → 7.
- Frag 207 → 225 (+18): tăng ít hơn IDSW, nghĩa là v2 chủ yếu đổi ID khi vẫn bám vật, không phải mất khớp rồi bắt lại.
- Mức giảm recall phân bố ở cả 5 sequence (−1,7 đến −5,2 điểm), không dồn vào một sequence → không phải lỗi dữ liệu của riêng một sequence. Phân tích theo lát ở `slices.md` cho thấy 210/245 TP mất nằm ở class 5.
- Một chỉ số không đủ: recall gộp giảm 3,6 điểm che mất việc class 5 giảm 40,2 điểm trong khi các class khác gần như không đổi.
