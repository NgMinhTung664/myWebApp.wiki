📌**Sprint Meeting 7 & 8 (3 - 8/10/2025)**

# RESTful API Request GET
## 1. Khái niệm
- Là một phương thức truy vấn và lấy data từ server trong Lavarel.
- **Phương thức GET**: RESTful API GET cho phép client gửi yêu cầu lấy dữ liệu từ server, thường truy xuất danh sách hoặc chi tiết tài nguyên (ví dụ: danh sách sách).
- **Truy vấn dữ liệu**: Trong Laravel, phương thức GET gọi hàm như index hoặc show trong controller, truy xuất dữ liệu từ model (ví dụ: Book::all()).
- **Phản hồi JSON**: Server trả về dữ liệu dưới dạng JSON với mã trạng thái 200 OK nếu thành công, hoặc 404 Not Found nếu không tìm thấy tài nguyên.
- **Ví dụ thực tế**: Yêu cầu GET tới /api/books sẽ trả về danh sách sách, được định dạng bởi resource hoặc trực tiếp từ model.
- **Kiểm tra API**: Sử dụng Postman hoặc Thunder Client để gửi yêu cầu GET và kiểm tra phản hồi JSON từ endpoint.

## Code

**Setup**:
```
php artisan make:controller NameResourceController --api
```

**routes/web.php**:
```
use App\Http\Controllers\BookController;
Route::post('/book', 'App\Http\Controllers\apipostBook@postBook');
```

**App/Http/Controllers/NameResourceController.php**
```
public function bookStore(Request $request)
    {
        
        $book = Book::all();
        $data = json_decode($book, true);
        return response()->json($data);
    }
```

<img width="1747" height="615" alt="1" src="https://github.com/user-attachments/assets/f1fe44f1-575b-485e-a996-f938fd9c34df" />

**Sử dụng Postman**:
<img width="1891" height="888" alt="2" src="https://github.com/user-attachments/assets/0bad9527-20a3-40a1-8395-c48434e48bd1" />

**Demo**:
<img width="1812" height="400" alt="3" src="https://github.com/user-attachments/assets/27fc2963-f2d8-4126-bc6e-6cb4e4eb4656" />




# RESTful API Request POST
- Mục đích: Gửi dữ liệu mới lên server để tạo mới bản ghi
- URL ví dụ: /api/products
- Body (payload): Dữ liệu JSON hoặc form data (ví dụ: tên sản phẩm, giá, ảnh, ...)
