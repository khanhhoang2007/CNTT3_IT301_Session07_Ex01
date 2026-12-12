# Phân tích và thiết kế: quầy thuốc Long Châu

1. Input / Output

| Chức năng | Nhập                  | In ra                                                           | Lỗi/bẫy                                |
| --------- | --------------------- | --------------------------------------------------------------- | -------------------------------------- |
| xem quầy  | ko                    | ds thuốc + `Đang lưu <size>/<capacity> ô, đã chép <copies> lần` | ko in ô trống                          |
| nhập      | mã, tên, số hộp (str) | `Đã thêm mới...` / `Đã cộng thêm...`                            | sai mã, sai số hộp, tên trống (mã mới) |
| tra cứu   | mã                    | `Vị trí <i>: ...`                                               | `Không có thuốc này (so sánh <k> mã).` |
| bán       | mã, số hộp            | `Đã bán <mã>: còn <n> hộp.`                                     | ko có thuốc, sai số hộp, ko đủ hàng    |
| thoát     | ko                    | `Tạm biệt!`                                                     |                                        |

chọn menu sai thì in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`
lỗi dữ liệu thì in `Lỗi: ...`, quầy giữ nguyên

2. Luồng chương trình

tạo quầy -> in menu -> chọn 1-4 thì làm chức năng đó -> quay lại menu, chọn 5 thì thoát

3. Mảng động khi thêm 1 đến 9 thuốc

| Lần thêm | size | capacity | copies |
| -------- | ---- | -------- | ------ |
| 1        | 1    | 1        | 0      |
| 2        | 2    | 2        | 1      |
| 3        | 3    | 4        | 3      |
| 4        | 4    | 4        | 3      |
| 5        | 5    | 8        | 7      |
| 6        | 6    | 8        | 7      |
| 7        | 7    | 8        | 7      |
| 8        | 8    | 8        | 7      |
| 9        | 9    | 16       | 15     |

Tổng số lần chép khi thêm n thuốc: chưa tới 2n. lâu lâu mới phải chép nên chia trung bình thì thêm cuối vẫn là O(1)

4. Tìm theo mã và Big-O

mã ở đầu so 1 lần, ở cuối so n lần, ko có cũng n lần

| Thao tác           | Big-O | Lý do         |
| ------------------ | ----- | ------------- |
| append ko đổi vùng | O(1)  | gán 1 ô       |
| append đổi vùng    | O(n)  | chép hết sang |
| find               | O(n)  | dò từ đầu     |
| items              | O(n)  | lấy n phần tử |
