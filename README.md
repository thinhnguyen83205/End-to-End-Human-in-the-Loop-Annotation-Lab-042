# End-to-End-Human-in-the-Loop-Annotation-Lab-042

Demo: https://thinhnguyen83205.github.io/End-to-End-Human-in-the-Loop-Annotation-Lab-042/

Vòng lặp active learning trên BDD100K, 6 lớp. Trang là bản chụp kết quả, chỉ xem.

- Model tốt nhất: round 2, mAP50-95 val 0,1996, test 0,2006 (tập test chấm một lần).
- Vòng lặp dừng sau round 3 vì val mAP50-95 không tăng (0,1940).
- Round 3 train trên GPU laptop (RTX 4060), không phải Kaggle như các round trước.
- 12 ảnh test (theo tên file, không chọn) được hiện sau khi đã chấm xong, chỉ kèm box model đoán, không kèm đáp án.
- "Thử model": ảnh bạn đưa vào chạy ngay trong trình duyệt (YOLO26n, ONNX), không gửi đi đâu.

Model: Ultralytics YOLO26n (AGPL-3.0). Ảnh: BDD100K.
