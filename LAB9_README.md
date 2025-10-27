# Laravel Lab 9 - Validation, Middleware, Authentication & Authorization

## 📋 Mục tiêu

Lab này thực hành các kỹ năng:
- **Validation**: Form Request, Custom Rule, File Validation
- **Middleware**: CheckAdmin, Throttle, CSRF Protection  
- **Authentication**: Laravel Breeze
- **Authorization**: Policy (Article Policy)
- **Security**: XSS Protection, SQL Injection Prevention

## 🚀 Cài đặt và chạy dự án

### 1. Cài đặt dependencies

```bash
# Nếu chưa cài composer dependencies
composer install

# Nếu chưa cài npm dependencies
npm install
npm run build
```

### 2. Cấu hình database

Chỉnh sửa file `.env`:
```env
DB_CONNECTION=sqlite
# hoặc sử dụng MySQL
# DB_CONNECTION=mysql
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_DATABASE=lab9
# DB_USERNAME=root
# DB_PASSWORD=
```

### 3. Tạo database và migrate

```bash
# Nếu dùng SQLite, tạo file database
touch database/database.sqlite

# Chạy migrations
php artisan migrate

# Seed dữ liệu mẫu
php artisan db:seed
```

### 4. Tạo storage link

```bash
php artisan storage:link
```

### 5. Chạy development server

```bash
php artisan serve
```

Truy cập: http://localhost:8000

## 👤 Tài khoản mẫu

Sau khi seed database, bạn có 2 tài khoản:

**Admin:**
- Email: `demo@huit.edu.vn`
- Password: `password123`

**User thường:**
- Email: `user@huit.edu.vn`  
- Password: `password123`

## 📂 Cấu trúc dự án

### Validation
- ✅ `app/Http/Requests/StoreArticleRequest.php` - Validation cho create
- ✅ `app/Http/Requests/UpdateArticleRequest.php` - Validation cho update
- ✅ `app/Rules/NoForbiddenWords.php` - Custom Rule kiểm tra từ cấm

### Middleware
- ✅ `app/Http/Middleware/CheckAdmin.php` - Middleware kiểm tra admin
- ✅ Đăng ký trong `bootstrap/app.php` với alias `admin`

### Authentication
- ✅ Laravel Breeze đã được cài đặt
- ✅ Routes login/register/logout

### Authorization  
- ✅ `app/Policies/ArticlePolicy.php` - Policy cho Article
- ✅ Chỉ tác giả mới được sửa/xóa bài viết
- ✅ Admin có thể quản lý tất cả bài viết

### Models
- ✅ `app/Models/Article.php` - Model Article với user relationship
- ✅ `app/Models/User.php` - Model User với articles relationship

### Controllers
- ✅ `app/Http/Controllers/ArticleController.php` - CRUD Articles

### Views
- ✅ `resources/views/layouts/app.blade.php` - Layout chính
- ✅ `resources/views/articles/index.blade.php` - Danh sách bài viết
- ✅ `resources/views/articles/create.blade.php` - Tạo bài viết
- ✅ `resources/views/articles/edit.blade.php` - Sửa bài viết
- ✅ `resources/views/articles/show.blade.php` - Chi tiết bài viết
- ✅ `resources/views/admin/dashboard.blade.php` - Admin dashboard

### Routes
- ✅ `routes/web.php` - Định nghĩa routes
  - Public: index, show
  - Auth required: create, store, edit, update, destroy
  - Admin area: /admin/dashboard

## 🧪 Các tính năng đã triển khai

### Bài tập 1: Validation với Form Request
- ✅ Form Request cho Store và Update
- ✅ Custom messages tiếng Việt
- ✅ Custom attributes tiếng Việt
- ✅ Hiển thị lỗi với @error
- ✅ Giữ lại dữ liệu với old()

### Bài tập 2: Custom Rule & File Validation
- ✅ Custom Rule: NoForbiddenWords
- ✅ File validation: image, mimes:jpg,jpeg,png, max:2048
- ✅ Upload và lưu ảnh vào storage/app/public/articles
- ✅ Hiển thị ảnh trong danh sách và chi tiết

### Bài tập 3: Middleware
- ✅ CheckAdmin middleware
- ✅ Đăng ký alias trong bootstrap/app.php
- ✅ Throttle cho API: 60 requests/phút
- ✅ Throttle cho login: 5 requests/phút

### Bài tập 4: Authentication với Breeze
- ✅ Laravel Breeze (Blade)
- ✅ Bảo vệ routes với middleware auth
- ✅ Navigation phân biệt @auth/@guest
- ✅ Demo users được seed

### Bài tập 5: Authorization với Policy
- ✅ ArticlePolicy với các method: viewAny, view, create, update, delete
- ✅ Chỉ tác giả được sửa/xóa bài viết
- ✅ Authorization ở Controller, Route và Blade
- ✅ Ẩn/hiện nút theo quyền với @can/@cannot

## 🔒 Bảo mật

### CSRF Protection
- ✅ @csrf trong tất cả forms
- ✅ CSRF middleware tự động bật

### XSS Protection
- ✅ Escape với `{{ }}` hoặc `{!! nl2br(e($content)) !!}`
- ✅ HtmlPurifier cho rich content (nếu cần)

### SQL Injection
- ✅ Eloquent ORM với Prepared Statements
- ✅ Không dùng raw queries

### Password Security
- ✅ Hashing với bcrypt/argon
- ✅ Password confirmation

### Rate Limiting
- ✅ Throttle middleware cho login (5/phút)
- ✅ API throttling (60/phút)

## 📝 Cách kiểm thử

### 1. Test Validation
```bash
# Truy cập /articles/create và thử submit form trống
# Sẽ thấy thông báo lỗi validation

# Thử title chứa từ cấm (test, spam, xxx)
# Sẽ thấy lỗi từ custom rule

# Thử upload file > 2MB hoặc không phải ảnh
# Sẽ thấy lỗi file validation
```

### 2. Test Authentication
```bash
# Truy cập /articles/create khi chưa đăng nhập
# Sẽ bị redirect về /login

# Đăng nhập và thử lại
# Sẽ vào được trang create
```

### 3. Test Authorization
```bash
# Đăng nhập với user@huit.edu.vn
# Tạo một bài viết
# Đăng nhập với user khác
# Truy cập /articles/{id}/edit
# Sẽ bị 403 Forbidden

# Đăng nhập lại bằng chính tác giả
# Sẽ chỉnh sửa được bài viết
```

### 4. Test Admin Middleware
```bash
# Đăng nhập với user thường (user@huit.edu.vn)
# Truy cập /admin/dashboard
# Sẽ bị 403 Forbidden

# Đăng nhập với admin (demo@huit.edu.vn)
# Sẽ vào được /admin/dashboard
```

### 5. Test Throttle
```bash
# Gửi liên tiếp > 5 requests đến /login
# Hoặc > 60 requests đến /api/public-info
# Sẽ nhận 429 Too Many Requests
```

## 🎯 Kết quả mong đợi

Sau khi hoàn thành Lab 9, bạn đã:

✅ Hiểu và sử dụng Form Request để tổ chức validation  
✅ Tạo Custom Rule và validate files  
✅ Sử dụng Middleware để kiểm soát truy cập  
✅ Tích hợp Authentication với Breeze  
✅ Triển khai Authorization với Policy  
✅ Áp dụng các best practices về bảo mật  
✅ Xây dựng một hệ thống CRUD hoàn chỉnh với phân quyền

## 📖 Tài liệu tham khảo

- [Laravel 12 Documentation](https://laravel.com/docs/12.x)
- [Laravel Validation](https://laravel.com/docs/12.x/validation)
- [Laravel Middleware](https://laravel.com/docs/12.x/middleware)
- [Laravel Authentication](https://laravel.com/docs/12.x/authentication)
- [Laravel Authorization](https://laravel.com/docs/12.x/authorization)
- [Laravel Breeze](https://laravel.com/docs/12.x/starter-kits#laravel-breeze)

---

**Nếu gặp lỗi, kiểm tra:**
1. Đã chạy migrations chưa?
2. Đã tạo storage link chưa?
3. File .env cấu hình đúng chưa?
4. CSS/JS đã build chưa (npm run build)?
5. Cache đã clear chưa (php artisan cache:clear)?

**Chúc các bạn học tập tốt! 🎉**

