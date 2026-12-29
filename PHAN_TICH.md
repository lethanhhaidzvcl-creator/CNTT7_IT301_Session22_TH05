# Phân tích và thiết kế: ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không có (chọn `1`) | Danh sách `<stt>. <mã> \| <tên> \| <giá>` và `Có <n> phụ kiện` | Danh mục rỗng vẫn in `Có 0 phụ kiện` |
| 2. Ghép vừa đúng ngân sách | Chuỗi số tiền (`check_amount` -> `int`) | `<ngân sách>: <cặp>, <s> bước` | Không có cặp: `<ngân sách>: không có hai món nào vừa đúng, <s> bước`; sai tiền: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000` |
| 3. Ghép sát ngân sách nhất | Chuỗi số tiền (`check_amount` -> `int`) | `<ngân sách>: <cặp>, còn dư <số tiền>` | Không đủ 2 món / quá rẻ / rỗng: `<ngân sách>: không đủ mua hai món`; sai tiền: `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000` |
| 4. Thêm phụ kiện | `price_text` (`str`), `code` (`str`), `name` (`str`) | `Đã thêm <mã> ở vị trí <i>` (1-based) | Trùng mã: `Lỗi: Mã phụ kiện đã có: <mã>`; sai mã: `Lỗi: Mã phụ kiện phải có dạng FS và 3 chữ số`; sai tên: `Lỗi: Tên phụ kiện phải có từ 1 đến 40 ký tự` |
| 5. Thoát | Chọn `5` | `Danh mục có <n> phụ kiện. Tạm biệt!` | Chọn ngoài `1-5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `catalog = make_catalog()` (đã xếp tăng dần theo `(giá, mã)`) và `codes = {item[1] for item in catalog}`.
2. Lặp vô hạn: gọi `show_menu()`, đọc `choice`.
3. Điều nhánh `1..5`:
   - `1`: in danh mục và số lượng.
   - `2`: kiểm tra ngân sách -> `exact_pair(catalog, budget)` -> in kết quả hoặc thông báo lỗi.
   - `3`: kiểm tra ngân sách -> `closest_pair(catalog, budget)` -> in kết quả + tiền dư hoặc thông báo lỗi.
   - `4`: đọc giá, mã, tên -> `add_item(...)` -> in vị trí chèn (1-based) hoặc thông báo lỗi.
   - `5`: in tổng kết và `break`.
   - Khác: in thông báo lựa chọn không hợp lệ.

## 3. Các bước, lưu đồ của exact_pair; chạy tay

### Các bước `exact_pair`
- **B1:** Khởi tạo `left = 0`, `right = len(catalog) - 1`, `steps = 0`.
- **B2:** Lặp khi `left < right`.
- **B3:** Tính `total = catalog[left][0] + catalog[right][0]`, tăng `steps += 1`.
- **B4:** Nếu `total == budget`, trả về `(catalog[left], catalog[right]), steps`.
- **B5:** Nếu `total < budget`, tăng `left += 1`; ngược lại giảm `right -= 1`.
- **B6:** Kết thúc vòng lặp, trả về `None, steps`.

### Lưu đồ
```text
[Bắt đầu: left=0, right=n-1, steps=0]
          │
          ▼
   ┌─► (left < right?) ──No──► [Trả None, steps]
   │        │Yes
   │        ▼
   │  [total = price[left]+price[right], steps++]
   │        │
   │        ├── total == budget ──► [Trả (left, right), steps]
   │        ├── total < budget  ──► [left += 1] ──┐
   │        └── total > budget  ──► [right -= 1] ─┤
   └──────────────────────────────────────────────┘
```

### Chạy tay ngân sách `800.000đ` (danh mục 8 món: 90k, 150k, 250k, 250k, 390k, 490k, 650k, 890k)

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 (90k) | 7 (890k) | 980k | > 800k | `hi -= 1` |
| 2 | 0 (90k) | 6 (650k) | 740k | < 800k | `lo += 1` |
| 3 | 1 (150k) | 6 (650k) | 800k | == 800k | Dừng, trả `(FS201, FS202)` |

### Chạy tay ngân sách `180.000đ`

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| 1 | 0 (90k) | 7 (890k) | 980k | > 180k | `hi -= 1` |
| 2 | 0 (90k) | 6 (650k) | 740k | > 180k | `hi -= 1` |
| 3 | 0 (90k) | 5 (490k) | 580k | > 180k | `hi -= 1` |
| 4 | 0 (90k) | 4 (390k) | 480k | > 180k | `hi -= 1` |
| 5 | 0 (90k) | 3 (250k) | 340k | > 180k | `hi -= 1` |
| 6 | 0 (90k) | 2 (250k) | 340k | > 180k | `hi -= 1` |
| 7 | 0 (90k) | 1 (150k) | 240k | > 180k | `hi -= 1` (dừng vì `lo == hi`) |

## 4. Vì sao bỏ được một món

Điều kiện cần là danh mục **đã xếp tăng dần theo giá**.
- Khi `price[lo] + price[hi] < budget`: mọi cặp `(lo, k)` với `lo < k <= hi` đều có tổng `<= price[lo] + price[hi] < budget`, nên `lo` không thể tạo tổng bằng `budget` với bất kỳ phần tử nào bên trái `hi`. Ta loại `lo` (`lo += 1`).
- Khi `price[lo] + price[hi] > budget`: mọi cặp `(k, hi)` với `lo <= k < hi` đều có tổng `>= price[lo] + price[hi] > budget`, nên `hi` không thể tạo tổng bằng `budget` với bất kỳ phần tử nào bên phải `lo`. Ta loại `hi` (`hi -= 1`).

## 5. Thiết kế closest_pair; chạy tay 1.000.000đ

- **Khi nào ghi kỷ lục:** khi `total <= budget` và `total > best_total` (dùng `>` nghiêm ngặt để giữ cặp gặp trước khi hòa tổng).
- **Khi `total <= budget` dịch con trỏ nào:** tăng `left += 1`. Vì `price[right]` đã là giá lớn nhất còn xét cho `left` hiện tại; nếu giảm `right`, tổng chỉ nhỏ đi hoặc giữ nguyên, trong khi tăng `left` cho phép thử tổng lớn hơn tiến gần `budget`.
- **Chạy tay `1.000.000đ`:**
  - `left=0 (90k), right=7 (890k)` -> `total=980k <= 1.000k` -> cập nhật kỷ lục `980k` `(FS204, FS205)`, `left=1`.
  - Các bước tiếp theo với `right=7` đều `> 1.000k` nên `right` giảm dần tới `1`; vòng lặp kết thúc, trả `(FS204, FS205)` (dư `20.000đ`).

## 6. Big-O

| Thao tác | Bản thử mọi cặp (cũ) | Bản hai con trỏ / `bisect` (mới) |
|---|---|---|
| `exact_pair` | $O(n^2)$ | $O(n)$, tối đa $\max(n - 1, 0)$ bước |
| `closest_pair` | $O(n^2)$ | $O(n)$, tối đa $\max(n - 1, 0)$ bước |
| `add_item` | $O(n \log n)$ (nếu sort lại) | Tìm vị trí $O(\log n)$, dịch chuyển chèn list $O(n)$ |
