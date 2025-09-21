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
- Demo:<br>
![](https://github.com/NgMinhTung664/myWebApp/blob/main/image/home.png)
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
- Demo 1: <br>
<img width="472" height="157" alt="id" src="https://github.com/user-attachments/assets/24ec815a-ccdb-4f00-b84c-e5a9114b76e8" /> <br>

- Demo 2: <br>
<img width="472" height="157" alt="invalid" src="https://github.com/user-attachments/assets/a7d7ac4b-4cab-424e-9c54-0d85d3ff4640" />


### 2.3 . Route với Controller
- Kết nối với một phương thức trong `controller`
- `controller` : xử lý logic (lấy dữ liệu, xác thực, thao tác Database ...)
- View : phần giao diện hiện thị cho người dùng (HTML/Blade)
- Tách logic ra khỏi file route bằng Artisan
```
php artisan make:Controller BookController
```
Ví dụ: 
```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Book;   
class BookController extends Controller
{
    public function index()
    {

        $books = Book::all();
        return view('book', compact('books'));
    }
}
```
**View**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Danh sách Sách</title>
</head>
<body>
    <h1>Danh sách Sách</h1>
    <table border="1" cellpadding="5" cellspacing="0">
        <thead>
            <tr>
                <th>ID</th>
                <th>Tên sách</th>
                <th>Mã sách</th>
                <th>Tác giả</th>
                <th>Năm xuất bản</th>
                <th>ISBN</th>
                <th>Thể loại</th>
                <th>Mô tả</th>
            </tr>
        </thead>
        <tbody>
            @foreach ($books as $book)
                <tr>
                    <td>{{ $book->id }}</td>
                    <td>{{ $book->bookName }}</td>
                    <td>{{ $book->bookCode }}</td>
                    <td>{{ $book->bookAuthor }}</td>
                    <td>{{ $book->publishYear }}</td>
                    <td>{{ $book->ISBN }}</td>
                    <td>{{ $book->category }}</td>
                    <td>{{ $book->description }}</td>
                </tr>
            @endforeach
        </tbody>
    </table>
</body>
</html>
```
- Demo:
<img width="976" height="292" alt="contrl" src="https://github.com/user-attachments/assets/8a7ee603-b5ed-46cb-863a-8a9707bdfa17" />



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
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('books', function (Blueprint $table) {
            $table->id();
            $table->string('bookName');
            $table->string('bookCode')->unique();
            $table->string('bookAuthor');
            $table->year('publishYear');
            $table->string('ISBN')->unique();
            $table->string('category')->nullable();
            $table->text('description')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('books');
    }
};

```

## 3. Nhận xét
- Route là thành phần quan trọng giúp ứng dụng Laravel biết cách xử lý các yêu cầu HTTP từ người dùng dựa trên URL và phương thức.

- Việc định nghĩa route rõ ràng, đúng cách giúp tách biệt giữa phần giao diện (View), xử lý logic (Controller) và quản lý dữ liệu (Model), giúp ứng dụng dễ bảo trì và mở rộng.

- Laravel hỗ trợ nhiều kiểu route: route cơ bản, route có tham số, route kết hợp với controller và middleware để kiểm soát truy cập.

- Middleware là công cụ mạnh mẽ để xử lý các yêu cầu chung như xác thực, phân quyền trước khi vào logic xử lý chính.

- Migration giúp quản lý cấu trúc cơ sở dữ liệu một cách linh hoạt và có thể version hóa, giúp đồng bộ dữ liệu dễ dàng trong quá trình phát triển.

- Việc sử dụng kết hợp đúng route, controller, middleware và migration là nền tảng xây dựng ứng dụng Laravel hiệu quả, an toàn và dễ mở rộng



# Controller

## 1. Controller là gì 
- Là trung tâm xử lý logic trong ứng dụng của bạn.

- Chịu trách nhiệm xử lý các yêu cầu HTTP đến từ người dùng và trả về phản hồi tương ứng.

## 2. Code mẫu 

### 2.1. Tạo Controller
```
php artisan make:Controller BookController
```

Laravel sẽ tạo file : `app/Http/Controllers/BookController.php`

Code mẫu : 
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Book;   
class BookController extends Controller
{
    public function index()
    {

        $books = Book::all();
        return view('book', compact('books'));
    }
}
```

### 2.2. Định nghĩa **Route** để gọi Controller
Trong `routes/web.php`
```php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\BookController;

Route::get('/book', [BookController::class, 'index']);
```
