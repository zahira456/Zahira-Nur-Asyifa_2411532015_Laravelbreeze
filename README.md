# Auth Demo Laravel

Laravel Authentication dan Breeze

## Fitur

- Register User
- Login & Logout
- Update Profile
- Tambah Nomor HP
- Role User dan Admin
- Middleware Admin
- Halaman Admin untuk melihat daftar user

---

## Requirements

- PHP 8.2+
- Composer
- Node.js & NPM
- MySQL
- XAMPP/Laragon

---

## Cara Menjalankan Project

### 1. Clone Repository

```bash
git clone <url-repository>
cd auth-demo
```

### 2. Install Dependency PHP

```bash
composer install
```

### 3. Install Dependency Javascript

```bash
npm install
```

### 4. Copy File Environment

```bash
copy .env.example .env
```

atau

```bash
cp .env.example .env
```

### 5. Generate Application Key

```bash
php artisan key:generate
```

### 6. Buat Database MySQL

Buat database baru dengan nama:

```text
auth_demo
```

### 7. Atur Konfigurasi Database pada .env

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=auth_demo
DB_USERNAME=root
DB_PASSWORD=
```

Sesuaikan dengan konfigurasi MySQL masing-masing.

### 8. Jalankan Migration

```bash
php artisan migrate
```

### 9. Jalankan Server Laravel

```bash
php artisan serve
```

### 10. Jalankan Vite

Buka terminal baru:

```bash
npm run dev
```

---

## Akun Admin

Ubah role user menjadi admin melalui database.

Contoh:

```sql
UPDATE users
SET role='admin'
WHERE email='admin@gmail.com';
```

---

