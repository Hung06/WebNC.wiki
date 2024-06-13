# 1. Giới thiệu Laravel:
## 1. Ưu điểm:
* Cấu trúc rõ ràng và dễ hiểu: Laravel có cấu trúc MVC (Model-View-Controller) rõ ràng, giúp việc phát triển và bảo trì ứng dụng trở nên dễ dàng hơn. Các file và thư mục được tổ chức hợp lý, giúp lập trình viên nhanh chóng làm quen và bắt đầu làm việc với dự án.

* Tính năng phong phú: Laravel đi kèm với nhiều tính năng tích hợp sẵn như hệ thống routing, hệ thống xác thực, hệ thống quản lý người dùng, và cơ sở dữ liệu ORM (Eloquent), giúp giảm thiểu thời gian phát triển.

* Eloquent ORM: Laravel cung cấp Eloquent ORM, một hệ thống ORM mạnh mẽ và dễ sử dụng, giúp tương tác với cơ sở dữ liệu dễ dàng và linh hoạt hơn thông qua các mô hình đối tượng.

* Tài liệu và cộng đồng phong phú: Laravel có một cộng đồng lớn và nhiều tài liệu hỗ trợ chi tiết, bao gồm hướng dẫn, ví dụ, và diễn đàn, giúp người dùng dễ dàng giải quyết vấn đề và học hỏi.

* Bảo mật tốt: Laravel cung cấp nhiều tính năng bảo mật tích hợp sẵn như bảo vệ chống tấn công SQL injection, XSS (Cross-site Scripting), và CSRF (Cross-site Request Forgery).

* Khả năng mở rộng và tích hợp: Laravel có khả năng mở rộng tốt với hệ thống package manager Composer, cho phép dễ dàng tích hợp các thư viện và plugin từ bên thứ ba.

## 2. Nhược điểm:
* Yêu cầu cao về tài nguyên: Laravel có thể đòi hỏi tài nguyên hệ thống cao hơn so với một số framework khác, đặc biệt là đối với các ứng dụng lớn và phức tạp.

* Đường cong học tập: Mặc dù cấu trúc của Laravel rõ ràng, nhưng đối với những người mới bắt đầu, việc học tất cả các tính năng và cách sử dụng chúng có thể đòi hỏi thời gian và nỗ lực.

* Hiệu suất: Trong một số trường hợp, hiệu suất của Laravel có thể không cao bằng các framework nhẹ hơn do tính năng phong phú và cấu trúc phức tạp.

* Phụ thuộc vào Composer: Laravel phụ thuộc nhiều vào Composer để quản lý các package, điều này có thể gây khó khăn cho những người chưa quen với hệ thống quản lý package này.

# 2. Cài đặt Laravel:
Yêu cầu PHP >= 7.3, Composer.
Mở terminal và gõ câu lệnh: composer create-project --prefer-dist laravel/laravel myProject.
# 3. Cấu hình Laravel:
Chỉnh sửa file .env trong thư mục gốc của dự án để cấu hình các thiết lập như database, mail server, và các thông số khác.
# 4. Tạo Controller, Model, và View:
Tạo một Controller mới bằng lệnh: php artisan make:controller LoginController.
Tạo một Model mới bằng lệnh: php artisan make:model User.
Tạo View bằng cách tạo file blade (ví dụ: login.blade.php) trong thư mục resources/views.
# 5. Cấu hình Route:
Cấu hình các route trong file routes/web.php để ánh xạ các URL vào các phương thức của Controller tương ứng.
Ví dụ:
php
Demo
Route::get('/login', [LoginController::class, 'showLoginForm']);
Route::post('/login', [LoginController::class, 'login']);
# 6. Chạy code:
Mở terminal và gõ câu lệnh: php artisan serve.
Mở link localhost được hiển thị của bạn VD: http://localhost:8000.
