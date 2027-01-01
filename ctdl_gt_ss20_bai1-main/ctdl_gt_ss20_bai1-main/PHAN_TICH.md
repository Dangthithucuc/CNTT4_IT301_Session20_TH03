# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| `1. Xem lịch theo tiêu chí` | `criterion` (`str`: `"1"`, `"2"`, hoặc `"3"`) | In danh sách bản sao đã xếp theo tiêu chí, từng dòng `<i>. <mã> \| <HH:MM> \| P<phòng> \| <phim> \| <ghế> ghế` | Không phải `"1"`, `"2"` hoặc `"3"` (sau `strip()`) → `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| `2. Đặt vé` | `code` (`str`), `seats_text` (`str`) | Trừ `qty` ghế trống của suất tương ứng; in `Đã đặt vé suất <MÃ>, còn <con_lai> ghế.` | Không tìm thấy suất → `Lỗi: Không có suất <MÃ>`; suất còn `0` ghế → `Lỗi: Suất <MÃ> đã hết vé`; số vé không nguyên hoặc ngoài `1..còn_lại` → `Lỗi: Số vé phải từ 1 đến <còn_lại>` |
| `3. Xem suất còn vé` | Không cần nhập thêm | Lọc các suất `ghế > 0`, xếp như tiêu chí `"1"` rồi in bằng `show_rows` | Tất cả suất đã hết vé → `Không còn suất nào có vé.` |
| `4. Thoát` / chọn sai | `choice` (`str`) | Nhập `4` → `Tạm biệt!` rồi thoát vòng lặp | Nhập ngoài `1-4` → `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `shows = make_shows()` gồm 6 suất chiếu mẫu (`S01`–`S06`).
2. Vòng lặp `while True`: gọi `show_menu()` và đọc `choice`.
3. Trong khối `try ... except ValueError as err`:
   - Nhánh `1`: đọc `criterion`, gọi `sort_shows(shows, criterion)` dùng hàm khóa thường (`khoa_theo_gio`, `khoa_theo_ghe`, `khoa_theo_phim`, không dùng `lambda` hay `reverse`) để trả về **list mới**, rồi in bằng `show_rows`.
   - Nhánh `2`: đọc đủ `code` và `seats_text`, gọi `book(shows, code, seats_text)` trừ số ghế trống trực tiếp trên suất gốc.
   - Nhánh `3`: gọi `still_open(shows)` lọc các suất còn ghế rồi xếp theo tiêu chí `"1"`.
   - Nhánh `4`: in `Tạm biệt!` và `break`.
4. Mọi ngoại lệ `ValueError` được bắt ở `main()` và in chuẩn `Lỗi: <thông báo>`.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Ba hàm khóa trả về tuple (đều sắp xếp tăng dần bằng `sorted(shows, key=...)`):
- **Tiêu chí `"1"` (`khoa_theo_gio`):** `(suat[2], suat[3])` — giờ tăng dần (`"09:15"` < `"19:30"`), cùng giờ thì phòng tăng dần.
- **Tiêu chí `"2"` (`khoa_theo_ghe`):** `(-suat[4], suat[2], suat[3])` — đổi dấu số ghế để ghế trống **giảm dần**, cùng ghế thì giờ tăng dần, rồi phòng tăng dần.
- **Tiêu chí `"3"` (`khoa_theo_phim`):** `(suat[1], suat[2])` — tên phim A–Z, cùng phim thì giờ tăng dần.

**Chạy tay tiêu chí `"2"` trên `make_shows()`:**

| Suất | Dữ liệu `(ghế, giờ, phòng)` | Khóa `(-ghế, giờ, phòng)` | Vị trí sau xếp |
| --- | --- | --- | --- |
| `S01` | `(42, "19:30", 3)` | `(-42, "19:30", 3)` | 5 |
| `S02` | `(120, "09:15", 1)` | `(-120, "09:15", 1)` | 1 |
| `S03` | `(42, "09:15", 2)` | `(-42, "09:15", 2)` | 3 |
| `S04` | `(0, "21:50", 1)` | `(0, "21:50", 1)` | 6 |
| `S05` | `(80, "14:00", 2)` | `(-80, "14:00", 2)` | 2 |
| `S06` | `(42, "19:30", 1)` | `(-42, "19:30", 1)` | 4 |

Thứ tự kết quả: `["S02", "S05", "S03", "S06", "S01", "S04"]`.

## 4. Vì sao reverse=True sai

Trong tiêu chí `"2"`, ta muốn **ghế trống giảm dần** nhưng nếu cùng số ghế thì **giờ chiếu và phòng phải tăng dần**.
Nếu dùng `sorted(shows, key=lambda s: (s[4], s[2], s[3]), reverse=True)`, Python sẽ **đảo ngược toàn bộ cả 3 phần tử của tuple**:
- `S01 (42, "19:30", 3)` sẽ đứng trước `S06 (42, "19:30", 1)` và đứng trước `S03 (42, "09:15", 2)` — tức **ngược yêu cầu** ở tiêu chí phụ.
Đổi dấu riêng `-suat[4]` giữ nguyên chiều tăng dần cho `giờ` và `phòng` mà chỉ đảo chiều riêng `số ghế`.

## 5. Big-O, sorted và list.sort()

- **Độ phức tạp của `sorted()` (Timsort):** thời gian trung bình/xấu nhất $O(n \log n)$, tốt nhất $O(n)$ khi danh sách gần như đã có thứ tự; bộ nhớ phụ $O(n)$. Kịch bản `20.000` suất trong `kiem_tra.py` chạy rất nhanh (dưới `2 giây`).
- **So sánh `sorted(shows, key=...)` và `shows.sort(key=...)`:**
  - `sorted()` trả về một **list mới**, giữ nguyên thứ tự gốc của `shows` (an toàn khi người dùng chỉ muốn **xem** theo nhiều tiêu chí khác nhau mà không làm thay đổi lịch gốc).
  - `list.sort()` sắp xếp **tại chỗ** và trả về `None`, nên sẽ làm mất thứ tự lên lịch ban đầu của `shows`.
