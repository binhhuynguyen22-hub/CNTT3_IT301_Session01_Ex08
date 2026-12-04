# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Công thức số trang: 
với 7 đơn và 3 đơn mỗi trang
7//3 = 2 
Kết quả bằng 2 nhưng sai vì còn 1 đơn chưa được hiển thị.

| Số đơn | n_orders // size | Số trang đúng |
|---     |---               |---            |
| 6      |          2       |        2      |
| 7      |          2       |        3      |
| 0      |          0       |        0      |

Công thức làm tròn lên: (n_orders + size - 1) // size

## 2. start của trang 1 và công thức đúng
Đơn mới nhất nằm ở vị trí index 0 trong newest_first.
start của trang 1 phải bắt đầu từ index = 0 nên ta trừ số 1 ra khỏi trang
công thức đúng là: start = (page-1) *siez

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
theo như code cũ thì trang 0 hiện đơn vì code cũ không có kiểm tra số trang có hợp lệ hay không 
điều kiện cần kiểm tra là cần kiểm tra xem số trang có nhỏ hơn 1 hoặc lớn hơn tổng số trang hiện có hay không. Nếu trang không hợp lệ thì trả về danh sách rỗng, không lấy dữ liệu đơn hàng

## 4. Bộ nhớ phụ của orders[::-1]
Lệnh orders[::-1] tạo ra một danh sách mới chứa toàn bộ phần tử của danh sách ban đầu.
Với 50.000 đơn hàng, chương trình tạo thêm một list gồm 50.000 phần tử.
Bộ nhớ phụ của get_page hiện tại là O(n).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

| Lượt | i | Đơn thêm vào kết quả |
|---   |---|---                   |
| 1    | 3 |        DH8004        |
|2     | 2 |        DH8003        |
|3     |1  |        DH8002        |

Công thức: start_index = len(orders) -1 - (page -1) *size

với trang 2: start_index = 7 - 1 - (2 - 1) * 3 = 3


## 6. Bảng độ phức tạp

|               | Thời gian   | Bộ nhớ phụ |
|---            |---          |---         |
| Trước khi sửa |O(n + size)  | O(n + size)|
| Sau khi sửa   |     O(size) |   O(size)  |
