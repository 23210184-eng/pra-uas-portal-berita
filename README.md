# Portal Berita

Aplikasi Portal Berita berbasis web yang dibuat menggunakan Laravel sebagai tugas UAS Framework Programming Pertemuan 12 dan 13.

Aplikasi ini digunakan untuk mengelola dan menampilkan berita berdasarkan kategori, dilengkapi dengan dashboard admin, fitur CRUD berita, serta halaman frontend untuk pembaca.

## Teknologi yang Digunakan

- Laravel 12
- PHP
- MySQL
- Tailwind CSS
- Alpine.js
- Vite

## Fitur Aplikasi

### Admin
- Dashboard admin dengan statistik berita.
- Mengelola kategori berita (Tambah, Lihat, Edit, Hapus).
- Mengelola berita (Tambah, Lihat, Edit, Hapus).
- Upload gambar berita.
- Mengatur status berita (Draft dan Terbit).
- Mengatur berita unggulan (Slider).
- Mengelola berita berdasarkan kategori.

### Frontend
- Halaman utama Portal Berita.
- Slider berita unggulan.
- Daftar berita terbaru.
- Pagination berita.
- Sidebar kategori.
- Halaman detail berita.
- Informasi penulis, tanggal, dan waktu baca.
- Berita terkait.
- Halaman berdasarkan kategori.
- Tampilan responsif untuk desktop dan perangkat mobile.

## Struktur Database

Database yang digunakan adalah MySQL dengan nama:

`db_blog-berita`

Tabel utama:
- users
- categories
- posts

Relasi database:
- Category memiliki banyak Post (hasMany).
- Post dimiliki oleh satu Category (belongsTo).
- User memiliki banyak Post (hasMany).
- Post dimiliki oleh satu User (belongsTo).

## Cara Instalasi

1. Clone repository:

```bash
git clone https://github.com/23210184-eng/pra-uas-portal-berita.git
```

2. Masuk ke folder project:

```bash
cd pra-uas-portal-berita
```

3. Install dependency Laravel:

```bash
composer install
```

4. Salin file konfigurasi:

```bash
copy .env.example .env
```

5. Buat application key:

```bash
php artisan key:generate
```

6. Atur konfigurasi database pada file `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_blog-berita
DB_USERNAME=root
DB_PASSWORD=
```

7. Jalankan migration dan seeder:

```bash
php artisan migrate --seed
```

8. Buat symbolic link storage:

```bash
php artisan storage:link
```

9. Install dependency frontend:

```bash
npm install
npm run build
```

10. Jalankan aplikasi:

```bash
php artisan serve
```

Buka browser dan akses:

`http://127.0.0.1:8000`

## Akun Admin Demo

Email: `admin@portalberita.test`

Password: `password`

Catatan: Akun tersebut merupakan akun demo dari AdminSeeder. Ganti password sebelum digunakan pada lingkungan produksi.

## Repository

GitHub: https://github.com/23210184-eng/pra-uas-portal-berita

## Tujuan Pembuatan

Project ini dibuat untuk memenuhi tugas UAS Framework Programming dengan menerapkan konsep Laravel, database MySQL, migration, seeder, relasi antar-model, CRUD, serta pengembangan frontend dan backend.

---

**Portal Berita — Framework Programming Pertemuan 12 & 13**