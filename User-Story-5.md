# Route

## 1. Route là gì
- Nó là quá trình khớp các yêu cầu đến với một mã cụ thể nào đó trong ứng dụng của bạn, giúp xác định cách mà ứng dụng của bản phản hồi lại các yêu cầu từ người dùng. (The process of matching incoming HTTP requests to specific code in yoủ application)

## 2. Code 
- Định nghĩa các route trong file `web.php` hoặc `api.php` trong thư mục `routes`

### 2.1. Route cơ bản 
- Định nghĩa route cơ bản, có thể sử dụng phương thức `get`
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

### 2.3 . Route với Controller
- Kết nói với một phương thức trong `controller`
```php
use App\Http\Controllers\UserController;

Route::get('/user', [UserController::class, 'index']);
```

### 2.4. Route với Middleware
- Áp dụng `middleware` cho route để kiểm soát quyền truy cập
```php
Route::get('/admin', function () {
    return 'Admin Page';
})->middleware('auth');
```



