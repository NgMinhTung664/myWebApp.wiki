**📌Sprint Meeting 6 (29/9/2025)**

# Cài đặt liên kết với Aiven

- Nếu chưa tạo project : 
```
composer create-project --prefer-dist laravel/laravel NameProject
```

## Bước 1: Cài gói Aiven Laravel
```
composer require aiven/aiven-laravel
```

## Bước 2: Tạo file `.env` 
```
cp .env.example .env
```

Sau đó sinh mã khóa: ```php artisan key:generate```

## Bước 3: Tạo Cloud Database của bạn trên Aiven





