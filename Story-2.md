Ghép nối kiến thức của User Story 1 với minh họa cụ thể bằng các phần code trong Laravel Framework.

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

## Phân tích Project Framework

### 1. App folder
- Là trung tâm của ứng dụng Lavarel và chứa hầu hết các mã tùy chỉnh.
