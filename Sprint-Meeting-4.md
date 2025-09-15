**📌Sprint Meeting 4 (15/9/2025)**

# Database Model

1. **Khái niệm**: Là cách tổ chức, cấu trúc và định nghĩa các mối quan hệ giữa các phần tử dữ liệu trong một hệ quản trị cơ sở dữ liệu. Nói cách khác, nó là kiến trúc logic mô tả cách dữ liệu được lưu trữ, truy xuất và quản lý trong cơ sở dữ liệu.

2. **Các thành phần chính trong database model**:
  - Bảng (Table) – lưu trữ dữ liệu theo hàng và cột (trong mô hình quan hệ).

  - Thuộc tính (Attribute) – các cột trong bảng, đại diện cho thông tin chi tiết.

  - Thực thể (Entity) – một đối tượng cụ thể trong code (ví dụ: sinh viên, sản phẩm...).

  - Quan hệ (Relationship) – mô tả mối liên kết giữa các thực thể.

3. **Code**




# Migration Model
1. **Khái niệm**: Là một phương pháp để quản lý cấu trúc cơ sở dữ liệu của bạn. Nó cho phép bạn tạo, sửa đổi và xóa các bảng trong cơ sở dữ liệu một cách có tổ chức và dễ dàng. 

2. **Các phương thức**
- `up()`: Sử dụng để thực hiện các thay đổi trong cơ sở dữ liệu, chẳng hạn như tạo bảng mới hoặc thêm cột vào bảng hiện có.

- `down()`: Sử dụng để hoàn tác các thay đổi mà phương thức `up()` đã thực hiện.


# ORM (Object - Relational Mapping)
1. **Khái niệm**
- Là một kỹ thuật lập trình cho phép bạn tương tác với CSDL bằng cách sử dụng các `đối tượng` PHP, giúp đơn giản hóa việc truy vấn và thao tác dữ liệu.

2. **Các phương thức**
- `all()`: Lấy tất cả bản ghi trong CSDL.

- `find()`: Tìm một bản ghi cụ thể theo ID