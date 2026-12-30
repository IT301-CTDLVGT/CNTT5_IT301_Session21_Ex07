# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

- Với bộ 2 `([480], 960)`, hàm `brute` hiện tại trả về `(0, 0)` thay vì `None`.
- Chạy tay hai vòng lặp với `prices = [480]` (`len(prices) = 1`), `budget = 960`:
  - Vòng ngoài `for i in range(1)`: `i = 0`.
  - Vòng trong `for j in range(i, 1)` (tức `range(0, 1)`): `j = 0`.
  - Kiểm tra `prices[0] + prices[0] == 960` → `480 + 480 == 960` (đúng) → hàm trả về `(0, 0)`.
- **Dòng sai:** `for j in range(i, len(prices)):` (dòng 23). Vòng lặp trong cho phép `j = i`, khiến một dịch vụ bị ghép với chính nó. Cần sửa thành `for j in range(i + 1, len(prices)):` để luôn bảo đảm `i < j`.
- **Vì sao bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai:** Bản đối chiếu là chuẩn để chấm đúng/sai cho mọi hàm mới. Nếu hàm cần kiểm tra sai nhưng bản đối chiếu đúng thì lỗi sẽ bị bắt ngay. Ngược lại, khi bản đối chiếu sai, toàn bộ kết quả kiểm chứng đều lệch theo: hàm đúng bị báo sai (khiến nhóm suýt loại bỏ `find_hash`), còn hàm sai lại có nguy cơ được báo đúng và lọt vào sản phẩm.

## 2. Bộ 5: hai cặp đúng

- Với bộ 5 `([400, 100, 500, 200], 600)`:
  - `brute` trả về `(0, 3)` vì xét `i = 0` (`400`) trước và tìm thấy `j = 3` (`200`) có `400 + 200 = 600`.
  - `find_hash` trả về `(1, 2)` vì khi duyệt tới `j = 2` (`500`), giá trị cần tìm `need = 600 - 500 = 100` đã xuất hiện trong `seen` ở vị trí `1`.
- **Cả hai cặp đều đúng**, vì:
  - `(0, 3)`: `0 <= 0 < 3 < 4` và `prices[0] + prices[3] = 400 + 200 = 600`.
  - `(1, 2)`: `0 <= 1 < 2 < 4` và `prices[1] + prices[2] = 100 + 500 = 600`.
- **Dòng sai trong `is_valid`:** `return result == brute(prices, budget)` (dòng 31). Phép so sánh `==` ép mọi hàm phải trả đúng cặp đầu tiên mà `brute` tìm ra, nên `(1, 2) == (0, 3)` cho `False` và báo sai cho `find_hash` dù đáp án của nó hoàn toàn hợp lệ.

## 3. Ba điều kiện của một cặp hợp lệ

Để một cặp `(i, j)` là đáp án hợp lệ của bài toán, cần thỏa mãn đồng thời ba điều kiện:

1. **Vị trí hợp lệ trong danh sách:** Cả `i` và `j` đều không âm và nhỏ hơn số phần tử của `prices` (`0 <= i < len(prices)` và `0 <= j < len(prices)`).
2. **Hai vị trí phân biệt theo thứ tự tăng dần:** Vị trí đứng trước phải nhỏ hơn chặt vị trí đứng sau (`i < j`), tức không được ghép một dịch vụ với chính nó và không trả thứ tự ngược.
3. **Tổng đúng bằng giá trị voucher:** Tổng hai mức giá tại hai vị trí đó bằng đúng `budget` (`prices[i] + prices[j] == budget`).

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| Chỉ số nằm trong phạm vi danh sách (`0 <= i < len(prices)` và `0 <= j < len(prices)`) | `(1, 4)` với `([400, 100, 500, 200], 600)` vì vị trí `4` vượt ngoài danh sách; hoặc `(-1, 1)` với `([300, 300], 600)` vì vị trí âm |
| Vị trí đầu nhỏ hơn chặt vị trí sau (`i < j`) | `(0, 0)` với `([480], 960)` do ghép một giá với chính nó; hoặc `(3, 0)` với `([400, 100, 500, 200], 600)` do trả ngược thứ tự |
| Tổng hai phần tử bằng đúng ngân sách (`prices[i] + prices[j] == budget`) | `(0, 1)` với `([400, 100, 500, 200], 600)` vì `400 + 100 = 500 != 600` |

## 4. Trường hợp không có cặp

- **Vì sao `is_valid` vẫn phải gọi `brute` khi không có cặp:** Để khẳng định `None` là đáp án đúng (hoặc khẳng định bài toán thực sự vô nghiệm), không thể kiểm tra một cặp đơn lẻ mà phải chắc chắn rằng *không tồn tại bất kỳ cặp `(i, j)` hợp lệ nào* trong toàn bộ danh sách `prices`. Do đó `is_valid` cần gọi `brute(prices, budget)` để kiểm tra sự tồn tại của nghiệm; nếu không gọi, một hàm luôn trả `None` sẽ vượt qua mọi bộ test dù thực tế có cặp đúng.
- **Khi hàm cần kiểm tra trả `(0, 1)` cho list rỗng `([], 500)`:**
  - Trong `is_valid` sau khi sửa, nhánh đầu tiên kiểm tra `if brute(prices, budget) is None: return result is None`. Vì `brute([], 500)` trả `None`, kết quả `(0, 1)` bị bắt ngay tại **nhánh không có cặp nào** (`(0, 1) is None` → `False`).
  - (Ngoài ra, nếu có đi xuống nhánh kiểm tra cặp thì điều kiện biên `0 <= i < j < len(prices)` cũng loại ngay vì `1 < 0` là `False`.)

## 5. adjacent_only sau khi sửa

- **Vì sao `adjacent_only` qua được bộ 4 và bộ 5:**
  - Ở bộ 4 `([150, 320, 480, 250, 600, 410], 730)`: có hai cặp đúng là `(1, 5)` (`320 + 410`) và `(2, 3)` (`480 + 250`). Vì cặp `(2, 3)` tình cờ đứng kề nhau nên `adjacent_only` tìm ra `(2, 3)` — một đáp án hợp lệ.
  - Ở bộ 5 `([400, 100, 500, 200], 600)`: có hai cặp đúng là `(0, 3)` (`400 + 200`) và `(1, 2)` (`100 + 500`). Vì cặp `(1, 2)` cũng đứng kề nhau nên `adjacent_only` tìm ra `(1, 2)` và qua được kiểm tra.
- **Nếu bỏ bộ 6 khỏi danh sách:** Bộ 6 `([100, 500, 300, 400], 500)` là bộ duy nhất có cặp đúng không kề nhau `(0, 3)`. Nếu bỏ bộ này, `adjacent_only` sẽ đạt cả 5 bộ còn lại (`adjacent_only: đạt mọi bộ`) giống hệt `find_hash`, khiến bộ đối chiếu không phát hiện ra lỗi logic của `adjacent_only` và để hàm sai lọt qua kiểm thử.

## 6. Hai bộ dữ liệu bổ sung

1. **Bắt hàm trả vị trí theo thứ tự ngược `(j, i)`:**
   - Bộ dữ liệu: `([200, 300], 500)`.
   - Giải thích: Cặp đúng duy nhất là `(0, 1)`. Nếu hàm sai trả về `(1, 0)`, `is_valid` sẽ từ chối vì vi phạm điều kiện `i < j` (`1 < 0` là `False`).
2. **Bắt hàm ghép một giá với chính nó `(i, i)`:**
   - Bộ dữ liệu: `([250, 100], 500)`.
   - Giải thích: Không có hai dịch vụ phân biệt nào có tổng bằng `500` (đáp án đúng duy nhất là `None`), nhưng `prices[0] + prices[0] = 250 + 250 = 500`. Nếu hàm sai ghép phần tử vị trí `0` với chính nó và trả `(0, 0)`, `is_valid` sẽ bắt được ngay.

## 7. Chi phí của bộ đối chiếu

- Với $m$ bộ dữ liệu, mỗi bộ có $n$ giá:
  - Ở mỗi bộ, `is_valid` gọi `brute(prices, budget)` duyệt hai vòng lặp lồng nhau ($O(n^2)$ thời gian, tối đa $\frac{n(n-1)}{2}$ phép kiểm tra), và `cross_check` gọi thêm `func(prices, budget)` tốn $T_{\text{func}}(n)$ (ví dụ $O(n)$ với `find_hash`).
  - Tổng chi phí của `cross_check` là $O(m \cdot (n^2 + T_{\text{func}}(n)))$, với các hàm cần kiểm tra $O(n)$ thì chi phí bị chi phối bởi `brute` là $O(m \cdot n^2)$.
- **Vì sao bộ đối chiếu chỉ dùng dữ liệu nhỏ:** Vì bản đối chiếu `brute` có độ phức tạp bậc hai $O(n^2)$, nếu đưa dữ liệu lớn (hàng chục nghìn phần tử) qua nhiều bộ test thì thời gian chạy sẽ rất lâu. Mục đích của bộ đối chiếu là kiểm tra *tính đúng đắn* trên các tình huống dễ gây lỗi (rỗng, 1 phần tử, phần tử trùng, nhiều cặp đúng, cặp xa nhau) — những lỗi này đều bộc lộ ngay trên dữ liệu nhỏ; việc đo hiệu năng trên dữ liệu lớn cần thực hiện ở bước đo tốc độ riêng sau khi đã chắc chắn hàm đúng.

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | `[]` (`find_hash: đạt mọi bộ`) |
| `adjacent_only` | `[6]` (`adjacent_only: sai ở bộ 6`) |
| `lambda prices, budget: None` (luôn trả `None`) | `[3, 4, 5, 6]` (sai ở bộ 3, 4, 5, 6) |
