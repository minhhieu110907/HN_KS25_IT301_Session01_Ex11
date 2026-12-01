
# PHÂN TÍCH – GIẢM GIÁ HÀNG LOẠT SHOPEE

## 1. Phân tích Input / Output

| Hàm | Đầu vào | Kết quả trả về |
|---|---|---|
| `discounted_price` | `price`, `percent` kiểu `int` | Giá sau giảm, làm tròn xuống nghìn đồng, tối thiểu 1.000đ. |
| `apply_discount_in_place` | `prices` kiểu `list`, `percent` kiểu `int` | Sửa trực tiếp list ban đầu, trả về `None`. |
| `discounted_copy` | `prices` kiểu `list`, `percent` kiểu `int` | Trả về list mới, không thay đổi list gốc. |
| `total_after_discount` | `prices` kiểu `list`, `percent` kiểu `int` | Trả về tổng giá sau giảm, kiểu `int`. |

**Các trường hợp đặc biệt:**

- `percent` ngoài khoảng 1–90: báo lỗi `ValueError`.
- Giá sau giảm được làm tròn xuống hàng nghìn.
- Giá sau giảm không thấp hơn 1.000đ.
- List rỗng: trả về `[]` hoặc `0`, tùy hàm.
- `discounted_copy` không được làm thay đổi list ban đầu.
- `apply_discount_in_place` trả về `None`, không được gán kết quả trả về vào biến `prices`.

## 2. Công thức làm tròn xuống đến nghìn đồng

Công thức sử dụng phép tính số nguyên:

```python
new_price = price * (100 - percent) // 100
new_price = new_price // 1000 * 1000
new_price = max(1000, new_price)
```

Với mức giảm 15%:

| Giá gốc | Giá sau giảm | Kết quả làm tròn |
|---:|---:|---:|
| 259.000đ | 220.150đ | 220.000đ |
| 99.000đ | 84.150đ | 84.000đ |
| 1.500đ | 1.275đ | 1.000đ |

## 3. Các list trong bộ nhớ

### 3.1. Hàm apply_discount_in_place

Chỉ có **1 list**, dữ liệu được sửa trực tiếp.

```text
prices ──────► [220000, 84000, 1266000, 1000]
```

Không tạo list mới, bộ nhớ phụ O(1).

### 3.2. Hàm discounted_copy

Có **2 list**: list gốc và list kết quả.

```text
prices ──────► [259000, 99000, 1490000, 1500]

result ──────► [220000, 84000, 1266000, 1000]
```

List gốc không thay đổi. Bộ nhớ phụ O(n).

### 3.3. Hàm total_after_discount

Chỉ có **1 list** ban đầu và một biến tổng.

```text
prices ──────► [259000, 99000, 1490000, 1500]

total = 1571000
```

Không tạo list mới, bộ nhớ phụ O(1).

## 4. Kiểm tra percent và ảnh hưởng đến dữ liệu

`discounted_price` kiểm tra `percent` ở đầu hàm.

Với 200.000 sản phẩm, khi gọi `discounted_copy`, phép kiểm tra được thực hiện 200.000 lần vì hàm được gọi một lần cho mỗi sản phẩm.

Việc kiểm tra này không làm thay đổi Big-O, vì mỗi lần kiểm tra chỉ mất O(1).

Nếu phần trăm sai, `apply_discount_in_place` không để lại list bị giảm giá một nửa, vì `discounted_price` báo lỗi ngay ở lần gọi đầu tiên, trước khi giá nào được thay đổi.

## 5. Độ phức tạp Big-O

Gọi n là số sản phẩm trong gian hàng.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` | O(n) | O(1) |
| `discounted_copy` | O(n) | O(n) |
| `total_after_discount` | O(n) | O(1) |

Với 200.000 sản phẩm, `discounted_copy` tạo thêm 200.000 phần tử trong list mới.

Màn hình "Áp dụng" không dùng `discounted_copy` rồi gán đè vì cách đó tạo thêm một list lớn không cần thiết, làm tăng bộ nhớ sử dụng.

Sử dụng `apply_discount_in_place` giúp tiết kiệm bộ nhớ bằng cách sửa trực tiếp list ban đầu.

## 6. Kết luận

- Dùng `discounted_price` để xử lý quy tắc giảm giá thống nhất.
- Dùng `apply_discount_in_place` khi muốn áp dụng giá mới trực tiếp.
- Dùng `discounted_copy` khi cần xem trước và giữ nguyên giá gốc.
- Dùng `total_after_discount` khi chỉ cần tính tổng tiền.

Các hàm đều xử lý được list rỗng và phần trăm giảm giá không hợp lệ.
