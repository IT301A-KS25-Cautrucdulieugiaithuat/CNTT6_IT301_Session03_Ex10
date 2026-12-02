# Phân tích và thiết kế: định dạng số tiền trên biên lai

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `format_money` | amount (int): số nguyên biểu diễn số tiền cần định dạng. | str: chuỗi số tiền có dấu chấm (.) ngăn cách mỗi 3 chữ số từ phải sang trái (VD: 1234567 -> "1.234.567", 45000 -> "45.000"). | - Số < 1.000: trả về nguyên chuỗi số không có dấu chấm (0 -> "0", 950 -> "950").<br>- Nhóm có số 0 ở đầu: giữ đủ 3 chữ số mỗi nhóm sau nhóm đầu (1005 -> "1.005", 1000005 -> "1.000.005").<br>- Số âm: có dấu - ở đầu, không có dấu chấm ngay sau dấu - (-1500000 -> "-1.500.000", -999 -> "-999").<br>- Số rất lớn: định dạng đúng hàng tỷ (2500000000 -> "2.500.000.000"). |
| `receipt_line` | name (str): tên người nhận.<br>amount (int): số tiền chuyển. | str: dòng thông báo "Chuyển tiền cho <tên đã chuẩn hóa>: <tiền>đ" (VD: ("  Nguyễn   Văn An ", 1005000) -> "Chuyển tiền cho Nguyễn Văn An: 1.005.000đ"). | - Tên trống hoặc chỉ gồm dấu cách: thay tên bằng "Không rõ người nhận" (VD: ("   ", 20000) -> "Chuyển tiền cho Không rõ người nhận: 20.000đ"). |

## 2. Ba câu hỏi kiểm tra cho format_money

1. Trường hợp cơ sở là gì?
   Khi số tiền không âm nhỏ hơn 1000 (0 <= amount < 1000). Lúc này số chỉ có tối đa 3 chữ số nên không cần tách nhóm hay thêm dấu chấm nữa, hàm trả về trực tiếp str(amount).
2. Phần ghép từ kết quả nhỏ hơn ra sao?
   Với amount >= 1000, ta tách số thành phần đầu (amount // 1000) và 3 chữ số cuối (amount % 1000). Kết quả trả về được ghép bởi: format_money(amount // 1000) + "." + <3 chữ số cuối đã bù đủ số 0 ở đầu>.
3. Mỗi lần gọi tiến về cơ sở thế nào?
   Mỗi bước đệ quy, tham số truyền vào được chia lấy nguyên cho 1000 (amount // 1000), tức là giá trị giảm đi 1.000 lần (bớt đi 3 chữ số). Vì amount là số nguyên hữu hạn nên sau hữu hạn bước chắc chắn sẽ nhỏ hơn 1000 và chạm trường hợp cơ sở.

## 3. Chạy tay format_money(1005000)

| Lời gọi | amount | Phần đầu | Ba chữ số cuối | Trả về |
|---|---|---|---|---|
| 1 | 1005000 | 1005 | "000" | "1.005.000" |
| 2 | 1005 | 1 | "005" | "1.005" |
| 3 | 1 | (cơ sở) | (cơ sở) | "1" |

Bước làm cách viết nhanh ra 1.5.0:
Cách viết nhanh nối trực tiếp str(amount % 1000) mà không đệm thêm các chữ số '0' ở đầu khi phần dư nhỏ hơn 100:
- Ở lời gọi 2: 1005 % 1000 = 5 -> str(5) cho ra "5" (bị thiếu hai chữ số 0 thành "005").
- Ở lời gọi 1: 1005000 % 1000 = 0 -> str(0) cho ra "0" (bị thiếu hai chữ số 0 thành "000").
- Khi quay lên ghép chuỗi lại thành "1" + "." + "5" + "." + "0" = "1.5.0".

## 4. Xử lý số âm ở đâu

- Nên xử lý: Trước khi đệ quy (ngay đầu hàm format_money: if amount < 0: return "-" + format_money(-amount)).
- Vì sao:
  1. Phép chia lấy nguyên (//) và chia lấy dư (%) của Python với số âm làm tròn về âm vô cực (ví dụ -1500 // 1000 = -2 và -1500 % 1000 = 500), làm sai hoàn toàn giá trị tách nhóm.
  2. Nếu không tách dấu - từ đầu, các số như -100000 khi đệ quy xuống còn -100 (có 4 ký tự gồm cả dấu -) dễ bị chèn nhầm dấu chấm ngay sau dấu trừ thành "-.100.000".

## 5. Số lời gọi với số có d chữ số

- Số lời gọi đệ quy: Một số nguyên dương có d chữ số sẽ cần làm tròn lên của d / 3 lời gọi đệ quy (nếu là số âm thì cộng thêm 1 lời gọi ban đầu để đổi dấu).
- Có cần lo RecursionError không? Không. Giới hạn ngăn xếp đệ quy mặc định của Python là 1000 tầng. Để vượt quá giới hạn này, số tiền phải có gần 3.000 chữ số (10^3000), con số hoàn toàn không tồn tại trong giao dịch tiền tệ thực tế.
- So sánh với cách chuyển sang str(amount) rồi chèn dấu chấm từ phải sang:
  - Có cần đệ quy không? Không bắt buộc, có thể dùng vòng lặp hoặc cắt lát chuỗi (slicing) lùi mỗi 3 ký tự từ phải sang trái.
  - Ưu điểm: Không lo bị mất các chữ số 0 ở đầu mỗi nhóm (vì ký tự '0' đã nằm sẵn trong chuỗi).
  - Nhược điểm: Tốn bộ nhớ tạo ra nhiều chuỗi trung gian khi thao tác cắt/nối chuỗi liên tục, thay vì xử lý trực tiếp bằng phép toán số học trên kiểu int.

## 6. Độ phức tạp

- Theo số chữ số d: O(d)
- Theo giá trị n của số tiền: O(log10(n)) (hay O(log n))
- Vì sao hai cách ghi đều đúng?
  Số lượng chữ số d của một số nguyên dương n trong hệ thập phân được tính bằng công thức d = phần nguyên của log10(n) + 1. Do d tỷ lệ thuận trực tiếp với log10(n), nên độ phức tạp tuyến tính theo số chữ số O(d) và độ phức tạp logarit theo giá trị số O(log n) là tương đương nhau.

## 7. Bộ dữ liệu thử

| STT | Hàm & Đầu vào | Bẫy kiểm thử | Kết quả mong đợi (Tính tay) | Kết quả chạy thật |
|---|---|---|---|---|
| 1 | format_money(0) | Bẫy 1: Số < 1.000 | "0" | "0" |
| 2 | format_money(950) | Bẫy 1: Số < 1.000 | "950" | "950" |
| 3 | format_money(1005) | Bẫy 2: Nhóm có số 0 ở đầu | "1.005" | "1.005" |
| 4 | format_money(1000005) | Bẫy 2: Nhiều nhóm có số 0 | "1.000.005" | "1.000.005" |
| 5 | format_money(-1500000) | Bẫy 3: Số âm nhiều nhóm | "-1.500.000" | "-1.500.000" |
| 6 | format_money(-999) | Bẫy 3: Số âm < 1.000 | "-999" | "-999" |
| 7 | format_money(2500000000) | Bẫy 4: Số rất lớn | "2.500.000.000" | "2.500.000.000" |
| 8 | receipt_line("   ", 20000) | Bẫy 5: Tên trống/dấu cách | "Chuyển tiền cho Không rõ người nhận: 20.000đ" | "Chuyển tiền cho Không rõ người nhận: 20.000đ" |