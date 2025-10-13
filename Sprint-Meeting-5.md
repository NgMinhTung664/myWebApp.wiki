**📌Sprint Meeting 5 (22/9/2025)**

# Migration Model Table

## Khái niệm

- Migration là cách quản lý thay đổi cấu trúc cơ sở dữ liệu (tạo bảng, thêm cột, đổi tên, xoá...).

- Để theo dõi lịch sử migration, framework thường dùng một bảng đặc biệt trong database, gọi là migration table hoặc schema migrations table.

- Bảng này không chứa dữ liệu nghiệp vụ, mà chỉ lưu metadata về việc DB đã chạy migration nào rồi, giúp framework:

- Biết cần chạy migration nào tiếp theo. Tránh chạy lại migration đã áp dụng.

- Đồng bộ code và database.


# Code
- Tạo file migration 
```
php artisan make:migration create_migrations_table
```

- Ví dụ:
<img width="1094" height="595" alt="1" src="https://github.com/user-attachments/assets/1f8074e7-2a60-47f4-8ae4-c96cb26fa66b" />



# ORM (Object - Relational Mapping)

## Khái niệm

- Là kỹ thuật (hoặc thư viện/framework) giúp chuyển đổi dữ liệu giữa cơ sở dữ liệu quan hệ (RDBMS) và ngôn ngữ lập trình hướng đối tượng (OOP).

- Thay vì viết trực tiếp SQL query (INSERT, SELECT, UPDATE...), bạn làm việc với object/class trong code. ORM sẽ dịch ngầm các thao tác đó thành SQL và chạy trên database.

## Các bước thực hiện
- Bước 1: Tạo key bảo mật (APP_KEY) 
```
php artisan key:generate
```

- Bước 2: Tạo bảng trong database 
```
php artisan migrate
```

- Bước 3: Đưa data mẫu vào database
```
php artisan db:seed
```

## Ví dụ:
```php
public function up(): void
{
    Schema::create('books', function (Blueprint $table) {
        $table->id();
        $table->string('bookName');
        $table->string('bookCode')->unique();
        $table->string('bookAuthor');
        $table->year('publishYear')->nullable();
        $table->string('ISBN')->unique();
        $table->string('category')->nullable();
        $table->text('description')->nullable();
        $table->timestamps();
    });
}
```

