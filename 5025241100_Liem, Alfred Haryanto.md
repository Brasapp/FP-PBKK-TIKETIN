# Laporan Final Project PBKK: TIKETIN

**Sistem Pemesanan dan Pengelolaan Tiket Acara Berbasis Web**

Daftar Anggota Kelompok:

| NRP        | Nama                   |
| ---------- | ---------------------- |
| 5025241038 | Danish Faiq Ibad Yuadi |
| 5025241100 | Liem, Alfred Haryanto   |
| 5025241098 | Bramantya Saputra      |

## 1. Pendahuluan

### 1.1 Latar Belakang

Penjualan tiket acara secara manual menimbulkan beberapa masalah: stok sulit dipantau, tiket bisa terjual
melebihi kuota, pembayaran harus dicocokkan satu per satu, dan tiket mudah digandakan. TIKETIN menyatukan seluruh
proses tersebut dalam satu aplikasi web, mulai dari publikasi acara sampai pemeriksaan tiket di pintu masuk.

### 1.2 Tujuan

* Memudahkan pelanggan mencari acara, memesan, membayar, dan menerima tiket secara online.
* Menjaga agar tiket yang terjual tidak melebihi kuota, termasuk saat banyak orang memesan bersamaan.
* Menerbitkan e-ticket ber-QR yang hanya bisa dipakai satu kali.
* Menyediakan data penjualan dan kehadiran bagi penyelenggara acara.

### 1.3 Ruang Lingkup

Aplikasi mencakup pengelolaan akun, acara, kategori tiket, pemesanan, pembayaran, e-ticket, check-in, kode
referral, refund, dan laporan. Pemesanan hanya dilakukan oleh akun customer. Antarmuka aplikasi memakai bahasa Inggris.

## 2. Teknologi yang Digunakan

| Bagian | Teknologi |
|---|---|
| Bahasa dan framework | PHP 8.3, CodeIgniter 4.7 |
| Database | MySQL 8.4 (InnoDB) |
| Antarmuka | Bootstrap 5, DataTables, Chart.js |
| Kode QR | `endroid/qr-code` untuk membuat, `html5-qrcode` untuk memindai |
| Dokumen | `dompdf/dompdf` (PDF) dan `phpoffice/phpspreadsheet` (Excel) |
| Pembayaran | Simulator bawaan dan integrasi Midtrans Snap (sandbox) |
| Pengujian | PHPUnit 10 |

## 3. Pengguna dan Fitur

| Peran | Fitur |
|---|---|
| Pengunjung | Melihat beranda, mencari acara menurut nama, lokasi, kategori, atau tanggal, melihat detail acara, dan mendaftar akun |
| Customer | Memesan dan membayar tiket, membatalkan booking yang belum dibayar, mengunduh e-ticket PDF, dan membagikan kode referral |
| Officer | Melakukan check-in untuk acara yang ditugaskan dan melihat riwayat pemindaian |
| Organizer | Mengelola acara miliknya beserta kategori tiket dan petugasnya, memantau booking dan pembayaran, mengonfirmasi pembayaran manual, melakukan check-in, dan mengunduh laporan |
| Admin | Seluruh fitur organizer untuk semua acara, serta mengelola pengguna, kategori acara, refund, dan log aktivitas |

Semua pengguna yang masuk dapat mengubah profil dan kata sandi. Pengguna yang lupa kata sandi dapat meminta tautan
reset sekali pakai yang berlaku selama satu jam.

## 4. Perancangan Sistem

### 4.1 Arsitektur

Aplikasi memakai pola MVC dari CodeIgniter 4 dengan tambahan *service layer*. Controller menangani permintaan HTTP
dan validasi input, sedangkan aturan bisnis ditempatkan di service agar bisa dipakai ulang dan diuji terpisah.

```
src/app/Controllers/        permintaan HTTP dan validasi input
src/app/Services/           logika booking, pembayaran, tiket, referral, dan laporan
src/app/Models/             model pengguna, acara, dan kategori acara
src/app/Views/              halaman untuk setiap peran dan templat PDF
src/app/Filters/            pemeriksaan login dan peran
src/app/Commands/           perintah terminal
src/app/Database/           migration dan seeder
src/app/Config/Routes.php   daftar endpoint
src/tests/integration/      pengujian otomatis
```

### 4.2 Alur Utama

```mermaid
flowchart TD
    A[Customer memilih acara dan tiket] --> B{Stok tersedia?}
    B -- Tidak --> C[Pemesanan ditolak]
    B -- Ya --> D[Booking dibuat, stok dipesan sementara]
    D --> E{Dibayar dalam 15 menit?}
    E -- Tidak --> F[Booking kedaluwarsa, stok dikembalikan]
    E -- Ya --> G[Booking lunas, e-ticket terbit]
    G --> H[Petugas memindai QR]
    H --> I{Tiket valid?}
    I -- Ya --> J[Check-in berhasil]
    I -- Tidak --> K[Ditolak dan dicatat]
```

### 4.3 Status Booking

| Status | Arti |
|---|---|
| `pending` | Menunggu pembayaran |
| `paid` | Lunas dan e-ticket sudah terbit |
| `expired` | Melewati batas waktu pembayaran |
| `cancelled` | Dibatalkan oleh pelanggan atau karena acaranya dibatalkan |
| `refunded` | Dana dikembalikan dan tiket dibatalkan |

### 4.4 Database

Database terdiri dari 14 tabel yang saling terhubung dengan *foreign key*.

| Kelompok | Tabel |
|---|---|
| Pengguna | `roles`, `users`, `password_resets`, `activity_logs` |
| Acara | `event_categories`, `events`, `event_officers`, `ticket_categories` |
| Transaksi | `bookings`, `booking_items`, `payments`, `payment_logs` |
| Tiket | `e_tickets`, `check_ins` |

```mermaid
erDiagram
    roles ||--o{ users : "dimiliki"
    users ||--o{ password_resets : "meminta"
    users |o--o{ activity_logs : "mencatat"
    users ||--o{ events : "menyelenggarakan"
    event_categories ||--o{ events : "mengelompokkan"
    events ||--o{ event_officers : "menugaskan"
    users ||--o{ event_officers : "ditugaskan"
    events ||--o{ ticket_categories : "memiliki"
    users ||--o{ bookings : "memesan"
    events ||--o{ bookings : "dipesan"
    bookings ||--o{ booking_items : "berisi"
    ticket_categories ||--o{ booking_items : "dipilih"
    bookings ||--o{ payments : "dibayar"
    payments |o--o{ payment_logs : "dicatat"
    booking_items ||--o{ e_tickets : "menerbitkan"
    e_tickets |o--o{ check_ins : "dipindai"
    users ||--o{ check_ins : "memindai"
```

## 5. Implementasi

### 5.1 Pengelolaan Acara

Organizer dan admin dapat membuat acara beserta poster, jadwal, lokasi, dan statusnya. Setiap acara memiliki satu
atau lebih kategori tiket dengan harga, kuota, batas pembelian, dan periode penjualan sendiri. Kuota tidak dapat
diturunkan di bawah jumlah tiket yang sudah dipesan atau terjual. Acara yang diarsipkan tidak dihapus dari
database, sehingga riwayat transaksinya tetap utuh.

### 5.2 Pemesanan dan Stok

Total pembayaran dihitung di server dengan rumus:

> Total = (harga tiket × jumlah) + biaya admin − diskon

Saat booking dibuat, stok dipesan sementara pada kolom `reserved_qty`. Setelah pembayaran diterima, stok dipindahkan
ke `sold_qty`. Jika booking dibatalkan atau melewati 15 menit, stok dikembalikan.

Penjualan berlebih dicegah dengan `UPDATE` bersyarat di dalam transaksi database. Stok hanya berkurang jika jumlah
tiket yang dipesan masih muat dalam kuota. Aturan yang sama dijaga lagi oleh `CHECK` pada tabel `ticket_categories`.

### 5.3 Pembayaran

Aplikasi mendukung dua jalur: simulator bawaan untuk demonstrasi dan Midtrans Snap sandbox. Keduanya melewati
proses yang sama, yaitu pemeriksaan nominal, perubahan status booking, dan penerbitan tiket dalam satu transaksi.
Notifikasi webhook wajib memiliki tanda tangan yang sah, dan notifikasi berulang tidak menerbitkan tiket ganda.

Jika gateway bermasalah, organizer atau admin dapat mengonfirmasi pembayaran secara manual. Pembayaran yang masuk
setelah booking ditutup tidak menghasilkan tiket dan ditandai untuk di-refund.

### 5.4 Refund

Admin mencatat refund beserta alasannya. Sistem kemudian membatalkan tiket dan mengembalikan stok. Refund ditolak
jika salah satu tiket dalam booking sudah dipakai. Pengembalian dananya sendiri dilakukan di luar aplikasi.

### 5.5 E-Ticket dan Check-in

Setiap kursi mendapat satu e-ticket dengan kode unik dan token QR acak. E-ticket dapat dilihat di aplikasi, diunduh
sebagai PDF, dan dikirim ke email peserta.

Petugas memindai QR dengan kamera atau memasukkan token secara manual. Sistem menolak tiket yang tidak dikenal,
milik acara lain, belum lunas, dibatalkan, atau sudah dipakai. Pemindaian yang berhasil maupun ditolak disimpan
dalam riwayat.

### 5.6 Kode Referral

Setiap customer memiliki kode referral. Customer lain yang memakainya mendapat diskon 10% dari harga tiket, maksimal
Rp50.000, satu kali per akun. Kode milik sendiri tidak dapat digunakan.

### 5.7 Dashboard dan Laporan

Dashboard menampilkan jumlah acara, tiket terjual, pendapatan, tingkat kehadiran, acara terpopuler, dan grafik
pendapatan 14 hari terakhir. Tersedia tujuh laporan yang dapat diekspor ke PDF dan Excel:

1. Daftar acara
2. Penjualan tiket
3. Transaksi pembayaran
4. Pendapatan per acara
5. Penjualan per kategori tiket
6. Daftar peserta
7. Kehadiran

## 6. Keamanan

| Aspek | Penerapan |
|---|---|
| Hak akses | Peran dan status akun diperiksa dari database pada setiap permintaan ke halaman yang dilindungi |
| Kepemilikan data | Organizer hanya dapat mengelola acaranya sendiri; customer hanya dapat membuka booking dan tiketnya sendiri |
| Kata sandi | Disimpan dalam bentuk hash; ID sesi diperbarui setelah login |
| Form | Dilindungi token CSRF |
| Webhook | Diverifikasi dengan tanda tangan HMAC SHA-256 atau signature key Midtrans |
| Unggahan poster | Hanya JPG/PNG maksimal 2 MB dan disimpan dengan nama acak |
| Ekspor Excel | Teks dari pengguna tidak pernah dijalankan sebagai formula |
| Audit | Aktivitas penting dicatat di `activity_logs` |

## 7. Pengujian

Pengujian otomatis terdiri dari 22 tes integrasi PHPUnit yang berjalan pada database terpisah (`tiketin_test`).

| Kelompok | Jumlah tes | Skenario yang diuji |
|---|---|---|
| Pemesanan | 5 | Perhitungan total, pemesanan melebihi stok, batas per pesanan, kedaluwarsa, dan pembatalan |
| Pembayaran | 7 | Penerbitan tiket, tanda tangan atau nominal salah, notifikasi berulang, pemrosesan ulang setelah gagal, pembayaran terlambat, refund, dan verifikasi Midtrans |
| Referral | 4 | Pemberian diskon, batas maksimal, kode tidak sah, dan pemakaian satu kali per akun |
| Check-in | 2 | Tiket hanya diterima sekali untuk acara yang benar, dan keamanan ekspor Excel |
| Hak akses | 4 | Pengunjung tanpa login, batas setiap peran, sumber data peran, dan kepemilikan acara |

## 8. Panduan Menjalankan Aplikasi

### 8.1 Instalasi

Kebutuhan: PHP 8.3 atau lebih baru, Composer, MySQL 8, dan koneksi internet untuk memuat pustaka antarmuka.

1. Buat database `tiketin` dan `tiketin_test`, lalu salin berkas konfigurasi:

   ```bash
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

Aplikasi dapat dibuka di http://localhost:8080. Perintah `php spark booking:expire` menutup booking yang melewati
batas waktu dan dapat dijadwalkan setiap menit dengan cron. Pengujian dijalankan dengan `php vendor/bin/phpunit`
dari folder `src`.

Biaya admin, batas waktu pembayaran, diskon referral, email, dan kunci Midtrans dapat diatur melalui `src/.env`.

### 8.2 Akun Demo

Kata sandi semua akun adalah `password123`.

| Peran | Email |
|---|---|
| Admin | `admin@tiketin.test` |
| Organizer | `organizer@tiketin.test` |
| Officer | `officer@tiketin.test` |
| Customer | `customer@tiketin.test` |

### 8.3 Skenario Demo

1. Masuk sebagai **customer**, buka *Tech Seminar 2027*, lalu pesan dua tiket VIP dengan total Rp505.000.
2. Lanjutkan ke pembayaran dan tekan **Simulate: pay**. E-ticket muncul di *My Tickets*.
3. Masuk sebagai **officer**, buka *Check-in*, lalu pindai QR atau masukkan tokennya. Pemindaian kedua akan ditolak.
4. Masuk sebagai **admin** untuk melihat *Payments*, *Reports*, dan *Users*.

## 9. Kesimpulan

TIKETIN menggabungkan pengelolaan acara, pemesanan, pembayaran, e-ticket, check-in, dan laporan dalam satu aplikasi
berbasis CodeIgniter 4. Transaksi database dan pembaruan stok bersyarat menjaga penjualan tetap sesuai kuota,
sedangkan token QR acak dan proses check-in sekali pakai mencegah satu tiket dipakai berulang. Pembagian empat peran
pengguna membuat setiap pihak hanya mengakses fitur dan data yang menjadi tanggung jawabnya.
