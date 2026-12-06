# Lab10Web
# Praktikum 10 – PHP OOP dan Framework Modular

## Deskripsi
Project ini dibuat untuk memenuhi tugas Praktikum 10 Pemrograman Web tentang PHP Object Oriented Programming (OOP) dan Framework Modular.

Aplikasi ini menerapkan konsep pemrograman berorientasi objek, modularisasi program, penggunaan class, koneksi database, serta sistem routing menggunakan front controller.

## Teknologi yang Digunakan
- PHP
- MySQL
- XAMPP
- Visual Studio Code
- phpMyAdmin

## Fitur Aplikasi
1. Class Mobil dan Mahasiswa.
2. Class Form untuk membuat form input.
3. Class Database untuk mengelola koneksi database.
4. Menampilkan daftar barang.
5. Menambahkan barang.
6. Mengubah data barang.
7. Menghapus barang.
8. Routing halaman menggunakan index.php.
9. Halaman 404 jika halaman tidak ditemukan.

## Konfigurasi Database
Database yang digunakan:
- Nama database: db_barang
- Nama tabel: data_barang

Konfigurasi koneksi database terdapat pada file config.php.

Sesuaikan host, username, password, dan nama database dengan konfigurasi XAMPP masing-masing.

## Struktur Folder
```text
lab10_php_oop/
├── class/
│   ├── Database.php
│   └── Form.php
├── module/
│   ├── artikel/
│   └── barang/
│       ├── index.php
│       ├── tambah.php
│       ├── ubah.php
│       └── hapus.php
├── template/
│   ├── header.php
│   ├── sidebar.php
│   └── footer.php
├── ss/
├── config.php
├── index.php
├── .htaccess
└── README.md

## Cara Menjalankan Aplikasi
1. Jalankan Apache dan MySQL melalui XAMPP.
2. Simpan folder project di dalam htdocs.
3. Buat database db_barang melalui phpMyAdmin.
4. Pastikan tabel data_barang sudah tersedia.
5. Buka browser.
6. Akses alamat berikut:

http://localhost/lab10_php_oop/artikel/index

Untuk membuka daftar barang:

http://localhost/lab10_php_oop/barang/index

## Pengujian
Pengujian aplikasi dilakukan dengan mencoba fitur:
- Menampilkan daftar barang.
- Menambahkan barang.
- Mengubah data barang.
- Menghapus barang.
- Mengakses halaman yang tidak tersedia untuk menguji error 404.

Seluruh dokumentasi pengujian disimpan dalam folder ss.

## Kesimpulan
Melalui praktikum ini, saya mempelajari penerapan konsep OOP dalam PHP, penggunaan class dan object, pengelolaan database, serta pembuatan aplikasi modular dengan sistem routing.

#<img width="290" height="347" alt="Screenshot 2026-12-06 105637" src="https://github.com/user-attachments/assets/cc467564-4901-44b0-9be7-d7d04ec56cfc" />
<img width="443" height="272" alt="Screenshot 2026-12-06 121204" src="https://github.com/user-attachments/assets/7dbb2658-73da-48f0-a719-9bd199de4e65" />
<img width="479" height="298" alt="Screenshot 2026-12-06 130053" src="https://github.com/user-attachments/assets/50749da8-5912-48f5-849b-c6ab826abb09" />
<img width="478" height="342" alt="Screenshot 2026-12-06 123259" src="https://github.com/user-attachments/assets/d86b3b53-24b7-40b9-ac7c-187e778707ca" />
<img width="387" height="117" alt="Screenshot 2026-12-06 135145" src="https://github.com/user-attachments/assets/b5e06598-0c3b-4a12-9c62-2331da2c5bcc" />
<img width="946" height="495" alt="image" src="https://github.com/user-attachments/assets/d0630858-051b-48ff-aa78-9a0b5b1f78b3" />
<img width="1888" height="1120" alt="image" src="https://github.com/user-attachments/assets/298ad073-5ac3-4328-82f7-d10ec9e85213" />
<img width="955" height="632" alt="image" src="https://github.com/user-attachments/assets/9fa97dd7-0999-4976-b5c8-965820f692c4" />
<img width="946" height="442" alt="image" src="https://github.com/user-attachments/assets/5615df0c-0388-4b5c-9745-82152deb567c" />
<img width="955" height="437" alt="image" src="https://github.com/user-attachments/assets/10258c84-9952-4b5c-bf30-0347f75fe8b4" />
<img width="950" height="433" alt="image" src="https://github.com/user-attachments/assets/d5cfe51e-991f-413c-ba21-75187571fbde" />
<img width="887" height="562" alt="image" src="https://github.com/user-attachments/assets/e0302b41-965e-4440-9c72-01a3aab1422d" />
<img width="1856" height="1120" alt="image" src="https://github.com/user-attachments/assets/77e375dc-ddb3-4386-9791-87972a4263e6" />
<img width="926" height="340" alt="image" src="https://github.com/user-attachments/assets/fbd9d186-e73d-40e8-a69c-aa67abb06893" />
<img width="940" height="652" alt="image" src="https://github.com/user-attachments/assets/c53f4766-0689-4572-a83a-859b78eaae23" />
