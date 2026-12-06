# Sistem Management Gudang — Clarice Beauty Mojokerto

Sistem manajemen gudang berbasis Laravel untuk **Clarice Beauty Mojokerto**: otomatisasi stok dan tracking produk, menggantikan pencatatan stok manual.

Dibangun oleh **TIM IT Clarice**.

## Masalah yang Diselesaikan

Stok produk yang beragam dan bergerak cepat sulit dilacak secara manual: pergerakan barang tidak tercatat rapi dan pengecekan fisik memakan waktu. Sistem ini mencatat stok dan pergerakan produk dalam satu tempat, sehingga stok selalu bisa dilacak dan dipertanggungjawabkan.

## Fitur

- **Otomatisasi stok:** pencatatan dan pemantauan stok produk dalam satu sistem.
- **Tracking produk:** stok dan pergerakan produk tercatat dan terlacak.
- **Dukungan spreadsheet:** PhpSpreadsheet tersedia untuk pengolahan data spreadsheet.
- **Alur kerja tim:** pengerjaan terorganisir lewat branch Git per tugas, dengan migrasi database dan seeder yang konsisten untuk semua anggota tim.
- **Antarmuka modern:** dibangun dengan Vite + Tailwind CSS.

Screenshot dan demo belum tersedia di repository ini.

## Stack

Laravel 11, PHP 8.2, MySQL, Vite + Tailwind CSS, PhpSpreadsheet. Database dijalankan di MySQL (Laragon untuk pengembangan lokal).

## Menjalankan Secara Lokal

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

Kredensial dan konfigurasi database diatur di file `.env` masing-masing dan tidak ditulis di README ini.

## Butuh Sistem Gudang Serupa?

Mohef Tech membangun sistem gudang dan inventaris untuk toko dan usaha: stok, tracking produk, dan laporan yang rapi. Konsultasikan kebutuhan gudang Anda lewat WhatsApp: [Hubungi Mohef Tech](https://wa.me/6282336744354).
