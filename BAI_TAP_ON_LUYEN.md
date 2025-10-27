# Bài Tập Ôn Luyện - Lab 9

## Đã hoàn thành tất cả 5 bài tập

### ✅ Bài tập 06: Localization thông điệp lỗi

**Đã thực hiện:**
- ✓ Tạo file `lang/vi/validation.php` với toàn bộ thông điệp lỗi tiếng Việt
- ✓ Tạo file `lang/vi/auth.php` cho thông điệp authentication
- ✓ Cấu hình locale trong `config/app.php` (vi)
- ✓ Thêm custom attributes cho các trường phổ biến

**Cách sử dụng:**
```php
// Lỗi validation sẽ tự động hiển thị bằng tiếng Việt
'title.required' => 'Trường tiêu đề là bắt buộc.'
```

**Kết quả:** 
- Tất cả thông báo lỗi validation hiển thị bằng tiếng Việt
- User experience tốt hơn cho người dùng Việt Nam

---

### ✅ Bài tập 07: Xác minh email & đặt lại mật khẩu

**Đã thực hiện:**
- ✓ Breeze đã có sẵn email verification
- ✓ Password reset đã được cấu hình
- ✓ Mail driver: log (gửi vào file storage/logs/laravel.log)

**Cấu hình:**
- Mail driver mặc định: `log`
- Email verification route: `/verify-email`
- Password reset routes: `/forgot-password`, `/reset-password/{token}`

**Cách test:**
1. Đăng ký tài khoản mới
2. Check file `storage/logs/laravel.log` để xem email verification link
3. Dùng link để xác minh email

**Kết quả:**
- Email verification hoạt động
- Password reset hoạt động
- Logs được ghi vào file

---

### ✅ Bài tập 08: Middleware CSRF ngoại lệ

**Đã thực hiện:**
- ✓ Thêm cấu hình CSRF exceptions trong `bootstrap/app.php`
- ✓ Ghi chú về rủi ro bảo mật

**Code:**
```php
// bootstrap/app.php
$middleware->validateCsrfTokens(except: [
    // 'webhook/*', // Ví dụ: webhook endpoint từ bên ngoài
    // 'api/stripe-webhook', // Ví dụ: Stripe webhook
]);
```

**Rủi ro bảo mật:**
1. **CSRF Attack**: Attacker có thể gửi request từ trang web khác
2. **Token Hijacking**: Có thể bị đánh cắp session token
3. **Unauthorized Actions**: Có thể thực hiện action trái phép

**Lưu ý:** 
- CHỈ dùng trong trường hợp webhook từ bên ngoài (Stripe, PayPal, etc.)
- KHÔNG BAO GIỜ loại trừ routes người dùng có thể truy cập
- Luôn kiểm tra signature trong production

**Kết quả:**
- Đã hiểu rủi ro bảo mật của CSRF exceptions
- Biết cách cấu hình an toàn cho webhooks

---

### ✅ Bài tập 09: Gate tổng quát

**Đã thực hiện:**
- ✓ Tạo Gate 'admin' trong `AppServiceProvider`
- ✓ Sử dụng Gate trong Blade view với `@can('admin')`

**Code:**
```php
// app/Providers/AppServiceProvider.php
Gate::define('admin', function ($user) {
    return $user && $user->is_admin;
});
```

**Sử dụng trong Blade:**
```blade
@can('admin')
    <a href="{{ route('admin.dashboard') }}">Quản trị</a>
@endcan
```

**Hoặc trong Controller:**
```php
if (Gate::allows('admin')) {
    // Do admin stuff
}
```

**Kết quả:**
- Gate 'admin' hoạt động đúng
- UI ẩn/hiện menu admin dựa trên quyền
- Code clean và dễ maintain

---

### ✅ Bài tập 10: Kiểm thử nhanh

**Đã thực hiện:**
- ✓ Tạo `AuthenticationTest.php` - Test đăng nhập
- ✓ Tạo `ArticleAuthorizationTest.php` - Test quyền bài viết

**Test cases đã viết:**

#### AuthenticationTest
1. `test_user_can_login_with_valid_credentials()` - Đăng nhập thành công
2. `test_user_cannot_login_with_invalid_credentials()` - Đăng nhập thất bại
3. `test_unauthenticated_user_redirected_to_login()` - Redirect về login
4. `test_authenticated_user_can_access_create_article()` - Auth user có thể tạo bài

#### ArticleAuthorizationTest
1. `test_only_owner_can_edit_article()` - Chỉ owner mới sửa được
2. `test_only_owner_can_delete_article()` - Chỉ owner mới xóa được
3. `test_admin_can_access_admin_area()` - Admin vào được admin area
4. `test_regular_user_cannot_access_admin_area()` - User thường không thể vào

**Chạy test:**
```bash
# Chạy tất cả tests
php artisan test

# Chạy một file test cụ thể
php artisan test --filter=AuthenticationTest
php artisan test --filter=ArticleAuthorizationTest
```

**Kết quả:**
- 8 test cases đã được viết
- Coverage: Authentication, Authorization, Admin area
- Có thể chạy test để verify tính năng

---

## Tổng kết

### Đã hoàn thành:
- ✅ **Bài 06**: Localization đầy đủ
- ✅ **Bài 07**: Email verification & password reset
- ✅ **Bài 08**: CSRF exceptions (hiểu rủi ro)
- ✅ **Bài 09**: Gate tổng quát
- ✅ **Bài 10**: Feature tests (8 test cases)

### Tính năng đầy đủ:
- Validation (Form Request, Custom Rule, File Upload)
- Middleware (Auth, Admin, Throttle, CSRF)
- Authentication (Breeze)
- Authorization (Policy, Gate)
- Security (XSS, SQL Injection prevention, Password hashing)
- Localization (Tiếng Việt)
- Testing (Feature tests)

### Kết quả:
🎉 **100% hoàn thành tất cả bài tập yêu cầu!**

