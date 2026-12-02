# Báo cáo Day 18

Mã số: 2A202603100
Link fork GitHub: https://github.com/hdat2031-dotcom/K5-L2-Lab-Day18-HOANGBADAT-2A202603100-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab (NVIDIA T4 GPU)

## 1. Dữ liệu và rà nhãn

Kết quả từ lệnh `python scripts/lab.py labels`: tập `test_real` (24 ảnh) có 106 car và 23 person (giữ nguyên 121, chỉnh 4, thêm 4, xóa 18); tập `real_train` (30 ảnh) có 139 car và 13 person (giữ nguyên 146, chỉnh 1, thêm 5, xóa 30). Trong quá trình rà bằng mắt, các lỗi hay gặp ở nhãn YOLO26x gán sẵn là bỏ sót người đứng xa/bị che (như ở `r011.jpg`, `r026.jpg`), gán thừa nhãn không hợp lệ hoặc box lệch phần nhìn thấy (như ở `r015.jpg`, `r018.jpg`). Một trường hợp khó quyết định là ở ảnh `r029.jpg` và `r024.jpg` khi các xe ở rất xa bị che khuất gần hết hoặc sát ngưỡng kích thước 12×12 pixel; sau khi phóng to kiểm tra phần nhìn thấy, mình xóa các box quá mờ/nhỏ và chỉ giữ những xe còn nhận diện rõ hình dáng.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 65.2

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 44.9 | 64.8 | 25.0 | 68.8 |
| synth_only | 30.3 | 38.7 | 21.9 | 95.5 |

Mô hình `synth_only` đạt 95.5 AP50 trên ảnh mô phỏng nhưng chỉ đạt 30.3 AP50 trên ảnh thật, tạo ra domain gap 65.2 điểm. Khi xem `results/synth_only_misses.jpg`, ở ảnh `r028.jpg` và `r015.jpg` mô hình bỏ sót rất nhiều xe ô tô lẫn người đi bộ (khung đỏ), kể cả xe trắng cỡ lớn bị cắt một phần ở góc phải `r028.jpg` và hàng xe đỗ dưới bóng cây ở `r015.jpg`. Một khác biệt rõ giữa ảnh thật và ảnh mô phỏng CARLA là ảnh thật có ánh sáng ngược sáng, bóng đổ phức tạp và nhiều vật thể ở xa bị che khuất, trong khi ảnh CARLA có ánh sáng đồng đều, bề mặt sạch và bối cảnh đơn giản hơn.

## 3. Quá trình thử nghiệm

- `thu1` (30 thật + 200 synth): giả thuyết thêm 200 ảnh mô phỏng sẽ cải thiện AP50 trên ảnh thật. Kết quả tăng từ 44.9 lên 51.7 (+6.8), `person` tăng từ 25.0 lên 36.7. Quyết định thử giảm lượng synth ở lượt sau để so sánh.
- `thu2` (30 thật + 100 synth): giả thuyết giảm còn 100 ảnh synth sẽ giảm nhiễu domain gap. Kết quả đạt 49.2, thấp hơn `thu1`, nên giữ mức 200 synth cho lượt kế tiếp.
- `thu3` (30 thật + 200 synth + augmentation đơn giản `fliplr`, `hsv_v`, `scale`): giả thuyết augmentation đơn giản giúp tổng quát hóa tốt hơn. Kết quả tăng lên 53.8 (+8.9 so với `real_only`), xác nhận augmentation đơn giản có ích.
- `thu4` (30 thật + 200 synth + augmentation nâng cao `mosaic`, `offline` tạo 1 bản sao `hist` và `paste_person` trên synth): kết quả giảm còn 47.0 do nhân đôi ảnh synth làm loãng tỉ lệ ảnh thật. Xem `results/thu4_augmented.jpg`, phép chuyển màu `hist` áp lên ảnh mô phỏng ban đêm/mưa khiến mặt đường ướt bị cháy sáng loang xanh trắng và nhiễu hạt mạnh, làm vật thể khó nhận diện hơn.
- `thu5` (lặp ảnh thật 4 lần + lọc 100 synth ban ngày không mưa/sương `night=0, rain=0, fog=0` + aug đơn giản & nâng cao + `imgsz=640`, `800` bước, `freeze=0`): kết quả tăng lên 55.4. Quyết định bỏ bản sao offline trên synth ở lượt tiếp theo.
- `thu6` (giữ `thu5` nhưng bỏ `offline` trên synth): kết quả tiếp tục tăng lên 57.3 (+12.4), xác nhận giữ tỉ lệ ảnh thật cao giúp giảm lệch miền.
- `thu7` (lặp ảnh thật 6 lần + lọc 200 synth ban ngày không sương `night=0, fog=0` + aug đầy đủ + `offline` `paste_person` trên ảnh thật + `imgsz=640`, `1000` bước, `freeze=0`): đạt 59.1 (`car` 73.0, `person` 45.3). Xem `results/thu7_augmented.jpg` và `results/thu7_batch.jpg`, người được dán thêm lên ảnh thật ban ngày hiển thị rõ và giữ đúng tông màu nền (không bị cháy sáng như `thu4`), còn trong ảnh ghép `mosaic` của `thu7_batch.jpg` các vật thể và khung box `car`/`person` vẫn bám sát và rõ ràng.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 44.9 | 64.8 | 25.0 | 53.5 | 71.9 | 68.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 30.3 | 38.7 | 21.9 | 25.6 | 78.6 | 95.5 |
| thu7 | 180+200+30 | 1000 | 640 | 0 | 59.1 | 73.0 | 45.3 | 63.6 | 78.1 | 97.7 |
| thu6 | 120+100+0 | 800 | 640 | 0 | 57.3 | 71.4 | 43.2 | 59.7 | 78.6 | 100.0 |
| thu5 | 120+100+100 | 800 | 640 | 0 | 55.4 | 72.7 | 38.0 | 58.1 | 72.1 | 99.3 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 53.8 | 71.6 | 36.0 | 52.7 | 75.6 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 51.7 | 66.7 | 36.7 | 53.5 | 79.3 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 49.2 | 68.8 | 29.6 | 56.6 | 81.1 | 99.8 |
| thu4 | 30+200+200 | 400 | 480 | 10 | 47.0 | 65.7 | 28.3 | 47.3 | 70.9 | 99.8 |

Cấu hình được chọn là **`thu7`**, đạt AP50 thật **59.1**, tăng **+14.2 điểm AP50** so với baseline `real_only` (44.9), cải thiện mạnh cả lớp `car` (+8.2) lẫn `person` (+20.3). Một giới hạn quan trọng là toàn bộ 7 lượt thử đều được so sánh và chọn trên cùng một tập 24 ảnh `test_real` có kích thước nhỏ, nên điểm AP50 có thể dao động vài điểm do nhiễu lấy mẫu và dễ gặp hiện tượng chọn quá khớp vào chính 24 ảnh này khi đem đánh giá trên tập ảnh thật mới.