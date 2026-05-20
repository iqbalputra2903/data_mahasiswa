<p align="center">
  <a href="https://laravel.com" target="_blank">
    <img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo">
  </a>
</p>

<p align="center">
  <a href="https://github.com/laravel/framework/actions">
    <img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status">
  </a>
  <a href="https://packagist.org/packages/laravel/framework">
    <img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads">
  </a>
  <a href="https://packagist.org/packages/laravel/framework">
    <img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version">
  </a>
  <a href="https://packagist.org/packages/laravel/framework">
    <img src="https://img.shields.io/packagist/l/laravel/framework" alt="License">
  </a>
</p>

---

# 📋 Profil Mahasiswa

<p align="center">

| Field        | Detail                                        |
|--------------|-----------------------------------------------|
| 👤 **Nama**  | Iqbal Putra Ananda                            |
| 🎓 **NIM**   | 2411081011                                    |
| 🏫 **Kelas** | TRPL 2B                                       |
| 💻 **Prodi** | Teknologi Rekayasa Perangkat Lunak            |
| 📚 **Program** | Data Mahasiswa                              |

</p>

---

# 📌 Tentang Program

## 🗂️ Data Mahasiswa

Program **Data Mahasiswa** adalah aplikasi web yang dibangun menggunakan **Laravel Framework**. Aplikasi ini dirancang untuk mengelola data mahasiswa secara digital dan efisien.

### ✨ Fitur Utama

- 📄 **Lihat Data** — Menampilkan seluruh daftar data mahasiswa
- ➕ **Tambah Data** — Menambahkan data mahasiswa baru
- ✏️ **Edit Data** — Mengubah data mahasiswa yang sudah ada
- 🗑️ **Hapus Data** — Menghapus data mahasiswa dari sistem

---

# 🚀 Cara Menjalankan Aplikasi

### 1. Clone Repository

```bash
git clone https://github.com/IqbalPutraAnanda/belajar-laravel2.git
cd belajar-laravel2
```

### 2. Install Dependency PHP

```bash
composer install
```

### 3. Install Dependency Node.js

```bash
npm install
```

### 4. Konfigurasi Environment

```bash
cp .env.example .env
php artisan key:generate
```

### 5. Konfigurasi Database

Buka file `.env` dan sesuaikan pengaturan berikut:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=belajar_laravel2
DB_USERNAME=root
DB_PASSWORD=
```

### 6. Jalankan Migrasi Database

```bash
php artisan migrate
```

### 7. Jalankan Server Development

```bash
php artisan serve
```

> Akses aplikasi di: **[http://localhost:8000](http://localhost:8000)**

---

# 🛠️ Teknologi yang Digunakan

| Teknologi        | Keterangan                        |
|------------------|-----------------------------------|
| 🐘 **PHP**       | >= 8.1                            |
| 🔴 **Laravel**   | >= 10.x                           |
| 🗄️ **MySQL**     | >= 5.7                            |
| 🟩 **Node.js**   | >= 16.x                           |
| ⚡ **Vite**      | Asset Bundler                     |
| 🎨 **Bootstrap** | CSS Framework                     |

---

# 📁 Struktur Direktori
