# Phân tích và thiết kế: giờ cao điểm của GrabBike

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| busiest_window_v1(trips, k) | trips: list số chuyến theo từng giờ; k: độ dài khung (giờ) | Bộ (giờ bắt đầu, tổng số chuyến) của k giờ liên tiếp có nhiều chuyến nhất | k <= 0 hoặc k > len(trips) (kể cả trips rỗng): None; tổng bằng nhau: lấy khung sớm nhất |
| busiest_window_v2(trips, k) | Như trên | Cùng kết quả với v1 | Như trên |
| window_message(trips, k) | Như trên | Cao điểm <k> giờ: từ giờ thứ <a> đến giờ thứ <b>, <tổng> chuyến. | k <= 0: Độ dài khung giờ phải lớn hơn 0.; k > len(trips): Chưa đủ dữ liệu: cần ít nhất <k> giờ. |

## 2. Hai giải pháp

Giải pháp 1 (duyệt từng khung): với mỗi giờ bắt đầu từ 0 đến n-k, cộng lại cả k giờ của khung đó rồi so với tổng lớn nhất hiện có

v1(trips, k):
    nếu k <= 0 hoặc k > n: trả None
    best = tổng k giờ đầu, start = 0
    với s từ 1 đến n-k:
        tổng = cộng trips[s .. s+k-1]
        nếu tổng > best: cập nhật best, start = s
    trả (start, best)


Giải pháp 2 (cửa sổ trượt): hai khung liền nhau chỉ khác một giờ. Khi trượt sang phải, tổng mới = tổng cũ + giờ mới vào - giờ cũ rời đi, nên không cần cộng lại cả k giờ.

v2(trips, k):
    nếu k <= 0 hoặc k > n: trả None
    tổng = cộng k giờ đầu, best = tổng, start = 0
    với e từ k đến n-1:
        tổng = tổng + trips[e] - trips[e-k]
        nếu tổng > best: best = tổng, start = e-k+1
    trả (start, best)


Cả hai dùng so sánh chặt >, nên khi hai khung bằng tổng thì giữ khung sớm hơn, đúng đề.

## 3. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian | O(n·k) | O(n) |
| Bộ nhớ phụ | O(k) vì trips[s:s+k] tạo list con; có thể O(1) nếu cộng bằng vòng lặp | O(1) |
| Độ dễ đọc | Rất dễ: đúng như định nghĩa | Cần hiểu ý trượt khung |
| Dễ sai | Ít | Dễ sai chỉ số end - k và khung đầu tiên |

Dữ liệu lớn nhất của đề: 175.200 giờ (20 năm), k = 1.000. v1 cần khoảng 175.200 × 1.000 ≈ 175 triệu phép cộng, v2 chỉ khoảng 175.200 bước. Giải pháp được chọn cho window_message là v2, vì n lớn và k lớn.

## 4. Số đo

Máy đo: Python 3.13, máy chủ đám mây (Linux); máy bạn sẽ cho số khác. Mỗi số là trung bình 3 lần chạy (ms).

n = 20.000, k thay đổi:

| k | v1 (ms) | v2 (ms) |
|---|---|---|
| 100 | 26,7 | 1,24 |
| 200 | 25,5 | 1,20 |
| 400 | 50,7 | 1,75 |

k = 200, n thay đổi:

| n | v1 (ms) | v2 (ms) |
|---|---|---|
| 20.000 | 34,9 | 1,15 |
| 40.000 | 51,5 (x1,5) | 2,37 (x2,1) |
| 80.000 | 108,4 (x2,1) | 5,70 (x2,4) |

Nhận xét: v2 nhanh hơn v1 khoảng 20 đến 30 lần ở các cỡ trên, và tăng gần tuyến tính theo n. Phần v1 tăng không gấp đôi đều như lý thuyết vì sum trên list con chạy bằng C, rất nhanh với k nhỏ, nên các số đo lúc này còn nhiễu; kết luận về Big-O dựa vào số phép cộng (n·k so với n) chắc hơn dựa vào một lần đo.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| DAY, k = 3 | (16, 171) | Đúng |
| DAY, k = 1 | (17, 66) | Đúng |
| [5, 9, 9, 5], k = 2 | (1, 18) (bằng nhau lấy sớm nhất) | Đúng |
| [4, 4, 4], k = 1 | (0, 4) | Đúng |
| DAY[:2], k = 3; DAY, k = 0 và -1; [], k = 1 | None | Đúng |
| DAY, k = 24 | Bắt đầu ở giờ 0 | Đúng |
| 200 danh sách ngẫu nhiên, k từ -1 đến 16 | v1 và v2 cho cùng kết quả | Đúng |
| 175.200 giờ, k = 1.000 | Xong trong dưới 2 giây | Đúng (7/7 test đạt) |