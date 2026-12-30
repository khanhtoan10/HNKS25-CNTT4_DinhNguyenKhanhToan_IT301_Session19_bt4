# Phân tích lỗi: hai nút sắp xếp chuyến

## 1. by_price hiện tại: khóa và kết quả

Mã hiện tại dùng khóa là giá (t[2]). Khóa của từng chuyến theo thứ tự mở bán và vị trí trong kết quả:

| Chuyến | Khóa | Vị trí trong kết quả |
| ------ | ---- | -------------------- |
| FT105  | 290  | 4                    |
| FT103  | 250  | 1                    |
| FT102  | 310  | 6                    |
| FT108  | 290  | 5                    |
| FT101  | 250  | 2                    |
| FT110  | 275  | 3                    |

FT103 đứng trước FT101 vì hai chuyến cùng khóa 250. sorted và sort đều ổn định: khóa bằng nhau thì giữ thứ tự trong list vào, mà thứ tự vào là thứ tự mở bán (FT103 mở bán trước FT101), không phải thứ tự giờ. Giờ khởi hành (09:15 và 05:30) không được dùng để phân định

## 2. Lỗi làm mất thứ tự mở bán

Dòng trips.sort(key=lambda t: t[2]) trong by_price. sort xếp tại chỗ, tức sửa ngay list mà nơi gọi truyền vào. by_price vẫn trả về list đã xếp vì return trips trả đúng list đó, nhưng đó cũng chính là biến trips ở đoạn chạy thử, nên khi in lại thứ tự mở bán thì list đã bị đổi thứ tự

## 3. Nếu viết return trips.sort(...)

sort trả về None, nên by_price trả None. Dòng in đầu gọi codes(None) và báo lỗi TypeError: 'NoneType' object is not iterable (vì codes duyệt for t in trips)

## 4. by_rating hiện tại: khóa và kết quả

Mã hiện tại dùng khóa (t[3], t[2]) với reverse=True. Sort tăng dần theo khóa rồi đảo cả list:

| Chuyến | Khóa (điểm, giá) | Sau khi đảo (vị trí) |
| ------ | ---------------- | -------------------- |
| FT105  | (4.6, 290)       | 4                    |
| FT103  | (4.6, 250)       | 6                    |
| FT102  | (4.8, 310)       | 2                    |
| FT108  | (4.9, 290)       | 1                    |
| FT101  | (4.8, 250)       | 3                    |
| FT110  | (4.6, 275)       | 5                    |

Thứ tự sau khi đảo: FT108, FT102, FT101, FT105, FT110, FT103. Nhóm bằng điểm bị sai: nhóm 4.8 có FT102 (310) trước FT101 (250), nhóm 4.6 có giá 290, 275, 250 giảm dần. Vì reverse=True đảo cả tiêu chí phụ, giá cũng bị giảm dần trong khi đề yêu cầu giá thấp trước

## 5. Khóa đúng cho hai hàm

- by_price: sorted(trips, key=lambda t: (t[2], t[1])), giá tăng dần rồi giờ tăng dần (so chuỗi HH:MM đúng thứ tự thời gian)
- by_rating: sorted(trips, key=lambda t: (-t[3], t[2])), điểm đổi dấu nên điểm cao nằm trước khi xếp tăng dần, còn giá giữ nguyên nên giá thấp trước

Khóa của by_rating không cần reverse vì reverse sẽ đảo cả tuple, làm giá cũng giảm dần. Đổi dấu điểm chỉ đảo chiều tiêu chí chính

## 6. by_rating bằng hai lượt

Xếp tiêu chí phụ trước, tiêu chí chính sau, dựa vào tính ổn định (reverse=True vẫn giữ ổn định):

sorted(sorted(trips, key=lambda t: t[2]), key=lambda t: t[3], reverse=True)

Lượt đầu xếp giá tăng dần. Lượt hai xếp điểm giảm dần; các chuyến cùng điểm giữ thứ tự giá tăng dần của lượt đầu. Mình đã chạy với dữ liệu đề: kết quả FT108, FT101, FT102, FT103, FT110, FT105, giống hệt khóa tuple

## 7. Độ phức tạp

sorted trên n chuyến: thời gian O(n log n); bộ nhớ phụ O(n) (một list mới n phần tử, cộng vùng tạm của Timsort khi trộn). Đổi lại list vào không bị sửa

## 8. Bộ dữ liệu thử

| Dữ liệu                                                              | Kết quả mong đợi                 | Kết quả sau khi sửa |
| -------------------------------------------------------------------- | -------------------------------- | ------------------- |
| List rỗng                                                            | by_price và by_rating đều trả [] | [] và []            |
| Một chuyến FT105                                                     | Trả list có đúng chuyến đó       | [FT105]             |
| Ba chuyến cùng giá 200: A 12:00, B 08:00, C 10:00 (by_price)         | B, C, A (giờ sớm trước)          | B, C, A             |
| Ba chuyến cùng điểm 4.5: A giá 300, B giá 100, C giá 200 (by_rating) | B, C, A (giá thấp trước)         | B, C, A             |
