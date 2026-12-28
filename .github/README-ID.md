🌐 **Bahasa:**

[English](README.md) | Bahasa Indonesia

# WiraKampus — Aplikasi Web Marketplace & Kewirausahaan Kampus

**WiraKampus adalah aplikasi web berbasis PHP native dan MySQL dengan tampilan Bootstrap 5 serta CSS kustom yang berfungsi sebagai marketplace kewirausahaan kampus, memungkinkan mahasiswa dan penjual kampus memasarkan produk maupun jasa dalam berbagai kategori (Food, Jasa, Preloved, Styling), mengelola toko penjual, menyimpan bookmark, serta mengelola pengguna dan daftar produk melalui dashboard admin.**

---

## Daftar Isi

- [Ringkasan & Fitur Utama](#ringkasan--fitur-utama)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Struktur Proyek](#struktur-proyek)
- [Persyaratan](#persyaratan)
- [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
- [Pengaturan & Konfigurasi Database](#pengaturan--konfigurasi-database)
- [Catatan Keamanan & Produksi](#catatan-keamanan--produksi)

---

## Ringkasan & Fitur Utama

- **Autentikasi & Proteksi Sesi:** Dilengkapi halaman registrasi (`register.php`), login (`login.php`), logout (`logout.php`), serta helper autentikasi terpusat (`helper/auth.php`).
- **Halaman Utama & Katalog Produk:** Menyediakan halaman beranda (`index.php`), katalog produk (`catalog/index.php`), dan halaman detail produk (`catalog/detail.php`) yang mencakup kategori kampus seperti **Food**, **Jasa**, **Preloved**, dan **Styling**.
- **Manajemen Produk (CRUD):** Mendukung penuh pembuatan, tampilan, pembaruan, dan penghapusan produk (`products/dashboard.php`, `create.php`, `store.php`, `edit.php`, `update.php`, `delete.php`) lengkap dengan unggahan gambar ke `uploads/products/`.
- **Dashboard Penjual & Manajemen Toko:** Portal khusus penjual (`seller-dashboard/index.php`, `edit.php`, `update-store.php`) untuk mengelola informasi toko dan produk.
- **Profil Pengguna (Pribadi & Publik):** Pengelolaan profil pribadi (`profile/index.php`) dengan unggah foto profil (`uploads/profiles/`) serta halaman profil publik penjual/pengguna (`profile/public.php`).
- **Bookmark:** Pengguna dapat menyimpan, melihat, dan menghapus produk favorit mereka (`bookmarks/index.php`, `bookmarks/dashboard.php`, `bookmarks/delete.php`).
- **Dashboard Admin & Manajemen Pengguna:** Antarmuka khusus admin (`admin-dashboard/index.php`, `components/sidebar-admin.php`) dengan fitur CRUD manajemen pengguna (`users/dashboard.php`, `create.php`, `store.php`, `edit.php`, `update.php`, `delete.php`).
- **Komponen UI Modular:** Navigasi dan sidebar yang dapat digunakan kembali (`components/navbar.php`, `components/sidebar.php`, `components/sidebar-admin.php`) dipadukan dengan stylesheet khusus per halaman.

---

## Teknologi yang Digunakan

| Lapisan | Teknologi |
| :--- | :--- |
| Backend | PHP Native (skrip PHP prosedural/modular) |
| Database | MySQL / MariaDB (`db/db-wirakampus.sql`) |
| Framework Frontend | Bootstrap 5 (CSS & JS bawaan di folder `css/` dan `js/`) |
| Styling Kustom | CSS Modular (`css/globals.css`, `css/style.css`, serta file `style_*.css` per halaman) |
| Penyimpanan Media | Sistem berkas lokal (`uploads/products/`, `uploads/profiles/`) |
| Server Lokal | Stack Apache / PHP (seperti XAMPP, Laragon, MAMP, atau PHP built-in server) |

---

## Struktur Proyek

```text
wirakampus-website-main/
├── index.php                     # Halaman utama (landing page)
├── login.php                     # Halaman login pengguna
├── register.php                  # Halaman registrasi pengguna
├── logout.php                    # Handler keluar sesi
├── admin-dashboard/
│   └── index.php                 # Dashboard utama admin
├── bookmarks/
│   ├── index.php                 # Halaman daftar bookmark
│   ├── dashboard.php             # Tampilan bookmark di dashboard
│   └── delete.php                # Handler hapus bookmark
├── catalog/
│   ├── index.php                 # Halaman katalog produk
│   └── detail.php                # Halaman detail produk
├── components/
│   ├── navbar.php                # Komponen navbar atas
│   ├── sidebar.php               # Sidebar dashboard penjual/pengguna
│   └── sidebar-admin.php         # Sidebar dashboard admin
├── css/
│   ├── bootstrap*.css            # Stylesheet Bootstrap 5 bawaan
│   ├── globals.css               # Gaya global & variabel tampilan
│   ├── style.css                 # Gaya dasar bersama
│   └── style_*.css               # Gaya khusus per halaman (index, login, register, catalog, detail, bookmark, dashboard, dashboard-admin, profile, public)
├── db/
│   └── db-wirakampus.sql         # Skema & data awal database MySQL
├── helper/
│   ├── auth.php                  # Helper autentikasi & pengecekan sesi
│   └── connection.php            # Konfigurasi koneksi database
├── img/                          # Aset gambar statis (logo_WK.png, banner kategori, latar belakang)
├── js/                           # File JavaScript Bootstrap 5 bawaan
├── products/
│   ├── dashboard.php             # Tabel daftar produk
│   ├── create.php                # Form tambah produk
│   ├── store.php                 # Handler simpan produk baru
│   ├── edit.php                  # Form ubah produk
│   ├── update.php                # Handler perbarui produk
│   └── delete.php                # Handler hapus produk
├── profile/
│   ├── index.php                 # Halaman profil & edit akun
│   └── public.php                # Halaman profil publik pengguna/penjual
├── seller-dashboard/
│   ├── index.php                 # Dashboard utama penjual
│   ├── edit.php                  # Form edit profil toko
│   └── update-store.php          # Handler perbarui data toko
├── uploads/
│   ├── products/                 # Gambar produk yang diunggah
│   └── profiles/                 # Foto profil pengguna yang diunggah
└── users/
    ├── dashboard.php             # Tabel manajemen pengguna (admin)
    ├── create.php                # Form tambah pengguna
    ├── store.php                 # Handler simpan pengguna baru
    ├── edit.php                  # Form ubah pengguna
    ├── update.php                # Handler perbarui pengguna
    └── delete.php                # Handler hapus pengguna
```

---

## Persyaratan

- **PHP 7.4 atau lebih baru** (dengan ekstensi `mysqli` atau `pdo_mysql` aktif)
- **MySQL 5.7+ / 8.0+ atau MariaDB 10.4+**
- **Web Server Lokal** seperti **XAMPP**, **Laragon**, **WAMP**, atau **MAMP**
- **phpMyAdmin** atau `mysql` CLI untuk mengimpor `db/db-wirakampus.sql`

---

## Menjalankan Secara Lokal

1. **Ekstrak atau clone repositori** ke dalam folder document root web server lokal Anda (misalnya `htdocs/wirakampus-website-main` di XAMPP atau `www/wirakampus-website-main` di Laragon).
2. **Jalankan layanan Apache dan MySQL** melalui panel kontrol server lokal Anda.
3. **Impor database** menggunakan file `db/db-wirakampus.sql` (lihat bagian [Pengaturan & Konfigurasi Database](#pengaturan--konfigurasi-database)).
4. **Periksa kredensial database** di `helper/connection.php` agar sesuai dengan host, username, password, dan nama database MySQL lokal Anda.
5. **Pastikan folder unggahan dapat ditulisi** (`uploads/products/` dan `uploads/profiles/`) agar gambar produk dan foto profil baru dapat tersimpan dengan baik.
6. **Buka aplikasi melalui browser:**

   ```text
   http://localhost/wirakampus-website-main/
   ```

   *(Atau jalankan server pengembangan bawaan PHP dari direktori root proyek:)*

   ```bash
   php -S localhost:8000
   ```

   Lalu kunjungi `http://localhost:8000/`.

---

## Pengaturan & Konfigurasi Database

1. Buka **phpMyAdmin** (atau MySQL CLI) dan buat database baru sesuai nama database yang dikonfigurasi di `helper/connection.php` (misalnya `db-wirakampus` atau `wirakampus`—periksa `helper/connection.php` dan `db/db-wirakampus.sql` untuk memastikan nama persisnya).
2. Impor file `db/db-wirakampus.sql` ke database yang baru dibuat:

   ```bash
   # Contoh melalui MySQL CLI
   mysql -u root -p <nama_database_anda> < db/db-wirakampus.sql
   ```

3. Buka `helper/connection.php` dan sesuaikan parameter koneksi (host, username, password, dan nama database) apabila lingkungan lokal Anda menggunakan kredensial khusus.

---

## Catatan Keamanan & Produksi

- **Kredensial Database:** Jangan menyimpan kredensial produksi di repositori publik dan batasi hak akses user database sebelum melakukan deployment.
- **Keamanan Unggahan:** Pastikan direktori `uploads/products/` dan `uploads/profiles/` tidak mengizinkan eksekusi skrip (misalnya melalui aturan `.htaccess`) serta lakukan validasi tipe dan ukuran file di sisi server.
- **File Contoh Unggahan:** Folder `uploads/` di dalam arsip ini berisi gambar contoh `.png` untuk produk dan profil; bersihkan file uji yang tidak diperlukan sebelum rilis produksi.