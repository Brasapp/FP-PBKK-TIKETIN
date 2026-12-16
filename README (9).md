# TIKETIN: Sistem Pemesanan Tiket Event

Final Project (EAS) - Pemrograman Berbasis Kerangka Kerja (PBKK) C 2026

**Aplikasi:** https://yangpentingrunning.my.id

## Identitas

Kelompok **Yang Penting Running**

| NRP        | Nama                   |
| ---------- | ---------------------- |
| 5025241038 | Danish Faiq Ibad Yuadi |
| 5025241100 | Alfred Haryanto Liem   |
| 5025241098 | Bramantya Saputra      |

## Tentang Project

**TIKETIN** adalah aplikasi web pemesanan tiket event yang dibangun dengan **CodeIgniter 4** dan **MySQL**. Aplikasi ini mencakup pengelolaan event dan kategori tiket, pemesanan dengan reservasi stok, pembayaran, penerbitan e-ticket ber-QR code, validasi check-in oleh petugas, serta dashboard dan laporan untuk admin dan penyelenggara. Aplikasi memiliki empat role: **admin**, **organizer**, **officer**, dan **customer**.

## Fitur

- **Autentikasi**: registrasi, login, logout, reset password lewat email, dan
  pengelolaan profil. Kata sandi disimpan sebagai hash.
- **Role & otorisasi**: setiap halaman dibatasi sesuai role yang dibaca dari
  database; organizer hanya bisa mengelola event miliknya.
- **Halaman publik**: daftar event dengan pencarian dan filter kategori, serta
  detail event dengan sisa kuota tiket.
- **CRUD event** (soft delete / archive), **CRUD kategori tiket** (harga, kuota,
  maksimal per order, periode jual), **penugasan officer**, **CRUD kategori
  event**, dan **manajemen user**.
- **Pemesanan tiket** dengan reservasi stok di dalam transaksi dan batas bayar
  15 menit; booking yang lewat batas otomatis menjadi expired dan stok kembali.
- **Kode referral**: diskon 10% dari subtotal tiket, maksimal Rp50.000.
- **Pembayaran** lewat Midtrans sandbox atau simulator bawaan, webhook
  bertanda tangan HMAC, konfirmasi manual, dan refund.
- **E-ticket PDF** dengan QR code untuk setiap peserta, dikirim lewat email.
- **Check-in** oleh officer: satu tiket hanya bisa check-in sukses satu kali.
- **Dashboard** per role dan **7 jenis laporan** (event, penjualan, pembayaran,
  pendapatan, kategori tiket, peserta, kehadiran) dengan export **PDF** dan **Excel**.
- **Activity log**, tampilan **responsif**, dan **mode terang/gelap**.

## Teknologi yang Digunakan

- **Framework:** CodeIgniter 4.7 (PHP 8.2+)
- **Database:** MySQL 8.4 (InnoDB), 14 tabel berelasi
- **Tampilan:** HTML5, CSS3, Bootstrap 5.3, Bootstrap Icons, JavaScript, font Plus Jakarta Sans
- **Pustaka:** dompdf (PDF), PhpSpreadsheet (Excel), endroid/qr-code (QR code)
- **Infrastruktur:** Docker Compose, Caddy (produksi), Mailpit (email uji), phpMyAdmin

## Struktur Project

```text
FP-PBKK-TIKETIN/
├── 01_SOURCE_CODE/
│   ├── compose.yaml, compose.prod.yaml
│   ├── docker/
│   └── src/
│       ├── app/
│       │   ├── Config/          Routes, Filters, Tiketin
│       │   ├── Controllers/     Auth, Event, AdminEvent, Admin, Booking,
│       │   │                    Payment, ETicket, Validation, Dashboard, Report
│       │   ├── Services/        Booking, Payment, Ticket, Referral, Report
│       │   ├── Models/          User, Event, EventCategory
│       │   ├── Filters/         RoleFilter, HomeEntryFilter
│       │   ├── Database/        Migrations, Seeds
│       │   ├── Commands/        CreateAdmin, ExpireBookings
│       │   └── Views/           layouts, events, auth, customer, admin, officer, tickets
│       ├── public/assets/
│       └── tests/integration/
├── 02_DATABASE/                 database.sql, ERD.png
├── 03_DOKUMENTASI/              UseCase.png, Activity Diagram, Screenshot/
├── 04_LAPORAN/                  Laporan_Final_Project.pdf
├── 05_VIDEO_DEMO/               Video_Demo.mp4
└── README.md
```

## 1. Routing dan Hak Akses

Rute dikelompokkan per area dan setiap grup diberi filter role:

| Area      | Contoh URL                                       | Role yang boleh akses     |
| --------- | ------------------------------------------------ | ------------------------- |
| Publik    | `/`, `/events`, `/events/{slug}`, `/login`       | Semua                     |
| Customer  | `/customer/dashboard`, `/customer/bookings`, `/customer/tickets` | customer |
| Check-in  | `/officer/scan`, `/officer/check-ins`            | officer, organizer, admin |
| Organizer | `/organizer/events`, `/organizer/reports`        | organizer                 |
| Admin     | `/admin/events`, `/admin/users`, `/admin/reports` | admin                     |

## 2. Database

Database terdiri atas 14 tabel: `roles`, `users`, `password_resets`, `event_categories`, `events`, `event_officers`, `ticket_categories`, `bookings`, `booking_items`, `payments`, `payment_logs`, `e_tickets`, `check_ins`, dan `activity_logs`. ERD ada di `02_DATABASE/ERD.png`.

Beberapa aturan konsistensi dijaga langsung di database:

- `CHECK` pada `ticket_categories` agar `reserved_qty + sold_qty` tidak melebihi `quota`.
- Kolom turunan unik pada `check_ins` agar satu tiket tidak punya dua check-in sukses.
- Kolom turunan unik pada `payment_logs` agar satu notifikasi gateway tidak diproses dua kali.

## 3. Alur Utama

1. Customer memilih event, menentukan jumlah tiket, mengisi data pemesan, dan (opsional) kode referral.
2. Sistem memvalidasi stok, lalu membuat booking **pending** dengan batas bayar 15 menit.
3. Customer membayar; setelah notifikasi pembayaran sah diterima, booking menjadi **paid** dan e-ticket terbit.
4. Di lokasi event, officer memindai QR code e-ticket; tiket yang valid berubah menjadi **used**.

## Dokumentasi Penggunaan

### 1. Beranda

![Beranda](03_DOKUMENTASI/Screenshot/01_beranda.png)

### 2. Detail event dan form pemesanan

![Detail event dan form pemesanan](03_DOKUMENTASI/Screenshot/02_detail_event_pemesanan.png)

### 3. Booking berhasil dibuat (menunggu pembayaran)

![Booking pending](03_DOKUMENTASI/Screenshot/03_booking_pending.png)

### 4. Halaman pembayaran

![Pembayaran pending](03_DOKUMENTASI/Screenshot/04_pembayaran_pending.png)

### 5. Pembayaran berhasil, e-ticket terbit

![Pembayaran berhasil](03_DOKUMENTASI/Screenshot/05_pembayaran_berhasil.png)

### 6. E-ticket PDF dengan QR code

![E-ticket PDF](03_DOKUMENTASI/Screenshot/06_eticket_pdf.png)

### 7. Dashboard customer

![Dashboard customer](03_DOKUMENTASI/Screenshot/07_dashboard_customer.png)

### 8. Dashboard admin

![Dashboard admin](03_DOKUMENTASI/Screenshot/08_dashboard_admin.png)

### 9. Kelola event

![Kelola event](03_DOKUMENTASI/Screenshot/09_kelola_event.png)

### 10. Form edit event

![Form edit event](03_DOKUMENTASI/Screenshot/10_form_edit_event.png)

### 11. Laporan dan export PDF/Excel

![Laporan](03_DOKUMENTASI/Screenshot/11_laporan.png)

## Cara Menjalankan

Butuh Docker Desktop.

```bash
cd 01_SOURCE_CODE
cp .env.example .env          # isi kedua password database
cp src/env src/.env           # pakai password database yang sama
docker compose up -d --build
docker compose exec app composer install
docker compose exec app php spark migrate
docker compose exec app php spark db:seed DatabaseSeeder
```

| Layanan             | Alamat                |
| ------------------- | --------------------- |
| Aplikasi            | http://localhost:8080 |
| phpMyAdmin          | http://localhost:8081 |
| Mailpit (email uji) | http://localhost:8025 |

Akun demo (password `password123`): `admin@tiketin.test`, `organizer@tiketin.test`, `officer@tiketin.test`, `customer@tiketin.test`.

Menjalankan pengujian:

```bash
docker compose exec app php vendor/bin/phpunit
```

## Catatan

- Pengembangan awal dilakukan bersama di laboratorium dan di-deploy dari repositori kerja
  [freddskii/tiketinpbkk](https://github.com/freddskii/tiketinpbkk). Kode kemudian dimasukkan
  ke repositori ini per modul oleh anggota yang mengerjakannya.
- Jika `payment.serverKey` di `src/.env` tidak diisi, aplikasi memakai simulator pembayaran bawaan
  (tombol *Simulate: pay* / *Simulate: fail*).
- Booking yang tidak dibayar diubah menjadi expired setiap 60 detik oleh container `scheduler`.
