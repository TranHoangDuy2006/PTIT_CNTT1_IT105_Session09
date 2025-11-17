
# Thuộc tính thực thể User

| Attribute | Kiểu dữ liệu | Vai trò                                 |
|-----------|--------------|------------------------------------------|
| user_id   | int          | Định danh duy nhất cho người dùng        |
| name      | string       | Tên người dùng                           |
| email     | string       | Địa chỉ email của người dùng             |
| role      | string       | Phân biệt học viên/giảng viên            |

## Thuộc tính thực thể Course

| Attribute   | Kiểu dữ liệu | Vai trò                                 |
|-------------|--------------|------------------------------------------|
| course_id   | int          | Định danh duy nhất cho khóa học          |
| title       | string       | Tên khóa học                             |
| description | string       | Mô tả nội dung khóa học                  |
| start_date  | date         | Ngày bắt đầu khóa học                    |

## Thuộc tính thực thể Enrollment

| Attribute       | Kiểu dữ liệu | Vai trò                                 |
|-----------------|--------------|------------------------------------------|
| enrollment_id   | int          | Định danh duy nhất cho đăng ký học       |
| user_id         | int          | Tham chiếu đến người dùng đăng ký        |
| course_id       | int          | Tham chiếu đến khóa học được đăng ký     |
| enrollment_date | date         | Ngày người dùng đăng ký tham gia khóa học|
