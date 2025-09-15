📌**Sprint Meeting 2 (25/8/2025)**

# PHP Programming

## Chương 1: Giới thiệu về PHP và Laravel khóa Coursera (Khóa 1)

Module 1: [https://www.coursera.org/learn/laravel-framework-and-php/home/module/1](https://www.coursera.org/learn/laravel-framework-and-php/home/module/1)

### 1.1. Giới thiệu PHP
- PHP viết tắt là Hypertext Preprocessor.
- Là ngôn ngữ lập trình kịch bản (scripting language) phía máy chủ (server-side).
- Được dùng chủ yếu để tạo và phát triển các ứng dụng web động (dynamic websites).

### 1.2. Cú pháp PHP
- Đóng mở thẻ:
```php
<?php
 // Viết code vào đây 
?>
```
- Comment:
<br>`// Dùng để viết một dòng`<br>
`/*
Dùng để viết nhiều dòng
*/`<br>
- Biến: <br>
 String:  `$name = 'Hogan';` <br>
 Integer: `$number = 43;` <br>
 Float:   `$pi = 3.14;`<br>
 Array:   `colors = array{"red", "blue", "orange"};`

### 1.3. Cấu trúc điều khiển
- Toán tử: `+` , `-` , `*` , '/', `==`, `!=`, `>`, `<` , `<=` , `>=`
- Câu điều kiện: `if`, `if...else`, `elseif` 
```php
$t = 14;

if ($t == 14) {
  echo "Have a good day!";
}
?> 
```

```php
if ($t < "20") {
  echo "Have a good day!";
} else {
  echo "Have a good night!";
}
?>
```

- Vòng lặp: `for`, `while`, `do...while`, `foreach`, `switch...case` <br>

**WHILE**
```php 
$i = 1;

while ($i < 6) {
  echo $i;
  $i++;
} 
```

**DO...WHILE**
```php
$i = 1;

do {
  echo $i;
  $i++;
} while ($i < 6);
```

**FOR**
```php
for ($x = 0; $x <= 10; $x++) {
  echo "The number is: $x <br>";
}
```

**FOREACH**
```php
$colors = array("red", "green", "blue", "yellow");

foreach ($colors as $x) {
  echo "$x <br>";
}
```
**SWITCH...CASE**
```php
$ngay = "thu hai";
switch ($ngay)
{ case "thu hai":
  echo "Hôm nay là đầu tuần.";
  break;

  case "thu ba":
  echo "Hôm nay là thứ 3.";
  break;

  default: echo "Không rõ ngày.";
}

```

### 1.4. Hàm
- Hàm là một khối mã thực hiện một nhiệu vụ cụ thể, có thể ái sử dụng.<br>
```php
<?php
function greet($name){
  echo"Xin chào, $name!";
}
greet("Thái");
greet("Huy");
?>
```

```php
class NameController extends Controller
{
  public function index(){
     return NameController;
  }
}
```
### 1.5. Vai trò của PHP trong phát triển ứng dụng web 
- PHP là xương sống của nhiều ứng dụng web.
- Xử lý dữ liệu từ biểu mẫu (form) người dùng.
- Kết nối và thao tác với CSDL.
- Xử lý các nghiệp vụ phát triển phần mềm <br>
Ví dụ: Xử lý xác thực ,định danh và phân quyền người dùng (login, register); CRUD; Phân tích xử lý nghiệp vụ doanh nghiệp (business logic) 
- Control/ Điều khiển nội dung động (dynamic content) từ CSDL về View hoặc từ View về Model(CSDL).
- Tích hợp framework frontend, HTML, CSS, Javascript.
- Website thương mại.


### 1.6. Giới thiệu về Lavarel
- Là một framework mã nguồn mở được thiết kế để phát triển các trang web sử dụng MVC (Model - View - Controller).
- Cú pháp rõ ràng, dễ đọc. 
- Chức năng: 
  - **Hỗ trợ MVC**: Giúp tách biệt phần dữ liệu (Model), giao diện (View) và xử lý logic (Controller).
  - **Routing**: Quản lý đường dẫn URL và điều hướng đến controller một cách rõ ràng.
  - **Authentication & Authorization**: Tích hợp sẵn hệ thống đăng nhập, đăng ký, phân quyền người dùng.
  - **Eloquent ORM**: Làm việc với database dễ dàng.
  - **Blade Templating Engine**: đơn giản, giúp tạo các trang web động một cách dễ dàng.
  - **Migration**: Quản lý và thay đổi cấu trúc database.
  - **Security**: Nhiều tính năng bảo mật như XSS (cross-site scripting), ...
  - **Artisan CLI**: Là công cụ giúp dễ dàng tạo các lệnh, chạy mã và quản lý ứng dụng.
- Ứng dụng: Hệ thống quản lý (quản lý sách, sinh viên ...), website tin tức 


### 1.7. Cài đặt môi trường phát triển Lavarel
- **Cài đặt PHP (version 8.0 trở lên)**
  - Link tải: [https://windows.php.net/download/](php.net)
  - Tải phiên bản thread-safe, rồi thêm `C:\php` vào `PATH`
  - Kiểm tra: vào `cmd` rồi chạy dòng code `php -v`
- **Cài đặt Composer**
  - Link tải: [https://getcomposer.org/download/](getcomposer.org)
  - Làm giống phần tải PHP: `Add to PATH`
  - Kiểm tra: `cmd` chạy dòng lệnh `composer --version`


### 1.8. Cấu trúc code Laravel
- Folder **App**:
  - Là trung tâm của Laravel và chứa hầu hết các code có thể tùy chỉnh.
  - `\app\Http`      : Chịu trách nhiệm xử lý các yêu cầu và trả lại phản hồi.
  - `\app\Models`    : Làm việc với database.
  - `\app\Providers` : Dùng để đăng ký service.
- Folder **Bootstrap**: Nơi khởi động và tối ưu hiệu năng.
- Folder **Config**: Lưu trữ cấu hình ứng dụng.
- Folder **Database**: Quản lý database, gồm các folder: `factories`, `migrations`, `seeders`.
- Folder **Public**: Chứa `index.php` và một số `assets` như ảnh, JavaScript, CSS ..., chứa các file công khai, người dùng có thể truy cập trực tiếp.
- Folder **Resources**: chứa các file gốc như chưa biên dịch hoặc tối ưu, thường là source code cho dev.
- Folder **Routes**: Chứa các định nghĩa route cho ứng dụng như web, api, console.
- Folder **Storage**: Chứa logs, cache và có thư mục public cho file upload.
- Folder **Test**: Lưu trữ và chạy test tự dộng bằng lệnh `php artisan test`.
- Folder **Vendor**: Chứa các thư viện phụ thuộc cài bằng `Composer`.




- Ghép nối kiến thức của User Story 1 với minh họa cụ thể bằng các phần code trong Laravel Framework.

# Laravel Framework Web App (repo Project)
- install Composer
```
composer create-project --prefer-dist laravel/laravel Project_name
```

## Ghép nối kiến thức của User Story 1 với minh họa cụ thể từ Project vừa tạo

### 1. Cú pháp PHP
Bắt đầu - kết thúc code: 
```php
<?php

?>
```
Khai báo biến:
```php
protected $fillable = [
        'name',
        'email',
        'password',
];

protected $hidden = [
         'password',
         'remember_token',
];
```
Chú thích:
- Một dòng
```php
// use Illuminate\Contracts\Auth\MustVerifyEmail
```
- Nhiều dòng
```php
/**
* The attributes that are mass assignable.
*
* @var list<string>
*/
```

### 2. Cấu trúc điều khiển
```php
public function index ()
  {
     $age = 16;
     if ($age >= 18) {
         echo "Đã đủ tuổi.";
     } elseif ($age == 17) {
         echo "Gần đủ tuổi.";
     } else {
         echo "Chưa đủ tuổi.";
     }

     return view('MinhTungView');      

  }
```

### 3. Hàm
```php
class MinhTungController extends Controller
{
    public function index(){

        return view('MinhTungView');
    }
}
```


