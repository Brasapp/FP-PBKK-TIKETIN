# FP-PBKK-TIKETIN

**TIKETIN** adalah sistem pemesanan tiket event berbasis web, dibuat sebagai Final Project mata kuliah Pemrograman Berbasis Kerangka Kerja (D), Departemen Teknik Informatika ITS. Aplikasi ini mengelola event dan kategori tiket, pemesanan dengan reservasi stok, pembayaran, e-ticket ber-QR code, check-in peserta, serta dashboard dan laporan.

Aplikasi: <https://yangpentingrunning.my.id>

## Kelompok Yang Penting Running

| Nama                    | NRP        | Tugas utama |
|-------------------------|------------|-------------|
| Danish Faiq Ibad Yuadi  | 5025241038 | Autentikasi dan role, pemesanan dan expiry booking, kode referral, dashboard dan laporan, penyusunan laporan |
| Bramantya Saputra       | 5025241098 | Desain antarmuka dan halaman publik, CRUD event, kategori tiket, officer, manajemen user dan activity log |
| Liem, Alfred Haryanto   | 5025241100 | Setup proyek, Docker dan skema basis data, pembayaran dan refund, e-ticket dan check-in, deployment VPS |

## Fitur Utama

- Registrasi, login, reset password, dan empat role: admin, organizer, officer, customer
- CRUD event, kategori tiket, kategori event, dan user
- Pemesanan tiket dengan reservasi stok dan batas bayar 15 menit
- Diskon kode referral (10%, maksimal Rp50.000)
- Pembayaran (simulator atau sandbox Midtrans), konfirmasi manual, dan refund
- E-ticket PDF ber-QR code dan validasi check-in satu kali
- Dashboard dan tujuh laporan yang dapat diekspor ke PDF dan Excel

## Teknologi

| Bagian    | Teknologi                                       |
|-----------|-------------------------------------------------|
| Framework | CodeIgniter 4.7 (PHP 8.2+)                      |
| Frontend  | HTML5, CSS3, Bootstrap 5.3, JavaScript          |
| Database  | MySQL 8.4 (InnoDB)                              |
| Pustaka   | dompdf, PhpSpreadsheet, endroid/qr-code         |
| Deployment| Docker Compose, Caddy (HTTPS)                   |
| Tampilan  | Responsif (desktop & mobile), mode terang/gelap |

## Struktur Folder

```
FP-PBKK-TIKETIN/
├── 01_SOURCE_CODE/     # Source code aplikasi (CodeIgniter 4 + Docker Compose)
├── 02_DATABASE/        # database.sql dan ERD.png
├── 03_DOKUMENTASI/     # UseCase.png, ActivityDiagram_*.png
│   └── Screenshot/     # Screenshot aplikasi
├── 04_LAPORAN/         # Laporan Final Project (PDF dan DOCX)
├── 05_VIDEO_DEMO/      # Video demo (5–10 menit)
└── README.md
```

## Petunjuk Instalasi

Membutuhkan Docker Desktop. Jalankan dari folder `01_SOURCE_CODE`:

```bash
cp .env.example .env            # isi kedua password database
cp src/env src/.env             # isi password database yang sama
docker compose up -d --build
docker compose exec app composer install
docker compose exec app php spark migrate
docker compose exec app php spark db:seed DatabaseSeeder
```

| Layanan                 | Alamat                  |
|-------------------------|-------------------------|
| Aplikasi                | http://localhost:8080   |
| phpMyAdmin              | http://localhost:8081   |
| Kotak masuk email uji   | http://localhost:8025   |

Akun demo lokal (password `password123`): `admin@tiketin.test`, `organizer@tiketin.test`, `officer@tiketin.test`, `customer@tiketin.test`.

Sebagai alternatif migrate dan seed, impor `02_DATABASE/database.sql` lewat phpMyAdmin.

Menjalankan pengujian otomatis:

```bash
docker compose exec app php vendor/bin/phpunit
```

Panduan deployment ke VPS ada di `01_SOURCE_CODE/DEPLOY_VPS.md`.
