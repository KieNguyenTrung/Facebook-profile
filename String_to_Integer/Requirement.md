8. Chuyển đổi chuỗi ký tự sang số nguyên (atoi)

Hãy triển khai myAtoi(string s)hàm chuyển đổi chuỗi ký tự thành số nguyên có dấu 32 bit.

Thuật toán myAtoi(string s)được thực hiện như sau:

Khoảng trắng : Bỏ qua bất kỳ khoảng trắng nào ở đầu ( " ").
Tính chất dấu : Xác định dấu bằng cách kiểm tra xem ký tự tiếp theo có phải là '-'hoặc hay không '+', giả định là dương nếu cả hai đều không xuất hiện.
Chuyển đổi : Đọc số nguyên bằng cách bỏ qua các số 0 đứng đầu cho đến khi gặp ký tự không phải chữ số hoặc đến cuối chuỗi. Nếu không đọc được chữ số nào, thì kết quả là 0.
Làm tròn : Nếu số nguyên nằm ngoài phạm vi số nguyên có dấu 32 bit , thì hãy làm tròn số nguyên đó để vẫn nằm trong phạm vi. Cụ thể, các số nguyên nhỏ hơn nên được làm tròn thành , và các số nguyên lớn hơn nên được làm tròn thành .[-231, 231 - 1]-231-231231 - 1231 - 1
Trả về số nguyên đó làm kết quả cuối cùng.

 

Ví dụ 1:

Đầu vào: s = "42"

Kết quả: 42

Giải thích:

Các ký tự được gạch chân là những gì đang được đọc vào và dấu mũ biểu thị vị trí hiện tại của người đọc.
Bước 1: "42" (không có ký tự nào được đọc vì không có khoảng trắng đầu dòng)
         ^
Bước 2: "42" (không có ký tự nào được đọc vì không có dấu '-' hay '+')
         ^
Bước 3: " 42 " ("42" được đọc vào)
           ^
Ví dụ 2:

Đầu vào: s = " -042"

Kết quả: -42

Giải thích:

Bước 1: "    -042" (khoảng trắng đầu dòng được đọc và bỏ qua)
            ^
Bước 2: "    - 042" (dấu '-' được đọc, vì vậy kết quả phải là số âm)
             ^
Bước 3: " - 042 " ("042" được đọc vào, các số 0 đứng đầu sẽ bị bỏ qua trong kết quả)
               ^
Ví dụ 3:

Đầu vào: s = "1337c0d3"

Kết quả: 1337

Giải thích:

Bước 1: "1337c0d3" (không đọc được ký tự nào vì không có khoảng trắng đầu dòng)
         ^
Bước 2: "1337c0d3" (không có ký tự nào được đọc vì không có dấu '-' hoặc '+')
         ^
Bước 3: " 1337 c0d3" ("1337" được đọc vào; quá trình đọc dừng lại vì ký tự tiếp theo không phải là chữ số)
             ^
Ví dụ 4:

Đầu vào: s = "0-1"

Kết quả: 0

Giải thích:

Bước 1: "0-1" (không có ký tự nào được đọc vì không có khoảng trắng đầu dòng)
         ^
Bước 2: "0-1" (không có ký tự nào được đọc vì không có dấu '-' hay '+')
         ^
Bước 3: " 0 -1" ("0" được đọc vào; quá trình đọc dừng lại vì ký tự tiếp theo không phải là chữ số)
          ^
Ví dụ 5:

Đầu vào: s = "từ và 987"

Kết quả: 0

Giải thích:

Quá trình đọc dừng lại ở ký tự không phải chữ số đầu tiên là 'w'.

 

Hạn chế:

0 <= s.length <= 200
sbao gồm các chữ cái tiếng Anh (chữ thường và chữ hoa), các chữ số ( 0-9), ' ', '+', '-', và '.'.