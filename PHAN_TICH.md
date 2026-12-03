# Phân tích và thiết kế: tiền điện bậc thang

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tiền điện (1: tất cả hộ) | Lựa chọn menu phụ `"1"` (`str`) | Mỗi hộ 1 dòng: `<mã> \| <tên> \| <kWh> kWh \| <tiền>` (0 kWh: `0đ`) | Menu phụ ngoài `1`, `2`: `Lựa chọn không hợp lệ.` |
| 1. Xem tiền điện (2: chi tiết bậc) | Lựa chọn `"2"` (`str`), mã khách hàng (`str`, không phân biệt hoa/thường) | Từng bậc: `Bậc <i>: <kWh> kWh = <tiền>` | 0 kWh: `Tháng này không dùng điện.`; Mã không có: `Lỗi: Không có khách hàng <MÃ>` |
| 2. Ghi chỉ số mới | Mã khách hàng (`str`), chỉ số mới (`str` -> `int >= 0`) | `Đã ghi <mã>: <kWh> kWh, <tiền>.` | Không có mã: `Lỗi: Không có khách hàng <MÃ>`; Không phải số nguyên không âm: `Lỗi: Chỉ số phải là số nguyên không âm`; Nhỏ hơn chỉ số cũ: `Lỗi: Chỉ số mới không được nhỏ hơn chỉ số cũ (<cũ>)` |
| 3. Tổng tiền cả tổ | Không cần nhập thêm | `Tổng tiền điện cả tổ: <tiền>` | Tổ rỗng: `Tổng tiền điện cả tổ: 0đ` |
| 4. Hộ dùng nhiều điện nhất | Không cần nhập thêm | `Dùng nhiều nhất: <mã> - <tên> (<kWh> kWh)` (bằng nhau lấy hộ trước) | Tổ rỗng: `Chưa có hộ nào.` |
| 5. Thoát / Menu chính | Lựa chọn `"1"`–`"5"` (`str`) | Chọn `"5"`: `Đã chốt sổ ghi điện. Tạm biệt!` và thoát | Chọn sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `customers = make_customers()`.
2. Lặp vô hạn (`while True`):
   - Gọi `show_menu()` và đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: gọi `view_menu(customers)` (in menu phụ `1` / `2`, xử lý xem tất cả hoặc chi tiết bậc của một hộ).
   - Nếu `choice == "2"`: nhập mã khách hàng và chỉ số mới; gọi `update_reading(customers, code, reading_text)` trong `try ... except ValueError` để in kết quả mới hoặc `Lỗi: {error}` mà vẫn giữ nguyên dữ liệu nếu lỗi.
   - Nếu `choice == "3"`: gọi `total_bill(customers, TIERS)` và in tổng tiền.
   - Nếu `choice == "4"`: gọi `top_user(customers)` và in hộ dùng nhiều điện nhất.
   - Nếu `choice == "5"`: in `Đã chốt sổ ghi điện. Tạm biệt!` và `break`.
   - Ngược lại: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Bốn hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| bill | `kwh <= 0 or not tiers` trả về `0` | Lấy `(limit, price) = tiers[0]`, tính `used` ở bậc đầu, trả về `used * price + bill(kwh - used, tiers[1:])` | Mỗi tầng bỏ 1 bậc (`tiers[1:]`) và trừ `kwh` đi `used`; tối đa qua hết các bậc trong `tiers` là dừng |
| breakdown | `kwh <= 0 or not tiers` trả về `[]` | Tính `used` ở bậc `level`, trả về `[(level, used, used * price)] + breakdown(kwh - used, tiers[1:], level + 1)` | Mỗi tầng rút ngắn `tiers[1:]` và giảm `kwh` đến `<= 0` hoặc hết bậc |
| total_bill | `not customers` trả về `0` | `bill(usage(customers[0]), tiers) + total_bill(customers[1:], tiers)` | Mỗi tầng cắt bớt 1 hộ (`customers[1:]`), chắc chắn về list rỗng `[]` |
| top_user | `not customers` trả `None`; `len(customers) == 1` trả `customers[0]` | `best_rest = top_user(customers[1:])`; trả về `customers[0]` nếu `usage(customers[0]) >= usage(best_rest)`, ngược lại trả `best_rest` | Mỗi tầng giảm 1 hộ (`customers[1:]`), chắc chắn về 1 hộ rồi dừng |

Chạy tay `bill(230, TIERS)`:

| Tầng | kWh còn lại | Bậc | kWh tính ở bậc | Tiền bậc |
|---|---|---|---|---|
| 1 | 230 | Bậc 1 (50 kWh, 1.893đ) | 50 | 94.650đ |
| 2 | 180 | Bậc 2 (50 kWh, 1.956đ) | 50 | 97.800đ |
| 3 | 130 | Bậc 3 (100 kWh, 2.271đ) | 100 | 227.100đ |
| 4 | 30 | Bậc 4 (100 kWh, 2.860đ) | 30 | 85.800đ |
| 5 | 0 | *(cơ sở `kwh <= 0`)* | 0 | 0đ |

Tổng cộng khi quay lên: `94.650 + 97.800 + 227.100 + 85.800 = 505.350đ`.

## 4. Độ sâu đệ quy

- **Độ sâu đệ quy của `bill`:** Phụ thuộc vào **số bậc** (`len(tiers)`), **không** phụ thuộc vào số kWh. Với bảng giá 6 bậc của EVN, dù tiêu thụ 100.000 kWh thì `bill` cũng chỉ gọi tối đa 7 tầng (6 bậc + 1 lần chạm `tiers` rỗng hoặc `kwh <= 0`).
- **Độ sâu đệ quy của `total_bill` (và `top_user`):** Phụ thuộc tuyến tính vào **số hộ dân** (`len(customers)`). Với $n$ hộ cần $n + 1$ tầng gọi (cộng thêm tối đa 7 tầng khi gọi `bill` ở mỗi hộ).
- **Tổ có 2.000 hộ thì sao?** Python có giới hạn độ sâu đệ quy mặc định (`sys.getrecursionlimit()`) là **`1000`**. Khi tổ có 2.000 hộ, `total_bill` và `top_user` cần 2.001 tầng gọi, vượt quá `1000` nên sẽ phát sinh lỗi **`RecursionError: maximum recursion depth exceeded`** (với quy mô tổ dân phố vài chục đến vài trăm hộ như bài toán 400 hộ thì chạy an toàn).
