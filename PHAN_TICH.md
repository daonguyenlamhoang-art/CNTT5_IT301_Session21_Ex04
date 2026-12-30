# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với tuần mẫu `nightly = [800, 800, 950, 1200, 1200, 800, 750]` (7 đêm):

- Mảng do `build_prefix` hiện tại trả về: `[800, 1600, 2550, 3750, 4950, 5750, 6500]` (dài `7`, chỉ số từ `0` đến `6`).
- Mảng đúng theo đặc tả: `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` (dài `8`, chỉ số từ `0` đến `7`).

Hai mảng khác nhau ở hai điểm:
- Mảng hiện tại thiếu phần tử `0` ở đầu (`prefix[0] = 0`, tổng giá của 0 đêm đầu) vì khởi tạo `prefix = []` thay vì `prefix = [0]`, nên ngắn hơn 1 phần tử (`len(nightly)` thay vì `len(nightly) + 1`).
- Toàn bộ các giá trị còn lại bị lệch sang trái 1 chỉ số: trong mảng hiện tại, `prefix[k]` là tổng của `k + 1` đêm đầu (đêm `0` đến đêm `k`), chứ không phải tổng của `k` đêm đầu (đêm `0` đến đêm `k - 1`).

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

Với mảng hiện tại `prefix = [800, 1600, 2550, 3750, 4950, 5750, 6500]`:

- `prefix[5] = 5750` là tổng 6 đêm đầu (`nightly[0] + ... + nightly[5]`).
- `prefix[2] = 2550` là tổng 3 đêm đầu (`nightly[0] + nightly[1] + nightly[2]`).
- Khi tính `prefix[5] - prefix[2] = 5750 - 2550 = 3200`, phép trừ này thực chất cộng các đêm **3, 4 và 5**:
  `nightly[3] + nightly[4] + nightly[5] = 1200 + 1200 + 800 = 3200` (nghìn đồng).

Đúng ra khách nhận ngày 2, trả ngày 5 ở các đêm **2, 3 và 4** (`950 + 1200 + 1200 = 3350` nghìn đồng). Vì mảng `prefix` bị lệch sang trái 1 chỉ số, phép trừ đã bỏ mất đêm 2 (`950`) và cộng nhầm thêm đêm 5 (`800`), nên ra `3200` thay vì `3350`.

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

- **Vì sao nhận 0 trả 7 gây `IndexError`:** tuần mẫu có 7 đêm, nhưng mảng `prefix` hiện tại thiếu `0` ở đầu nên chỉ dài `7` (chỉ số hợp lệ từ `0` đến `6`). Khi gọi `stay_total(prefix, 0, 7)`, lệnh truy cập `prefix[7]` vượt ngoài phạm vi của list nên báo `IndexError: list index out of range`.
- **Vì sao nhận 0 trả 1 lại ra đúng 800:** ở mảng hiện tại, `prefix[1] - prefix[0] = (nightly[0] + nightly[1]) - nightly[0] = nightly[1]`, tức là đang lấy giá của **đêm 1** chứ không phải đêm 0. Do tuần mẫu có đêm 0 và đêm 1 cùng giá `800`, nên `1600 - 800 = 800` vô tình trùng với giá đêm 0 (chỉ đúng do may mắn).
- **Nếu đêm 1 có giá 950:** mảng hiện tại có `prefix[0] = 800`, `prefix[1] = 800 + 950 = 1750`, nên `stay_total(prefix, 0, 1) = 1750 - 800 = 950`, còn số đêm ở mã cũ vẫn tính là `1 - 0 + 1 = 2`. Dòng đó sẽ in:
  `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng` (lộ rõ sai cả số tiền lẫn số đêm).

## 4. Lỗi số đêm

- Dòng làm số đêm thừa một là dòng `nights = checkout - checkin + 1` trong hàm `report(nightly, checkin, checkout)`. Vì đêm của ngày trả phòng (`checkout`) không tính (giống lát cắt `nightly[checkin:checkout]`), số đêm đúng là `checkout - checkin`, không cộng thêm 1.
- Khách nhận ngày 2, trả ngày 5 ở **3 đêm**: **đêm 2, đêm 3 và đêm 4** (ứng với `nightly[2:5] = [950, 1200, 1200]`; ngày 5 là ngày trả phòng nên không tính đêm 5).

## 5. Chạy tay sau khi sửa

Sau khi sửa `prefix = [0]`, mảng cộng dồn là:
`prefix = [0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` (chỉ số `0` đến `7`).

- `stay_total(prefix, 5, 6)`:
  - Hai phần tử được trừ: `prefix[6] = 5750` và `prefix[5] = 4950`.
  - Kết quả: `5750 - 4950 = 800` (nghìn đồng), đúng bằng giá đêm 5 (`nightly[5] = 800`).
- `stay_total(prefix, 0, 7)`:
  - Hai phần tử được trừ: `prefix[7] = 6500` và `prefix[0] = 0`.
  - Kết quả: `6500 - 0 = 6500` (nghìn đồng), đúng bằng tổng cả 7 đêm (`800 + 800 + 950 + 1200 + 1200 + 800 + 750 = 6500`).

## 6. 10.000 lượt báo giá trên 365 đêm

- **Cộng lại từ đầu mỗi lượt:** trường hợp xấu nhất mỗi lượt đặt cả năm 365 đêm, mỗi lượt cần cộng 365 số (khoảng `365` phép cộng, hoặc `364` phép cộng nếu không tính cộng với `0`). Với 10.000 lượt báo giá cần khoảng `10.000 * 365 = 3.650.000` phép cộng (khoảng 3,65 triệu phép cộng).
- **Dùng mảng cộng dồn:** dựng mảng `prefix` một lần cho 365 đêm tốn `365` phép cộng; sau đó mỗi lượt `stay_total` chỉ tốn đúng `1` phép trừ, nên 10.000 lượt tốn `10.000` phép trừ. Tổng cộng chỉ khoảng `365 + 10.000 = 10.365` phép toán, ít hơn rất nhiều (hơn 350 lần) so với cộng lại từng lượt.

## 7. Độ phức tạp

Gọi `n = len(nightly)` là số đêm:

- `build_prefix(nightly)`: duyệt qua `n` phần tử một lần -> độ phức tạp thời gian `O(n)`.
- `stay_total(prefix, checkin, checkout)`: chỉ lấy hai phần tử theo chỉ số và trừ một lần -> độ phức tạp thời gian `O(1)`.
- Bộ nhớ phụ của mảng cộng dồn: lưu thêm list `prefix` dài `n + 1` phần tử -> độ phức tạp bộ nhớ phụ `O(n)`.

(Nếu có `q` lượt báo giá trên cùng một mảng `prefix` đã dựng sẵn, tổng thời gian là `O(n + q)`, tốt hơn nhiều so với `O(n * q)` khi cộng trực tiếp mỗi lượt.)

## 8. Bộ dữ liệu thử

Kiểm thử trên tuần mẫu `nightly = [800, 800, 950, 1200, 1200, 800, 750]`:

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một đêm đầu tuần: nhận `0`, trả `1` (đêm 0) | 1 đêm, `800` -> `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` |
| Một đêm cuối tuần: nhận `3`, trả `4` (đêm 3) | 1 đêm, `1200` -> `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` |
| Cả tuần: nhận `0`, trả `7` (đêm 0..6) | 7 đêm, `800+800+950+1200+1200+800+750 = 6500` -> `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` |
| Đêm cuối cùng: nhận `6`, trả `7` (đêm 6) | 1 đêm, `750` -> `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` |
| Hai đêm khác giá: nhận `2`, trả `4` (đêm 2, 3) | 2 đêm, `950+1200 = 2150` -> `Nhận 2, trả 4: 2 đêm, 2150 nghìn đồng` | `Nhận 2, trả 4: 2 đêm, 2150 nghìn đồng` |
