# Phân tích lỗi: bộ đệm điểm GPS

## 1. \_size và \_capacity sau 6 lần append (mã hiện tại)

| Lần append | \_size | \_capacity | Số tham chiếu chép thêm |
| ---------- | ------ | ---------- | ----------------------- |
| 1          | 1      | 1          | 0                       |
| 2          | 2      | 3          | 1                       |
| 3          | 3      | 3          | 0                       |
| 4          | 4      | 5          | 3                       |
| 5          | 5      | 5          | 0                       |
| 6          | 6      | 7          | 5                       |

Vì sao len ra 7:Trong mã hiện tại, hàm **len** lại trả về self.\_capacity (sức chứa của vùng nhớ) thay vì self.\_size (số phần tử thật đã ghi). Ban đầu mảng có sức chứa 1 ô. Khi ghi đủ 6 điểm, mảng bị đầy ở các lần ghi thứ 2, thứ 4 và thứ 6 nên phải mở rộng 3 lần, mỗi lần cộng thêm 2 ô (từ 1 lên 3, lên 5 rồi lên 7). Kết quả là vùng nhớ có 7 ô gồm 6 điểm GPS thật và 1 ô dự phòng trống (None), nhưng len(points) lại đếm cả ô dự phòng nên báo ra 7

## 2. Chỉ số \_normalize_index cho qua; chỉ số trỏ vào ô dự phòng

Với các chỉ số không âm, điều kiện nhỏ hơn 7 cho phép đi qua các chỉ số: 0, 1, 2, 3, 4, 5 và 6
Với các chỉ số âm, sau khi cộng thêm 6 để nằm trong đoạn từ 0 đến 5, các chỉ số đi qua được là: -6, -5, -4, -3, -2 và -1
chỉ số 6 là chỉ số trỏ vào ô dự phòng

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

Ban đầu mảng có sức chứa 1 ô. Khi áp dụng cách mở rộng cộng thêm 2 ô mỗi lần đầy, sức chứa của mảng sẽ tăng dần theo các số lẻ: 1, 3, 5, 7, 9...

Cứ sau mỗi 2 lần thêm phần tử, mảng lại đầy và phải cấp vùng nhớ mới rồi chép toàn bộ các phần tử đang có sang. Do đó, số tham chiếu phải chép ở từng lần mở rộng sẽ là tổng các số lẻ liên tiếp: 1, 3, 5, 7...
Với n lần append, số lần mở rộng bằng phần nguyên của n chia 2. Tổng của m số lẻ đầu tiên luôn bằng m bình phương. Nói cách khác, khi n chẵn thì tổng số lần chép bằng (n / 2) bình phương (tức n² / 4), còn khi n lẻ thì bằng ((n - 1) / 2) bình phương.
Kiểm tra với n = 10.000 điểm: mảng phải mở rộng 5.000 lần (lần lượt chép 1, 3, 5... cho đến 9.999 tham chiếu). Tổng số tham chiếu đã chép bằng 5.000 nhân 5.000, đúng bằng 25.000.000 lần chép như màn hình Console đã in ra.
Về độ phức tạp: tổng số thao tác chép cho n lần ghi tăng theo bậc hai là O(n²). Chia đều cho n lần ghi thì độ phức tạp trung bình của một lần append là O(n), khiến ứng dụng bị chậm và nóng máy khi chuyến đi dài.

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Khi sửa lại chiến lược mở rộng thành cấp phát vùng nhớ mới gấp đôi vùng nhớ cũ (bắt đầu từ sức chứa 1):

Khi ghi 10 điểm, mảng chỉ phải mở rộng đúng 4 lần:
Lần append thứ 2 (đang có 1 điểm): mở rộng từ 1 lên 2 ô, chép 1 tham chiếu.
Lần append thứ 3 (đang có 2 điểm): mở rộng từ 2 lên 4 ô, chép 2 tham chiếu.
Lần append thứ 5 (đang có 4 điểm): mở rộng từ 4 lên 8 ô, chép 4 tham chiếu.
Lần append thứ 9 (đang có 8 điểm): mở rộng từ 8 lên 16 ô, chép 8 tham chiếu.
Tổng số tham chiếu đã chép khi ghi 10 điểm là: 1 + 2 + 4 + 8 = 15 tham chiếu.
Lý do ghi 10.000 điểm chỉ chép 16.383 tham chiếu:
Mảng chỉ mở rộng khi số phần tử chạm các mốc lũy thừa của 2 nhỏ hơn 10.000, cụ thể là các mốc: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1.024, 2.048, 4.096 và 8.192.
Tại lần ghi thứ 8.193, mảng mở rộng lần cuối từ 8.192 lên 16.384 ô (chép 8.192 tham chiếu). Từ điểm thứ 8.193 đến 10.000, vùng nhớ 16.384 ô vẫn còn dư chỗ nên không cần mở rộng nữa.
Cộng tất cả số tham chiếu đã chép ở 14 lần mở rộng đó lại: 1 + 2 + 4 + ... + 8.192 = 16.384 - 1 = 16.383 tham chiếu (nhỏ hơn rất nhiều so với 25.000.000 của cách cũ và luôn nhỏ hơn 2 lần số phần tử).

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

Bộ nhớ dự phòng lớn nhất: Tình huống dư nhiều ô trống nhất xảy ra ngay sau khi mảng vừa đầy và ta thêm 1 phần tử mới làm mảng nhân đôi sức chứa. Ví dụ, mảng đang đầy 8 ô, thêm phần tử thứ 9 thì sức chứa tăng lên 16 ô, lúc này có 9 phần tử thật và 7 ô dự phòng trống. Tổng quát, số ô dự phòng lớn nhất luôn ít hơn số phần tử hiện có (bằng \_size - 2 ô, tức gần bằng số phần tử đang lưu và chiếm tối đa gần một nửa tổng dung lượng đã cấp phát).
Sự đánh đổi: Cách nhân đôi dung lượng là sự đánh đổi giữa bộ nhớ và tốc độ. Ta chấp nhận cấp phát dư thêm bộ nhớ dự phòng (tối đa gần 50% sức chứa) để giảm mạnh số lần phải cấp phát lại và sao chép dữ liệu, nhờ đó đổi lấy tốc độ thêm phần tử trung bình đạt O(1) khấu hao thay vì O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu                      | Kết quả mong đợi                                       | Sau khi sửa                                     |
| ---------------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| Mảng rỗng                    | `len` = 0, `copies` = 0; đọc `a[0]`, `a[-1]` báo lỗi   | Đạt (`len` = 0, `copies` = 0, báo `IndexError`) |
| Đọc chỉ số `size` (`a[6]`)   | Báo `IndexError("Chỉ số ngoài phạm vi phần tử")`       | Đạt (báo đúng `IndexError`)                     |
| Đọc chỉ số `-size` (`a[-6]`) | Trả về phần tử đầu tiên `"GPS1"`                       | Đạt (trả về `"GPS1"`)                           |
| 8 lần `append` (đúng đầy)    | `len` = 8, `_capacity` = 8, `copies` = 7, `a[-1]` đúng | Đạt (`len` = 8, `_capacity` = 8, `copies` = 7)  |
