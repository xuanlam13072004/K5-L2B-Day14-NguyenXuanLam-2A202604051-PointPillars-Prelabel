# Báo cáo Day 14 — Nguyễn Xuân Lam — 2A202604051

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `2A202604051`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr=0.5` và `min_points=5`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa sẽ phải xóa nhiều nhất, sau đó là người (Pedestrian) bị bỏ sót cần đánh thêm. Số đo cấu hình gốc trên tập A: xóa 46, thêm 2, sửa 5, chi phí 18.3.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 46 | 2 | 5 | 18.3 |
| `best_config.json` | 14 | 7 | 3 | 12.7 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5, `min_points` 0 → 10 (các tham số khác giữ mặc định).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s02f29: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 2.2 (tốt nhất có thể 2.2)
  s04f04: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 5.1 (tốt nhất có thể 4.9)
  s05f01: cấu hình chọn {'score_thr': '0.5', 'min_points': '10'} → 5.4 (tốt nhất có thể 5.4)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ổn định vì cả 3 lượt leave-one-out cùng chọn cấu hình này và sát mức tốt nhất, nên tôi chọn nó

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604051/compare/s04f04.jpg)

- `scripts/pp_compare.py` báo giảm 31% công sửa trên tập A (chi phí 18.3 → 12.7; xóa 46 → 14, thêm 2 → 7, sửa 5 → 3).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Tôi đoán đúng một phần. Trong hai tham số, `score_thr` mới thật sự giảm công sửa: ở cùng `min_points`, tăng `score_thr` từ 0.1 lên 0.5 làm chi phí giảm khoảng 4–5 điểm (số hộp phải xóa giảm từ 46 xuống 14). Còn `min_points` gần như không tác dụng: ở `score_thr=0.5`, `min_points` 0 và 5 cùng cho 13.0, 10 cho 12.7. Đổi lại, số vật phải thêm tăng từ 2 lên 7 nên chi phí chỉ giảm 31% (18.3 → 12.7).

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604051/frames_B.txt --config d14_2A202604051/best_config.json --gt d14_2A202604051/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 19 | 28 | 3 | 35.2 |

- Loại box tốn công sửa nhất ở tập B: thêm vật bị sót (28 × 1.0 = 28 trên tổng 35.2). Vật phải thêm: Car 10, Pedestrian 6, Cyclist 5, Bus 5, Truck 2. Hộp phải xóa: Car 10, Cyclist 9.

## 5. Giới hạn

- Chỉ có 3 frame để tune. Leave-one-out cho thấy cấu hình ổn định, nhưng 3 frame là quá ít để tin cấu hình sẽ tốt trên dữ liệu khác; tập B (12 frame) mới là phép kiểm tra thực sự.
- Model học trên KITTI (LiDAR 64 tia, chỉ nhìn phía trước, 3 lớp) nên không biết Truck/Bus và sót nhiều người đi bộ, xe máy. Ở tập B, 28 vật phải thêm tay chiếm 28/35.2 chi phí; tune ngưỡng không sửa được loại lỗi này.
- Chi phí là công thức `0.3·xóa + 1.0·thêm + 0.5·sửa` do đề đặt, chưa phải thời gian sửa thật. Các chỉnh nhỏ dưới ngưỡng (0.3 m, 0.2 m, 10°) không được tính, nên giảm 31% không có nghĩa là tiết kiệm 31% thời gian.
- `score_thr=0.5` là giá trị lớn nhất trong lưới nên chưa biết ngưỡng cao hơn có tốt hơn không; ngưỡng cao cũng làm mất vật thật (ví dụ người đi bộ ở s04f04).
