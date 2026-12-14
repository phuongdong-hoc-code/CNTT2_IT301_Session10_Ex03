# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các mẫu in | Lựa chọn `1` (`str`) | Danh sách `<stt>. <mẫu_in>` theo thứ tự hiện có | Nếu danh sách rỗng: không in dòng mẫu nào (hoặc giữ nguyên danh sách hiện tại) |
| 2. Thêm mẫu in | Lựa chọn `2` (`str`), nội dung mẫu (`str`) | `Đã thêm mẫu <stt_mới>.` và thêm mẫu đã `strip()` vào danh sách | - Mẫu rỗng hoặc `> 200` ký tự sau `strip()`: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`<br>- Mẫu sai ngoặc / nháy kép: `Lỗi: <thông báo lỗi đầu tiên của check_template>` |
| 3. Kiểm tra một mẫu | Lựa chọn `3` (`str`), cách kiểm tra `1`/`2` (`str`), mẫu in (`str`) | - Cách `1`: `Hợp lệ`<br>- Cách `2`: `Hợp lệ` | - Cách `1` khi lỗi: `Không hợp lệ`<br>- Cách `2` khi lỗi: in thông báo lỗi đầu tiên (`Vị trí <p>: dấu '<c>' không có dấu mở`, `Vị trí <p>: dấu '<c>' không khớp với '<o>' ở vị trí <q>`, `Vị trí <q>: dấu nháy kép chưa được đóng`, hoặc `Vị trí <q>: dấu '<o>' chưa được đóng`)<br>- Cách kiểm tra sai (`!= "1"` và `!= "2"`): `Lựa chọn không hợp lệ.` |
| 4. Thoát | Lựa chọn `4` (`str`) | `Đã lưu các mẫu in. Tạm biệt!` và kết thúc vòng lặp | - Nhập sai menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` và tiếp tục vòng lặp |

## 2. Luồng chương trình

1. Khởi tạo `templates = make_templates()`.
2. Vòng lặp chính chạy đến khi người dùng chọn `4`:
   - In menu chính bằng `show_menu()` và nhận `choice` từ `input("Chọn chức năng (1-4): ").strip()`.
   - Nếu `choice == "1"`: duyệt `templates` từ chỉ mục `1` và in `<index>. <template>`.
   - Nếu `choice == "2"`: đọc mẫu đầu vào, gọi `add_template(templates, raw_text)`. Nếu có `ValueError`, in `Lỗi: <error>`; ngược lại in `Đã thêm mẫu <len(templates)>.`.
   - Nếu `choice == "3"`: in `1. Chỉ báo đúng/sai  2. Chi tiết lỗi`, đọc cách kiểm tra:
     - Nếu không thuộc `{"1", "2"}`: in `Lựa chọn không hợp lệ.` rồi quay lại menu chính.
     - Đọc mẫu in (`raw_text.strip()`), nếu chọn `1` thì in `Hợp lệ` / `Không hợp lệ`; nếu chọn `2` thì in `Hợp lệ` (nếu `None`) hoặc thông báo lỗi từ `check_template`.
   - Nếu `choice == "4"`: in `Đã lưu các mẫu in. Tạm biệt!` và thoát.
   - Các lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

## 3. Chạy tay check_template

### Ví dụ 1: `Giảm (10%]` (độ dài 10 ký tự, đánh số từ 1)
- Vị trí `1..5` (`Giảm `): không có ngoặc -> ngăn xếp rỗng `[]`.
- Vị trí `6` (`(`): đẩy `('(', 6)` vào ngăn xếp -> ngăn xếp (đáy -> đỉnh): `[('(', 6)]`.
- Vị trí `7..9` (`10%`): không có ngoặc -> ngăn xếp `[('(', 6)]`.
- Vị trí `10` (`]`): dấu đóng `']'` cần mở `'['`, nhưng đỉnh ngăn xếp là `'('` ở vị trí `6` -> dừng ngay tại lỗi đầu tiên.

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` (vị trí 6) | `[('(', 6)]` | Đưa dấu mở `(` tại vị trí 6 vào đỉnh |
| `Giảm (10%]` | `]` (vị trí 10) | `[('(', 6)]` (lỗi tại vị trí 10) | `Vị trí 10: dấu ']' không khớp với '(' ở vị trí 6` |

### Ví dụ 2: `([)]` (độ dài 4 ký tự, đánh số từ 1)
- Vị trí `1` (`(`): đẩy `('(', 1)` -> `[('(', 1)]`.
- Vị trí `2` (`[`): đẩy `('[', 2)` -> `[('(', 1), ('[', 2)]`.
- Vị trí `3` (`)`): dấu đóng `')'` cần mở `'('`, nhưng đỉnh ngăn xếp là `'['` ở vị trí `2` -> dừng ngay tại lỗi đầu tiên.

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy -> đỉnh) | Kết luận |
|---|---|---|---|
| `([)]` | `(` (vị trí 1) | `[('(', 1)]` | Đưa dấu mở `(` tại vị trí 1 vào ngăn xếp |
| `([)]` | `[` (vị trí 2) | `[('(', 1), ('[', 2)]` | Đưa dấu mở `[` tại vị trí 2 lên đỉnh |
| `([)]` | `)` (vị trí 3) | `[('(', 1), ('[', 2)]` (lỗi tại vị trí 3) | `Vị trí 3: dấu ')' không khớp với '[' ở vị trí 2` |

## 4. Big-O, bộ nhớ

- **Vì sao chỉ đếm số ngoặc là không đủ:**
  - Việc đếm riêng tổng số ngoặc mở và ngoặc đóng chỉ kiểm tra được điều kiện cần về số lượng, không kiểm tra được thứ tự lồng nhau và loại ngoặc tương ứng (ví dụ `([)]` có số lượng từng loại ngoặc bằng nhau nhưng sai thứ tự đóng/mở).
  - Ngoài ra, đếm đơn thuần cũng không xác định được vị trí ký tự gây lỗi đầu tiên hay phân biệt ngoặc nằm trong chuỗi nháy kép `"..."`.
- **Độ phức tạp thời gian (Big-O) theo độ dài mẫu $n$:**
  - Mỗi thao tác `push`, `pop`, `peek`, `is_empty`, `size` của `LinkedStack` tốn $O(1)$.
  - `check_template(text)` quét tối đa một lượt qua $n$ ký tự của chuỗi nên thời gian là **$O(n)$**.
- **Bộ nhớ ngăn xếp nhiều nhất khi nào:**
  - Bộ nhớ ngăn xếp đạt mức lớn nhất (tối đa $O(n)$ node, khi toàn bộ $n$ ký tự đều là dấu ngoặc mở lồng nhau như `{{{{...` hoặc `([{[...`).