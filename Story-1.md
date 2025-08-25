# PHP Programming

## Chương 1: Giới thiệu về PHP và Laravel khóa Coursera (Khóa 1)

Module 1: [https://www.coursera.org/learn/laravel-framework-and-php/lecture/ZvUgC/what-you-ll-learn-in-this-lesson?isExternal=true](https://www.coursera.org/learn/laravel-framework-and-php/lecture/ZvUgC/what-you-ll-learn-in-this-lesson?isExternal=true)

### 1.1. Giới thiệu PHP
- PHP viết tắt là Hypertext Preprocessor, là ngôn ngữ sử dụng dành cho backend, bên phía máy chủ.
- Nó giúp tạo trang web động.
- Dễ học, có một cộng đồng lớn hỗ trợ, phù hợp đối với full-stack. 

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

- Vòng lặp: `for`, `while`, `do...while`, `foreach`<br>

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

