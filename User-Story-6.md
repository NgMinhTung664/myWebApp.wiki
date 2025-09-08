📌**Sprint Meeting 3 (8/9/2025)**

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
