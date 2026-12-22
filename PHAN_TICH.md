# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm (mã cũ) | Thực ra đếm |
|---|---|---|
| `selection_sort_dem` | Ngoài vòng lặp trong `for j in range(i + 1, n)`, ngay trước lệnh đổi chỗ `a[i], a[min_index] = a[min_index], a[i]` (dòng 10) | **Số lượt vòng lặp ngoài** (`for i in range(n - 1)` — cũng là số lần chạy khối đổi chỗ ở cuối mỗi lượt), luôn bằng `n - 1` (với `n >= 1`) thay vì đếm số lần so `a[j] < a[min_index]` trong vòng `for j`. |
| `bubble_sort_dem` | Bên trong nhánh `if a[j] > a[j + 1]:` (dòng 23) | **Số lần đổi chỗ** (các cặp nghịch thế có `a[j] > a[j + 1]` đúng), bỏ qua toàn bộ các phép so sánh không dẫn tới đổi chỗ (`a[j] <= a[j + 1]`). |
| `insertion_sort_dem` | Bên trong thân vòng lặp `while j >= 0 and a[j] > key:` (dòng 38) | **Số lần dịch phần tử** (`a[j + 1] = a[j]`), tức chỉ đếm khi `a[j] > key` đúng; bỏ sót phép so sánh `a[j] > key` cho kết quả sai làm vòng `while` dừng lại. |

## 2. Selection trên list đã xếp

Xét list đã xếp `[12, 18, 25, 31, 40]` (`n = 5`). Vòng ngoài `i` chạy từ `0` đến `3`:

- **Lượt `i = 0`** (`a[0] = 12`): `j` chạy `1, 2, 3, 4` -> vòng trong chạy **4 lần** (`18 < 12`, `25 < 12`, `31 < 12`, `40 < 12`, đều sai).
- **Lượt `i = 1`** (`a[1] = 18`): `j` chạy `2, 3, 4` -> vòng trong chạy **3 lần** (`25 < 18`, `31 < 18`, `40 < 18`, đều sai).
- **Lượt `i = 2`** (`a[2] = 25`): `j` chạy `3, 4` -> vòng trong chạy **2 lần** (`31 < 25`, `40 < 25`, đều sai).
- **Lượt `i = 3`** (`a[3] = 31`): `j` chạy `4` -> vòng trong chạy **1 lần** (`40 < 31`, sai).

- **Tổng số phép so sánh thật**: `4 + 3 + 2 + 1 = 10` (đúng công thức `n(n - 1)/2 = 5 × 4 / 2 = 10`).
- **Số mã cũ báo**: `4` (mỗi lượt `i` chỉ tăng `dem` đúng `1` lần ở ngoài vòng `for j`).

## 3. Bubble trên list gần xếp xong

Xét list gần xếp xong `[12, 25, 18, 31, 40]` (`n = 5`):

- **Lượt `i = 0`** (`j` chạy `0..3`, `swapped = False`):
  - `j = 0`: so `(12, 25)` -> `12 > 25` (Sai) -> không đổi chỗ.
  - `j = 1`: so `(25, 18)` -> `25 > 18` (Đúng) -> **đổi chỗ** thành `[12, 18, 25, 31, 40]`, đặt `swapped = True`.
  - `j = 2`: so `(25, 31)` -> `25 > 31` (Sai) -> không đổi chỗ.
  - `j = 3`: so `(31, 40)` -> `31 > 40` (Sai) -> không đổi chỗ.
  - Hết lượt 0: `swapped == True` (tiếp tục lượt sau), có **4** phép so sánh, **1** lần đổi chỗ.
- **Lượt `i = 1`** (`j` chạy `0..2`, `swapped = False`):
  - `j = 0`: so `(12, 18)` -> `12 > 18` (Sai) -> không đổi chỗ.
  - `j = 1`: so `(18, 25)` -> `18 > 25` (Sai) -> không đổi chỗ.
  - `j = 2`: so `(25, 31)` -> `25 > 31` (Sai) -> không đổi chỗ.
  - Hết lượt 1: `swapped == False` -> dừng sớm (`break`), có **3** phép so sánh, **0** lần đổi chỗ.

- **Tổng số phép so sánh thật**: `4 + 3 = 7`.
- **Số mã cũ báo**: `1` (chỉ đếm 1 lần đổi chỗ cặp `(25, 18)` ở lượt 0).

## 4. Insertion trên list gần xếp xong

Xét list gần xếp xong `[12, 25, 18, 31, 40]` (`n = 5`). Vòng `while j >= 0 and a[j] > key` có 2 lối ra: `j < 0` (cạn biên, không so `a[j] > key`) hoặc `a[j] > key` sai (`a[j] <= key`).

- **Lượt `i = 1`** (`key = 25`, `j = 0`): kiểm tra `0 >= 0` (Đúng), so `12 > 25` (Sai) -> dừng vì **lối ra `a[j] > key` sai**. (1 phép so thật; mã cũ báo `0`).
- **Lượt `i = 2`** (`key = 18`, `j = 1`):
  - `j = 1`: `1 >= 0` (Đúng), so `25 > 18` (Đúng) -> dịch `a[2] = 25`, `j = 0`.
  - `j = 0`: `0 >= 0` (Đúng), so `12 > 18` (Sai) -> dừng vì **lối ra `a[j] > key` sai**, chèn `a[1] = 18`. (2 phép so thật; mã cũ báo `1`).
- **Lượt `i = 3`** (`key = 31`, `j = 2`): `2 >= 0` (Đúng), so `25 > 31` (Sai) -> dừng vì **lối ra `a[j] > key` sai**. (1 phép so thật; mã cũ báo `0`).
- **Lượt `i = 4`** (`key = 40`, `j = 3`): `3 >= 0` (Đúng), so `31 > 40` (Sai) -> dừng vì **lối ra `a[j] > key` sai**. (1 phép so thật; mã cũ báo `0`).

- **Kết luận**: Ở cả 4 lượt, vòng dịch đều dừng vì **lối ra `a[j] > key` sai** (`a[j] <= key`). Trong mã cũ, **lần so làm vòng dừng đều không được đếm** vì `dem += 1` đặt trong thân `while` chỉ chạy khi `a[j] > key` đúng. Do đó tổng số phép so sánh thật là `1 + 2 + 1 + 1 = 5`, còn mã cũ chỉ báo `1` (chỉ đếm đúng 1 lần dịch của `25`).

## 5. Vì sao dòng xếp ngược trùng số đúng

Trên list xếp ngược giảm chặt `[40, 31, 25, 18, 12]`:

- **Bubble sort**: Mọi cặp kề `(a[j], a[j + 1])` ở mọi lượt đều thỏa `a[j] > a[j + 1]`. Do đó mọi phép so sánh đều đi vào nhánh `if` để đổi chỗ và cờ `swapped` luôn `True` ở mọi lượt `i = 0..n-2` (không dừng sớm). Vì vậy `số lần đổi chỗ == số phép so sánh == 4 + 3 + 2 + 1 = 10` (chỉ cần list có phần tử bằng nhau, hai số này sẽ không còn trùng).
- **Insertion sort**: Ở mỗi lượt `i`, phần tử `key = a[i]` nhỏ hơn toàn bộ `i` phần tử đứng trước nó. Điều kiện `a[j] > key` luôn đúng cho đến hết `j = 0`, nên vòng `while` **không bao giờ dừng vì `a[j] > key` sai**, mà luôn dừng vì `j` giảm xuống `-1` (`j >= 0` sai, short-circuit không thực hiện `a[j] > key`). Không có lần so sánh nào làm vòng dừng bị bỏ sót ngoài thân `while`, nên `số lần dịch == số phép so sánh == 1 + 2 + 3 + 4 = 10`.

Chính sự trùng hợp này khiến bộ kiểm thử trước chỉ chạy trên list xếp ngược đã che khuất hoàn toàn lỗi đặt bộ đếm của hai hàm.

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion |
|---|---|---|---|
| đã xếp (`[12, 18, 25, 31, 40]`) | 10 | 4 | 4 |
| gần xếp xong (`[12, 25, 18, 31, 40]`) | 10 | 7 | 5 |
| xáo trộn (`[31, 12, 40, 18, 25]`) | 10 | 9 | 8 |
| xếp ngược (`[40, 31, 25, 18, 12]`) | 10 | 10 | 10 |

Thuật toán nên dùng cho từng loại dữ liệu:

- **Đã xếp**: Dùng **Insertion sort** hoặc **Bubble sort (có cờ dừng sớm)** — cả hai chỉ tốn `n - 1` phép so sánh (`O(n)`) và 0 lần đổi chỗ/dịch; trong thực tế ưu tiên **Insertion sort** vì gọn hơn, không tốn chi phí duy trì cờ `swapped`. Tránh Selection sort vì luôn tốn `n(n - 1)/2` phép so.
- **Gần xếp xong**: Dùng **Insertion sort** (`5` phép so, ít hơn Bubble `7` và Selection `10`), vì chỉ dịch đúng các phần tử lệch vị trí cục bộ rồi dừng ngay, không phải chạy thêm một lượt quét kiểm tra cờ như Bubble sort.
- **Xáo trộn**: Dùng **Insertion sort** (`8` phép so, thấp nhất trong ba thuật toán), vì trung bình chỉ cần so khoảng một nửa đoạn đã xếp phía trước thay vì luôn so toàn bộ phần còn lại.
- **Xếp ngược**: Về số phép so sánh cả ba đều tốn `n(n - 1)/2 = 10` (`O(n^2)`), nhưng nên chọn **Selection sort** nếu xét trên tập ba thuật toán này vì Selection sort chỉ ghi/đổi chỗ tối đa `n - 1` lần (`O(n)`), tránh được `n(n - 1)/2` lần dịch/đổi chỗ của Insertion và Bubble sort.

## 7. Đếm thêm j >= 0

Trong `insertion_sort_dem`, gọi `C` là số phép so sánh dữ liệu `a[j] > key`, và `k` (`0 <= k <= n - 1`) là số lượt có `key` nhỏ hơn toàn bộ các phần tử đứng trước nó (khiến vòng `while` thoát vì `j < 0`).

- Mỗi lần `a[j] > key` được chạy thì trước đó `j >= 0` đã được kiểm tra và cho kết quả đúng (gồm `C` lần).
- Mỗi lần vòng `while` thoát tại `j = -1`, điều kiện `j >= 0` được kiểm tra thêm `1` lần và cho kết quả sai (gồm `k` lần).
- Do đó, `j >= 0` được kiểm tra `C + k` lần; nếu **đếm cả `j >= 0` lẫn `a[j] > key`**, tổng số phép kiểm tra tăng từ `C` lên `2C + k`:
  - **List đã xếp** (`k = 0`, `C = n - 1`): tăng gấp đôi từ `n - 1` lên `2(n - 1)` (với `n = 5`: từ `4` lên `8`).
  - **List xếp ngược** (`k = n - 1`, `C = n(n - 1)/2`): tăng từ `n(n - 1)/2` lên `n(n - 1) + (n - 1) = n^2 - 1` (với `n = 5`: từ `10` lên `24`).

**Kết luận "gấp đôi `n` thì số đếm gấp bao nhiêu lần" có đổi không?**
**Không đổi** (xét theo quy luật tăng trưởng khi `n` lớn):

- Với **list đã xếp** (`O(n)`): `T(2n) / T(n) = 2(2n - 1) / (2(n - 1)) ≈ 2` -> gấp đôi `n` thì số đếm vẫn **gấp ~2 lần**.
- Với **list xếp ngược / xáo trộn** (`O(n^2)`): `T(2n) / T(n) = ((2n)^2 - 1) / (n^2 - 1) ≈ 4` -> gấp đôi `n` thì số đếm vẫn **gấp ~4 lần**, vì hằng số nhân `2` bị triệt tiêu khi lập tỉ lệ và phần cộng thêm `k <= n - 1` là bậc tuyến tính không đáng kể so với `n^2`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Selection | Bubble | Insertion |
|---|---|---|---|
| List rỗng: `[]` (`n = 0`) | 0 | 0 | 0 |
| Một phần tử: `[7]` (`n = 1`) | 0 | 0 | 0 |
| 100 phần tử đã xếp: `list(range(100))` (`n = 100`) | 4950 | 99 | 99 |
| 100 phần tử xếp ngược: `list(range(100, 0, -1))` (`n = 100`) | 4950 | 4950 | 4950 |
