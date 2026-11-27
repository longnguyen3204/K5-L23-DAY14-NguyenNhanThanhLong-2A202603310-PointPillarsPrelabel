# Báo cáo Day 14 — Nguyễn Nhân Thành Long — 2A202603310

- Mã học viên dùng với `--student`: `<ID>`
- `seed_tag` trong `frames_A.txt`: `<...>`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box thừa nhiều hơn là sót.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 46 | 4 | 0 | 17.8 |
| `best_config.json` | 17 | 5 | 0 | 10.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr` được đặt ở `0.4`; `min_points` giữ ở `0`. Các dòng sweep cho thấy thay đổi `min_points` từ 0 đến 10 không làm đổi kết quả ở các ngưỡng đã thử.
- Kết quả leave-one-out: 
  s02f24: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.9 (tốt nhất có thể 3.4)
  s04f18: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 1.6 (tốt nhất có thể 1.3)
  s05f17: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.1 (tốt nhất có thể 4.3)        
- Chưa ổn định hoàn toàn. So với cấu hình gốc, score_thr=0.4 giảm chi phí ở s02f24 (8.5 → 3.4) và s05f17 (7.7 → 5.1), giữ nguyên ở s04f18 (1.6). Tuy nhiên, score_thr=0.5 tốt hơn 0.4 ở s04f18 (1.3 so với 1.6) và s05f17 (4.3 so với 5.1). Mức 0.4 có tổng chi phí thấp hơn nhờ s02f24 (3.4 so với 4.9). Leave-one-out chọn 0.4 ở 2/3 lượt và 0.5 ở 1/3 lượt, tổng chi phí trên các frame bỏ ra là 11.6, cao hơn mức 10.1 khi chọn và chấm trên cùng 3 frame. Tôi vẫn chọn 0.4 vì tổng chi phí thấp nhất trên tập A (10.1 so với 10.5 của mức 0.5, giảm khoảng 43% so với gốc), nhưng chênh lệch với 0.5 nhỏ và 3 frame chưa đủ để kết luận 0.4 tốt hơn trên dữ liệu khác. min_points (0, 5, 10) không làm đổi kết quả ở mức 0.4, nên giữ mặc định là 0.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/s02f24.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) 43% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng trong phạm vi các tham số đã quét. Ở cấu hình gốc, số box thừa nhiều hơn hẳn số box sót (46 xóa, 4 thêm). Khi tăng `score_thr` từ 0.1 lên 0.4, số box cần xóa giảm từ 46 xuống 17 (giảm 29), số box cần thêm tăng từ 4 lên 5 (tăng 1), số box cần sửa giữ nguyên là 0. Phần xóa giảm được 8.7 điểm chi phí, phần thêm tăng 1.0 điểm, nên tổng chi phí giảm 7.7 điểm (17.8 → 10.1). Theo từng frame, chi phí giảm ở s02f24 (8.5 → 3.4) và s05f17 (7.7 → 5.1), không đổi ở s04f18 (1.6). Với `min_points`, ở `score_thr=0.4` ba mức 0, 5, 10 cho cùng chi phí.

## 4. Tập B

Số đo từ scripts/pp_prelabel.py --frames d14_2A202603310/frames_B.txt --config d14_2A202603310/best_config.json --gt d14_2A202603310/ref_B.json:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 101 | 18 | 9 | 52.8 |

- Loại box tốn công sửa nhất ở tập B: Box thừa cần xóa, chiếm 30.3/52.8 điểm chi phí, tiếp theo là box sót cần thêm (18.0 điểm, 34%) và box cần sửa (4.5 điểm, 9%). Trong 225 box dự đoán có 124 box khớp với 142 box tham chiếu; 101 box dự đoán là thừa và 18 box tham chiếu bị sót. Tính trên từng box, thêm một box tốn nhất (1.0 điểm, so với sửa 0.5 và xóa 0.3), nhưng do số box thừa lớn nên tổng công xóa cao nhất.

## 5. Giới hạn

- Chỉ dùng 3 frame để tune. Cấu hình chọn chưa ổn định: score_thr=0.5 tốt hơn 0.4 ở 2/3 frame, và leave-one-out cho tổng chi phí 11.6, cao hơn mức 10.1 khi chọn và chấm trên cùng 3 frame. Chi phí trung bình mỗi frame ở tập B là 4.4, so với 3.37 ở tập A (cao hơn khoảng 31%). Hai tập gồm các frame khác nhau, nên chênh lệch này chưa đủ để kết luận cấu hình bị overfit.
- Sweep chỉ quét score_thr và min_points. Các tham số khác giữ mặc định, nên chưa biết thay đổi chúng có giảm thêm công sửa hay không.
- Tập B chỉ được đo với best_config.json, báo cáo không có số của cấu hình gốc trên tập này. Vì vậy, mức giảm 43% chỉ áp dụng cho tập A.
- Model được huấn luyện trên KITTI với ba lớp Car, Pedestrian và Cyclist. Truck và Bus chỉ được suy ra bằng ngưỡng kích thước ở bước hậu xử lý; log tập B không có box dự đoán nào thuộc hai lớp này.