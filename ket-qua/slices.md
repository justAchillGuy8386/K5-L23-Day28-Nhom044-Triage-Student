# Cắt lát — Nhóm Nhom044

Lệnh: `python p1_slices.py` (dùng `evalkit.load_seq` + `match_all`, BEV IoU ≥ 0,3, cùng tập hộp nhãn cho v1 và v2). Một hộp được tính vào tử số khi `lab_match >= 0`. Mẫu số < 30 ghi "ít mẫu".

Toàn bộ: recall v1 83,4% (5683/6816), v2 79,8% (5438/6816), Δ -3,6 điểm. Giữa hai bản: 245 hộp v1 khớp mà v2 mất, 0 hộp v2 khớp mà v1 không; mất ròng 245 TP.

Cột *Mất / được*: số hộp v1 khớp nhưng v2 không / v2 khớp nhưng v1 không. Cột *Phần mức giảm*: mất ròng của lát chia cho mất ròng toàn bộ, so với tỉ trọng hộp nhãn của lát.

## Khoảng cách

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ điểm | Mất / được | Phần mức giảm / tỉ trọng hộp | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe thu, hypot(x, y) | 92,3% (492/533) | 91,2% (486/533) | -1,1 | 6 / 0 | 2% / 8% | Không lệch đáng kể so với mức chung |
| 10–20 m | như trên | 89,2% (1044/1171) | 80,8% (946/1171) | -8,4 | 98 / 0 | 40% / 17% | Do class 5: bỏ class 5 thì Δ chỉ −1,1 (924/1053 so với 936/1053); class 5 ở 10–20 m giảm 91,5% → 18,6% (108 → 22/118) |
| 20–30 m | như trên | 84,8% (1077/1270) | 79,1% (1004/1270) | -5,7 | 73 / 0 | 30% / 19% | Do class 5: class 5 giảm 90,7% → 19,6% (88 → 19/97); class khác chỉ −0,3 |
| 30–50 m | như trên | 83,2% (1985/2386) | 80,4% (1919/2386) | -2,8 | 66 / 0 | 27% / 35% | Class 5 giảm 87,6% → 62,4% (191 → 136/218); class khác −0,5 |
| ≥ 50 m | như trên | 74,5% (1085/1456) | 74,4% (1083/1456) | -0,1 | 2 / 0 | 1% / 21% | Thấp ở cả hai bản, Δ ≈ 0: giới hạn cảm biến (SNS), không do v2 |

## Class

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ điểm | Mất / được | Phần mức giảm / tỉ trọng hộp | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Class 1 | cls = 1 của hộp nhãn | 82,8% (3808/4597) | 82,4% (3787/4597) | -0,5 | 21 / 0 | 9% / 67% | Recall gần như giữ nguyên, nhưng IDSW class 1 tăng 39 → 66 |
| Class 2 | cls = 2 của hộp nhãn | 91,0% (202/222) | 91,0% (202/222) | +0,0 | 0 / 0 | 0% / 3% | v2 không kém v1 ở lát này |
| Class 3 | cls = 3 của hộp nhãn | 80,6% (125/155) | 80,6% (125/155) | +0,0 | 0 / 0 | 0% / 2% | Recall giữ nguyên, nhưng v2 sinh 30 episode size ở class 3 (v1: 0) → v2 ước lượng sai kích thước xe lớn |
| Class 4 | cls = 4 của hộp nhãn | 83,9% (1107/1320) | 82,8% (1093/1320) | -1,1 | 14 / 0 | 6% / 19% | Recall −1,1; IDSW 2 → 11, episode yaw 0 → 7 ở v2 |
| Class 5 | cls = 5 của hộp nhãn | 84,5% (441/522) | 44,3% (231/522) | -40,2 | 210 / 0 | 86% / 8% | **Nguồn chính của mức giảm**: 210/245 TP mất. Kích thước trung vị 0,8 × 0,8 × 1,7 m (giống người đi bộ; đối chiếu hướng dẫn cuboid Ngày 24). Giảm ở cả 5 sequence (−19,8 đến −48,3 điểm) |

## Số điểm LiDAR

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ điểm | Mất / được | Phần mức giảm / tỉ trọng hộp | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| < 8 điểm | n_points của dòng src=label trong support.csv, ghép theo frame và ID nhãn | 8,2% (73/888) | 8,0% (71/888) | -0,2 | 2 / 0 | 1% / 13% | Thấp ở cả hai bản; 649/6816 hộp nhãn có 0 điểm (chỉ 46 hộp khớp ở v1): ứng viên LBL (hộp nhãn rỗng) hoặc SNS |
| 8–29 điểm | như trên | 92,8% (1637/1764) | 89,3% (1576/1764) | -3,5 | 61 / 0 | 25% / 26% | Không lệch đáng kể so với mức chung |
| 30–99 điểm | như trên | 93,2% (1615/1732) | 86,1% (1492/1732) | -7,1 | 123 / 0 | 50% / 25% | Giảm mạnh dù đủ điểm; class 5 trong lát này 95,6% → 22,5% (153 → 36/160) → MDL, không phải SNS |
| ≥ 100 điểm | như trên | 97,0% (2358/2432) | 94,5% (2299/2432) | -2,4 | 59 / 0 | 24% / 36% | Class 5 trong lát này 96,8% → 33,9% (60 → 21/62): đủ điểm mà v2 vẫn bỏ sót → MDL |
| Không có số điểm | không có dòng support tương ứng | — (0/0) | — (0/0) | — | — | — | không có hộp |

## Vị trí trong sequence

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ điểm | Mất / được | Phần mức giảm / tỉ trọng hộp | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Đầu (1/3 đầu) | frame / (số frame − 1) < 1/3 | 88,0% (2427/2758) | 83,8% (2310/2758) | -4,2 | 117 / 0 | 48% / 40% | Không lệch đáng kể so với mức chung |
| Giữa (1/3 giữa) | 1/3 ≤ vị trí < 2/3 | 83,2% (1808/2174) | 79,2% (1722/2174) | -4,0 | 86 / 0 | 35% / 32% | Không lệch đáng kể so với mức chung |
| Cuối (1/3 cuối) | vị trí ≥ 2/3 | 76,9% (1448/1884) | 74,6% (1406/1884) | -2,2 | 42 / 0 | 17% / 28% | Không lệch đáng kể so với mức chung |

## Khoảng đứt dữ liệu

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ điểm | Mất / được | Phần mức giảm / tỉ trọng hộp | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Gần khoảng đứt (≤ 2 frame) | cách frame hai bên khoảng đứt (ego.json null) ≤ 2 frame | 89,2% (1333/1495) | 85,2% (1274/1495) | -3,9 | 59 / 0 | 24% / 22% | Δ −3,9 ≈ mức chung −3,6; tỉ lệ bỏ sót gần đứt còn thấp hơn phần còn lại (bảng PRC bên dưới) → khoảng đứt không giải thích mức giảm |
| Ngay sau khoảng đứt (2 frame đầu) | frame g … g+1 với T[g] = null | 86,2% (476/552) | 84,1% (464/552) | -2,2 | 12 / 0 | 5% / 8% | Không lệch đáng kể so với mức chung |
| Xa khoảng đứt, sequence có khoảng đứt | sequence có khoảng đứt, cách > 2 frame | 79,8% (2919/3659) | 76,9% (2814/3659) | -2,9 | 105 / 0 | 43% / 54% | Không lệch đáng kể so với mức chung |
| Sequence không có khoảng đứt | toàn bộ hộp nhãn của sequence không có null trong ego.json | 86,1% (1431/1662) | 81,2% (1350/1662) | -4,9 | 81 / 0 | 33% / 24% | Không lệch đáng kể so với mức chung |

## Tốc độ track (lát nhóm tự chọn)

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ điểm | Mất / được | Phần mức giảm / tỉ trọng hộp | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Đứng yên (< 0,5 m/s) | trung vị tốc độ track nhãn đã bù chuyển động xe thu | 81,4% (1383/1699) | 77,2% (1311/1699) | -4,2 | 72 / 0 | 29% / 25% | Không lệch đáng kể so với mức chung |
| Chậm (0,5–3 m/s) | như trên | 85,7% (695/811) | 69,2% (561/811) | -16,5 | 134 / 0 | 55% / 12% | Do class 5 (người đi bộ đi chậm): bỏ class 5 thì Δ chỉ −0,8 (420/495 so với 424/495) |
| Nhanh (≥ 3 m/s) | như trên | 84,8% (3082/3633) | 84,3% (3063/3633) | -0,5 | 19 / 0 | 8% / 53% | Không lệch đáng kể so với mức chung |
| Không tính được tốc độ | track không có hai frame liền kề hợp lệ | 77,7% (523/673) | 74,7% (503/673) | -3,0 | 20 / 0 | 8% / 10% | Không lệch đáng kể so với mức chung |

## Độ dài track (lát nhóm tự chọn)

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ điểm | Mất / được | Phần mức giảm / tỉ trọng hộp | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Track ngắn (< 10 frame) | số frame có nhãn của track | 82,4% (3501/4251) | 77,9% (3312/4251) | -4,4 | 189 / 0 | 77% / 62% | Phần mức giảm 77% so với tỉ trọng 62%; 184/190 track class 5 dài < 10 frame (446/522 hộp class 5 nằm ở lát này), nên lát này phần lớn phản ánh class 5 |
| Track 10–29 frame | như trên | 85,1% (1647/1935) | 82,3% (1593/1935) | -2,8 | 54 / 0 | 22% / 28% | Không lệch đáng kể so với mức chung |
| Track dài (≥ 30 frame) | như trên | 84,9% (535/630) | 84,6% (533/630) | -0,3 | 2 / 0 | 1% / 9% | Không lệch đáng kể so với mức chung |

## Theo sequence

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Δ điểm | Mất / được | Phần mức giảm / tỉ trọng hộp | Nhận xét |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | mọi hộp nhãn của sequence | 86,1% (1431/1662) | 81,2% (1350/1662) | -4,9 | 81 / 0 | 33% / 24% | Không lệch đáng kể so với mức chung |
| sequence_02 | mọi hộp nhãn của sequence | 91,5% (987/1079) | 86,3% (931/1079) | -5,2 | 56 / 0 | 23% / 16% | Không lệch đáng kể so với mức chung |
| sequence_03 | mọi hộp nhãn của sequence | 75,2% (869/1155) | 71,4% (825/1155) | -3,8 | 44 / 0 | 18% / 17% | Không lệch đáng kể so với mức chung |
| sequence_04 | mọi hộp nhãn của sequence | 78,1% (1110/1422) | 75,3% (1071/1422) | -2,7 | 39 / 0 | 16% / 21% | Không lệch đáng kể so với mức chung |
| sequence_05 | mọi hộp nhãn của sequence | 85,8% (1286/1498) | 84,2% (1261/1498) | -1,7 | 25 / 0 | 10% / 22% | Giảm ít nhất; class 5 ở đây vẫn giảm 87,5% → 67,7% |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

- **Class · Class 5**: 84,5% (441/522) → 44,3% (231/522), Δ -40,2 điểm; mất 210, được 0; gánh 86% mức giảm ròng dù chỉ chiếm 8% số hộp.
- **Tốc độ track (lát nhóm tự chọn) · Chậm (0,5–3 m/s)**: 85,7% (695/811) → 69,2% (561/811), Δ -16,5 điểm; mất 134, được 0; gánh 55% mức giảm ròng dù chỉ chiếm 12% số hộp.
- **Khoảng cách · 10–20 m**: 89,2% (1044/1171) → 80,8% (946/1171), Δ -8,4 điểm; mất 98, được 0; gánh 40% mức giảm ròng dù chỉ chiếm 17% số hộp.

Lát giảm mạnh, hộp có đủ điểm LiDAR và ở gần là nơi nghi lỗi mô hình (MDL) trước tiên; kiểm tiếp bằng episode trong mẫu 40.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **Số điểm LiDAR · < 8 điểm**: v1 8,2% (73/888), v2 8,0% (71/888), Δ -0,2 điểm.
- **Khoảng cách · ≥ 50 m**: v1 74,5% (1085/1456), v2 74,4% (1083/1456), Δ -0,1 điểm.
- **Vị trí trong sequence · Cuối (1/3 cuối)**: v1 76,9% (1448/1884), v2 74,6% (1406/1884), Δ -2,2 điểm.

Recall thấp ở cả v1 và v2 trên cùng tập hộp gợi ý giới hạn cảm biến (SNS: xa, ít điểm) hoặc nhãn khó khớp (LBL: hộp không có điểm, kích thước sai), không phải thay đổi của v2.

## Lát làm thay đổi kết luận

- Lát mà v2 không kém v1: Class · Class 2 (Δ +0,0), Class · Class 3 (Δ +0,0).
- Lát gánh mức giảm lớn hơn nhiều so với tỉ trọng hộp: Khoảng cách · 10–20 m (40% mức giảm / 17% hộp), Khoảng cách · 20–30 m (30% mức giảm / 19% hộp), Class · Class 5 (86% mức giảm / 8% hộp), Số điểm LiDAR · 30–99 điểm (50% mức giảm / 25% hộp), Tốc độ track (lát nhóm tự chọn) · Chậm (0,5–3 m/s) (55% mức giảm / 12% hộp). Nếu mức giảm dồn vào một vài lát, "v2 kém hơn" không phải nhận định chung cho mọi tình huống.

## Phân tích theo thời gian và khoảng đứt dữ liệu

Phép thử PRC: so tỉ lệ hộp nhãn bị bỏ sót trong vòng 2 frame quanh khoảng đứt với phần còn lại của **cùng sequence**. Nếu hai tỉ lệ gần nhau thì khoảng đứt không giải thích được lỗi. Nếu v1 cũng tăng bỏ sót ở đó, nguyên nhân nằm ở dữ liệu/quy trình, không ở v2.

| Sequence | Frame khoảng đứt (T null) | Bỏ sót v2 gần đứt | Bỏ sót v2 phần còn lại | Tỉ số | Bỏ sót v1 gần đứt | Bỏ sót v1 phần còn lại | Tỉ số |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | không có | — | — | — | — | — | — |
| sequence_02 | 28, 49, 52 | 8,3% (15/180) | 14,8% (133/899) | 0,6× | 6,1% (11/180) | 9,0% (81/899) | 0,7× |
| sequence_03 | 5, 21 | 26,0% (97/373) | 29,8% (233/782) | 0,9× | 19,6% (73/373) | 27,2% (213/782) | 0,7× |
| sequence_04 | 4, 7 | 17,7% (41/232) | 26,1% (310/1190) | 0,7× | 9,9% (23/232) | 24,3% (289/1190) | 0,4× |
| sequence_05 | 3, 20, 26, 29, 36 | 9,6% (68/710) | 21,4% (169/788) | 0,4× | 7,7% (55/710) | 19,9% (157/788) | 0,4× |

### Frame có nhiều track cùng mất khớp ở v2

Ngưỡng: số track nhãn bị bỏ sót trong frame ≥ max(3, trung bình + 2 độ lệch chuẩn của sequence). Nhiều track cùng lỗi trong cùng frame là hình dạng PRC; một track lỗi lẻ là hình dạng MDL/SNS/LBL.

| Sequence | Frame | Track bỏ sót v2 / track có nhãn | Track bỏ sót v1 | Mới mất ở v2 | Cách khoảng đứt |
| --- | --- | --- | --- | --- | --- |
| sequence_01 | 48 | 16/39 | 14 | 2 | — |
| sequence_02 | 7 | 7/37 | 5 | 2 | 20 frame |
| sequence_02 | 9 | 8/38 | 3 | 5 | 18 frame |
| sequence_02 | 10 | 10/36 | 4 | 6 | 17 frame |
| sequence_02 | 11 | 7/35 | 2 | 5 | 16 frame |
| sequence_03 | 22 | 33/35 | 33 | 0 | 1 frame |
| sequence_03 | 23 | 23/24 | 23 | 0 | 2 frame |
| sequence_04 | 21 | 22/54 | 20 | 2 | 14 frame |
| sequence_04 | 22 | 24/52 | 21 | 3 | 15 frame |
| sequence_04 | 23 | 31/55 | 27 | 4 | 16 frame |
| sequence_04 | 24 | 28/52 | 27 | 1 | 17 frame |
| sequence_05 | 44 | 12/41 | 12 | 0 | 8 frame |
| sequence_05 | 45 | 22/37 | 22 | 0 | 9 frame |
| sequence_05 | 46 | 15/24 | 15 | 0 | 10 frame |

## Episode theo loại (5 sequence, BEV IoU ≥ 0,3)

Đếm theo episode (track × loại × khoảng frame, nối khi trống ≤ 2 frame) và theo frame lỗi. Dùng cho câu 2 exit ticket: đếm theo frame phóng đại các lỗi kéo dài.

| Loại | Episode v1 | Episode v2 | Frame lỗi v1 | Frame lỗi v2 | Frame / episode v2 |
| --- | --- | --- | --- | --- | --- |
| miss | 649 | 724 | 1133 | 1378 | 1,9 |
| fp | 77 | 94 | 186 | 235 | 2,5 |
| id | 55 | 124 | 74 | 143 | 1,2 |
| cls | 14 | 18 | 41 | 81 | 4,5 |
| yaw | 5 | 13 | 22 | 47 | 3,6 |
| size | 6 | 36 | 24 | 149 | 4,1 |

Episode sát khoảng đứt: v1 159/806, v2 205/1009.

## Recall có trọng số theo class (chuyển cho P4)

Gợi ý cho P4: class 5 (người đi bộ, theo kích thước) và class 4 (kích thước 2,3 × 0,8 × 1,4 m, giống xe hai bánh) là người tham gia giao thông dễ tổn thương, nên trọng số 2. Trọng số: class 1 = 1, class 2 = 1, class 3 = 1, class 4 = 2, class 5 = 2. P4 ghi lý do chọn trọng số (ví dụ class dễ gây nguy hiểm hơn khi bỏ sót). Cùng trọng số, cùng cách khớp cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số | Recall thường |
| --- | --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% | 83,4% (5683/6816) |
| v2 | 6762 | 8658 | 78,1% | 79,8% (5438/6816) |

Δ recall có trọng số -5,4 điểm so với Δ recall thường -3,6 điểm. IDSW báo riêng ở `metrics_repro.md`.

## Ghi chú của P1

**Kết luận T3 (số tổng hợp, chưa phải nguyên nhân cuối cùng):**

1. **Mức giảm recall gần như toàn bộ nằm ở class 5.** Class 5: 84,5% → 44,3% (441 → 231/522), mất 210/245 TP. Bỏ class 5: 83,3% → 82,7% (5242 → 5207/6294), chỉ −0,6 điểm. Các lát "10–30 m" và "track chậm" giảm mạnh chỉ vì chứa nhiều hộp class 5; bỏ class 5 thì mỗi lát chỉ còn −0,3 đến −1,1 điểm.
2. **Lỗi ở class 5 không giải thích được bằng nhãn hay cảm biến.** Nhãn v1 và v2 là **cùng một tệp**: hộp nào v1 khớp mà v2 mất thì nhãn không đổi, chỉ mô hình đổi. Class 5 có 30–99 điểm: 95,6% → 22,5%; ≥ 100 điểm: 96,8% → 33,9%. Hộp gần và đủ điểm LiDAR mà v2 vẫn bỏ sót → nghiêng **MDL**. v2 không khớp thêm hộp nào mà v1 bỏ sót (0 hộp).
3. **Nhận định của đội mô hình bị bác ở hai điểm.** (a) "Nguyên nhân là nhãn": số trên cho thấy phần giảm nằm ở mô hình trên cùng bộ nhãn. (b) "Ổn định hơn ở xe lớn": class 3 (dài trung vị 12 m) giữ recall 80,6% (125/155) nhưng v2 sinh 30 episode size mới (v1: 0).
4. **Khoảng đứt dữ liệu không phải nguyên nhân chung.** Tỉ lệ bỏ sót sát khoảng đứt thấp hơn phần còn lại ở cả v1 (0,4–0,7×) lẫn v2 (0,4–0,9×). Ngoại lệ: sequence_03 frame 22–23, ngay sau khoảng đứt ở frame 21: 33/35 track bỏ sót ở **cả v1 và v2**, trung vị 0 điểm trong hộp nhãn, 34/36 dự đoán v2 là fp → hộp nhãn lệch khỏi dữ liệu: **PRC (lệch frame nhãn – dữ liệu)** hoặc LBL, cần xem BEV ở T4.
5. **Các cụm lỗi chung của v1 và v2:** sequence_05 frame 44–46 (trung vị 0 điểm, 22/37 bỏ sót ở cả hai bản, 0 fp) → ứng viên LBL (hộp nhãn không có điểm). sequence_04 frame 21–24 (trung vị 9 điểm, bỏ sót gần bằng nhau ở hai bản) → ứng viên SNS. Các cụm này có ở cả v1 nên không góp vào mức giảm v1 → v2.
6. **Recall ≥ 50 m và hộp < 8 điểm thấp ở cả hai bản** (74,5%/74,4%; 8,2%/8,0%) → giới hạn cảm biến hoặc nhãn rỗng; 649 hộp nhãn 0 điểm là danh sách ứng viên cho P3 (`delete_label`), cần kiểm BEV từng track trước khi xóa.

**Đề xuất cho T4:** giả thuyết đầu tiên cho episode miss class 5 ở 10–50 m là MDL, nhưng vẫn kiểm từng episode (điểm, khoảng cách, v1 có khớp không); không gán hàng loạt. Episode ở sequence_03 frame 21–23 và sequence_05 frame 44–46 xét PRC/LBL trước.

**Giới hạn:** class 5 = người đi bộ là suy từ kích thước trung vị, cần đối chiếu hướng dẫn cuboid Ngày 24. Phân rã theo lát là mô tả, chưa chứng minh nhân quả; số mẫu class 5 ở 0–10 m và ≥ 50 m nhỏ (14 và 75 hộp).
