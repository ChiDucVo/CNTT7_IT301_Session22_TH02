# Phân tích và thiết kế: số vé theo khoảng ngày Galaxy Cinema

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem số vé từng ngày** | Lựa chọn `"1"` (`str`) | In từng dòng `Ngày <d>: <số> vé` (`d` từ `1`), cuối cùng `Có <n> ngày`. | Ngày có `0` vé (Bẫy 4) vẫn hiển thị bình thường `Ngày <d>: 0 vé`. |
| **2. Tổng vé trong khoảng ngày** | Lựa chọn `"2"` (`str`), `Từ ngày`, `Đến ngày` (`str`) | `Ngày <a> đến <b>: <tổng> vé` (tính gồm cả hai đầu qua 1 phép trừ trên `prefix`). | - Ngày `< 1`, `> n` hoặc không nguyên (Bẫy 2): `Lỗi: Ngày phải là số nguyên từ 1 đến <n>`<br>- Khoảng ngược `a > b` (Bẫy 2): `Lỗi: Khoảng ngày không hợp lệ: <a> - <b>`<br>- Khoảng 1 ngày `a == b` (Bẫy 1): trả đúng số vé ngày `a`. |
| **3. Trung bình trong khoảng ngày** | Lựa chọn `"3"` (`str`), `Từ ngày`, `Đến ngày` (`str`) | `Trung bình ngày <a> đến <b>: <x> vé/ngày` (làm tròn 1 chữ số thập phân). | Báo lỗi ngày ngoài `[1, n]` hoặc khoảng ngược `a > b` tương tự Chức năng 2; dùng được ngay cả ngày mới thêm (Bẫy 3). |
| **4. Thêm ngày mới** | Lựa chọn `"4"` (`str`), số vé (`str`) | Nối số vé vào `sales`, cập nhật `prefix` tại chỗ bằng 1 lần `append` và in `Đã thêm ngày <d>: <số> vé`. | - Số vé `0` hợp lệ (Bẫy 4).<br>- Số âm, `> 100000`, số thực hoặc chữ (Bẫy 3): `Lỗi: Số vé phải là số nguyên từ 0 đến 100000` (không thêm vào `sales` hay `prefix`). |
| **5. Thoát** | Lựa chọn `"5"` (`str`) | `Tổng <t> vé trong <n> ngày. Tạm biệt!` và kết thúc chương trình. | Nhập lựa chọn menu ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (không dừng chương trình). |

## 2. Luồng chương trình

```text
B1: Khởi tạo sales = make_sales() và dựng mảng cộng dồn prefix = build_prefix(sales) đúng MỘT lần.
B2: Lặp vô hạn:
    - Gọi show_menu() in 5 chức năng.
    - Đọc lựa chọn choice từ bàn phím.
    - choice == "1": duyệt sales in từng ngày và tổng số ngày.
    - choice == "2": gọi ask_range(len(sales)) và tickets_between(prefix, first, last) trong try/except ValueError.
    - choice == "3": gọi ask_range(len(sales)) và average_between(prefix, first, last) trong try/except ValueError.
    - choice == "4": đọc số vé -> gọi add_day(sales, prefix, text) trong try/except ValueError.
    - choice == "5": in "Tổng <prefix[-1]> vé trong <len(sales)> ngày. Tạm biệt!" và thoát vòng lặp.
    - Khác: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.".
```

## 3. Mảng cộng dồn của 14 ngày mẫu; công thức và chạy tay

Bảng `prefix` của `sales = [120, 95, 80, 150, 210, 340, 310, 130, 90, 85, 160, 230, 360, 330]`:

| Ngày | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `sales` | - | `120` | `95` | `80` | `150` | `210` | `340` | `310` | `130` | `90` | `85` | `160` | `230` | `360` | `330` |
| `prefix` | `0` | `120` | `215` | `295` | `445` | `655` | `995` | `1305` | `1435` | `1525` | `1610` | `1770` | `2000` | `2360` | `2690` |

- **Công thức tổng vé từ ngày `a` đến ngày `b` (1-indexed, gồm cả hai đầu):**
  $$\text{tickets\_between}(\text{prefix}, a, b) = \text{prefix}[b] - \text{prefix}[a - 1]$$
- **Vì sao dùng ô `a - 1` chứ không phải ô `a`:** `prefix[b]` là tổng vé từ ngày `1` đến hết ngày `b`; `prefix[a]` đã cộng luôn số vé của ngày `a` rồi. Nếu trừ `prefix[a]` sẽ làm mất số vé của ngày đầu `a`. Vì vậy phải trừ `prefix[a - 1]` (tổng từ ngày `1` đến ngày `a - 1`) để giữ nguyên ngày `a` trong khoảng kết quả.
- **Chạy tay:**
  - **Ngày `5` đến `7`:** `prefix[7] - prefix[5 - 1] = prefix[7] - prefix[4] = 1305 - 445 = 860` (đúng bằng `210 + 340 + 310 = 860`).
  - **Ngày `7` đến `7`:** `prefix[7] - prefix[7 - 1] = prefix[7] - prefix[6] = 1305 - 995 = 310` (đúng bằng số vé ngày `7`).

## 4. Thêm ngày mới; sửa ngày cũ

- **Vì sao thêm một ngày chỉ cần một lần `append`:** Vì `prefix[-1]` đã lưu tổng cộng dồn của tất cả các ngày từ `1` đến `n`. Khi thêm ngày `n + 1` có `ticket_count` vé vào cuối `sales`, tổng cộng dồn mới bằng đúng `prefix[-1] + ticket_count`, nên chỉ cần `prefix.append(prefix[-1] + ticket_count)` trong $O(1)$ mà không cần dựng lại cả mảng từ đầu.
- **Nếu sửa số vé của một ngày cũ `d`:** Việc thay đổi ngày `d` làm mọi tổng cộng dồn từ `prefix[d]` trở về sau (`prefix[d..n]`) đều bị sai theo, nên phải cập nhật lại toàn bộ phần hậu tố `prefix[d:]` (cộng thêm lượng chênh lệch `new_val - old_val` vào `prefix[k]` với `k >= d`) hoặc dựng lại phần `prefix` từ ngày `d`, tốn thời gian $O(n)$ trong trường hợp xấu nhất (hoặc dùng cấu trúc chuyên dụng hơn như cây Fenwick / Segment Tree nếu phải sửa thường xuyên).

## 5. Số phép cộng và Big-O

Xét trường hợp xấu nhất: **300.000 ngày**, **200.000 câu hỏi** (mỗi câu hỏi phủ gần hết 300.000 ngày):
- **Bản cũ (cộng từng ngày cho mỗi câu hỏi):** Mỗi câu hỏi thực hiện tới $300.000 - 1 \approx 300.000$ phép cộng $\rightarrow$ $200.000 \times 300.000 \approx \mathbf{60.000.000.000}$ **(60 tỷ) phép cộng** $\rightarrow$ treo chương trình.
- **Bản mới (dùng mảng cộng dồn):** Dựng `prefix` mất $300.000$ phép cộng, cộng thêm $200.000$ phép trừ cho 200.000 câu hỏi $\rightarrow$ tổng chỉ tốn khoảng **500.000 phép tính** (giảm hàng trăm nghìn lần).
- **Độ phức tạp Big-O:**
  - Dựng mảng cộng dồn (`build_prefix`): thời gian **$O(n)$**, bộ nhớ phụ **$O(n)$**.
  - Trả lời một câu hỏi (`tickets_between`, `average_between`): thời gian **$O(1)$**, bộ nhớ phụ **$O(1)$**.
  - Thêm một ngày mới (`add_day`): thời gian **$O(1)$** (amortized), bộ nhớ phụ **$O(1)$**.
