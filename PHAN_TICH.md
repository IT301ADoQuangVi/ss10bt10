# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

### `find_tags(text)` (hàm có sẵn)
- **Đầu vào:** `text`, kiểu `str`, là toàn bộ mô tả sản phẩm.
- **Đầu ra:** danh sách `list[tuple[int, str]]`. Mỗi phần tử gồm vị trí của dấu `<` và nguyên văn thẻ tìm được, theo thứ tự xuất hiện. Hàm chỉ nhận dạng `<ten>`, `</ten>`, `<ten/>` với tên gồm chữ cái. Vì vậy ký tự `<` trong `Giá < 100k` không được xem là thẻ.
- Hàm này được giữ nguyên theo yêu cầu.

### `check_tags(text)`
- **Đầu vào:** `text`, kiểu `str`.
- **Đầu ra khi hợp lệ:** `None`, kể cả chuỗi rỗng, mô tả không có thẻ, thẻ tự đóng, và tên thẻ khác nhau về chữ hoa/chữ thường.
- **Đầu ra khi không hợp lệ:** một chuỗi `str` mô tả lỗi đầu tiên:
  - Thẻ đóng không có thẻ mở tương ứng: `Thẻ </u> ở vị trí 12 không có thẻ mở`.
  - Thẻ đóng không khớp với thẻ mở gần nhất: thông báo nêu thẻ đóng, vị trí đóng, tên thẻ mở dạng chữ thường và vị trí mở.
  - Hết mô tả nhưng còn thẻ mở: thông báo thẻ mở nằm trên cùng ngăn xếp, dạng chữ thường, cùng vị trí.
- **Các bẫy:** lồng sai được báo ngay tại thẻ đóng gây sai; `</u>` sau phần văn bản `Giá < 100k` được nhận diện là thẻ đóng không có thẻ mở; `<li>` chưa đóng làm `</ul>` không khớp; `<br/>` không đưa vào ngăn xếp; tên thẻ được chuẩn hóa bằng `lower()`; 20.000 cặp lồng nhau được xử lý bằng vòng lặp, không dùng đệ quy.

### `review_message(text)`
- **Đầu vào:** `text`, kiểu `str`.
- **Đầu ra khi hợp lệ:** chuỗi `str` theo dạng `Hợp lệ (N thẻ).`, trong đó `N` là tổng số thẻ do `find_tags` tìm được, bao gồm cả thẻ tự đóng.
- **Đầu ra khi không hợp lệ:** chuỗi `str` theo dạng `Từ chối: <dòng lỗi>`, trong đó dòng lỗi chính là kết quả của `check_tags`.

## 2. Thiết kế ngăn xếp và chạy tay

Ngăn xếp lưu một bộ `(tên_thẻ_mở_đã_viết_thường, vị_trí_mở)` cho mỗi thẻ mở chưa được đóng. Cần lưu cả tên và vị trí để kiểm tra cặp thẻ, đồng thời tạo thông báo chỉ rõ thẻ mở sai và vị trí của nó. Thẻ tự đóng kết thúc bằng `/` nên được bỏ qua, không push vào ngăn xếp.

Chạy tay với `<b>Giảm <i>50%</b></i>`:

| Thẻ gặp (vị trí) | Xử lý | Ngăn xếp sau thẻ (đáy → đỉnh) |
|---|---|---|
| `<b>` (0) | Push `("b", 0)` | `[(b, 0)]` |
| `<i>` (8) | Push `("i", 8)` | `[(b, 0), (i, 8)]` |
| `</b>` (14) | Đỉnh là `i`, không khớp `b`, trả lỗi ngay | `[(b, 0), (i, 8)]` |

Không tiếp tục tới `</i>` vì lỗi đầu tiên đã xảy ra tại `</b>`.

## 3. So sánh với kiểm tra dấu ngoặc ở Lesson 02

| Trường hợp | Tương ứng kiểm tra dấu ngoặc | Thông báo |
|---|---|---|
| Gặp thẻ đóng khi ngăn xếp rỗng | Dấu đóng thừa, không có dấu mở | `Thẻ </...> ... không có thẻ mở` |
| Gặp thẻ đóng khác tên thẻ ở đỉnh ngăn xếp | Đóng sai loại hoặc sai thứ tự | `Thẻ </...> ... không khớp với <...> ...` |
| Duyệt hết chuỗi nhưng ngăn xếp còn phần tử | Còn dấu mở chưa đóng | `Thẻ <...> ... chưa đóng` |

Điểm khác so với ngoặc đơn giản là mỗi phần tử ngăn xếp phải giữ thêm tên thẻ và vị trí, thay vì chỉ lưu một loại dấu ngoặc.

## 4. Vì sao báo thẻ mở sau cùng khi còn nhiều thẻ chưa đóng?

Thẻ mở sau cùng chưa được đóng nằm trên đỉnh ngăn xếp theo nguyên tắc LIFO. Đây là thẻ gần nhất cần được đóng trước để giữ đúng thứ tự lồng. Vì vậy khi hết mô tả, phần tử trên đỉnh là vị trí sai gần nhất và hữu ích nhất để người bán sửa trước.

## 5. Vì sao chỉ đếm số thẻ mở và đóng là sai?

Ví dụ: `<b><i></b></i>`. Số thẻ mở và đóng của `b` đều bằng 1, của `i` cũng đều bằng 1, nhưng thứ tự lồng sai: `</b>` xuất hiện khi `<i>` vẫn còn ở đỉnh ngăn xếp. Đếm số lượng không thể phát hiện thứ tự sai.

## 6. Nếu cho phép thuộc tính trong thẻ

- **Cần đổi:** phần nhận diện/tách thẻ trong `find_tags`, để phân tích tên thẻ và thuộc tính, đồng thời phân biệt dấu `/` tự đóng ở cuối thẻ. Ví dụ `<a href=...>` phải được nhận diện với tên thẻ là `a`, không coi toàn bộ phần `a href=...` là tên.
- **Giữ nguyên:** thuật toán ngăn xếp trong `check_tags`: vẫn lưu tên thẻ đã chuẩn hóa và vị trí mở, push thẻ mở, bỏ qua thẻ tự đóng, so sánh tên ở đỉnh khi gặp thẻ đóng, và báo phần tử đỉnh nếu còn thẻ chưa đóng. `review_message` cũng giữ nguyên cách định dạng kết quả và đếm danh sách thẻ đã tách.

## 7. Bộ dữ liệu thử

Kết quả chạy thật được lấy từ `python kiem_tra_the.py` và `pytest -q` sau khi triển khai. Các chuỗi lỗi được tính vị trí từ 0, đúng theo chỉ số dấu `<`.

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `<b>Tai nghe</b> <i>chống ồn</i><br/>Pin <b>30 giờ</b>` | `Hợp lệ (7 thẻ).` | `Hợp lệ (7 thẻ).` |
| `<b>Giảm <i>50%</b></i>` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| `Giá < 100k, </u>bảo hành 12 tháng` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` |
| `<B>Hàng chính hãng</b>` | `Hợp lệ (2 thẻ).` | `Hợp lệ (2 thẻ).` |
| `<ul><li>Màu đen<li>Màu trắng</ul>` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` |
| `Không có thẻ nào` | `Hợp lệ (0 thẻ).` | `Hợp lệ (0 thẻ).` |
| `<b><i>x</i></b>` | `None` từ `check_tags` | `None` |
| `<b>Hàng <i>mới` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` |
| `<b>` lặp 20.000 lần + `x` + `</b>` lặp 20.000 lần | `None` từ `check_tags` | `None`, test tải lớn đạt |

## 8. Độ phức tạp

Gọi `n` là độ dài mô tả và `t` là số thẻ được `find_tags` nhận diện.

- Phần kiểm tra ngăn xếp duyệt danh sách `t` thẻ đúng một lần; mỗi thao tác push, pop, peek và so sánh là **O(1)**. Riêng phần này có thời gian **O(t)**.
- Tính cả `find_tags` có sẵn, thời gian xấu nhất của `check_tags` là **O(n² + t)**: hàm `find_tags` dùng `str.find(">", i)` mỗi khi gặp `<`; với dữ liệu bất thường có nhiều dấu `<` nhưng không có `>` phù hợp, các lần tìm có thể quét lại phần đuôi chuỗi. Nếu bộ tách thẻ được cài đặt bằng một lần quét tuyến tính, tổng thời gian sẽ là **O(n + t) = O(n)**.
- Bộ nhớ phụ của danh sách thẻ do `find_tags` tạo là **O(t)**; ngăn xếp chứa tối đa `t` thẻ mở nên cũng **O(t)**. Tổng bộ nhớ phụ là **O(t)**.

Việc dùng vòng lặp và ngăn xếp giúp xử lý lồng sâu 20.000 cấp mà không phụ thuộc giới hạn đệ quy của Python.
