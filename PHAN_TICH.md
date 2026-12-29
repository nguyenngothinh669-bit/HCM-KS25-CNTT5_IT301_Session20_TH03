# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không có | Danh sách sản phẩm + `Có <n> sản phẩm` | Danh mục rỗng in `Có 0 sản phẩm` |
| 2. Lọc theo giá | `sub: str`, `price/low/high: str` | Danh sách thỏa điều kiện + `Có <k> sản phẩm` | `Lỗi: Lựa chọn lọc phải từ 1 đến 4`; `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`; không có sản phẩm in `Có 0 sản phẩm` |
| 3. Gợi ý ngân sách | `budget: str` | `Vừa túi tiền nhất: ...` và `Rẻ nhất vượt ngân sách: ...` | Không có ở đầu nào thì in `không có` ở dòng tương ứng; giá sai báo `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| 4. Thêm sản phẩm | `price_text`, `code`, `name` (`str`) | `Đã thêm <MÃ> ở vị trí <i>` (từ 1) | `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`; `Lỗi: Mã sản phẩm đã có: <MÃ>`; `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự` |
| 5. Thoát | Không có | `Danh mục có <n> sản phẩm. Tạm biệt!` | Thoát vòng lặp menu bình thường |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo `catalog = make_catalog()`, `codes = {r[1] for r in catalog}`.
2. Lặp menu chính 1–5 trong `try ... except ValueError`:
   - `1`: gọi `show_rows(catalog)`.
   - `2`: gọi `filter_menu(catalog)` (in menu phụ 1–4; `1` gọi `in_range`, `2` gọi `below`, `3` gọi `at_least`, `4` quay lại; lựa chọn khác ném `ValueError`).
   - `3`: đọc `budget`, gọi `suggest(catalog, budget)` và in hai dòng gợi ý.
   - `4`: đọc giá, mã, tên; gọi `add_product` và in vị trí `pos + 1`.
   - `5`: in tổng số sản phẩm và `return`.
   - Mọi `ValueError` được bắt và in `Lỗi: <thông báo>`.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

- **Mốc tìm với `bisect_left`**:
  - `in_range(catalog, low, high)`: `left = bisect_left(catalog, (low,))`, `right = bisect_left(catalog, (high + 1,))`, trả `catalog[left:right]`.
  - `below(catalog, price)`: `right = bisect_left(catalog, (price,))`, trả `catalog[:right]`.
  - `at_least(catalog, price)`: `left = bisect_left(catalog, (price,))`, trả `catalog[left:]`.
  - `suggest(catalog, budget)`: `pos = bisect_left(catalog, (budget + 1,))`, `best = catalog[pos - 1]` (nếu `pos > 0`), `nxt = catalog[pos]` (nếu `pos < len`).
- **Vì sao `(gia,)` đứng trước mọi sản phẩm cùng giá**: Các phần tử trong `catalog` là tuple 3 phần tử `(gia, ma, ten)`. Khi so tuple 1 phần tử `(gia,)` với `(gia, ma, ten)`, phần tử đầu bằng nhau nhưng tuple ngắn hơn luôn nhỏ hơn trong Python, nên `(gia,)` luôn đứng **trước** mọi sản phẩm có cùng `gia`.
- **Bảng vị trí trên dữ liệu mẫu (`len = 8`)**:

| Mốc tìm | `bisect_left(catalog, (moc,))` | Ý nghĩa trên dữ liệu mẫu |
|---|---:|---|
| `(3990000,)` | `1` | Đầu nhóm giá `3.990.000đ` (`NK1002`) |
| `(4000000,)` | `3` | Sau toàn bộ nhóm `3.990.000đ` (`NK1005` ở chỉ số `2`) |
| `(8990000,)` | `4` | Đầu nhóm giá `8.990.000đ` (`NK1004`) |
| `(9000000,)` | `6` | Sau toàn bộ nhóm `8.990.000đ` (`NK1008` ở chỉ số `5`) |

## 4. Mốc "giá đến + 1"

- Mốc `(high + 1,)` đứng ngay trước sản phẩm đầu tiên có giá $\ge high + 1$ (tức $> high$), nên `bisect_left(catalog, (high + 1,))` trả về đúng vị trí ngay sau toàn bộ sản phẩm có giá $\le high$.
- Nếu dùng `bisect_right(catalog, (high,))`: vì `(high,) < (high, ma, ten)`, `bisect_right` vẫn chèn **trước** các sản phẩm có giá bằng `high` (chỉ số bằng `bisect_left(catalog, (high,))`), làm bỏ sót toàn bộ sản phẩm có giá đúng bằng `high`!

## 5. Big-O

- **Truy vấn (`in_range`, `below`, `at_least`, `suggest`)**: tìm vị trí bằng `bisect_left` tốn $O(\log n)$ thời gian. Riêng `suggest` trả 2 phần tử nên tổng thời gian là $O(\log n)$, bộ nhớ phụ $O(1)$; các hàm lọc cắt lát `k` kết quả tốn $O(\log n + k)$ thời gian và $O(k)$ bộ nhớ cho list mới.
- **Thêm sản phẩm (`add_product`)**: kiểm tra trùng mã qua `set` mất $O(1)$, tìm vị trí bằng `bisect_left` mất $O(\log n)$, chèn vào list `catalog.insert` mất $O(n)$ → tổng thời gian $O(n)$, bộ nhớ phụ $O(1)$.
