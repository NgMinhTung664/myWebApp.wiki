📌**Sprint Meeting 3 (8/9/2025)**

# Route

## 1. Route là gì
- Route là quá trình khớp các yêu cầu HTTP (GET, POST, PUT, DELETE...) đến một đoạn mã cụ thể trong ứng dụng của bạn. Route giúp xác định cách ứng dụng phản hồi với các yêu cầu từ người dùng dựa trên URL và phương thức HTTP.

## 2. Code 
- Định nghĩa các route trong file `web.php` hoặc `api.php` trong thư mục `routes`
  - `web.php` : Cho giao diện web, có middleware `web` mặc định (session, cookie...)
  - `api.php` : cho API (thường dùng cho mobile/app)

### 2.1. Route cơ bản 
- Định nghĩa route cơ bản, có thể sử dụng phương thức `get` : để xử lý yêu cầu HTTP GET.
```php
Route::get('/home', function(){
    return 'Welcome to the Page';
});
```

### 2.2. Route với tham số
- Định nghĩa route với tham số để nhận dữ liệu từ URL
```php
Route::get('/user/{id}', function ($id) {
    return 'User ID: ' . $id;
});
```

- Ví dụ về các tham số ràng buộc:
```php
Route::get('/user/{id?}', function ($id = null) {
    return $id ? "User ID: $id" : "No user ID provided";
})->where('id', '[0-9]+');
```

### 2.3 . Route với Controller
- Kết nối với một phương thức trong `controller`
- `controller` : xử lý logic (lấy dữ liệu, xác thực, thao tác Database ...)
- View : phần giao diện hiện thị cho người dùng (HTML/Blade)
- Tách logic ra khỏi file route bằng Artisan
```
php artisan make:controller UserController
```
Ví dụ: 
```php
class UserController extends Controller {
    public function getUser($id) {
        $user = User::find($id);
        return view('user.profile', ['user' => $user]);
    }
}
```
Ví dụ **View**
```html
<!DOCTYPE html>
<html>
<head><title>Thông tin người dùng</title></head>
<body>
   <h1>Xin chào {{ $user->name }}</h1>
</body>
</html>
```

### 2.4. Route với Middleware
- Áp dụng `middleware` cho route để kiểm soát quyền truy cập
```php
Route::get('/admin', function () {
    return 'Admin Page';
})->middleware('auth');
```

### 2.5 Database Migration
- **Migration** : quản lý cấu trúc CSDL bằng code (tạo bảng, thêm cột...).
- Các lệnh Artisan :
```
php artisan migrate           # chạy tất cả migration
php artisan db:seed           # thêm dữ liệu mẫu
php artisan migrate:refresh   # reset lại DB và migrate
```

Ví dụ :
```php
public function up() {
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}

public function down() {
    Schema::dropIfExists('users');
}
```

## 3. Nhận xét
- Route là thành phần quan trọng giúp ứng dụng Laravel biết cách xử lý các yêu cầu HTTP từ người dùng dựa trên URL và phương thức.

- Việc định nghĩa route rõ ràng, đúng cách giúp tách biệt giữa phần giao diện (View), xử lý logic (Controller) và quản lý dữ liệu (Model), giúp ứng dụng dễ bảo trì và mở rộng.

- Laravel hỗ trợ nhiều kiểu route: route cơ bản, route có tham số, route kết hợp với controller và middleware để kiểm soát truy cập.

- Middleware là công cụ mạnh mẽ để xử lý các yêu cầu chung như xác thực, phân quyền trước khi vào logic xử lý chính.

- Migration giúp quản lý cấu trúc cơ sở dữ liệu một cách linh hoạt và có thể version hóa, giúp đồng bộ dữ liệu dễ dàng trong quá trình phát triển.

- Việc sử dụng kết hợp đúng route, controller, middleware và migration là nền tảng xây dựng ứng dụng Laravel hiệu quả, an toàn và dễ mở rộng

⚠️![warning](https://img.shields.io/badge/BTVN-Warning-red?style=for-the-badge)
Thêm phần demo code (image) và tự tạo project của bản thân


# Controller

## 1. Controller là gì 
- Là trung tâm xử lý logic trong ứng dụng của bạn.

- Chịu trách nhiệm xử lý các yêu cầu HTTP đến từ người dùng và trả về phản hồi tương ứng.

## 2. Code mẫu 

### 2.1. Tạo Controller
```
php artisan make:controller StudentController
```

Laravel sẽ tạo file : `app/Http/Controllers/StudentController.php`

Code mẫu : 
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class StudentController extends Controller
{
    // Hiển thị danh sách sinh viên
    public function index()
    {
        return "Danh sách sinh viên";
    }

    // Hiển thị chi tiết 1 sinh viên theo id
    public function show($id)
    {
        return "Thông tin sinh viên có ID = " . $id;
    }

    // Xử lý form thêm sinh viên
    public function store(Request $request)
    {
        $name = $request->input('name');
        return "Đã thêm sinh viên: " . $name;
    }
}
```

### 2.2. Định nghĩa **Route** để gọi Controller
Trong `routes/web.php`
```php
use App\Http\Controllers\StudentController;

// Gọi hàm index()
Route::get('/students', [StudentController::class, 'index']);

// Gọi hàm show()
Route::get('/students/{id}', [StudentController::class, 'show']);

// Gọi hàm store()
Route::post('/students', [StudentController::class, 'store']);
```
