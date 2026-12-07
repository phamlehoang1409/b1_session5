Phân tích lỗi: hàng chờ đặt xe tại sân bay

1. Chạy tay kịch bản với mã hiện tại
join YC01..YC04: hàng gồm YC01, YC02, YC03, YC04.
serve lần 1: hàng còn YC01, YC02, YC03, trả về YC04.
serve lần 2: hàng còn YC01, YC02, trả về YC03.
position của YC04: báo lỗi ValueError vì YC04 đã bị lấy ra khỏi hàng.
Thao tác làm sai thứ tự là serve dùng pop không tham số nên lấy người đến sau cùng ở cuối list thay vì lấy người đến trước ở đầu list.

2. serve đúng, Big-O, hàng 300 và 200.000 người
Nếu hàng rỗng thì trả về None, ngược lại gọi pop tại vị trí 0 để lấy yêu cầu đầu hàng.
Thao tác pop tại vị trí 0 có Big-O là O n vì phải dồn n trừ 1 phần tử còn lại sang trái.
Với hàng 300 người, mỗi lượt dời tối đa 299 tham chiếu nên chạy rất nhanh, không làm treo màn hình.
Với hàng 200.000 người, nếu phục vụ toàn bộ 200.000 lượt thì tổng chi phí lên tới O n bình phương, gây chậm rõ rệt; lúc đó nên dùng cấu trúc deque để thao tác đầu hàng đạt O 1.

3. position vì sao nhỏ hơn một và trường hợp mã không có
Hàm index trả về chỉ số list đếm từ 0, trong khi số thứ tự cho người dùng đếm từ 1 nên nhỏ hơn thực tế 1 đơn vị; cần cộng thêm 1.
Khi mã không có trong hàng, index gây lỗi ValueError; cần bắt ValueError để trả về None.

4. cancel
cancel dùng remove nên sẽ báo lỗi ValueError khi mã không tồn tại trong hàng.
Sửa bằng cách đặt remove trong khối try và bắt ValueError để trả về False, nếu xóa thành công thì trả True.

5. Số phần tử phải xét trong trường hợp xấu nhất
Trong trường hợp xấu nhất khi mã không có hoặc nằm ở cuối hàng, position xét đủ n phần tử, còn cancel xét đủ n phần tử khi tìm hoặc dời tối đa n trừ 1 phần tử khi xóa ở đầu hàng; cả hai đều là O n.

6. Bộ dữ liệu thử
Hàng rỗng: serve mong đợi None, position mong đợi None, cancel mong đợi False; sau sửa đều đúng.
Hủy mã không có YC09 trong YC01, YC02: cancel mong đợi False và size là 2; sau sửa đều đúng.
Mã đứng đầu YC01 trong YC01, YC02, YC03: position mong đợi 1, serve mong đợi YC01; sau sửa đều đúng.
Mã đứng cuối YC03 trong YC01, YC02, YC03: position mong đợi 3, cancel mong đợi True và hàng còn YC01, YC02; sau sửa đều đúng.
