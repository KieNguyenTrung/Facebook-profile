11. Bình chứa nhiều nước nhất
Trung bình
Các chủ đề
biểu tượng khóa cao cấp
Các công ty
Gợi ý
Cho một mảng số nguyên heightcó độ dài n. Có ncác đường thẳng đứng được vẽ sao cho hai điểm cuối của đường thẳng là và .ith(i, 0)(i, height[i])

Tìm hai đường thẳng cùng với trục x tạo thành một hình trụ, sao cho hình trụ đó chứa được lượng nước nhiều nhất.

Đổ lại lượng nước tối đa mà bình chứa có thể chứa được .

Lưu ý rằng bạn không được nghiêng hộp đựng.

 

Ví dụ 1:
https://s3-lc-upload.s3.amazonaws.com/uploads/2018/07/17/question_11.jpg

Đầu vào: chiều cao = [1,8,6,2,5,4,8,3,7]
 Đầu ra: 49
 Giải thích: Các đường thẳng đứng ở trên được biểu diễn bằng mảng [1,8,6,2,5,4,8,3,7]. Trong trường hợp này, diện tích tối đa của nước (phần màu xanh) mà thùng chứa có thể chứa là 49.
Ví dụ 2:

Đầu vào: chiều cao = [1,1]
 Đầu ra: 1
 

Hạn chế:

n == height.length
2 <= n <= 105
0 <= height[i] <= 104