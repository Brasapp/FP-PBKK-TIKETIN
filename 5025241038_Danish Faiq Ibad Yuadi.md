# TIKETIN: Sistem Pemesanan Tiket Event

Final Project (EAS) - Pemrograman Berbasis Kerangka Kerja (PBKK) C 2026

**Aplikasi:** https://yangpentingrunning.my.id

## Identitas

Kelompok **Yang Penting Running**

| NRP        | Nama                   |
| ---------- | ---------------------- |
| 5025241038 | Danish Faiq Ibad Yuadi |
| 5025241100 | Liem, Alfred Haryanto   |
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
- **Infrastruktur:** Caddy (produksi), Mailpit (email uji), phpMyAdmin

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

<img width="1897" height="923" alt="Screenshot 2026-12-16 111623" src="https://github.com/user-attachments/assets/10b45f93-e770-4507-9685-68e625f7921e" />

### 2. Detail event dan form pemesanan

<img width="1218" height="922" alt="Screenshot 2026-12-16 112106" src="https://github.com/user-attachments/assets/2518a9fd-6df9-4caf-895c-60401e83a87a" />

### 3. Booking berhasil dibuat (menunggu pembayaran)

<img width="1237" height="847" alt="Screenshot 2026-12-16 112150" src="https://github.com/user-attachments/assets/1ad2776f-8150-48bc-8708-825de9dac8c2" />

### 4. Halaman pembayaran

<img width="1227" height="852" alt="Screenshot 2026-12-16 112139" src="https://github.com/user-attachments/assets/e6f8b37a-d74f-467a-b0e1-253d90814662" />

### 5. Pembayaran berhasil, e-ticket terbit

<img width="1198" height="846" alt="Screenshot 2026-12-16 112156" src="https://github.com/user-attachments/assets/120d174a-ee7e-412d-b932-ebca1ac29775" />

### 6. E-ticket PDF dengan QR code

<img width="605" height="695" alt="Screenshot 2026-12-16 112210" src="https://github.com/user-attachments/assets/e7ae652f-a7a2-47da-9b3f-71c41c0cf088" />

### 7. Dashboard customer

<img width="1207" height="921" alt="Screenshot 2026-12-16 112055" src="https://github.com/user-attachments/assets/1f5520b1-3c96-481f-8959-1d9b43576c00" />

### 8. Dashboard admin

<img width="1197" height="850" alt="Screenshot 2026-12-16 111851" src="https://github.com/user-attachments/assets/ff0c47f0-e678-4b4d-a116-d727163d0074" />

### 9. Kelola event

<img width="1232" height="623" alt="Screenshot 2026-12-16 111922" src="https://github.com/user-attachments/assets/70914f15-088b-40ed-9d19-bd21a5f3529b" />

### 10. Form edit event

<img width="1207" height="877" alt="Screenshot 2026-12-16 111929" src="https://github.com/user-attachments/assets/a025f25a-e55f-40d2-b06b-7c089f25101e" />

## Cara Menjalankan

Butuh PHP 8.3 atau lebih baru, Composer, MySQL 8, dan koneksi internet untuk memuat pustaka antarmuka.

1. Buat database `tiketin` dan `tiketin_test`, lalu salin berkas konfigurasi:

   ```bash
   cd 01_SOURCE_CODE
   cp src/env src/.env
   ```

2. Isi kredensial database di `src/.env` dan tambahkan host untuk database pengujian:

   ```ini
   database.tests.hostname = localhost
   ```

3. Pasang dependensi, siapkan database, dan jalankan aplikasi:

   ```bash
   cd src
   composer install
   php spark migrate
   php spark db:seed DatabaseSeeder
   php spark serve
   ```

Buka `http://localhost:8080`.

Akun demo (password `password123`):

| Role      | Email                    |
| --------- | ------------------------ |
| Admin     | `admin@tiketin.test`     |
| Organizer | `organizer@tiketin.test` |
| Officer   | `officer@tiketin.test`   |
| Customer  | `customer@tiketin.test`  |

Menjalankan pengujian (22 tes integrasi PHPUnit pada database `tiketin_test`), dari folder `src`:

```bash
php vendor/bin/phpunit
```

## Catatan

- Jika `payment.serverKey` di `src/.env` tidak diisi, aplikasi memakai simulator pembayaran bawaan
  (tombol *Simulate: pay* / *Simulate: fail*).
- Booking yang tidak dibayar diubah menjadi expired setiap 60 detik oleh container `scheduler`.
