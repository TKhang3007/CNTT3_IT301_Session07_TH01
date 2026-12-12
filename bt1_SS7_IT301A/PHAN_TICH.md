# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output
| Chức năng         | Dữ liệu nhập (kiểu)         | Kết quả in ra khi hợp lệ                                       | Thông báo trong các bẫy |
|---                |---                          |---                                                             |---|
| 1                 | Không cần nhập              | Hiển thị danh sách thuốc và số lượng tồn kho                   | Không có |
| 2                 | Mã thuốc, tên thuốc, số hộp | Thêm thuốc mới hoặc tăng số lượng nếu thuốc đã tồn tại         | Sai định dạng mã, số lượng không hợp lệ, tên thuốc bị bỏ trống |
| 3                 | Mã thuốc                    | Hiển thị thông tin và vị trí của thuốc                         | Không tìm thấy thuốc |
| 4                 | Mã thuốc, số hộp cần bán    | Cập nhật số lượng thuốc còn lại                                | Không có thuốc hoặc số lượng tồn kho không đủ |
| 5                 | Không cần nhập              | Đã đóng quầy. Chúc sức khỏe!                                   | Menu sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 |
## 2. Luồng chương trình
2Hiển thị menu gồm 5 chức năng
Người dùng nhập lựa chọn từ 1 đến 5
     Nếu chọn 1:
          Chương trình hiển thị danh sách thuốc
     Nếu chọn 2:
          Chương trình yêu cầu nhập mã, tên và số hộp. Sau đó kiểm tra mã thuốc đã tồn tại hay chưa
     Nếu chọn 3:
          Chương trình yêu cầu nhập mã thuốc và tìm kiếm trong danh sách
     Nếu chọn 4:
          Chương trình yêu cầu nhập mã thuốc và số hộp muốn bán. Nếu đủ hàng thì cập nhật số lượng
     Nếu chọn 5:
          Chương trình kết thúc
Nếu nhập lựa chọn không hợp lệ thì thông báo lỗi và quay lại menu

## 3. Mảng động khi thêm 1 đến 9 thuốc
| Lần thêm     | size    | capacity | copies |
|---           |---:     |---:      |---:|
| 1            | 1       | 1        | 0 |
| 2            | 2       | 2        | 1 |
| 3            | 3       | 4        | 3 |
| 4            | 4       | 4        | 3 |
| 5            | 5       | 8        | 7 |
| 6            | 6       | 8        | 7 |
| 7            | 7       | 8        | 7 |
| 8            | 8       | 8        | 7 |
| 9            | 9       | 16       | 15 |

Tổng số lần chép khi thêm n thuốc:
Khi mảng không còn chỗ trống, chương trình sẽ tạo một mảng mới có dung lượng gấp đôi rồi sao chép dữ liệu cũ sang. Với 9 lần thêm, số lần chép là:
1 + 2 + 4 + 8 = 15 lần
Như vậy, không phải lần thêm nào cũng cần mở rộng mảng. Vì vậy, thao tác thêm phần tử có độ phức tạp trung bình là O(1)

## 4. Tìm theo mã và Big-O
| Thao tác                         | Big-O| Lý do |
| Tìm thuốc ở đầu danh sách        | O(1) | Chỉ cần so sánh phần tử đầu tiên |
| Tìm thuốc ở cuối danh sách       | O(n) | Cần duyệt qua các phần tử trước đó |
| Tìm mã thuốc không tồn tại       | O(n) | Phải kiểm tra toàn bộ danh sách |
| Thêm thuốc khi mảng chưa đầy     | O(1) | Gán phần tử vào vị trí trống tiếp theo |
| Thêm thuốc khi mảng đầy          | O(n) | Cần tạo mảng mới và sao chép dữ liệu cũ |
| Lấy danh sách thuốc (items)      | O(n) | Cần duyệt qua các phần tử đang được lưu trong mảng |