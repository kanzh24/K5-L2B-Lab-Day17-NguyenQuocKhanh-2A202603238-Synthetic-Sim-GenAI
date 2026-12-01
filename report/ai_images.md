# Ảnh sinh bằng AI

- Model / công cụ: `stable-diffusion-v1-5/stable-diffusion-v1-5` chạy qua thư viện `diffusers` trên Google Colab (T4 GPU), kích thước `768×432`, `num_inference_steps=30`, `guidance_scale=7.5` (tuân thủ giấy phép CreativeML OpenRAIL-M).
- Prompt (ghi các prompt đã dùng):
  - **Negative prompt chung:** `blurry, distorted, deformed face, extra limbs, mutated, cartoon, anime, illustration, 3d render, painting, watermark, text, aerial view, top-down view`
  - **G1 (Trẻ em xuất hiện từ sau xe buýt đang đỗ):** `realistic dashcam photo from car windshield, Vietnamese residential street, child stepping out from behind a parked bus, daytime, clear view`
  - **G2 (Đêm mưa, người băng qua đường):** `realistic dashcam photo from car windshield, Hanoi street at night, heavy rain, pedestrian crossing the road, wet asphalt reflections, car headlights`
  - **G3 (Ngõ hẹp ban ngày, nhiều người và xe đỗ):** `realistic dashcam photo from car windshield, narrow Vietnamese alley, parked cars on roadside, people walking, daytime, urban street`
  - **G4 (Sương mù hoặc ngược sáng):** `realistic dashcam photo from car windshield, Vietnamese road in dense fog, bus and cars ahead, person standing on roadside, low visibility`
  - **G5 (Giờ tan tầm đông đúc):** `realistic dashcam photo from car windshield, crowded Vietnamese city street at rush hour, city buses, cars, pedestrians, motorbikes`
- Số ảnh sinh ra: 35 ảnh (7 ảnh/nhóm).            Số ảnh giữ lại: 27 ảnh (`g1`: 6, `g2`: 5, `g3`: 7, `g4`: 4, `g5`: 5); đã loại bỏ 8 ảnh (`g1_05.png`, `g2_01.png`, `g2_04.png`, `g4_01.png`, `g4_03.png`, `g4_04.png`, `g5_02.png`, `g5_03.png`). Tổng cộng đã gán 94 bounding box (`car`: 60, `person`: 26, `bus`: 8) trong `ai_images/boxes.xml`.
- Lỗi thường gặp ở ảnh AI:
  - **Biến dạng người và chi thể:** Ở một số ảnh, người đi bộ/trẻ em bị méo mặt, thừa hoặc cụt chi, thậm chí xuất hiện khối dị dạng không rõ hình thù (ví dụ khối đỏ–đen cạnh bánh sau xe buýt ở `g1_05.png` nên phải loại bỏ); hoặc tư thế/phương tiện bị sinh lạ (như người ở `g4_06.png` trông giống đang ngồi trên xe lăn).
  - **Vật thể dính/hòa lẫn vào nền hoặc biến dạng xe:** Thân cây nối liền vào xe (`g4_06.png`), người ngồi xe máy dính liền vào yên/khung xe trong cảnh đông (`g5_04.png`, `g5_06.png`, `g5_07.png`), đầu/đuôi ô tô bị méo hình học nặng (như 2 xe ở góc ngoài bên phải ảnh `g5_07.png` bị dị dạng nên không đánh box).
  - **Chữ và biển số bị nhiễu:** Biển số xe và bảng hiệu ven đường bị bóp méo thành ký tự vô nghĩa.
  - **Thiếu kiểm soát đủ vật thể theo prompt:** Khi prompt yêu cầu nhiều đối tượng cùng lúc (như G4 gồm xe buýt, ô tô và người), model thường chỉ sinh được 1–2 đối tượng nổi bật hoặc bỏ sót lớp `bus`.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn CARLA:** Bối cảnh đường phố, cây cối, nhà cửa, xe máy và mật độ giao thông gần với thực tế Việt Nam hơn; hiệu ứng thời tiết (sương mù dày ở G4, ánh đèn phản chiếu đêm mưa ở G2) tự nhiên và đa dạng hơn; dễ tạo nhanh các tình huống hiếm (ngõ hẹp, giờ tan tầm) chỉ bằng cách sửa prompt.
  - **Kém CARLA:** Không có nhãn tự động (bounding box, instance/semantic mask, visibility) nên phải tốn công gán nhãn thủ công và dễ sai sót ở cảnh đông; hay phát sinh lỗi giải phẫu/hình học; khó kiểm soát chính xác vị trí, góc độ, khoảng cách hay tái lập cùng một kịch bản với tham số vật lý cố định như mô phỏng CARLA.
