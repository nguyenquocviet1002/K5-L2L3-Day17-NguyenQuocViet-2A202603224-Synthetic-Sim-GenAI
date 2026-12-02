# Ảnh sinh bằng AI

- Model / công cụ: `stable-diffusion-v1-5/stable-diffusion-v1-5` (chạy trên Google Colab T4 GPU, kích thước 768×432).
- Prompt (ghi các prompt đã dùng):
  - **G1:** `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - **G2:** `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - **G3:** `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - **G4:** `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - **G5:** `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: **25 ảnh** (5 ảnh/nhóm × 5 nhóm) · Số ảnh giữ lại: **23 ảnh** (đã loại 2 ảnh hỏng nặng: `g2_01.png` bị nhòe/biến dạng nặng và `g5_00.png` bị motion blur, biến dạng xe).
- Lỗi thường gặp ở ảnh AI:
  - **Biến dạng vật thể & hòa trộn chi tiết:** Ở cảnh đông đúc (G5), các xe ô tô và xe máy bị dính vào nhau, méo khung xe; một số người đi bộ/trẻ em có khuôn mặt hoặc dáng người chưa tự nhiên.
  - **Sai góc nhìn dashcam:** Nhóm G5 cho ra góc nhìn từ trên cao (high-angle) thay vì góc camera gắn trên xe ngang tầm mắt.
  - **Thiếu vật thể mục tiêu hoặc nhòe do ánh sáng:** Một số ảnh sương mù (G4) không có người hoặc xe để gán nhãn (`g4_00`, `g4_03`); ảnh đêm mưa (G2) dễ bị nhòe do ánh đèn phản chiếu.
  - **Artifact chữ rác:** Xuất hiện ký tự vô nghĩa ở góc ảnh hoặc trên biển hiệu/biển số xe.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** Bối cảnh Việt Nam chân thực và đa dạng hơn hẳn (ngõ hẹp, dây điện, cây xanh, nhà ống, đường sương mù, đêm mưa phản chiếu đèn neon); thể hiện được các tình huống mà lô CARLA thiếu như trẻ em, giờ tan tầm đông đúc, sương mù dày và mưa rơi rõ rệt.
  - **Kém:** Không có nhãn tự động (ground-truth box/mask/visibility) chính xác từng pixel như CARLA mà phải gán tay; cấu trúc vật lý của xe và người không ổn định (dễ biến dạng, sai góc nhìn) và không kiểm soát được chính xác vị trí/mức độ che khuất của từng đối tượng.
