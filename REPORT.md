# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603334
Link fork GitHub: https://github.com/Tsukito235711/K5-L2B-Lab-Day18-LeHoangDuc-2A202603334-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): google colab GPU T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.


Tôi rà nhãn do YOLO26x gán sẵn cho hai tập ảnh thật. Ở `test_real` (24 ảnh), nhãn gán sẵn có 143 box; sau khi rà tôi giữ nguyên 135 box, chỉnh 2, thêm 4 và xóa 6, còn 141 box (107 car, 34 person). Ở `real_train` (30 ảnh), nhãn gán sẵn có 177 box; tôi giữ nguyên 143, chỉnh 0, thêm 6 và xóa 34, còn 149 box (135 car, 14 person). Lỗi gán nhãn phổ biến nhất là điền box car cho khung xe của mình, ví dụ ở ảnh r054, nơi tôi đã xóa 2 box. Số box xóa ở tập train lớn vì cứ vài ảnh lại có 1 ảnh gán cho khung kính xe đang lái. Một trường hợp khó quyết định là ảnh r058, vì người bị làm mờ thân trên; tôi chọn giữ box vì tôi vẫn xác định đó là người
## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.



Model chỉ train trên 448 ảnh mô phỏng đạt AP50 99.8 trên ảnh mô phỏng nhưng chỉ 34.8 trên ảnh thật, tức khoảng cách 65.0 điểm. Chênh lệch này lệch một chiều: model chỉ train trên ảnh thật vẫn đạt 81.8 trên ảnh mô phỏng. Recall của `synth_only` chỉ 26.2 trong khi precision lên 90.2, nghĩa là model ít báo sai nhưng bỏ sót nhiều vật. Trong `results/synth_only_misses.jpg`, ở ảnh r028, hàng xe nhỏ ở xa gần như bị bỏ sót hết và chiếc xe con trắng lớn ở mép phải chỉ được tìm ra một phần.

Domain gap (điểm AP50): 65.0

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 54.5 | 63.0 | 45.9 | 81.8 |
| synth_only | 34.8 | 43.7 | 25.9 | 99.8 |



## 3. Quá trình thử nghiệm


Tất cả các lượt dùng 30 ảnh thật (lặp một lần), 400 bước, imgsz 480, freeze 10 và seed mặc định 0; tôi không lọc ảnh mô phỏng theo ngày đêm, mưa hay sương, chỉ đổi số lượng. Ở lượt `thu1`, giả thuyết là thêm 200 ảnh mô phỏng sẽ giúp model thấy nhiều vật hơn; kết quả AP50 thật là 54.5, bằng đúng `real_only`, với car tăng nhẹ lên 64.6 còn person giảm xuống 44.5. Tôi cho rằng 200 ảnh mô phỏng lấn át 30 ảnh thật, nên ở lượt `thu2` tôi giảm xuống 100 ảnh; AP50 thật tăng lên 60.7 (car 65.0, person 56.4), nên tôi lấy 100 ảnh làm cấu hình cơ sở cho các lượt sau. Ở `thu3` tôi thêm lật ngang (`fliplr` 0.5) để xem biến đổi hình học đơn giản có giúp không; AP50 là 60.4, car tăng lên 68.5 nhưng person giảm xuống 52.3, nên tôi không giữ. Ảnh `results/thu3_batch.jpg` cho thấy ảnh lật ngang và box vẫn bám đúng vật. Ở `thu4` tôi thêm mosaic (`mosaic` 1.0) để xem việc ghép ảnh có giúp nhận ra vật nhỏ không; AP50 là 60.5, car giảm còn 63.6 và person tăng lên 57.3, và vài epoch cuối mosaic tự tắt do `close_mosaic`. Ảnh `results/thu4_batch.jpg` cho thấy mỗi ảnh là ô ghép bốn ảnh, vật thể bị cắt và thu nhỏ, box vẫn đúng chỗ. Cả hai lượt augmentation không vượt `thu2`, nên tôi giữ `thu2` làm cấu hình tốt nhất.

## 4. Kết quả và kết luận



| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 54.5 | 63.0 | 45.9 | 53.9 | 73.1 | 81.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 34.8 | 43.7 | 25.9 | 26.2 | 90.2 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 60.7 | 65.0 | 56.4 | 54.6 | 77.0 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 60.5 | 63.6 | 57.3 | 54.6 | 77.8 | 99.5 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 60.4 | 68.5 | 52.3 | 56.0 | 77.5 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 54.5 | 64.6 | 44.5 | 50.4 | 77.2 | 99.8 |

Tôi chọn cấu hình `thu2` (30 ảnh thật cộng 100 ảnh mô phỏng, không augmentation), vì có AP50 thật cao nhất là 60.7, hơn `real_only` 6.2 điểm; mức tăng đến chủ yếu từ person (từ 45.9 lên 56.4), còn car tăng 2.0 điểm. Giới hạn của việc chọn là tôi so và chọn cấu hình trên chính 24 ảnh thật dùng để đánh giá, nên con số 60.7 có thể hơi lạc quan hơn so với ảnh mới. Tập này chỉ có 34 box person, và `thu2`, `thu3`, `thu4` chỉ cách nhau tối đa 0.3 điểm, nên không thể kết luận phép augmentation nào tốt hơn.
