**📌Sprint Meeting 4 (15/9/2025)**

# Database Model

1. **Khái niệm**: Là cách tổ chức, cấu trúc và định nghĩa các mối quan hệ giữa các phần tử dữ liệu trong một hệ quản trị cơ sở dữ liệu. Nói cách khác, nó là kiến trúc logic mô tả cách dữ liệu được lưu trữ, truy xuất và quản lý trong cơ sở dữ liệu.

2. **Các thành phần chính trong database model**:
  - Bảng (Table) – lưu trữ dữ liệu theo hàng và cột (trong mô hình quan hệ).

  - Thuộc tính (Attribute) – các cột trong bảng, đại diện cho thông tin chi tiết.

  - Thực thể (Entity) – một đối tượng cụ thể trong code (ví dụ: sinh viên, sản phẩm...).

  - Quan hệ (Relationship) – mô tả mối liên kết giữa các thực thể.

3. **Code**
```php
use Illuminate\Database\Eloquent\Model;

class Book extends Model
{
    public $fillable =[
        'bookID',
        'bookName',
        'NXB',
    ];
}
```



# Migration Model
1. **Khái niệm**: Là một phương pháp để quản lý cấu trúc cơ sở dữ liệu của bạn. Nó cho phép bạn tạo, sửa đổi và xóa các bảng trong cơ sở dữ liệu một cách có tổ chức và dễ dàng. 

2. **Các phương thức**
- `up()`: Sử dụng để thực hiện các thay đổi trong cơ sở dữ liệu, chẳng hạn như tạo bảng mới hoặc thêm cột vào bảng hiện có.

- `down()`: Sử dụng để hoàn tác các thay đổi mà phương thức `up()` đã thực hiện.

3. ***Code*
```php
php artisan make:migration create_books_table
```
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

# ORM (Object - Relational Mapping)
1. **Khái niệm**
- Là một kỹ thuật lập trình cho phép bạn tương tác với CSDL bằng cách sử dụng các `đối tượng` PHP, giúp đơn giản hóa việc truy vấn và thao tác dữ liệu.

2. **Các phương thức**
- `all()`: Lấy tất cả bản ghi trong CSDL.

- `find()`: Tìm một bản ghi cụ thể theo ID

3. ***Code*
```
php artisan key:generate
php artisan migrate
php artisan db:seed
```

## Review
### Controller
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

### View
```php
<div>

    {{ $books }}
    <p>===========================================</p>

    @foreach($books as $book)
        <div class="row">
            {{$book->bookID}}
        </div>
        <div class="row">
            {{$book->bookName}}
        </div>
        <div class="row">
            {{$book->NXB}}
        </div>
    @endforeach
</div>
```
### Route
```php
Route::get('/book', [BookController::class, 'index']);
```
### Demo
<img width="1217" height="220" alt="demo" src="https://github.com/user-attachments/assets/3796315e-3890-4cb4-8b00-686a15eb314c" />
