# End-to-End-Human-in-the-Loop-Annotation-Lab-042

Demo: https://thinhnguyen83205.github.io/End-to-End-Human-in-the-Loop-Annotation-Lab-042/

Vòng lặp active learning trên BDD100K, 6 lớp. Cả hai trang là bản chụp kết quả, chỉ xem.

## Trang chính: mô phỏng trên bộ 10K

- **Nhãn là nhãn gốc BDD100K được nạp vào CVAT, không phải người gán.** Đây là mô phỏng để xem vòng lặp chọn ảnh và train.
- Seed 2.000 ảnh, mỗi round thêm 500 ảnh khó, train 5 epoch trên GPU laptop (RTX 4060).
- mAP50-95 val của YOLO26n: 0,215 (round 0) lên 0,262 (round 5). Dừng ở round 5 do đạt số round tối đa (6), mAP chưa chững.
- Test 500 ảnh, chấm sau khi vòng lặp dừng (màn 6):

  | Model | round 0 | round 5 |
  |---|---|---|
  | YOLO26n | 0,2196 | 0,2638 |
  | RT-DETR-L | 0,3352 | 0,3669 |

- Công gán ước tính (màn 5): so box model gán nháp trên 300 ảnh val với nhãn gốc, round 0 → 5, box phải vẽ mới giảm 17% nhưng tổng thao tác sửa gần như không đổi (−2%). Không phải thời gian người gán.
- "Thử model" (màn 7) dùng model YOLO26n của bộ 10K (`10k/`). 12 ảnh mẫu lấy từ pool 10K mà model chưa train; 12 ảnh test chỉ kèm box model đoán.

## `thu.html`: kết quả người review thật (bộ 2K)

- Model tốt nhất: round 2, mAP50-95 val 0,1996, test 0,2006 (tập test chấm một lần).
- Vòng lặp dừng sau round 3 vì val mAP50-95 không tăng (0,1940).
- 12 ảnh test (theo tên file, không chọn) được hiện sau khi đã chấm xong, chỉ kèm box model đoán, không kèm đáp án.
- "Thử model": ảnh bạn đưa vào chạy ngay trong trình duyệt (YOLO26n, ONNX), không gửi đi đâu.

Không so trực tiếp hai bộ: cùng tập val và test nhưng khác số epoch, cỡ seed và nguồn nhãn.

Model: Ultralytics YOLO26n (AGPL-3.0). Ảnh: BDD100K.
