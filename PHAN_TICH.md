# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1.xem lịch sử và điểm | số chức năng(1)| in ra toàn bộ danh sách hoá đơn| lịch sử rỗng, hoá đơn rỗng trả về none, chức năng 1-4 không có đơn hàng|
| 2.thêm hóa đơn |  số nguyên dương(float) | thêm hoá đơn vào cuối dánh sách| đối với hoá đơn dưới 10k thì không được tích điểm, đúng 10k thì dc 1 điểm|
| 3.đếm hóa đơn lớn | số nguyên dương(float) | in ra các hoá đơn có ngưỡng >= với ngưỡng nhập vào| lỗi nếu số không phải nguyên dươn từ 1000-5000000|
| 4.hóa đơn lớn nhất | số chức năng(4)| in ra hoá đơn có giá trị lớn nhất| lịch sử rỗng trả về none|
| 5.thoát | số chức năng(5) | thoát khỏi chưng trình| thông báo nhập sai yêu cầu nhập lại, chỉ nhâph từ 1 đến 5|

## 2. Luồng chương trình
1. hiển thị danh sách gồm 5 chức năng
2. nhận lựa chọn người dùng từ 1-5
3. nếu chọn 1: quyệt qua các phần tử và hiển thị danh sách hoá đơn, nếu rỗng thì in ra none
4. nếu chọn 2: nhập thông tin hoá đơn mới, kiểm tra dữ liệu nếu hợp lệ thì thêm hoá đơn vào cuối danh sách còn sai thì giữ nguyên danh sách và báo lỗi
5. nếu chọn 3: nhập ngưỡng, chuẩn hoá và tìm kiếm từ đầu danh sách. Dừng khi tìm thấy hoặc khi đã duyệt hết danh sách sau đó in kết quả và số lần so sánh hoá đơn để tìm ra vị trí
6. nếu chọn 4: duyệt danh sách và tìm hoá đơn có giá trị lớn nhất, không phân biệt chữ hoa và chữ thường
7. nếu chọn 5: thoát chương trình
## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points | khi danh sách rỗng (not bills), trả về giá trị 0 | lấy bills[0] // 10000 cộng với total_points(bills[1:])| mỗi lần gọi cắt bớt 1 phần tử qua bills[1:], độ dài giảm dần về 0 |
| count_big | khi danh sách rỗng (not bills), trả về giá trị 0 | kiểm tra 1 if bills[0] >= threshold else 0 rồi cộng với count_big(bills[1:], threshold) | mỗi lần gọi cắt bớt 1 phần tử qua bills[1:], độ dài giảm dần về 0 |
| largest | khi danh sách rỗng (not bills) trả về None; khi có 1 phần tử (len(bills) == 1) trả về bills[0] | gọi sub = largest(bills[1:]), trả về bills[0] nếu bills[0] > sub, ngược lại trả về sub | mỗi lần gọi cắt bớt 1 phần tử qua bills[1:], độ dài giảm dần về 1 (hoặc 0) |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):
```text
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])
= 4 + 12 + total_points([59000])
= 4 + 12 + 5 + total_points([])
= 4 + 12 + 5 + 0
= 21

## 4. Hội viên có 5.000 hóa đơn

Ba hàm đệ quy duyệt từng phần tử nên độ sâu lời gọi tối đa là số hóa đơn. Python mặc định giới hạn khoảng 1.000 lần gọi đệ quy, vì vậy xử lý trực tiếp 5.000 hóa đơn bằng các hàm trên có thể làm tràn ngăn xếp và gây `RecursionError`.
