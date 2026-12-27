# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

Danh sách `keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]` (`len = 7`).
Khởi tạo: `lo = 0`, `hi = 6`, `ket_qua = 7`.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | KH03 | 7 | keys[3] == "KH03" -> return ngay 3 |

Kết quả mã hiện tại trả về: `3`. Kết quả đúng phải là: `1`.

## 2. Lỗi làm thiếu đơn

- Hai dòng gây lỗi trong `insert_position`:
  - `if keys[mid] == target: return mid`
  - `if keys[mid] > target:` (thiếu dấu `=`, phải là `>=`).
- Lỗi trái với **B3 của giải thuật**: *"`keys[mid] >= target` thì ghi `ket_qua = mid` rồi tìm tiếp bên trái, `hi = mid - 1`. Không có nhánh dừng khi bằng nhau."*
- Do dừng ngay khi gặp `keys[3] == "KH03"`, hàm bỏ qua hai đơn đầu của `KH03` ở chỉ số `1` và `2` (`GH10047`, `GH10052`).
- Tra `KH01` vẫn đúng vì `KH01` chỉ có đúng 1 đơn (ở chỉ số `0`), nên dù dừng sớm hay tiếp tục tìm bên trái đều ra vị trí `0`.

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

Với `customer = "KH07"`, `insert_position` trả về `i = 5`.

| Vòng while | i | keys[i] | Hành động |
|---|---|---|---|
| 1 | 5 | KH07 | Thêm `GH10160`, tăng `i = 6` |
| 2 | 6 | KH07 | Thêm `GH10194`, tăng `i = 7` |
| 3 | 7 | Vượt biên | Đọc `keys[7]` -> `IndexError: list index out of range` |

## 4. Lỗi IndexError và điều kiện while đúng

- Lỗi `IndexError` xảy ra với khách có đơn ở **cuối list** (hoặc mã lớn hơn mọi mã trong list, hoặc list rỗng) vì `i` tăng lên bằng `len(keys)` nhưng điều kiện `while keys[i] == customer:` không chặn biên trước khi đọc `keys[i]`.
- Điều kiện `while` đúng: `while i < len(keys) and keys[i] == customer:`
- Thứ tự hai vế rất quan trọng nhờ cơ chế **ngắt mạch (short-circuit)** của `and`: Python kiểm tra `i < len(keys)` trước; nếu `False` thì dừng ngay, không đọc `keys[i]`. Nếu đảo ngược thứ tự hai vế, `keys[i]` vẫn được đọc trước và gây `IndexError`.

## 5. Chạy tay bản đã sửa

Chạy tay `insert_position(keys, "KH03")` sau khi sửa (`lo = 0`, `hi = 6`, `ket_qua = 7`):

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | KH03 | 3 | keys[3] >= "KH03" -> ket_qua = 3, hi = 2 |
| 2 | 0 | 2 | 1 | KH03 | 1 | keys[1] >= "KH03" -> ket_qua = 1, hi = 0 |
| 3 | 0 | 0 | 0 | KH01 | 1 | keys[0] < "KH03" -> lo = 1 |

Sau vòng 3, `lo = 1 > hi = 0` nên vòng lặp dừng và trả về `ket_qua = 1` (vị trí đơn đầu tiên của `KH03`).

## 6. Số bước của orders_of

- Với `n` đơn và khách có `k` đơn:
  - Tạo list `keys`: `O(n)`.
  - `insert_position`: `O(log n)`.
  - Vòng `while` lấy `k` đơn liên tiếp: `O(k)`.
- Nếu `keys` đã có sẵn thì tốn `O(log n + k)`, nhanh hơn duyệt tuyến tính cả list `O(n)`; còn nếu tính cả bước tạo `keys` mỗi lần gọi thì tổng vẫn là `O(n)`.

## 7. Đếm số đơn bằng hai lần tìm nhị phân

- Lần 1: `left = insert_position(keys, customer)` — chỉ số đầu tiên có `keys[i] >= customer`.
- Lần 2: `right = upper_bound(keys, customer)` — chỉ số đầu tiên có `keys[i] > customer` (viết tương tự `insert_position` nhưng đổi điều kiện `>=` thành `>`).
- Công thức: `so_don = right - left`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `orders_of([], "KH01")` | `[]` | `[]` |
| Khách nhỏ hơn mọi mã: `orders_of(ORDERS, "KH00")` | `[]` | `[]` |
| Khách lớn hơn mọi mã: `orders_of(ORDERS, "KH99")` | `[]` | `[]` |
| Khách có nhiều đơn ở giữa: `orders_of(ORDERS, "KH03")` | `['GH10047', 'GH10052', 'GH10088']` | `['GH10047', 'GH10052', 'GH10088']` |
| Khách có nhiều đơn ở cuối: `orders_of(ORDERS, "KH07")` | `['GH10160', 'GH10194']` | `['GH10160', 'GH10194']` |