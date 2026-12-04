1. batch / 2 ra kiểu gì và cách chia đôi làm tròn lên không mất đơn

code cũ dùng batch / 2 nên kết quả ra số thực float, vì vậy mới có mấy số lẻ như 312.5 hay 488.28125. lô đơn lẻ như vậy thì ở kho không biết in phiếu kiểu gì.
để chia đôi mà phần lớn hơn nhận thêm 1 đơn khi số lẻ, vẫn là số nguyên và không mất đơn nào thì mình dùng:
batch = (batch + 1) // 2
thử với 625 đơn: (625 + 1) // 2 = 313, phần còn lại là 625 - 313 = 312. cộng lại vẫn đủ 625 đơn và đều là số nguyên.

2. chạy tay batch >= capacity với 1.000 đơn, sức chứa 500

mình thử chạy tay theo nhánh lô lớn nhất (batch + 1) // 2:
- lúc đầu: batch = 1000, splits = 0. 1000 >= 500 đúng -> chia lần 1, lô lớn nhất còn 500, splits = 1.
- lượt 2: batch = 500. lô đã bằng 500 rồi nhưng điều kiện vẫn là >= nên 500 >= 500 vẫn đúng -> bị chia thêm lần 2, còn 250, splits = 2.
- lượt 3: batch = 250. 250 >= 500 sai -> dừng.
bị chia thừa 1 lần là do dấu = trong >=. lô bằng 500 là đạt rồi, chia tiếp làm gì. đổi thành while batch > capacity: thì tới 500 nó dừng luôn.

3. khi capacity = 0 thì sao và cần kiểm tra gì trước vòng lặp

thử với n_orders = 100, capacity = 0:
- trước vòng lặp: batch = 100, splits = 0
- lượt 1: batch = 50, splits = 1
- lượt 2: batch = 25, splits = 2
- lượt 3: batch = 13, splits = 3
- ...rồi chia tiếp tới khi chạm batch = 1.
dùng / hay // thì bắt đầu từ số dương, batch vẫn lớn hơn 0 (dùng // thì đứng ở 1, dùng / thì nhỏ dần về 0.0), trong khi capacity = 0. vậy nên điều kiện luôn đúng, vòng lặp chạy mãi không dừng.
trước vòng lặp cần kiểm tra if capacity <= 0: return None để gặp cấu hình lỗi là trả về None luôn.

4. số lần chia đôi khi tăng số đơn (capacity = 500)

- 1.000 đơn: chia 1 lần, lô lớn nhất 500
- 10.000 đơn: chia 5 lần, lô lớn nhất 313
- 100.000 đơn: chia 8 lần, lô lớn nhất 391
- 1.000.000 đơn: chia 11 lần, lô lớn nhất 489
cứ mỗi lần n tăng gấp 10 lần thì số lần chia chỉ tăng thêm khoảng 3 lần.

5. vì sao là O(log n) chứ không phải O(n), và không cần ghi cơ số log

mỗi lần chia đôi số đơn thì nó giảm rất nhanh, không phải giảm từng đơn một như O(n). lên tới cả triệu đơn cũng chỉ chia khoảng chục lần là xuống dưới capacity, nên độ phức tạp theo n là O(log n).
không cần ghi cơ số của log vì đổi cơ số nào thì cũng chỉ nhân thêm một hằng số, mà Big-O thì bỏ qua hằng số.

6. ước lượng và kiểm chứng với 8.000.000 đơn (capacity = 500)

8.000.000 gấp 8 lần 1.000.000. 1.000.000 chia 11 lần rồi, thêm 8 lần nữa là nhân đôi thêm 3 lần (2^3 = 8), nên mình đoán khoảng 14 lần chia.
chạy thử split_batches(8000000, 500) ra (14, 489) — đúng 14 lần chia như ước lượng.