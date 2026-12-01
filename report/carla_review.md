# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh chập tối, đường ẩm phản chiếu đèn pha nhưng không thấy hạt mưa hay sương mù như S-01. Xe buýt nằm vuông góc chắn ngang vạch vàng đôi; `person #3` đi ngang trước thân xe buýt, đường vắng hoàn toàn không có xe khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`), box và mask ôm sát đúng vật (box buýt hơi rộng sang phải để bao gương chiếu hậu). Cả 2 nhãn đều rõ ràng nên giữ; không sót vật nào trong khung hình.
- Cần cải thiện kịch bản: Xoay góc xe buýt tự nhiên hơn (đỗ lề hoặc rẽ) thay vì nằm ngang vạch vàng đôi, thêm xe chạy xung quanh và đặt người đi bộ ló ra từ mép xe buýt để tạo che khuất.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường cạnh bức tường xám bên phải, mặt đường ướt nhưng không thấy mưa rơi rõ. Đuôi xe buýt đâm xuyên vào tán cây trên dải phân cách bên trái và xe đâm xuyên cây ở cuối xe, `person #3` đi phía trước đầu xe buýt, thiếu xe con phía trước theo S-01.
- Nhận xét nhãn: Có `bus #1` (`vis=0.94`, bị tán cây che một phần thân sau và có cây đâm xuyên xe) và `person #3` (`vis=1.00`). Mask tách được phần tán cây che trước xe buýt khá chính xác; cả 2 nhãn đều rõ nên giữ.
- Cần cải thiện kịch bản: Kiểm tra va chạm (collision) khi spawn xe buýt để tránh đâm xuyên cây/lề đường, đồng thời tăng mật độ phương tiện và hiệu ứng hạt mưa.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh ngã tư rộng có cột đèn giao thông và tòa nhà trắng phía sau, trời chập tối hơi mờ sương ở xa nhưng mưa không rõ. Xe buýt chắn ngang giữa giao lộ, `person #3` đi ngang giữa thân xe, không có xe cộ qua lại.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`), mask và box khớp vật thể, không sót nhãn. Cả 2 đối tượng có kích thước lớn và rõ nên giữ lại.
- Cần cải thiện kịch bản: Thêm các xe khác dừng chờ hoặc rẽ tại ngã tư đúng mật độ S-01, đa dạng hóa trang phục/dáng người đi bộ thay vì lặp lại cùng một model.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Bối cảnh gần tường bê tông và góc ngã tư, mặt đường ướt phản chiếu ánh đèn nhưng thiếu hạt mưa. Xe buýt nằm ngang đường, đuôi xe sát thân cây bên trái; có thêm 1 xe con ở phía xa bên phải, `person #3` đi gần đuôi xe buýt.
- Nhận xét nhãn: Có `bus #1` (`vis=0.93`, bị cành cây che góc trên trái), `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`). Mask và box cả 3 vật đều sát và chuẩn xác, nên giữ cả 3.
- Cần cải thiện kịch bản: Đưa `car #16` hoặc thêm xe vào làn gần phía trước hơn, đồng thời dịch người đi bộ ra sau/mép xe buýt để có ca che khuất một phần.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường phố khu nhà cao tầng và bồn hoa bên phải, camera đặt khá gần xe buýt. Xe buýt chắn ngang vạch vàng đôi, đầu xe chạm sát bồn hoa vỉa hè; `person #3` đi ngang giữa xe, phía sau gầm buýt lấp ló một phần rất nhỏ của xe con.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #4` (77×5 px, `vis=0.01`). Nên giữ buýt và người, **lọc bỏ** `car #4` vì chỉ là dải mảnh dưới gầm xe (`vis=0.01`), không đủ đặc trưng nhận diện.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_visibility`và `min_area` để loại nhãn gầm xe, đồng thời căn lại vị trí xe buýt không để sát bồn hoa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường cong có tòa nhà gạch đỏ bên phải và tường chắn bên trái, mặt đường ẩm nhưng không thấy mưa rơi hay sương mù rõ. Xe buýt chắn ngang ngã rẽ, `person #3` đi trước phần đầu xe, không có xe khác trong cảnh.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`), box và mask ôm khít vật thể, không sót nhãn. Cả 2 nhãn đều rõ ràng nên giữ.
- Cần cải thiện kịch bản: Bổ sung xe con phía trước theo S-01, tăng cường hiệu ứng mưa/sương và đặt thêm người đi bộ bị khuất một phần sau xe buýt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Giao lộ có tòa nhà đỏ bên phải và xe con màu xanh ở làn bên trái. Xe buýt chắn ngang làn giữa, `person #3` đi trước thân buýt; dưới gầm buýt lộ một phần bánh/gầm của xe con phía sau.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`), `car #12` (`vis=0.94`) và `car #7` (82×18 px, `vis=0.18`). Nên giữ 3 vật chính và **lọc bỏ** `car #7` vì chỉ thấy phần gầm mảnh dưới xe buýt (`vis=0.18`).
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_visibility`và `min_area` để loại nhãn gầm xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh trong hầm chui tường gạch trắng, ánh sáng đèn hầm sáng rõ làm mất cảm giác chập tối và hoàn toàn không thấy mưa hay sương mù (trái điều kiện ngoài trời S-01). Xe buýt chắn hết chiều ngang hầm, `person #3` đi gần đuôi buýt.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #2` (38×9 px, `vis=0.03` lấp ló dưới gầm đuôi buýt). Nên giữ buýt và người, **lọc bỏ** `car #2` vì quá nhỏ và bị che gần hết.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong hầm kín khỏi kịch bản thời tiết mưa/chập tối S-01 và áp dụng ngưỡng lọc `min_visibility`và `min_area` để loại nhãn gầm xe.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước dãy nhà trắng, nền đường ướt nhưng không thấy hạt mưa. Xe buýt nằm ngang chiếm trọn làn đường, đầu xe sát vỉa hè phải; `person #3` đi trước cửa trước buýt, không có phương tiện khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`), mask và box sát vật thể, không sót nhãn. Cả 2 nhãn đều chất lượng tốt nên giữ.
- Cần cải thiện kịch bản: Thêm xe cộ lưu thông xung quanh để đạt mật độ S-01 và điều chỉnh vị trí người đi bộ để tạo tình huống bất ngờ từ sau buýt.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong ngoại ô có nhà dân và bãi cỏ hai bên, trời tối nhưng sương mù và mặt đường gần như khô thoáng như không có mưa. Xe buýt đặt ngang đường ngay khúc cua, phần đầu sát bãi cỏ; `person #3` đi gần bánh sau buýt, không có xe khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`), box và mask chuẩn xác, không bị sót vật nào. Nên giữ cả 2 nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt nằm ngang trên đoạn đường cong hẹp thiếu tự nhiên; thêm người đi bộ bị khuất một phần. Bổ sung thêm vũng nước dưới đường hoặc mưa/sương.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường có tường gạch bên phải và cây lá vàng, ánh đèn đường hắt xuống mặt đường ẩm nhưng không rõ hạt mưa. Xe buýt chắn ngang đường, `person #3` đi ngay trước phần giữa xe, xung quanh hoàn toàn trống trải.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`), mask ôm sát người và xe buýt, không sót nhãn. Cả 2 đều rõ nên giữ.
- Cần cải thiện kịch bản: Bổ sung các xe con ở làn đối diện/phía trước đúng S-01, đổi góc xoay xe buýt và tăng độ đậm của mưa/sương.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Khu phố có tòa nhà nhiều tầng bên phải, camera gần xe buýt. Xe buýt chắn ngang vạch vàng đôi, `person #3` đi ngang bánh sau xe buýt, hoàn toàn thiếu các xe chạy tự do và xe con phía trước.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`), box và mask khớp chính xác, không sót vật thể. Cả 2 nhãn đều đạt chuẩn nên giữ.
- Cần cải thiện kịch bản: Thêm xe khác trong khung hình, đa dạng hóa nhân vật người đi bộ và đặt người dịch về phía sau/cạnh xe buýt để tạo che khuất.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường có tường chắn cao bên phải và dãy nhà phía xa bên trái, mặt đường ẩm có vạch mũi tên. Đầu xe buýt đâm sát tường chắn bên phải thiếu hợp lý; `person #3` đi phía trước buýt, phía sau bên trái có 2 xe con bị che khuất nhiều.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`), `car #17` (23×29 px, `vis=0.27` ở mép trái đuôi buýt) và `car #2` (80×6 px, `vis=0.03` dưới gầm). Nên giữ buýt, người và `car #17` (ca che khuất vừa phải), **lọc bỏ** `car #2` vì quá dẹt dưới gầm.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_visibility`và `min_area` để loại nhãn gầm xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Ngã ba có tường bê tông phía trước, mặt đường có các vũng nước phản chiếu ánh đèn nhưng hạt mưa không rõ và sương không rõ. Xe buýt chắn ngang phần lớn đường, bên phải có xe con đang chạy tới gần, `person #3` đi trước thân buýt.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97` cắt nhẹ ở mép phải ảnh). Mask và box cả 3 vật đều sát và sạch, nên giữ cả 3.
- Cần cải thiện kịch bản: Thêm người đi bộ phụ hoặc tạo tình huống người khuất sau xe buýt, tăng hiệu ứng mưa/sương để sát S-01.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Cảnh gần tường bê tông bên phải tương tự ảnh 02, thiếu mưa rơi và sương mù. Xe buýt nằm ngang vạch vàng đôi đang bị cột đâm xuyên cuối xe, `person #3` đi gần đầu xe buýt; đường vắng, không có xe khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`), box và mask ôm sát đối tượng, không sót nhãn. Nên giữ cả 2 nhãn.
- Cần cải thiện kịch bản: Giảm trùng lặp góc cảnh trên cùng đoạn tường bê tông, thêm xe lưu thông và chỉnh vị trí người đi bộ để có ca che khuất. Nên điều chỉnh vị trí xe buýt để không bị trường hợp đâm xuyên vật thể.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư có hàng rào cây xanh và ghế đá bên phải, trời tối ẩm nhưng không thấy mưa rơi. Xe buýt chắn ngang đường, có 2 người đi bộ: `person #3` đi ngang đầu buýt và `person #7` đứng trên vỉa hè bên phải, thiếu xe con phía trước.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`). Box và mask cả 3 vật rất sát và chính xác, nên giữ cả 3.
- Cần cải thiện kịch bản: Bổ sung xe cộ chạy tự do và để `person #7` hoặc người khác đứng khuất một phần sau đầu/đuôi xe buýt.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường có tường gạch thấp bên phải và cầu vượt phía xa bên trái, mặt đường ướt nhưng không rõ hạt mưa. Xe buýt nằm ngang vạch vàng đôi, `person #3` đi gần bánh sau buýt, không có phương tiện nào khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`), mask và box khớp sát vật thể, không sót nhãn. Nên giữ cả 2 nhãn.
- Cần cải thiện kịch bản: Thêm xe con phía trước và xe trên đường theo S-01, đổi tư thế/vị trí xe buýt tự nhiên hơn và tăng mưa/sương.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có hàng rào trắng và cây xanh bên phải, camera đặt hơi gần xe buýt. Xe buýt chắn ngang đường, `person #3` đi ngang phía trước cửa xe, không có xe con hay người đi bộ khác. Mặt đường khô thoáng không có mưa/sương.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`), box và mask chuẩn xác, không sót nhãn. Cả 2 nhãn đều rõ nên giữ.
- Cần cải thiện kịch bản: Tăng mật độ xe và người đi bộ trong cảnh, thay đổi góc đặt xe buýt và bổ sung hiệu ứng mưa/sương mù. Bổ sung thêm vũng nước dưới đường hoặc hạt mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có đèn tín hiệu giao thông đỏ ở hai bên và nhà gạch phía sau, mặt đường ẩm phản chiếu đèn nhưng không thấy hạt mưa. Xe buýt nằm ngang qua vạch dừng ngã tư, `person #3` đi trước thân buýt, đường vắng xe khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`), mask và box sát đúng vật thể, không sót nhãn. Cả 2 đối tượng rõ ràng nên giữ.
- Cần cải thiện kịch bản: Cho thêm xe dừng đèn đỏ hoặc chạy cắt ngang giao lộ đúng mật độ S-01, thêm người khuất sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt có nhiều trụ cột bên phải, ánh sáng khá sáng và mặt đường ẩm nhưng thiếu hạt mưa. Đầu xe buýt chạm sát trụ cầu bê tông bên phải, `person #3` đi trước bánh trước buýt, không có xe khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`). Box `bus #1` bị dôi nhẹ sang phải phần gương nhưng ôm sát phần nhìn thấy và tách được trụ cầu (không dính mask vào cột), nên giữ cả 2 nhãn.
- Cần cải thiện kịch bản: Tránh đặt xe buýt quá sát trụ cầu gây cảm giác va chạm, đồng thời thêm xe lưu thông dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư dưới cầu vượt, bên trái có xe con màu xanh đang bật đèn pha chiếu sáng mặt đường ẩm. Xe buýt chắn ngang vạch vàng đôi, `person #3` đi gần đuôi buýt; dưới gầm buýt lộ vài pixel của một xe con khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`), `car #4` (`vis=0.58`, bị đuôi buýt che một phần) và `car #2` (6×2 px, `vis=0.0`). Nên giữ buýt, người và `car #4` (ca che khuất tốt), **lọc bỏ** ngay `car #2` vì 6×2 px (`vis=0.0`) là nhiễu hoàn toàn.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_visibility`và `min_area` để loại nhãn gầm xe.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm chui có trụ tường bê tông lớn bên trái và tường gạch trắng bên phải, ánh sáng đèn hầm rõ nên không thấy mưa/sương như S-01. Đuôi xe buýt bị trụ tường trái che khuất một phần, `person #3` đi trước đầu buýt, không có xe khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.86`, mask tách rất chuẩn theo mép trụ tường) và `person #3` (`vis=1.00`). Cả 2 nhãn đều chính xác và là ca che khuất tốt nên giữ.
- Cần cải thiện kịch bản: Hạn chế spawn kịch bản mưa đêm trong hầm kín, bổ sung thêm xe chạy phía sau/trước trong làn hầm nếu giữ bối cảnh hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường dưới cầu vượt, bên trái có hàng cây và ghế đá, bên phải là tòa nhà kính, không thấy hạt mưa rơi. Xe buýt chắn ngang vạch vàng đôi, `person #3` đi ngang giữa thân buýt, đường vắng hoàn toàn.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`), mask và box khớp chính xác với vật thể, không sót nhãn. Nên giữ cả 2.
- Cần cải thiện kịch bản: Thêm xe cộ và người đi bộ khác để đạt mật độ S-01, điều chỉnh vị trí người đi bộ ra sát mép buýt để tạo ca che khuất.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm chui cong, có các vũng nước dưới đường nhưng không có hạt mưa/sương. Trụ cột bê tông lớn giữa hầm che khuất và cắt ngang thân xe buýt (`bus #1`) trông thiếu hợp lý về mặt không gian (cột đâm ngay trước trục sau); `person #3` đi trước trụ cột ngay trước thân xe buýt.
- Nhận xét nhãn: Có `bus #1` (`vis=0.66`, mask tách làm hai mảnh hai bên trụ cột nhưng gộp chung một box lớn hợp lệ) và `person #3` (`vis=1.00`). Nhãn đúng kỹ thuật và là ca che khuất mạnh, nên giữ để model học vật bị chia cắt.
- Cần cải thiện kịch bản: Kiểm tra vị trí spawn xe buýt tránh sát/xuyên trụ hầm và không nên dùng bối cảnh hầm cho kịch bản mưa S-01.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đường có vạch đi bộ qua đường rõ nét ngay phía trước, trời tối ẩm nhưng hạt mưa không rõ. Xe buýt nằm ngang sau vạch qua đường, `person #3` đi trước đầu buýt; phía sau đầu buýt bên phải có 1 xe con lộ nửa đầu, dưới gầm buýt có chấm nhỏ của xe khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`), `car #6` (`vis=0.46`, ca che khuất tốt) và `car #2` (3×3 px, `vis=0.0`). Nên giữ 3 vật chính và **lọc bỏ** `car #2` vì 3×3 px (`vis=0.0`) là điểm nhiễu.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_visibility`và `min_area` để loại nhãn gầm xe, đồng thời cho người đi bộ đi đúng trên vạch qua đường để tăng tính thực tế.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường dưới cầu vượt, mặt đường khô thoáng không có dấu hiệu mưa/sương. Xe buýt nằm ngang vạch vàng đôi, đầu xe sát lề phải; `person #3` đi trước thân buýt, phía xa bên trái dưới gầm cầu có một xe con rất nhỏ.
- Nhận xét nhãn: Có `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #4` (9×4 px, `vis=1.00`). Nên giữ buýt và người, **lọc bỏ** `car #4` vì kích thước 9×4 px quá nhỏ, mắt thường hầu như không phân biệt được là xe.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_visibility`và `min_area` để loại nhãn xe ở xa. Bổ sung thêm vũng nước dưới đường hoặc mưa/sương.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đường hẹp có mảng tường/dốc tối lớn bên trái và tường gạch bên phải, không thấy mưa rơi rõ. Đuôi xe buýt bị mảng tường tối bên trái che khuất khoảng 20%, `person #3` đi ngay sát phần đuôi buýt lộ ra, không có xe khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.80`) và `person #3` (`vis=1.00`), box và mask ôm sát phần nhìn thấy của cả hai vật, không sót nhãn. Cả 2 đều rõ nên giữ.
- Cần cải thiện kịch bản: Tăng ánh sáng hoặc đèn pha chiếu rõ vùng che khuất bên trái, thêm xe con phía trước theo S-01.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Giao lộ khu nhà cao tầng, mặt đường khô thoáng, không có vũng nước. Xe buýt chắn ngang vạch vàng đôi, có 2 người đi bộ: `person #3` đi ngang đầu buýt và `person #29` đi bộ trên vỉa hè sát mép phải, thiếu xe cộ khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`). Mask và box cả 3 vật rất sát và rõ ràng, nên giữ cả 3.
- Cần cải thiện kịch bản: Bổ sung xe con phía trước và xe chạy tự do đúng mật độ S-01, tạo thêm tình huống người bị che khuất một phần sau xe buýt. Bổ sung thêm vũng nước dưới đường hoặc mưa/sương.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu giao thông màu xanh bên trái, mặt đường khô thoáng, không có vũng nước. Xe buýt nằm ngang chắn giữa ngã tư, phần đầu sát cột đèn bên phải; `person #3` đi ngang trước bánh sau buýt, đường vắng xe khác.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`), box và mask khớp sát vật thể, không sót nhãn. Cả 2 nhãn đều tốt nên giữ.
- Cần cải thiện kịch bản: Thêm các phương tiện di chuyển qua ngã tư khi đèn xanh và đặt người đi bộ ló ra từ sau xe buýt. Bổ sung thêm vũng nước dưới đường hoặc mưa/sương.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đoạn đường cạnh bức tường xám cao bên phải (tương tự cảnh 02 và 15), mặt đường ẩm nhưng không thấy mưa rơi rõ. Xe buýt chắn ngang làn đường, `person #3` đi gần đầu buýt; dưới gầm đuôi buýt lộ dải mảnh của một xe con phía sau.
- Nhận xét nhãn: Có `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #2` (81×11 px, `vis=0.09`). Nên giữ buýt và người, **lọc bỏ** `car #2` vì chỉ là vệt gầm xe bị che 91%.
- Cần cải thiện kịch bản: Giảm lặp lại góc cảnh, áp dụng ngưỡng lọc `min_visibility`và `min_area` để loại nhãn gầm xe, và tăng hiệu ứng mưa/sương của S-01.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố cục xe buýt và người đi bộ quá đơn điệu, thiếu tự nhiên:** Cả 30/30 ảnh đều chỉ dùng 1 mẫu xe buýt (`bus #1`) nằm chắn gần như vuông góc giữa đường/vạch vàng đôi (nhiều ảnh đâm sát cây, tường, trụ cầu như `097fbf54.png`, `a126bc19.png`, `ba18d40f.png`) và 1 nhân vật `person #3` luôn đi bộ lộ toàn thân (`vis=1.0`) phía trước buýt — không có ca người bị che khuất bởi xe buýt như S-01 mô tả.
  2. **Thời tiết và mật độ giao thông chưa đạt S-01:** Mặt đường có độ ẩm/phản chiếu nhưng hạt mưa (mưa 42) và sương mù (sương 12) gần như không thấy rõ; phần lớn ảnh chỉ có 2–3 đối tượng và thiếu xe con phía trước, thậm chí có 4 ảnh sinh trong hầm chui (`40394169.png`, `aa16401a.png`, `ba18d40f.png`, `dc597ecd.png`) làm mất điều kiện ngoài trời.
  3. **Nhiễu nhãn do vật thể siêu nhỏ hoặc che khuất cực đoan:** Nhiều nhãn `car` chỉ lộ vài pixel dưới gầm xe buýt hoặc ở quá xa (`vis` từ `0.00` đến `0.09` như `2b359456.png`, `40394169.png`, `659549ba.png`, `a3cc7d29.png`, `cac46a37.png`, `f49a4e3a.png`; hoặc 9×4 px ở `d5f2d73a.png`), gây nhiễu nếu đưa thẳng vào huấn luyện.
- Tình huống còn thiếu: Người đi bộ (đặc biệt trẻ em) bất ngờ bước ra hoặc bị che khuất một nửa sau xe buýt; bối cảnh đường phố Việt Nam (ngõ hẹp, xe máy/xe đạp đông đúc giờ tan tầm); điều kiện thời tiết khắc nghiệt rõ nét (mưa lớn có vệt nước trên kính, sương mù dày, ngược sáng đèn pha ban đêm).
- Đề xuất kịch bản cho lần chạy sau:
  - **Đa dạng hóa vị trí & nhân vật:** Random góc/vị trí đỗ hoặc di chuyển của xe buýt (tránh cắt trụ/tường/cây bằng kiểm tra collision), dùng nhiều mẫu người đi bộ (gồm trẻ em) và đặt một số frame có người khuất 30–70% sau đầu/đuôi xe buýt; loại bỏ các spawn point trong hầm kín khỏi kịch bản mưa.
  - **Chỉnh thời tiết & mật độ:** Tăng `precipitation` (65–80) và `fog_density` (25–40) để hiệu ứng mưa/sương rõ trên ảnh RGB; đảm bảo luôn có xe con phía trước và thêm nhiều xe/người trong tầm nhìn camera (thay vì rải rác ngoài khung hình).
  - **Lọc hậu kỳ nhãn tự động:** Áp dụng ngưỡng lọc cứng `min_area >= 400 px²` (khoảng 20×20 px) và `min_visibility >= 0.30` để loại bỏ các box gầm xe và điểm ảnh nhiễu trước khi đóng gói dữ liệu train.
