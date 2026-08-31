# پروژه بک‌اند Express با JWT و PostgreSQL

این پروژه یک بک‌اند کامل با **Node.js و Express** است که احراز هویت (Authentication) را با **JWT** پیاده‌سازی کرده و از دیتابیس **PostgreSQL** با کوئری‌های خام (بدون ORM) استفاده می‌کند.

## امکانات
- ثبت‌نام (Register) با هش کردن رمز عبور با bcryptjs
- ورود (Login) و صدور توکن JWT
- مسیرهای محافظت‌شده با middleware احراز هویت
- اعتبارسنجی ورودی‌ها با express-validator
- امنیت با helmet و cors و لاگ درخواست‌ها با morgan
- مدیریت متمرکز خطاها و هندلر ۴۰۴

## پیش‌نیازها
- Node.js نسخه ۱۸ یا بالاتر
- PostgreSQL نصب‌شده و در حال اجرا

## راه‌اندازی

۱. متغیرهای محیطی را تنظیم کنید:

```bash
cp .env.example .env
```

سپس مقادیر `DATABASE_URL` یا `PG_*` و همچنین `JWT_SECRET` را در فایل `.env` پر کنید.

۲. نصب وابستگی‌ها:

```bash
npm install
```

۳. اجرای migration (ساخت جدول users):

```bash
npm run migrate
```

۴. اجرای پروژه در حالت توسعه:

```bash
npm run dev
```

یا در حالت عادی:

```bash
npm start
```

سرور به‌صورت پیش‌فرض روی `http://localhost:3000` اجرا می‌شود.

## نقاط پایانی API

| متد | مسیر | بدنه (Body) | توضیح |
|------|------|--------------|--------|
| POST | `/api/auth/register` | `{ "name", "email", "password" }` | ثبت‌نام کاربر جدید و برگرداندن توکن JWT |
| POST | `/api/auth/login` | `{ "email", "password" }` | ورود و برگرداندن توکن JWT |
| GET | `/api/users/me` | — (نیازمند هدر Authorization) | اطلاعات کاربر جاری (بدون رمز عبور) |

## نمونه درخواست‌ها با curl

ثبت‌نام:

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Ali","email":"ali@example.com","password":"secret123"}'
```

ورود:

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ali@example.com","password":"secret123"}'
```

دسترسی به مسیر محافظت‌شده (توکن را در هدر قرار دهید):

```bash
curl http://localhost:3000/api/users/me \
  -H "Authorization: Bearer <TOKEN>"
```

## نکات امنیتی
- توکن JWT پس از مدت `JWT_EXPIRES_IN` (پیش‌فرض یک روز) منقضی می‌شود.
- هرگز فایل `.env` را در گیت کامیت نکنید (در `.gitignore` قرار دارد).
- از یک `JWT_SECRET` قوی و طولانی (ترجیحاً تصادفی ۳۲ کاراکتر به بالا) استفاده کنید.
- پاسخ ورود ناموفق همیشه «Invalid credentials» است تا وجود یا عدم وجود ایمیل فاش نشود.
