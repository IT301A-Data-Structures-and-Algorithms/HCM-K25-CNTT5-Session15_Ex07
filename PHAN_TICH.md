# Phân tích lỗi: bảng Flash Sale

Mã cũ (đánh số dòng trong thân hàm):

```python
board.append(price)                      # (1)
j = len(board) - 2                       # (2)
while j > 0 and board[j] >= price:       # (3)
    board[j + 1] = board[j]              # (4)
    j -= 1                               # (5)
board[j + 1] = price                     # (6)
return j                                 # (7)
```

## 1. Chạy tay thêm 89

Bảng ban đầu `[49, 79, 99, 99, 149]`. Dòng (1) thêm tạm 89 vào cuối thành `[49, 79, 99, 99, 149, 89]`, dòng (2) cho `j = 4`.

| j | So sánh | Dịch? | board |
|---|---|---|---|
| 4 | `4 > 0` đúng, `board[4]=149 >= 89` đúng | Có, `board[5] = 149` | `[49, 79, 99, 99, 149, 149]` |
| 3 | `3 > 0` đúng, `board[3]=99 >= 89` đúng | Có, `board[4] = 99` | `[49, 79, 99, 99, 99, 149]` |
| 2 | `2 > 0` đúng, `board[2]=99 >= 89` đúng | Có, `board[3] = 99` | `[49, 79, 99, 99, 99, 149]` |
| 1 | `1 > 0` đúng, `board[1]=79 >= 89` **sai** | Không, dừng | `[49, 79, 99, 99, 99, 149]` |

- Ô được đặt giá mới: `j + 1 = 2`, nên `board = [49, 79, 89, 99, 99, 149]` (bảng đúng).
- Giá trị trả về: `j = 1`, **sai**; đúng phải là 2. Giao diện tô sáng ô 79, ô ngay trước món mới.

## 2. Thêm 29

Bảng lúc này `[49, 79, 89, 99, 99, 99, 149]` (7 món). Thêm tạm 29 vào cuối, `j = 6`.

- `j = 6, 5, 4, 3, 2, 1`: mọi phần tử 149, 99, 99, 99, 89, 79 đều `>= 29` nên lần lượt bị dịch sang phải.
- `j = 0`: điều kiện `j > 0` **sai**, vòng lặp dừng **mà không so sánh** `board[0] = 49` với 29.
- Dòng (6) đặt 29 vào ô `j + 1 = 1`: `[49, 29, 79, 89, 99, 99, 99, 149]`. Hàm trả về `0`.

29 không lên được ô 0 vì điều kiện `j > 0` chặn việc xét ô 0: phần tử 49 ở ô 0 không bao giờ được dịch sang phải. Lối ra "đã đi qua ô 0" phải là `j < 0`, tức điều kiện lặp phải là `j >= 0`. Bảng không còn tăng dần (49 > 29).

## 3. Thêm 99 khi đã có hai món 99

Bảng `[49, 79, 89, 99, 99, 149]`, thêm tạm 99 vào cuối, `j = 5`.

| j | So sánh `board[j] >= 99` | Dịch? |
|---|---|---|
| 5 | `149 >= 99` đúng | Có |
| 4 | `99 >= 99` đúng | Có, món 99 cũ bị đẩy ra sau |
| 3 | `99 >= 99` đúng | Có, món 99 cũ thứ hai cũng bị đẩy ra sau |
| 2 | `89 >= 99` sai | Dừng |

- Mã cũ đặt món mới vào **ô 3**, đứng **trước** hai món 99 cũ (ô 4, 5). Hàm trả về 2.
- Theo quy tắc "món mới đứng sau mọi món cùng giá", món mới phải ở **ô 5** (sau hai món 99 ở ô 3, 4).
- Dòng gây khác biệt: **dòng (3)**, phép `>=` dịch cả món cùng giá. Phải dùng `>` để chỉ dịch món đắt hơn; với `>` vòng dừng ngay ở `j = 4` (`99 > 99` sai) và món mới vào ô 5.

## 4. Lỗi vị trí trả về

- Dòng **(7)** `return j` sai. Khi vòng dịch dừng ở `j`, ô trống (nơi đặt giá mới ở dòng 6) là `j + 1`, nên phải `return j + 1`. Vì vậy mọi vị trí trả về đều nhỏ hơn thật một đơn vị.
- Bảng trống: sau `append` bảng có 1 phần tử, `j = len(board) - 2 = -1`. Vòng lặp không chạy, dòng (6) đặt giá vào ô `-1 + 1 = 0` (đúng), nhưng dòng (7) trả về `j = -1`, một ô không tồn tại.

## 5. Danh sách lỗi và dữ liệu làm lộ

Tổng cộng **3 lỗi**. Dữ liệu nhỏ nhất xét từng lỗi riêng (giả sử hai lỗi kia đã sửa):

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Không xét ô 0: `j > 0` phải là `j >= 0` | (3) | `board = [5]`, thêm `1`: mã lỗi cho `[5, 1]` (không tăng dần); đúng là `[1, 5]` |
| Dịch cả món cùng giá: `>=` phải là `>` | (3) | `board = [5]`, thêm `5`: mã lỗi trả về vị trí 0 (món mới chen trước món cũ); đúng là 1 |
| Trả về sai ô: `return j` phải là `return j + 1` | (7) | `board = []`, thêm `5`: mã lỗi trả về −1; đúng là 0 |

Ghi chú: với lỗi `>=`, list sau khi chèn vẫn là `[5, 5]` vì hai số bằng nhau trông giống hệt nhau; lỗi chỉ lộ ra qua **vị trí trả về** (ô được tô sáng) hoặc khi phần tử mang thêm thông tin (shop nào đăng).

## 6. Số phép so sánh khi thêm một món

Sau khi sửa, mỗi vòng lặp so sánh `board[j] > price` một lần (không tính phép kiểm tra chỉ số `j >= 0`). Với bảng có `n` món:

- **Ít nhất: 1 phép so sánh** (với `n >= 1`), khi giá mới **lớn hơn hoặc bằng** món cuối bảng (đắt nhất hoặc bằng giá đắt nhất): `board[n-1] > price` sai ngay, không dịch món nào. Bảng trống thì 0 phép so sánh.
- **Nhiều nhất: n phép so sánh**, khi giá mới **nhỏ hơn hoặc bằng** món đầu bảng mà nhỏ hơn mọi món khác, điển hình là **rẻ hơn mọi món** (món 29): phải so với cả n món, dịch cả n món rồi thoát vì `j < 0`.

Vậy một lần thêm tốn O(1) trong trường hợp tốt nhất và O(n) trong trường hợp xấu nhất (cả so sánh lẫn dịch).

## 7. So với xếp lại cả bảng

Nếu thêm vào cuối rồi gọi Insertion sort cho cả bảng `n + 1` phần tử:

- Insertion sort phải chạy `n` lượt (i = 1..n). Với `n` món đầu đã xếp sẵn, mỗi lượt i = 1..n−1 vẫn tốn **ít nhất 1 phép so sánh** chỉ để xác nhận phần tử đã đúng chỗ: lãng phí `n − 1` phép so sánh.
- Lượt cuối (chèn món mới) tốn đúng như cách chèn một lượt: từ 1 đến n.
- Tổng: từ `n` đến `2n − 1` phép so sánh, so với **1 đến n** của cách chèn một lượt.

Cách chèn một lượt tận dụng điều kiện "bảng đã xếp sẵn": chỉ làm phần việc thật sự cần (lượt cuối), bỏ hẳn `n − 1` lượt kiểm tra thừa. Ví dụ khi món mới đắt nhất, chèn một lượt chỉ tốn 1 phép so sánh, còn xếp lại cả bảng vẫn tốn `n` phép.

## 8. Bộ dữ liệu thử

Đã chạy `insert_sorted` sau khi sửa với từng bộ:

| Dữ liệu | board và vị trí mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bảng trống: `[]`, thêm 59 | `[59]`, vị trí 0 | `[59]`, vị trí 0 ✅ |
| Giá rẻ nhất: `[49, 79, 99]`, thêm 29 | `[29, 49, 79, 99]`, vị trí 0 | `[29, 49, 79, 99]`, vị trí 0 ✅ |
| Giá đắt nhất: `[49, 79, 99]`, thêm 199 | `[49, 79, 99, 199]`, vị trí 3 | `[49, 79, 99, 199]`, vị trí 3 ✅ |
| Giá trùng: `[49, 99, 99, 149]`, thêm 99 | `[49, 99, 99, 99, 149]`, vị trí 3 (sau hai món 99 cũ) | `[49, 99, 99, 99, 149]`, vị trí 3 ✅ |
| Giá ở giữa: `[49, 79, 99, 149]`, thêm 89 | `[49, 79, 89, 99, 149]`, vị trí 2 | `[49, 79, 89, 99, 149]`, vị trí 2 ✅ |

Ngoài ra:

- `python flash_sale.py` in đúng năm dòng "Kết quả đúng cần hiển thị".
- `pytest -q`: `5 passed`.
