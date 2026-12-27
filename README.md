<div align="center">

# TIKETIN

**Sistem Pemesanan Tiket Online & Validasi E-Ticket Berbasis QR Code**

![CodeIgniter](https://img.shields.io/badge/CodeIgniter-4-EF4223?logo=codeigniter&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-db__tiketin-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?logo=chartdotjs&logoColor=white)
![DataTables](https://img.shields.io/badge/DataTables-2-0B5ED7)
![HTML5-QRCode](https://img.shields.io/badge/HTML5--QRCode-scanner-2563EB)
![Dompdf](https://img.shields.io/badge/Dompdf-PDF-D9480F)
![Excel](https://img.shields.io/badge/Export-XLSX%20%7C%20CSV-217346?logo=microsoftexcel&logoColor=white)

</div>

---

## Tentang Proyek

Penjualan tiket acara yang masih manual atau lewat pesan singkat rawan tiga masalah: **tiket terjual melebihi kuota**, **bukti bayar sulit diverifikasi**, dan **tiket dipakai berulang atau dipalsukan** di pintu masuk. **TIKETIN** menjawab ketiganya dalam satu alur terintegrasi:

1. Customer memesan tiket, kuota dikunci selama **15 menit** sampai pembayaran selesai.
2. Pembayaran dikonfirmasi lewat **webhook bertanda tangan** (atau verifikasi manual oleh admin), lalu **e-ticket dengan QR Code acak terbit otomatis**.
3. Petugas di lokasi memindai QR dengan kamera. Server memvalidasi secara **atomik**, sehingga satu tiket hanya bisa masuk satu kali, bahkan bila dipindai bersamaan di dua gerbang.
4. Penyelenggara dan admin memantau penjualan, pendapatan, dan kehadiran lewat **dashboard** dan **laporan** yang dapat diekspor.

---

## Fitur Utama Berdasarkan Role

Akses dikendalikan **RBAC** lewat `AuthFilter` dan `RoleFilter` di level route, ditambah pemeriksaan kepemilikan data di service.

| Role | Fitur yang tersedia |
|---|---|
| **Super Admin** | Kelola **seluruh** acara dan kategori tiket, arsip/pulihkan acara, penugasan Ticket Officer ke acara mana pun, **verifikasi pembayaran transfer manual**, monitoring transaksi, dashboard global (acara, tiket terjual, transaksi, pendapatan, grafik penjualan, transaksi terbaru, rekap check-in), laporan global + export |
| **Event Organizer** | CRUD acara **miliknya** (+ upload poster), kategori tiket (harga, kuota, maks. per pesanan, **periode penjualan**), penugasan Ticket Officer, dashboard khusus acaranya (kuota, terjual, sisa, pendapatan, kehadiran), laporan + export **hanya acara miliknya** |
| **Ticket Officer** | Halaman scan QR berbasis kamera (atau input kode manual / scanner USB), validasi check-in **hanya untuk acara yang ditugaskan**, hasil instan (sah / sudah dipakai / ditolak), statistik kehadiran per acara |
| **Customer** | Registrasi & login, cari/filter katalog acara, pilih kategori tiket, checkout, pembayaran (VA, QRIS, e-wallet, transfer manual) dengan hitung mundur, riwayat pesanan, **My Tickets** (QR Code, info acara), unduh **e-ticket PDF** |

---

## Arsitektur & Skema Database

### Pola MVC + Service Layer

Controller dibuat tipis: memvalidasi input dan memanggil service. **Aturan bisnis dan transaksi database berada di `app/Services/`**, sehingga dapat diuji tanpa HTTP dan dipakai ulang oleh beberapa jalur (webhook, simulator, admin, command CLI).

```text
Request ─► Filter (auth, role, CSRF) ─► Controller ─► Service ─► Model / Query ─► MySQL
                                              │
                                              └────► View (Bootstrap 5, Chart.js, DataTables)
```

```text
app/
├── Commands/      ExpireBookings            (php spark bookings:expire)
├── Config/        Routes, Filters, Tiketin  (konfigurasi bisnis terpusat)
├── Controllers/   Auth, Dashboard, Event, Ticket, Booking, Payment,
│                  ETicket, Validation, EventOfficer, Report
├── Filters/       AuthFilter, RoleFilter
├── Libraries/     QrEncoder (QR murni PHP), XlsxWriter (Excel tanpa dependensi)
├── Models/        User, Event, TicketCategory, Booking, Payment, ETicket, ...
├── Services/      Booking, Payment, Ticket, Event, ETicket, QRCode,
│                  CheckIn, EventOfficer, Report
└── Views/         layouts, public, customer, manage, officer, dashboard, reports
```

| Service | Tanggung jawab |
|---|---|
| `BookingService` | Hitung harga, checkout dalam transaksi + row locking, kedaluwarsa 15 menit, pembatalan |
| `PaymentService` | Metode bayar, webhook bertanda tangan + idempoten, transfer manual, pelunasan tunggal (`applyPaid`) |
| `TicketService` | Rumus stok `Kuota − Reserved − Sold`, status penjualan otomatis |
| `ETicketService` / `QRCodeService` | Penerbitan e-ticket per peserta, token acak, pembuatan QR (SVG/PNG) |
| `CheckInService` | Validasi check-in atomik (satu transaksi, satu kunci baris) |
| `ReportService` | Statistik dashboard, 6 laporan ber-scope role, export CSV/XLSX |

### Daftar 13 Tabel

| # | Tabel | Fungsi | Relasi utama |
|--:|---|---|---|
| 1 | `roles` | Master role (4 role) | 1 ─ N `users` |
| 2 | `users` | Akun semua role | N ─ 1 `roles` |
| 3 | `event_categories` | Kategori acara | 1 ─ N `events` |
| 4 | `events` | Acara, jadwal, lokasi, status, poster | N ─ 1 `users` (organizer), N ─ 1 `event_categories` |
| 5 | `ticket_categories` | Jenis tiket: harga, kuota, `reserved_qty`, `sold_qty`, periode jual | N ─ 1 `events` |
| 6 | `bookings` | Pesanan, total, status, `expired_at` | N ─ 1 `users`, N ─ 1 `events` |
| 7 | `booking_items` | Rincian pesanan (snapshot harga satuan) | N ─ 1 `bookings`, N ─ 1 `ticket_categories` |
| 8 | `payments` | Tagihan & status pembayaran | N ─ 1 `bookings` |
| 9 | `e_tickets` | 1 baris = 1 peserta, `ticket_code`, `qr_token`, status | N ─ 1 `booking_items` |
| 10 | `check_ins` | Riwayat pemindaian (Success / Duplicate / Invalid) | N ─ 1 `e_tickets`, N ─ 1 `users` (petugas) |
| 11 | `payment_logs` | Log webhook, `gateway_event_id` UNIQUE (idempotensi) | N ─ 1 `payments` |
| 12 | `activity_logs` | Jejak aktivitas dan kejadian keamanan | N ─ 1 `users` |
| 13 | `event_officers` | Penugasan petugas ke acara (UNIQUE event+petugas) | N ─ 1 `events`, N ─ 1 `users` |

```mermaid
erDiagram
    roles ||--o{ users : "memiliki"
    users ||--o{ events : "mengelola (organizer)"
    event_categories ||--o{ events : "mengelompokkan"
    events ||--o{ ticket_categories : "menjual"
    users ||--o{ bookings : "memesan"
    events ||--o{ bookings : "dipesan"
    bookings ||--o{ booking_items : "berisi"
    ticket_categories ||--o{ booking_items : "dibeli"
    bookings ||--o{ payments : "ditagih"
    payments ||--o{ payment_logs : "dicatat"
    booking_items ||--o{ e_tickets : "menerbitkan"
    e_tickets ||--o{ check_ins : "dipindai"
    users ||--o{ check_ins : "memindai (petugas)"
    events ||--o{ event_officers : "ditugaskan"
    users ||--o{ event_officers : "bertugas"
    users ||--o{ activity_logs : "melakukan"
```
---

## Fitur Keamanan & Aturan Bisnis

| Area | Implementasi |
|---|---|
| **Password** | `password_hash()` / `password_verify()` (bcrypt). Registrasi publik selalu menghasilkan role Customer. |
| **CSRF** | Aktif global. Form memakai `csrf_field()`, AJAX scanner memakai header `X-CSRF-TOKEN` dan memperbarui token dari tiap respons. Satu-satunya pengecualian: `POST /webhooks/payment` (diamankan tanda tangan HMAC). |
| **Anti-overselling** | Checkout dalam **transaksi database** dengan `SELECT … FOR UPDATE` pada kategori tiket (urutan kunci tetap: bookings → payments → ticket_categories, mencegah deadlock) plus `CHECK` constraint di tabel. |
| **Batas bayar 15 menit** | `bookings.expired_at`. Pesanan lewat waktu → `Expired`, `reserved_qty` dikembalikan, tanpa rilis ganda. Dijalankan oleh `php spark bookings:expire` (cron) dan secara lazy saat halaman dibuka. |
| **Webhook idempoten** | Tanda tangan `HMAC-SHA256` atas `"<timestamp>.<body>"`, toleransi waktu 5 menit, `payment_logs.gateway_event_id` UNIQUE dicek di bawah kunci baris, nominal harus sama. Callback ganda atau paralel hanya diproses sekali. |
| **Check-in atomik** | Satu transaksi dengan `FOR UPDATE` pada baris `e_tickets`, lalu `UPDATE … WHERE status='Valid'` (harus tepat 1 baris). Pemindaian serentak pada tiket yang sama menghasilkan tepat satu sukses. |
| **Token QR** | `qr_token` = 64 heks dari `random_bytes(32)`, `ticket_code` = `ETK-` + 12 karakter acak. Tidak berurutan dan tidak pernah muncul di URL. |
| **Otorisasi data** | Customer hanya melihat tiket/pesanannya sendiri, Organizer hanya acaranya, Officer hanya acara yang ditugaskan. Akses salah dijawab 404 agar ID tidak bisa ditebak. |
| **Injeksi & XSS** | Query ber-binding, output di-escape (`esc()`), validasi server-side, upload poster divalidasi MIME dan diganti nama acak, export CSV menetralkan sel berawalan `= + - @`. |

---
## Akun Demo (Testing)

Password semua akun: **`Password123`**

| Role | Email | Password | Halaman awal |
|---|---|---|---|
| Super Admin | `admin@tiketin.test` | `Password123` | `/admin/dashboard` |
| Event Organizer | `organizer@tiketin.test` | `Password123` | `/organizer/dashboard` |
| Ticket Officer | `officer@tiketin.test` | `Password123` | `/officer/scan` |
| Customer | `customer@tiketin.test` | `Password123` | `/customer/dashboard` |

---

## Galeri Screenshot

### 1. Halaman Utama (Landing Page & Katalog Acara)
<img width="1900" height="915" alt="image" src="https://github.com/user-attachments/assets/09f1a44e-30b4-4af5-9f57-cbde60f45898" />
*Katalog acara terbit dengan pencarian, filter kategori, dan kartu acara beserta harga mulai dan status tiket.*

### 2. Halaman Detail Acara & Pemilihan Kategori Tiket
<img width="1901" height="910" alt="image" src="https://github.com/user-attachments/assets/35547eb8-b530-4946-b744-135708f682df" />
*Informasi acara, daftar kategori tiket dengan sisa kuota dan periode penjualan, serta form jumlah tiket.*

### 3. Halaman Login & Register
<img width="1897" height="916" alt="image" src="https://github.com/user-attachments/assets/1aa799a6-ffdc-478e-bb76-33d0cc11d443" />
*Form autentikasi dengan validasi dan proteksi CSRF. Registrasi publik membuat akun Customer.*

### 4. Halaman Checkout & Simulasi Pembayaran
<img width="1900" height="912" alt="image" src="https://github.com/user-attachments/assets/c4a09093-9965-475e-9f02-6eb64715c722" />
*Ringkasan pesanan, hitung mundur 15 menit, pilihan VA/QRIS/e-wallet/transfer manual, dan tombol simulator pembayaran.*

### 5. Halaman My Tickets & E-Ticket QR Code (Customer)
![Screenshot 2026-12-27 163342](https://github.com/user-attachments/assets/3e9977fa-f64c-4a24-aac7-b25504011498)
*Daftar tiket aktif dengan QR Code, info acara, kode tiket, dan tombol Download PDF. Tiket terpakai masuk riwayat.*

### 6. Halaman Dashboard Admin / Event Organizer (Statistik & Grafik)
<img width="1895" height="911" alt="image" src="https://github.com/user-attachments/assets/5778daff-303e-4be6-94d4-8bfe6705062c" />
*Kartu statistik, grafik penjualan 30 hari (Chart.js), pendapatan per acara, transaksi terbaru, dan rekap check-in.*

### 7. Halaman Manajemen Acara & Kategori Tiket
<img width="1917" height="912" alt="image" src="https://github.com/user-attachments/assets/d3a8651a-0327-4b9b-a31c-443dd828eae0" />
<img width="1917" height="903" alt="image" src="https://github.com/user-attachments/assets/05f198c6-e047-46b6-a77d-a1f7784347c0" />
*Tabel acara (DataTables) dengan aksi edit/arsip/petugas, dan pengelolaan kategori tiket: harga, kuota, periode penjualan.*

### 8. Halaman Scan QR Code & Validasi Check-In (Ticket Officer)
<img width="1897" height="917" alt="image" src="https://github.com/user-attachments/assets/83591966-c885-48db-a36a-5a89dd005caf" />
*Viewport kamera, pemilih acara, hasil validasi berwarna (sah / sudah dipakai / ditolak), statistik kehadiran, dan riwayat scan.*

### 9. Halaman Laporan & Export PDF/Excel
<img width="1917" height="915" alt="image" src="https://github.com/user-attachments/assets/6908651e-91c8-48e8-97fe-20df03a03e94" />
*Enam jenis laporan dengan filter periode dan acara, total otomatis, serta tombol export Excel, CSV, dan PDF.*
