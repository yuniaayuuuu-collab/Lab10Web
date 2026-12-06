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

<img width="290" height="347" alt="Screenshot 2026-12-06 105637" src="https://github.com/user-attachments/assets/18c50064-c969-447c-9762-79ec7284e43a" />
