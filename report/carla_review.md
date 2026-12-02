# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ảnh chập tối, mặt đường hơi ẩm nhưng không thấy vệt mưa rơi hay sương mù rõ như S-01 (mưa 42, sương 12). Xe buýt Fuso Rosa nằm ngang giữa đường, người đi bộ mặc đồ vàng nâu băng qua trước mũi xe buýt; không có xe con phía trước hay giao thông xung quanh.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có box và mask bám sát vật thể, không sót nhãn.
- Cần cải thiện kịch bản: Tăng hiệu ứng hạt mưa rơi và sương mù (fog/rain particles) để rõ thời tiết xấu; thêm xe chạy tự do và đổi trang phục/tư thế người đi bộ.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Chập tối, mặt đường ướt phản chiếu đèn đường nhưng thiếu vệt mưa rơi. Lỗi bố cục nặng: đuôi xe buýt đâm xuyên vào thân cây trên vỉa hè bên trái; người đi bộ đang đi sát đầu xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.94, bị cây che nhẹ) và `person #3` (vis=1.00) được gán nhãn sát, đúng lớp.
- Cần cải thiện kịch bản: Kiểm tra va chạm (collision check) khi spawn xe buýt để không đè lên cây/vỉa hè; giữ khoảng cách an toàn với vật cản ven đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Khung cảnh ngã tư chập tối, mặt đường ẩm. Xe buýt nằm ngang đường, người đi bộ băng qua ngay giữa thân xe; không có xe khác hay người đi bộ phụ nào khác xuất hiện.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có box và mask chính xác, không có nhãn thừa hay thiếu.
- Cần cải thiện kịch bản: Bổ sung thêm xe con phía trước và các phương tiện/người đi bộ khác (S-01 yêu cầu tối đa 40 xe, 20 người) để tăng độ thực tế của ngã tư.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Chập tối, đường hơi ướt. Xe buýt đỗ chắn ngang từ vỉa hè trái sang lòng đường, người đi bộ ở phía sau xe buýt gần bánh sau; bên phải phía xa có thêm một xe con màu đỏ chạy ngang qua.
- Nhận xét nhãn: `bus #1` (vis=0.93), `person #3` (vis=1.00) và `car #16` (vis=1.00) đều có box và mask sát vật thể.
- Cần cải thiện kịch bản: Điều chỉnh vị trí xe buýt không leo lên vỉa hè trái; bổ sung thêm người đi bộ khuất một phần sau xe buýt để đúng kịch bản S-01.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Chập tối, mặt đường ẩm, không thấy mưa rơi. Xe buýt nằm ngang đường với phần đầu sát bồn hoa trên vỉa hè phải, người đi bộ đi ngang trước thân xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) chuẩn; tuy nhiên xuất hiện nhãn `car #4` (vis=0.01) chỉ là một dải pixel cực nhỏ dưới gầm xe buýt, nên lọc bỏ nhãn visibility quá thấp này.
- Cần cải thiện kịch bản: Lọc bỏ các ground-truth box có visibility < 0.05–0.10 khi xuất nhãn; kiểm tra vị trí spawn xe buýt tránh sát mép bồn hoa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Chập tối, đường ẩm nhẹ, thiếu mưa rơi. Xe buýt nằm ngang đường trước khu nhà, người đi bộ mặc đồ vàng nâu quen thuộc băng qua trước xe buýt; không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có box và mask bám sát, không sót nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa ngoại hình/trang phục người đi bộ (hiện lặp lại đúng 1 nhân vật) và thêm mật độ xe cộ xung quanh.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Chập tối, mặt đường ẩm. Xe buýt chắn ngang đường (đuôi xe hơi đè lên vỉa hè trái), người đi bộ đi trước xe buýt; bên trái có một xe con màu xanh đậm đang chạy tới.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #12` (vis=0.94) gán tốt. Có nhãn `car #7` (vis=0.18) lộ phần gầm/đèn dưới gầm xe buýt — có thể giữ làm ca che khuất nặng hoặc lọc tùy ngưỡng.
- Cần cải thiện kịch bản: Tránh để đuôi xe buýt đè vỉa hè trái; tăng hiệu ứng mưa và sương mù cho đúng thông số S-01.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh trong hầm chui/đường hầm, ánh sáng đèn hầm phản chiếu mạnh xuống mặt đường ướt. Xe buýt nằm ngang gần như bít toàn bộ lòng hầm từ cột trái sang tường phải, người đi bộ đi ở phía trái.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) gán sát. Có nhãn `car #2` (vis=0.03) lộ một khe nhỏ dưới gầm đuôi xe buýt, nên lọc bỏ.
- Cần cải thiện kịch bản: Hạn chế spawn kịch bản S-01 trong hầm hẹp vì xe buýt chắn ngang phi thực tế; lọc bỏ nhãn có visibility < 0.05.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Chập tối, đường ẩm, không thấy mưa. Xe buýt nằm ngang đường trước dãy nhà trắng, đầu xe hơi lấn lên vỉa hè phải; người đi bộ băng qua trước xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có box và mask chính xác, không có vật thể bị sót.
- Cần cải thiện kịch bản: Căn chỉnh lại vị trí xe buýt nằm gọn trong lòng đường, thêm xe con phía trước và người đi bộ phụ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Chập tối, đoạn đường cong khu dân cư, mặt đường hơi ẩm. Đầu xe buýt lao lên bãi cỏ ven đường bên phải, người đi bộ đi ngang qua phần thân sau xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có box và mask sát vật thể.
- Cần cải thiện kịch bản: Ràng buộc vị trí spawn xe buýt chỉ nằm trên mặt đường nhựa, tránh lao lên lề cỏ; bổ sung thêm xe chạy tự do.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Chập tối, mặt đường ẩm có phản chiếu đèn đường nhưng không thấy mưa rơi. Xe buýt nằm ngang đường trước hàng rào gạch, người đi bộ băng qua trước thân xe; không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có box và mask bám sát, không sót nhãn.
- Cần cải thiện kịch bản: Tăng hiệu ứng mưa và sương mù để đúng thông số S-01; bổ sung thêm xe con phía trước và người đi bộ phụ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Chập tối, đường ẩm nhẹ. Xe buýt chắn ngang đường trước tòa nhà chung cư, người đi bộ đi ngang qua phần bánh sau xe buýt; thiếu giao thông xung quanh.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) được gán nhãn chuẩn xác, không có nhãn thừa.
- Cần cải thiện kịch bản: Thay đổi vị trí người đi bộ (thêm ca ló ra từ phía trước/sau xe buýt) và tăng mật độ xe chạy tự do.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Chập tối, đường ướt phản chiếu đèn pha xe buýt chiếu thẳng vào tường bên phải. Đầu xe buýt đâm sát vào bức tường, người đi bộ đi ngang trước thân xe; phía sau bên trái có 1 xe con bị khuất gần hết.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) chuẩn; `car #17` (vis=0.27) ở rìa trái xe buýt nên giữ làm ca che khuất, còn `car #7` (vis=0.02) dưới gầm xe buýt quá nhỏ nên lọc bỏ.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách với tường bên phải khi spawn xe buýt; lọc bỏ nhãn có visibility < 0.05.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Chập tối, đường ẩm. Xe buýt nằm ngang đường (đuôi xe hơi chạm vỉa hè trái), người đi bộ đi trước thân xe; bên phải phía xa có một xe con màu đỏ chạy tới.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #14` (vis=0.97) đều có box và mask chính xác, không sót nhãn.
- Cần cải thiện kịch bản: Căn chỉnh xe buýt không chạm vỉa hè trái; bổ sung thêm hiệu ứng mưa rơi để đúng kịch bản đêm mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Chập tối, đường ẩm. Xe buýt nằm ngang đường (bánh sau đè lên vỉa hè/dải phân cách trái), người đi bộ đi sát đầu xe buýt; không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) gán sát, đúng lớp.
- Cần cải thiện kịch bản: Ràng buộc xe buýt nằm gọn trong làn đường, không đè lên dải phân cách/vỉa hè; thêm người đi bộ thứ hai khuất sau xe buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Chập tối, đường ẩm. Xe buýt chắn ngang đường, có 2 người đi bộ: người chính mặc đồ vàng nâu đi trước đầu xe buýt và một phụ nữ mặc áo xanh đứng trên vỉa hè phải.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00) và `person #7` (vis=1.00) đều được gán box và mask rất sát, đầy đủ.
- Cần cải thiện kịch bản: Bổ sung thêm nhiều khung hình có từ 2 người đi bộ trở lên (nhất là người khuất một phần sau xe buýt) và thêm xe cộ xung quanh.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Chập tối, đường ẩm, không thấy mưa rơi. Xe buýt nằm ngang đường trước hàng rào gạch, người đi bộ đi ngang qua phần bánh sau xe buýt; bối cảnh rất giống ảnh 11.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có box và mask chuẩn xác.
- Cần cải thiện kịch bản: Tăng sự đa dạng góc quay/vị trí trên bản đồ để tránh lặp nền cảnh; thêm xe con phía trước.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Chập tối, đường ẩm. Đuôi xe buýt lấn lên vỉa hè bên trái, người đi bộ băng qua trước thân xe; không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) gán sát, không có nhãn thừa/thiếu.
- Cần cải thiện kịch bản: Kiểm tra lề đường khi đặt xe buýt để không leo vỉa hè; tăng hiệu ứng mưa và sương mù.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu giao thông, chập tối, mặt đường hơi ướt. Xe buýt nằm ngang giữa ngã tư, người đi bộ băng qua trước thân xe; không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có box và mask bám sát vật thể.
- Cần cải thiện kịch bản: Tận dụng bối cảnh ngã tư để thêm xe cộ dừng đèn đỏ hoặc chạy cắt ngang, tăng độ phức tạp đúng với S-01.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Khung cảnh dưới gầm cầu vượt, chập tối, đường ẩm. Đầu xe buýt đâm sát vào trụ cầu bê tông bên phải, người đi bộ đi ngang trước đầu xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) được gán nhãn chính xác, sát vật thể.
- Cần cải thiện kịch bản: Tránh đặt xe buýt đâm sát trụ cầu bên phải; kiểm tra va chạm với kết cấu hạ tầng trước khi lưu frame.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư chập tối, đường ẩm, không thấy mưa rơi. Xe buýt nằm ngang đường, người đi bộ ở phía sau xe buýt gần đuôi xe; bên trái có một xe con màu xanh đậm đang chạy tới.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00) và `car #4` (vis=0.58) chuẩn xác. Có nhãn `car #2` (vis=0.00) chỉ là vài pixel nhiễu dưới gầm xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ tuyệt đối các nhãn có visibility = 0.00–0.05; tăng hiệu ứng mưa rơi để đúng kịch bản S-01.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bối cảnh trong hầm đường bộ, ánh sáng đèn hầm phản chiếu xuống mặt đường. Đuôi xe buýt bị cột bê tông lớn bên trái che khuất một phần, người đi bộ đi trước đầu xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.86, bị cột che) và `person #3` (vis=1.00) được gán box và mask bám sát phần nhìn thấy.
- Cần cải thiện kịch bản: Hạn chế spawn trong hầm hẹp; nếu giữ bối cảnh hầm cần đảm bảo xe buýt không chắn kín toàn bộ làn đường một cách phi thực tế.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Khung cảnh dưới cầu vượt, chập tối, đường ẩm. Xe buýt nằm ngang đường với phần đầu hơi lấn lên vỉa hè phải, người đi bộ băng qua trước thân xe; không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có box và mask chính xác, không sót nhãn.
- Cần cải thiện kịch bản: Căn chỉnh xe buýt không lấn vỉa hè phải; bổ sung thêm xe con phía trước và người đi bộ phụ.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi va chạm nghiêm trọng trong hầm: xe buýt đâm xuyên thẳng qua cột bê tông lớn giữa hầm, người đi bộ đứng ngay sát cột tối om rất khó nhìn.
- Nhận xét nhãn: `bus #1` (vis=0.66, bị cột cắt đôi) và `person #3` (vis=1.00) vẫn được gán nhãn nhưng đây là frame lỗi vật lý nặng, nên loại bỏ khỏi tập dữ liệu.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm (collision/overlap check) với tĩnh vật như cột hầm trước khi chụp frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đêm tối hơn các ảnh khác, có vạch qua đường cho người đi bộ. Người chính băng qua trước đầu xe buýt; phía sau bên phải có 1 xe con màu đỏ ló đầu ra từ sau xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #6` (vis=0.46) gán tốt. Có nhãn `car #2` (vis=0.00) là 1 điểm pixel dưới gầm xe buýt, cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ nhãn visibility = 0.00; tăng thêm các frame có vạch qua đường như ảnh này vì rất đúng ngữ cảnh S-01.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới gầm cầu vượt, chập tối, đường ẩm. Xe buýt nằm ngang đường (đầu xe hơi chạm vỉa hè phải), người đi bộ đi trước thân xe; phía xa bên trái có 1 xe con rất nhỏ.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) chuẩn; `car #4` (vis=1.00) ở rất xa, kích thước quá nhỏ (chỉ vài pixel), nên cân nhắc lọc theo ngưỡng diện tích tối thiểu.
- Cần cải thiện kịch bản: Lọc bỏ các box có kích thước quá nhỏ (< 15–20 px); kiểm tra vị trí đầu xe buýt tránh chạm vỉa hè.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Góc đường tối, bức tường lớn bên trái che khuất phần đuôi xe buýt, người đi bộ đứng trong vùng tối gần đuôi xe nên tương phản rất thấp.
- Nhận xét nhãn: `bus #1` (vis=0.80) và `person #3` (vis=1.00) gán sát phần nhìn thấy, không sót nhãn.
- Cần cải thiện kịch bản: Tránh để đuôi xe buýt đâm sát vào tường bên trái; giữ lại một số ca thiếu sáng nhưng cần đảm bảo bố cục hợp lý.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Chập tối, đường ẩm. Xe buýt nằm ngang đường, có 2 người đi bộ: người chính mặc đồ vàng nâu đi trước đầu xe buýt và một người đàn ông mặc áo sơ mi kẻ đứng trên vỉa hè phải.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00) và `person #29` (vis=1.00) đều được gán box và mask chính xác, đầy đủ.
- Cần cải thiện kịch bản: Tăng cường các frame có nhiều người đi bộ với trang phục đa dạng như ảnh này; thêm xe con phía trước.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư chập tối, đường ẩm. Xe buýt nằm ngang đường, đầu xe sát cột đèn tín hiệu trên vỉa hè phải; người đi bộ đi trước thân sau xe buýt, không có xe khác.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) có box và mask bám sát vật thể.
- Cần cải thiện kịch bản: Đặt xe buýt cách cột đèn tín hiệu một khoảng an toàn; thêm xe cộ di chuyển qua ngã tư.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Chập tối, đường ẩm, đèn pha xe buýt chiếu thẳng vào tường bên phải vì đầu xe đâm sát tường. Người đi bộ băng qua trước đầu xe buýt; có 1 xe con bị che khuất gần hết dưới gầm đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (vis=1.00) chuẩn; `car #2` (vis=0.09) chỉ lộ một dải bánh/gầm nhỏ dưới đuôi xe buýt, nên lọc bỏ.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách với tường bên phải khi spawn xe buýt; lọc bỏ nhãn có visibility < 0.10.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Lỗi đặt xe buýt (va chạm/lấn lề):** Xe buýt thường xuyên đè lên vỉa hè, lề cỏ, đâm sát tường hoặc thậm chí đâm xuyên cây (ảnh 02) và cột hầm (ảnh 24).
  2. **Thiếu hiệu ứng thời tiết & mật độ giao thông:** Dù kịch bản S-01 yêu cầu mưa 42, sương 12, tối đa 40 xe và 20 người, đa số ảnh chỉ thấy mặt đường hơi ẩm (không có vệt mưa rơi hay sương mù rõ), rất ít xe khác và hầu như chỉ lặp lại đúng 1 nhân vật người đi bộ mặc đồ vàng nâu.
  3. **Nhiễu nhãn visibility cực thấp:** Nhiều ảnh xuất hiện box `car` bị xe buýt che gần như hoàn toàn (`vis=0.00` đến `0.09`, chỉ lộ vài pixel dưới gầm) hoặc xe quá xa (< 15 px).
- Tình huống còn thiếu:
  - Người đi bộ **khuất một phần sau xe buýt** (ló đầu hoặc nửa người ra) — đây là ca cốt lõi của S-01 nhưng hầu hết ảnh lại để người đi bộ lộ 100% phía trước xe buýt.
  - Xe con chạy phía trước xe buýt và mật độ giao thông đông đúc vào giờ chập tối/đêm mưa.
  - Sự đa dạng về ngoại hình, độ tuổi (như trẻ em), tư thế của người đi bộ và góc nhìn đường phố thực tế.
- Đề xuất kịch bản cho lần chạy sau:
  - Thêm bước **collision & road-bound check** khi spawn xe buýt để đảm bảo xe nằm hoàn toàn trên lòng đường, không đâm xuyên cột/cây/tường và không đặt trong hầm hẹp.
  - Bật **hạt mưa rơi (rain particles)** và tăng **fog density** để thể hiện đúng thời tiết đêm mưa; tăng số lượng xe chạy tự do và đa dạng hóa model người đi bộ.
  - Lọc bỏ ground-truth box có `visibility < 0.10` hoặc kích thước dưới `20×20 px` khi xuất nhãn; điều chỉnh timing/vị trí để có nhiều frame người đi bộ vừa ló ra từ sau xe buýt.
