# Praktikum 11 – Autentikasi dan Manajemen Sesi PHP

## Identitas Mahasiswa

- **Nama:** Nazwa Salsabila
- **NIM:** 312510155
- **Mata Kuliah:** Pemrograman Web
- **Praktikum:** 11 – Autentikasi dan Manajemen Sesi

## Deskripsi Project

Project ini merupakan pengembangan dari Praktikum 10 menggunakan konsep PHP OOP dan Framework Modular.

Pada praktikum ini, aplikasi dikembangkan dengan fitur autentikasi pengguna dan manajemen sesi untuk mengatur hak akses pengguna ketika menggunakan aplikasi.

## Teknologi yang Digunakan

- PHP
- MySQL
- HTML
- CSS
- MAMP
- phpMyAdmin
- Visual Studio Code

## Struktur Direktori

```text
LAB10_PHP_OOP/
├── assets/
│   └── style.css
├── class/
│   ├── Auth.php
│   ├── Database.php
│   └── Form.php
├── database/
│   └── praktikum11_migrasi.sql
├── module/
│   ├── admin/
│   │   └── kelola.php
│   ├── artikel/
│   ├── auth/
│   │   ├── login.php
│   │   ├── logout.php
│   │   └── register.php
│   └── dashboard/
│       └── index.php
├── template/
│   ├── footer.php
│   ├── header.php
│   └── sidebar.php
├── config.php
├── index.php
└── README.md
```

## Fitur Aplikasi

1. Registrasi pengguna baru.
2. Validasi data registrasi.
3. Penyimpanan password menggunakan password hashing.
4. Login menggunakan email dan password.
5. Manajemen sesi pengguna.
6. Dashboard pengguna setelah login.
7. Logout dan penghapusan sesi.
8. Proteksi halaman yang membutuhkan login.
9. Pembatasan akses berdasarkan role pengguna.

## Konfigurasi Database

1. Jalankan Apache dan MySQL melalui MAMP.
2. Buka phpMyAdmin.
3. Buat database dengan nama `latihan_oop`.
4. Import file `database/praktikum11_migrasi.sql`.
5. Sesuaikan konfigurasi database pada `config.php`.

Konfigurasi database yang digunakan:

- Host: localhost
- Username: root
- Password: root
- Database: latihan_oop
- Port MySQL: 8889

## Cara Menjalankan Aplikasi

1. Simpan folder project di direktori `htdocs` MAMP.
2. Jalankan Apache dan MySQL.
3. Pastikan database sudah dibuat dan diimpor.
4. Buka browser.
5. Akses alamat berikut:

```text
http://localhost:8888/LAB10_PHP_OOP%202/
```

6. Pilih menu registrasi untuk membuat akun.
7. Login menggunakan akun yang sudah didaftarkan.
8. Setelah berhasil login, pengguna dapat mengakses dashboard.

## Pengujian

Pengujian aplikasi dilakukan melalui beberapa skenario:

- Membuka halaman registrasi.
- Menguji validasi form registrasi.
- Menguji password yang kurang dari 8 karakter.
- Menguji email yang sudah terdaftar.
- Melakukan registrasi akun baru.
- Memeriksa password hash pada database.
- Menguji login dengan password yang salah.
- Menguji login dengan data yang benar.
- Mengakses dashboard tanpa login.
- Menguji logout.
- Menguji pembatasan akses berdasarkan role pengguna.

## Kesimpulan

Melalui Praktikum 11 ini, saya mempelajari penerapan autentikasi dan manajemen sesi menggunakan PHP. Saya juga memahami penggunaan password hashing, validasi login, proteksi halaman, serta pembatasan hak akses berdasarkan role pengguna.

---

**Repository:** LAB10-PHP-OOP  
**Author:** Nazwa Salsabila
