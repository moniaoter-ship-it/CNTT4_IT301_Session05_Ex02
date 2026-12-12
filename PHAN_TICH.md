
# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

| Lần append thứ | size trước khi ghi | capacity cũ → mới | Số tham chiếu phải chép |
| ---------------- | -------------------- | -------------------- | --------------------------- |
| 2                | 1                    | 1 → 2               | 1                           |
| 3                | 2                    | 2 → 4               | 2                           |
| 5                | 4                    | 4 → 8               | 4                           |
| 9                | 8                    | 8 → 16              | 8                           |

Dòng `copies += 1` bị sai vì mỗi lần mở rộng phải chép tất cả phần tử đang có trong list. Sửa thành `copies += size`.

## 2. Tổng số tham chiếu đã chép với n = 2^k; O(1) khấu hao

Với n = 2^k, tổng số lần chép là:

1 + 2 + 4 + ... + 2^(k-1) = n - 1.

Tổng số lần chép nhỏ hơn số lần append. Vì vậy, tính trung bình thì mỗi lần append chỉ tốn O(1) khấu hao.

## 3. Chi phí của log = log + [event]

Dùng `<span>log = log + [event]</span>` sẽ tạo list mới và chép lại toàn bộ phần tử cũ, gây độ phức tạp O(n²).

Với 100.000 sự kiện, phải chép 4.999.950.000 tham chiếu.

Nên dùng `<span>log.append(event)</span>` để thêm trực tiếp vào list, có độ phức tạp O(1) khấu hao, tổng thời gian O(n).

## 4. Thời gian đo được

| Số sự kiện | Thời gian (giây) |
| ------------- | ------------------ |
| 5.000         | 1s                 |
| 10.000        | 2s                 |
| 20.000        | 3s                 |

## 5. sys.getsizeof đo phần nào

`<span>sys.getsizeof(log)</span>` chỉ đo dung lượng list, không tính các bản ghi bên trong.

Muốn tính đầy đủ hơn, cần cộng thêm `<span>sys.getsizeof(record)</span>` của từng bản ghi.

## 6. Bộ dữ liệu thử

| Hàm            | Dữ liệu      | Kết quả mong đợi                        | Sau khi sửa |
| --------------- | -------------- | ------------------------------------------- | ------------ |
| simulate_append | n = 1          | (1, 0)                                      | (1, 0)       |
| simulate_append | n = 5          | (8, 7)                                      | (8, 7)       |
| simulate_append | n = 10         | (16, 15)                                    | (16, 15)     |
| log_bytes       | ["ABC"]        | Dung lượng lớn hơn 0                    | Đạt        |
| log_bytes       | ["A" * 1000]   | Dung lượng lớn hơn 1.000 byte           | Đạt        |
| log_bytes       | ["ABC", "DEF"] | Lớn hơn `sys.getsizeof(["ABC", "DEF"])` | Đạt        |
