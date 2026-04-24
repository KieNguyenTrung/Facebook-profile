18. 4Tổng

Cho một mảng numscác nsố nguyên, hãy trả về một mảng chứa tất cả các bộ bốn số duy nhất [nums[a], nums[b], nums[c], nums[d]] sao cho:

0 <= a, b, c, d < n
a, b, c, và dlà các từ khác nhau .
nums[a] + nums[b] + nums[c] + nums[d] == target
Bạn có thể trả lời theo bất kỳ thứ tự nào .

 

Ví dụ 1:

Đầu vào: nums = [1,0,-1,0,-2,2], target = 0
 Đầu ra: [[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]
Ví dụ 2:

Đầu vào: nums = [2,2,2,2,2], target = 8
 Đầu ra: [[2,2,2,2]]
 

Hạn chế:

1 <= nums.length <= 200
-109 <= nums[i] <= 109
-109 <= target <= 109