# phân tích lỗi ước lượng chi phí thao tác
## 1 các tham chiếu phải dịch
với list 6 phần tử a b c d e f
| thao tác | tham chiếu phải dịch | số lượng | mã hiện tại |
| pop(0) | b c d e f dồn trái 1 ô | 5 | 6 |
| pop(5) | không có phần tử nào phía sau | 0 | 1 |
| insert(0 x) | a b c d e f dồn phải 1 ô | 6 | 5 |
| insert(6 x) | không có vì chèn vào cuối | 0 | -1 |
mã hiện tại sai vì pop dùng n - i thay vì n - i - 1 nên bị dư 1 còn insert dùng n - i - 1 thay vì n - i nên bị thiếu 1
## 2 pop(-1)
mã hiện tại không đổi chỉ số âm sang chỉ số dương mà thay thẳng i = -1 vào n - i nên ra 6 - (-1) = 7
trước khi tính cần đổi -1 thành -1 + 6 = 5 rồi mới tính 6 - 5 - 1 = 0
## 3 insert(99 x)
mã hiện tại kẹp 99 về 6 nhưng lại tính theo n - i - 1 nên ra 6 - 6 - 1 = -1
sau khi đổi chỉ số âm và kẹp về đoạn 0 đến 6 thì 99 thành 6 rồi tính theo n - i sẽ ra 6 - 6 = 0
## 4 queue_cost vì sao gấp đôi và công thức đóng
mã cũ nhân k với shift_cost("pop" n 0) tức là xem như hàng lúc nào cũng có n người và mỗi lần dịch n tham chiếu nên ra n * n = 40000000000
thực tế mỗi lần lấy 1 người thì hàng ngắn đi 1 người và lần thứ t chỉ dịch n - t - 1 tham chiếu
khi k = n thì tổng từ n - 1 giảm dần về 0 bằng n * (n - 1) / 2 nên với 200000 người chỉ có 19999900000 bằng khoảng một nửa mã cũ
## 5 hàng 200000 người pop(0) và đảo một lần rồi pop()
phục vụ bằng pop(0) phải dịch tổng cộng 19999900000 tham chiếu và có độ phức tạp O(n^2)
đảo hàng một lần rồi dùng pop() chỉ tốn 1 lần đảo hết n phần tử còn mỗi lần pop() dịch 0 tham chiếu nên độ phức tạp chỉ là O(n)
## 6 bộ dữ liệu thử
| dữ liệu | kết quả mong đợi | sau khi sửa |
| list rỗng shift_cost("pop" 0 0) | báo lỗi chỉ số không hợp lệ | báo lỗi chỉ số không hợp lệ |
| chỉ số -n shift_cost("pop" 6 -6) | 5 | 5 |
| insert chỉ số rất âm shift_cost("insert" 6 -99) | 6 | 6 |
| k lớn hơn n queue_cost(5 9) | 10 | 10 |
