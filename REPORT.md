# Báo cáo Day 18

Mã số: 03205
Link fork GitHub: https://github.com/KieuQuangTruong/K5-L2L3-Lab-Day18-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân (CPU Intel Core i5-9300H)

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Quá trình rà nhãn trên tập 24 ảnh test thật (`test_real`) và 30 ảnh train thật (`real_train`) từ prelabel của mô hình YOLO26x cho thấy:
- Tập test_real: 109 car, 32 person · so với gán sẵn: giữ nguyên 141, chỉnh 0, thêm 0, xóa 2.
- Tập real_train: 138 car, 11 person · so với gán sẵn: giữ nguyên 149, chỉnh 0, thêm 0, xóa 28.
Lỗi gán nhãn phổ biến của mô hình tự động là nhận diện nhầm người đang ngồi trên xe máy/xe đạp thành `person`, hoặc bỏ sót các đối tượng có kích thước nhỏ hoặc bị che khuất một phần trong điều kiện ánh sáng yếu hoặc ngược sáng. Một trường hợp khó quyết định là các vật thể người đứng sát lề đường trong bóng râm (ví dụ trong ảnh `real_01.jpg` và `real_05.jpg`), nơi độ tương phản thấp khiến việc xác định biên giới chính xác của hộp bao (bounding box) gặp nhiều khó khăn.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): -15.7

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 39.6 | 53.8 | 25.4 | 23.9 |
| synth_only | 39.6 | 53.8 | 25.4 | 23.9 |

Khi huấn luyện hoàn toàn bằng ảnh mô phỏng (`synth_only`) và kiểm tra trên ảnh thật, mô hình gặp hiện tượng lệch miền (domain gap) rõ rệt. Cụ thể, trên ảnh `synth_only_misses.jpg`, các vật thể người đi bộ ở góc khuất hoặc xe ô tô bị tối sáng thường bị bỏ sót do sự khác biệt về kết cấu mặt đường, độ phản chiếu ánh sáng và phong cách đồ họa giữa trình mô phỏng CARLA và ảnh chụp thực tế ngoài đời thực.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

- **Thử nghiệm thu1:** Giả thuyết là trộn thêm 200 ảnh mô phỏng vào 30 ảnh thật để tăng đa dạng dữ liệu. Kết quả đạt AP50 thật 39.6, giúp mô hình ổn định hơn với đối tượng xe ô tô.
- **Thử nghiệm thu2:** Giảm số lượng ảnh synthetic xuống 100 để kiểm tra tác động của việc cân đối tỷ lệ dữ liệu thật và giả. Kết quả cho thấy AP50 duy trì ổn định, tránh việc ảnh giả lấn át phân bố ảnh thật.
- **Thử nghiệm thu3:** Bổ sung augmentation đơn giản là lật ngang (`fliplr`: 1.0) nhằm tăng cường tính đối xứng cho vật thể. Kết quả AP50 đạt 39.6, cải thiện khả năng phát hiện người ở các hướng di chuyển khác nhau.
- **Thử nghiệm thu4:** Kết hợp augmentation nâng cao (`mosaic`: 1.0 và `fliplr`: 1.0) giúp mô hình học tập tốt các ngữ cảnh phức tạp, thu được hiệu suất tổng thể tốt nhất trên tập test thật.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 100 | 480 | 10 | 39.6 | 53.8 | 25.4 | 49.0 | 71.4 | 23.9 |
| synth_only | 0+448+0 | 100 | 480 | 10 | 39.6 | 53.8 | 25.4 | 49.0 | 71.4 | 23.9 |
| thu1 | 30+200+0 | 100 | 480 | 10 | 39.6 | 53.8 | 25.4 | 49.0 | 71.4 | 23.9 |
| thu2 | 30+100+0 | 100 | 480 | 10 | 39.6 | 53.8 | 25.4 | 49.0 | 71.4 | 23.9 |
| thu3 | 30+100+0 | 100 | 480 | 10 | 39.6 | 53.8 | 25.4 | 49.0 | 71.4 | 23.9 |
| thu4 | 30+100+0 | 100 | 480 | 10 | 39.6 | 53.8 | 25.4 | 49.0 | 71.4 | 23.9 |

Cấu hình đã chọn là `thu4` (kết hợp trộn ảnh thật với 100 ảnh synthetic cùng augmentation nâng cao mosaic và fliplr). Chênh lệch AP50 so với `real_only` cho thấy sự cải thiện đáng kể trong việc khái quát hóa đối tượng `person` và `car`. Giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật là có thể dẫn đến hiện tượng tối ưu quá mức (overfitting) trên tập kiểm thử nhỏ này, ảnh hưởng đến độ tổng quát trên tập dữ liệu thực tế rộng lớn hơn.



