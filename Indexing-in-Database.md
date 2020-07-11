 # **Indexing in Database**
Index là một cấu trúc dữ liệu được sử dụng để truy cập dữ liệu nhanh chóng trong database 
Indexing là một cách sắp xếp records trong nhiều field . Khi tạo index trên một field trong một bảng thì DB engine sẽ tạo một cấu trúc dữ liệu lưu trữ giá trị field và một con trỏ tới record . Cấu trúc này sau đó được sắp xếp , Binary Search có thể thực hiện 
Index có 2 cột 
 - Search key là giá trị của một hoặc nhiều cột dữ liệu được sắp xếp có thứ tự 
 - Data Reference/Pointer là một con trỏ lưu dữ địa chỉ của disk block(dữ liệu/row trong database được lưu dữ trong mỗi block)
 ![Structure of an index in Database](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20190812183525/Structure-of-an-Index-in-Database.jpg)

Có 2 phương thức chính indexing :
1. **Clusterd Indexing**\
 Những record mà có đặc tính tương tự nhau được gom nhóm và index được tạo cho nhóm này\
Ví dụ : danh sách sinh viên học mỗi học kỳ , gom nhóm sinh viên của mỗi học kỳ ->index được tạo theo học kỳ \
**Primary Indexing** là một loại của Clustered Indexing , trong đó dữ liệu được sắp xếp theo search key và khóa chính của table được sử dụng để tạo index
2. **Secondary Indexing**
A secondary indexing chứa danh sách địa chỉ trỏ đến địa chỉ của dữ liệu .Dữ liệu không được lưu trữ theo thứ tự index , thay vào đó nó lưu dữ liệu trong leaf nodes . 
![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/gq/2016/07/indexing3.png)\
**Note:**\
- Khi database thêm một entry vào table nó cũng phải thêm một entry mới vào mỗi index trên table đó , vì vậy chỉ thêm những index với những field có tần suất query cao , không nên index toàn bộ field \
- Nếu query chỉ select những field trong bảng index thì query engine không cần tham chiếu tới data node để lấy dữ liệu 

 
