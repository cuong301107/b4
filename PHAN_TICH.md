# Phân tích và thiết kế lộ trình Ahamove

## 1 Input và output

| Chức năng | Input | Output khi hợp lệ | Bẫy dữ liệu |
| --- | --- | --- | --- |
| 1 Xem lộ trình | Không cần | `1. Kho Quận 1 -> 2. Chợ Bến Thành -> ...` | Lộ trình rỗng thì in `Lộ trình trống.` |
| 2 Chèn điểm dừng | Vị trí, tên điểm | `Đã chèn vào vị trí i (dịch k điểm).` | Vị trí ngoài khoảng hoặc không nguyên báo `Lỗi: Vị trí phải từ 1 đến n+1` hoặc `Lỗi: Vị trí phải là số nguyên`; tên rỗng hoặc dài quá 40 ký tự báo `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| 3 Xóa điểm dừng | Vị trí | `Đã xóa tên (dịch k điểm).` | Lộ trình rỗng báo `Vị trí phải từ 1 đến 0`; vị trí sai báo `Vị trí phải từ 1 đến n` |
| 4 Sắp lại | Chọn đảo ngược hoặc chọn điểm k | Đảo ngược: `Đã đảo ngược (k lần đổi chỗ).`; xoay: `Đã xoay (k lần đổi chỗ).` | k ngoài khoảng báo lỗi vị trí; menu phụ hoặc menu chính sai báo lựa chọn không hợp lệ |
| 5 Thoát | Chọn 5 | `Chúc tài xế giao hàng thuận lợi!` | Menu chính sai quay lại menu |

## 2 Luồng chương trình

### Chức năng 1

1 Duyệt lộ trình bằng chỉ số
2 Ghép mỗi điểm với số thứ tự
3 In giữa các điểm bằng dấu ` -> `

### Chức năng 2

1 Đọc vị trí và tên
2 Kiểm tra vị trí trong khoảng `1` đến `len(route) + 1`
3 Kiểm tra tên bằng `check_name`
4 Thêm ô trống ở cuối
5 Dịch phần tử từ cuối về vị trí chèn
6 Gán tên vào vị trí mới
7 Trả về số điểm đã dịch

### Chức năng 3

1 Kiểm tra lộ trình không rỗng
2 Kiểm tra vị trí trong khoảng `1` đến `len(route)`
3 Lưu tên tại vị trí cần xóa
4 Dịch phần tử phía sau sang trái
5 Dùng `pop()` một lần để bỏ ô cuối
6 Trả về tên và số điểm đã dịch

### Chức năng 4

1 In menu phụ
2 Chọn đảo ngược thì gọi `reverse_route`
3 Chọn xoay thì đọc k, kiểm tra rồi gọi `rotate_route`
4 `rotate_route` đảo đoạn đầu, đoạn sau, rồi đảo cả list

### Luồng menu

1 Tạo lộ trình mẫu
2 Lặp: hiện menu và đọc lựa chọn
3 Gọi đúng chức năng
4 Nếu dữ liệu sai thì bắt `ValueError` và in `Lỗi: <thông báo>`
5 Chọn 5 thì kết thúc

## 3 Số điểm phải dịch

Giả sử lộ trình có `n` điểm

| Thao tác | Vị trí 1 | Giữa, vị trí i | Cuối | Big-O |
| --- | --- | --- | --- | --- |
| Chèn | n điểm | n - i + 1 điểm | 0 điểm | O(n) |
| Xóa | n - 1 điểm | n - i điểm | 0 điểm | O(n) |

- Chèn đầu dịch nhiều nhất `n` điểm
- Chèn cuối không dịch điểm nào
- Xóa đầu dịch `n - 1` điểm
- Xóa cuối không dịch điểm nào
- Chi phí trung bình phụ thuộc vị trí, trường hợp xấu là ở đầu

## 4 Xoay bằng ba lần đảo

Lộ trình mẫu

`[Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]`

Với `k = 3`

| Bước | Lộ trình sau bước |
| --- | --- |
| Đảo đoạn đầu 0..1 | `Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền` |
| Đảo đoạn sau 2..4 | `Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà` |
| Đảo cả list 0..4 | `Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành` |

Ba lần đảo cho đúng kết quả vì

1 Đảo đoạn trước làm thứ tự đoạn đầu bị đảo
2 Đảo đoạn sau làm thứ tự đoạn sau bị đảo
3 Đảo cả list đảo thứ tự hai đoạn đồng thời

Số lần đổi chỗ:

- Đảo đoạn đầu: `(k - 1) // 2`
- Đảo đoạn sau: `(n - k) // 2`
- Đảo cả list: `n // 2`
- Tổng: tối đa `n`

Không dùng cắt lát nên bộ nhớ phụ là `O(1)`, chỉ dùng vài biến và giá trị tạm
