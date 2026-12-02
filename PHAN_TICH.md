# Phân tích lỗi: phát hiện đơn đặt trùng

## 1. Các cặp (i, j) cho kết quả "trùng" với 5 đơn mẫu

| i | j | Hai đơn          | Lý do sai (so với chính nó / đếm hai lần / đúng) |
|---|---|------------------|---|
| 0 | 0 | DH3001 và DH3001 | so với chính nó |
| 0 | 2 | DH3001 và DH3003 | đúng (bị đếm lần 1) |
| 1 | 1 | DH3002 và DH3002 | so với chính nó |
| 2 | 0 | DH3003 và DH3001 | đếm hai lần |
| 2 | 2 | DH3003 và DH3003 | so với chính nó |
| 3 | 3 | DH3004 và DH3004 | so với chính nó |
| 4 | 1 | DH3005 và DH3002 | đúng (nếu vòng ngoài chạy tới n) |

## 2. Giá trị j bị bỏ sót và ví dụ
Với `range(n - 1)`, biến `j` không bao giờ nhận giá trị `n - 1` (chỉ số của đơn cuối cùng). Ví dụ với 5 đơn mẫu, cặp `(1, 4)` giữa `DH3002` và `DH3005` (`binh.tran`, `SP02`) bị bỏ sót vì `j` dừng ở `3`
## 3. Phạm vi đúng của vòng trong
Đổi vòng trong thành `for j in range(i + 1, n):` (vòng ngoài `for i in range(n - 1):`).

## 4. Số lượt vòng trong khi n = 5

| i | Các giá trị j | Số lượt |
|---|---|---|
| 0 | 1, 2, 3, 4    | 4 |
| 1 | 2, 3, 4       | 3 |
| 2 | 3, 4          | 2 |
| 3 | 4             | 1 |
| 4 | (không chạy)  | 0 |

Tổng: 10 ; công thức n(n - 1)/2 cho: 10[cite: 25]

## 5. Vì sao là O(n²)
Vì có hai vòng lặp lồng nhau cùng chạy theo `n`, số lần so sánh có bậc cao nhất là `n²` (cụ thể `n(n - 1)/2 = 0.5n² - 0.5n`). Giảm một nửa số lần so sánh vẫn là `O(n²)` vì Big-O bỏ qua hệ số nhân và số hạng bậc thấp[cite: 25]
## 6. Tỉ lệ tăng khi n tăng 10 lần
Khi `n` tăng từ 100 lên 1.000 (tăng 10 lần), số lần so sánh tăng từ 4.950 lên 499.500 (tăng khoảng 100 lần). Khớp với phản ánh của nhóm hạ tầng[cite: 25]
## 7. Số lần so sánh với 100.000 đơn
Khoảng `100.000 * 99.999 / 2 = 4.999.950.000` (gần 5 tỷ) lần so sánh[cite: 25].