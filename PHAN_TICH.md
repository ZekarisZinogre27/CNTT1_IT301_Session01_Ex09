# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm                         | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| ---------------------------- | ---------------------------- | --------------------- | ------------------------ |
| `parse_hour(text)`         | str                          | int                   | None                     |
| `count_by_hour(times)`     | list[str]                    | tuple(list(int))      | None                     |
| `peak_hour_message(times)` | list[str]                    | str                   | <br /> str               |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

+ Vì một ngày có 24 tiếng, được đánh số nguyên từ 0 đến 23 giúp có thể ánh xạ trực tiếp vào count[h] với thời gian truy cập O(1) mà không từng phút lẻ tẻ

| Giờ | Số đơn |
| ---- | --------- |
| 9    | 1         |
| 13   | 1         |
| 20   | 3         |
| 21   | 2         |

## 3. Các bước kiểm tra trong parse_hour

+ Kiểm tra kiểu dữ liệu nếu text không phải kiểu str thì trả về None
+ Loại bỏ khoảng trắng thừa hai đầu bên dùng với s = text.strip()
+ kiểm tra tính chất số: Hai đầu ký tự đầu của giờ và 2 đầu ký tự cuối phải là toàn bộ số tránh trường hợp chuỗi có chứa chữ cái với chứa dấu +, -
+ Kiểm tra hợp lệ: Ép kiểu sang int, kiểm tra giờ và phút hợp lệ, nếu giờ không hợp lệ thì trả về None

## 4. Mã giả của peak_hour_message

HÀM `peak_hour_message(times):`

	counts, invalid <- count_by_hour(times)

	max_orders <- giá trị lớn nhất trong count

	NẾU max_orders == 0:

		TRẢ VỀ thông báo "chưa có đơn hàng hợp lệ"

	`peak_hour_message(times)`<- Chỉ mục đầu tiên trong count có giá trị bằng max_orders

	TRẢ VỀ chuỗi thông báo chứa khung giờ peak_hour

## 5. Độ phức tạp

| Hàm                  | Thời gian | Bộ nhớ phụ |
| --------------------- | ---------- | ------------- |
| `parse_hour`        | O(1)       | O(1)          |
| `count_by_hour`     | O(n)       | O(1)          |
| `peak_hour_message` | O(n)       | O(1)          |

So với cách lưu tất cả các giờ rồi sắp xếp:

+ Cách lưu vào danh sách rồi sắp xếp sẽ tốn thời gian với O(nlog(n)) và tốn bộ nhớ phụ sẽ là O(n) để chứa toàn bộ mốc giờ hợp lệ
+ Cách dùng mảng đếm 24 ô tối ưu hơn hẳn bới thời gian tuyến tính O(n) và bộ nhớ phụ hằng số O(1)

## 6. Thêm khung giờ vắng nhất

+ Tận dụng mảng counts đã có từ count_by_hour(times) mà không cần duyệt lại times với độ phức tạp O(n) thời gian và O(1) bộ nhớ phụ
