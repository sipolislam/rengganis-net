# Rengganis Net

<div align="center">

**Sistem Informasi Manajemen Operasional, Penagihan WiFi Bulanan Bebas Tagihan Fiktif Cuti, & Cetak Struk Bluetooth ESC/POS**
*Solusi Web Operasional RT/RW Net — Otomatisasi Billing, Notifikasi WhatsApp Dual-Option, & Cetak Thermal Lapangan*

[![Deploy: Vercel + TiDB Cloud](https://img.shields.io/badge/DEPLOY-VERCEL%20%2B%20TIDB%20CLOUD-000000?style=for-the-badge&logo=vercel&logoColor=white)](#arsitektur-sistem)
[![PHP 8.4](https://img.shields.io/badge/PHP-8.4%20NATIVE-777BB4?style=for-the-badge&logo=php&logoColor=white)](#tech-stack)
[![MySQL 8.0 / TiDB](https://img.shields.io/badge/MYSQL%208.0-TIDB%20CLOUD%20TLS-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](#tech-stack)
[![Tailwind CSS](https://img.shields.io/badge/TAILWIND%20CSS-DAY%20%2F%20NIGHT%20UI-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](#tech-stack)
[![Web Bluetooth](https://img.shields.io/badge/WEB%20BLUETOOTH-ESC%2FPOS%2058MM%2F80MM-0082FC?style=for-the-badge&logo=bluetooth&logoColor=white)](#features)
[![Docker Ready](https://img.shields.io/badge/DOCKER-PHP%208.4%20APACHE-2496ED?style=for-the-badge&logo=docker&logoColor=white)](Dockerfile)
[![PRD Tests](https://img.shields.io/badge/TESTS-36%2F36%20PASS%20(100%25)-10B981?style=for-the-badge&logo=checkmarx&logoColor=white)](#scripts-and-commands)

[Tampilan Aplikasi](#tampilan-aplikasi) · [Alur Sistem](#alur-sistem) · [Arsitektur Sistem](#arsitektur-sistem) · [Technology Stack](#tech-stack) · [Struktur Proyek](#project-structure) · [Instalasi Lokal](#getting-started) · [Roadmap](#project-roadmap) · [Project Memory](#project-memory--development-history) · [Dokumentasi](#documentation)

</div>

---

## About

**Rengganis Net** adalah sistem informasi operasional dan penagihan berbasis web yang dirancang untuk mendigitalisasi pengelolaan layanan internet lokal (**RT/RW Net**). Aplikasi ini menggantikan pencatatan buku fisik serta penagihan manual pintu ke pintu yang lambat dan rawan selisih kas, dengan menghadirkan otomatisasi penagihan bulanan (`INV/YYYYMM/XXXX`), perlindungan mutlak **0 Tagihan Fiktif** bagi pelanggan berstatus **Cuti**, pengiriman tagihan dan kuitansi resmi melalui **WhatsApp Dual-Option** (Transfer/QRIS Online & Tunai Pas Offline), analitik omzet *real-time*, serta pencetakan bukti pembayaran langsung di lapangan via **printer thermal Web Bluetooth ESC/POS** dan **unduhan struk gambar PNG**.

Sistem dibangun untuk melayani kebutuhan tiga peran operasional nyata — **Admin Pengelola**, **Kolektor / Kasir Lapangan**, dan **Teknisi Lapangan** — baik pada server lokal **Laragon** maupun arsitektur cloud modern **Docker / Vercel + TiDB Cloud**.

---

## Tampilan Aplikasi

Seluruh tangkapan layar berikut diambil langsung dari aplikasi Rengganis Net yang berjalan menggunakan basis data aktual, menampilkan desain *Neo-Skeuomorphic*, pengalih tema **Mode Siang / Malam**, dan responsivitas ponsel lapangan.

### 1. Antarmuka Autentikasi & Pemulihan Akun
<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/01-login.png" alt="Halaman Login Multi-Role Rengganis Net" width="100%">
      <br><br>
      <strong>1. Login Multi-Role (<code>login.php</code>)</strong><br>
      <sub>Autentikasi berbasis sesi Bcrypt & token CSRF dengan tombol akses cepat peran Admin, Kolektor, dan Teknisi.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/02-forgot-password.png" alt="Halaman Lupa Sandi OTP Email Rengganis Net" width="100%">
      <br><br>
      <strong>2. Pemulihan Sandi OTP Email (<code>forgot-password.php</code>)</strong><br>
      <sub>Alur reset kata sandi mandiri menggunakan kode verifikasi OTP 6-digit yang dikirimkan ke email pengguna.</sub>
    </td>
  </tr>
</table>

### 2. Dasbor Analitik & Tema Siang / Malam (Day & Night Mode)
<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/03-dashboard-light.png" alt="Dasbor Operasional Mode Siang Rengganis Net" width="100%">
      <br><br>
      <strong>3. Dasbor Analitik — Mode Siang (<code>index.php</code>)</strong><br>
      <sub>KPI omzet lunas, sisa tunggakan, persentase tertagih (collection rate), rincian saluran bayar, dan rekap kinerja kasir.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/04-dashboard-dark.png" alt="Dasbor Operasional Mode Malam Rengganis Net" width="100%">
      <br><br>
      <strong>4. Dasbor Analitik — Mode Malam (<code>index.php</code>)</strong><br>
      <sub>Pengalih tema Siang/Malam di samping jam WIB pada bilah atas dengan persistensi <code>localStorage</code> & bebas FOUC.</sub>
    </td>
  </tr>
</table>

### 3. Manajemen Master Pelanggan & Paket Bandwidth
<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/05-customers.png" alt="Manajemen Pelanggan WiFi Rengganis Net" width="100%">
      <br><br>
      <strong>5. Database Pelanggan WiFi (<code>customers.php</code>)</strong><br>
      <sub>Kelola status Aktif/Cuti/Isolir, validasi nomor WhatsApp, IPv4 statis, pencarian cepat, & pencatatan riwayat <code>status_logs</code>.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/11-packages.png" alt="Manajemen Paket Bandwidth WiFi Rengganis Net" width="100%">
      <br><br>
      <strong>6. Katalog Paket Bandwidth (<code>packages.php</code>)</strong><br>
      <sub>Pengaturan varian kecepatan internet, tarif bulanan, toggle status aktif paket, dan proteksi referensial pelanggan.</sub>
    </td>
  </tr>
</table>

### 4. Mesin Penagihan Bulanan & Modal Struk Thermal ESC/POS
<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/06-bills.png" alt="Tagihan dan Billing Bulanan Rengganis Net" width="100%">
      <br><br>
      <strong>7. Tagihan & Batch Billing (<code>bills.php</code>)</strong><br>
      <sub>Penerbitan massal <code>INV/YYYYMM/XXXX</code> idempoten, bebas tagihan fiktif cuti (R1), tombol Kirim WA, & pelunasan.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/07-receipt-modal.png" alt="Modal Struk Pembayaran ESC/POS Bluetooth Rengganis Net" width="100%">
      <br><br>
      <strong>8. Modal Struk & Printer Bluetooth (<code>assets/js/bluetooth-print.js</code>)</strong><br>
      <sub>Cetak Bluetooth ESC/POS 58mm/80mm, fallback Cetak Browser (R3), unduh gambar PNG 3x Retina, & Kuitansi WA.</sub>
    </td>
  </tr>
</table>

### 5. Laporan Keuangan, Pengaturan Profil & Live Simulator
<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/08-reports.png" alt="Laporan Keuangan dan Audit Kas Rengganis Net" width="100%">
      <br><br>
      <strong>9. Laporan Keuangan & Ekspor (<code>reports.php</code>)</strong><br>
      <sub>Filter dwimode rentang tanggal & bulanan, tren kas harian, cetak dokumen A4 resmi, serta ekspor CSV & Excel.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/09-settings.png" alt="Pengaturan Profil Usaha dan Live Simulator Struk 58mm" width="100%">
      <br><br>
      <strong>10. Pengaturan Profil & Simulator Struk (<code>settings.php</code>)</strong><br>
      <sub>Konfigurasi nama usaha, tanggal jatuh tempo, rekening pembayaran, & pratinjau struk thermal 58mm secara real-time.</sub>
    </td>
  </tr>
</table>

### 6. Manajemen Otorisasi Pengguna & Antarmuka Mobile Lapangan
<table>
  <tr>
    <td width="64%" align="center" valign="top">
      <img src="docs/screenshots/12-users.png" alt="Manajemen Akun Pengguna Multi-Role Rengganis Net" width="100%">
      <br><br>
      <strong>11. Manajemen Akun & Otorisasi (<code>users.php</code>)</strong><br>
      <sub>Kontrol peran RBAC khusus Admin Pengelola untuk menambah dan mengelola akun Kolektor/Kasir serta Teknisi Lapangan.</sub>
    </td>
    <td width="36%" align="center" valign="top">
      <img src="docs/screenshots/10-mobile-field.png" alt="Tampilan Responsif Mobile Android Rengganis Net" width="100%">
      <br><br>
      <strong>12. Antarmuka Mobile Lapangan</strong><br>
      <sub>Target sentuh >=44px, kartu responsif, tombol tema, & tombol cepat <code>+ Pelanggan</code> di ponsel.</sub>
    </td>
  </tr>
</table>

---

## Features

Seluruh **6 fitur utama (`F1`–`F6`)**, **3 kendali risiko mutlak (`R1`–`R3`)**, dan pembaruan cloud telah terimplementasi 100%:

- **F1 - Autentikasi dan otorisasi multi-role (must)** — *Implemented*
  - Kontrol akses RBAC 3 tingkat (`admin`, `kolektor`, `teknisi`) dengan verifikasi `password_hash` Bcrypt, token CSRF di setiap mutasi, dan penolakan HTTP `403 Forbidden`.
  - Pemulihan kata sandi mandiri via **OTP Email 6-digit** (`forgot-password.php` & `api/auth.php`).
  - Penyimpanan sesi terpusat berbasis basis data (`PdoSessionHandler` di `includes/session.php`) agar status login tetap persisten pada deployment *stateless* multi-instance **Vercel + TiDB Cloud**.
- **F2 - Kelola data pelanggan dan status layanan (must)** — *Implemented*
  - Manajemen pelanggan (`RNG-XXX`, kontak WhatsApp tervalidasi `08xx`/`628xx`, alamat, paket bandwidth, IPv4 statis).
  - Status siklus langganan `aktif`, `cuti`, dan `isolir` dengan pencatatan audit otomatis ke `status_logs`.
  - Pencarian cepat multi-parameter, tombol cepat `+ Pelanggan` di layar desktop & HP, serta tampilan dwimode tabel & kartu mobile.
- **F3 - Pembuatan tagihan bulanan otomatis (must)** — *Implemented*
  - Mesin *batch billing* berformat nomor invoice resmi `INV/YYYYMM/XXXX` dengan tanggal jatuh tempo dinamis.
  - **Kendali Risiko R1 (0 Tagihan Fiktif):** Pelanggan berstatus `cuti` otomatis dilewati saat *generate* tagihan bulanan.
  - **Idempotensi Penuh:** Proteksi ganda aplikasi dan `UNIQUE KEY (customer_id, period_month, period_year)` (`SQLSTATE 23000`).
  - **Reaktivasi Cuti:** Mengaktifkan kembali pelanggan cuti otomatis menerbitkan tagihan bulan berjalan.
- **F4 - Notifikasi tagihan dan pembayaran WhatsApp (must)** — *Implemented*
  - **Kendali Risiko R2 (Dual-Option):** Template pesan WhatsApp memuat rincian tagihan, **Opsi 1 Transfer/QRIS Online**, dan **Opsi 2 Tunai Pas Offline**.
  - Template kuitansi pelunasan resmi pasca verifikasi pembayaran.
- **F5 - Pencatatan pelunasan dan cetak struk Bluetooth (must)** — *Implemented*
  - Pelunasan multi-metode atomik (Tunai, Transfer Bank, QRIS, Dompet Digital) lengkap dengan stempel waktu & nama kasir.
  - Driver **Web Bluetooth API ESC/POS** bawaan (segmentasi *chunk* 100 byte) untuk printer thermal 58mm & 80mm.
  - **Kendali Risiko R3 (Anti-Hang & Fallback):** Tombol sambung ulang (*reconnect*), fallback cetak browser `@media print`, dan render struk digital PNG resolusi tinggi (`html2canvas` & Canvas 2D).
- **F6 - Laporan keuangan dan ekspor data (should)** — *Implemented*
  - Dasbor analitik *real-time* (omzet, piutang, *collection rate*, ringkasan metode bayar, dan kinerja kolektor).
  - Laporan rentang tanggal & bulanan, cetak A4 tersinkronisasi (`print-report.php`), ekspor CSV/Excel ber-BOM UTF-8, serta tema **Mode Siang & Mode Malam**.

### Matriks Implementasi Fitur & Rute

| ID | Fitur / Modul | Rute / Berkas Utama | Role Akses | Status PRD | Status Implementasi |
|---|---|---|---|---|---|
| **F1** | Autentikasi, RBAC, OTP Email & Cloud Session | `login.php`, `forgot-password.php`, `includes/session.php` | Semua / Publik | Planned (must) | **Implemented** |
| **F2** | Manajemen Pelanggan, Kontak WA & Status Cuti | `customers.php`, `api/customers.php` | Admin, Kolektor, Teknisi | Planned (must) | **Implemented** |
| **F2** | Manajemen Paket Bandwidth & Tarif | `packages.php`, `api/packages.php` | Admin, Teknisi | Setup / must | **Implemented** |
| **F3** | Batch Billing Bulanan, Bebas Cuti (R1) & Idempotensi | `bills.php`, `includes/helpers.php` | Admin, Kolektor | Planned (must) | **Implemented** |
| **F4** | Notifikasi WhatsApp Dual-Option (R2) & Kuitansi | `bills.php`, `api/bills.php` | Admin, Kolektor | Planned (must) | **Implemented** |
| **F5** | Pelunasan Multi-Metode, Bluetooth ESC/POS & Fallback (R3) | `bills.php`, `assets/js/bluetooth-print.js`, `app.js` | Admin, Kolektor | Planned (must) | **Implemented** |
| **F6** | Dasbor Omzet, Laporan Keuangan & Ekspor Excel/CSV | `index.php`, `reports.php`, `print-report.php`, `api/dashboard.php` | Admin (Laporan), Semua (Dasbor) | Planned (should) | **Implemented** |
| **Setup** | Profil Usaha, Live Struk 58mm & Manajemen Pengguna | `settings.php`, `users.php` | Admin Only (403 lainnya) | Setup / Security | **Implemented** |

---

## Alur Sistem

### 1. Alur Autentikasi & Persistensi Sesi Cloud (`Vercel + TiDB Cloud`)

```mermaid
flowchart LR
    A["Pengguna Buka login.php"] --> B["Isi Username dan Sandi + Token CSRF"]
    B --> C{"Validasi Bcrypt & Peran"}
    C -- "Gagal" --> D["Tampilkan Error Tanpa Bocor Data"]
    C -- "Berhasil" --> E["PdoSessionHandler Simpan Sesi ke Tabel sessions TiDB Cloud"]
    E --> F["session_write_close Sebelum Redirect 302"]
    F --> G["Masuk Dashboard index.php"]
    G --> H["Klik Menu Lain via Instance Vercel Berbeda"]
    H --> I["initAppSession Baca Cookie & Ambil Sesi dari TiDB Cloud"]
    I --> J["Akses Diizinkan Sesuai RBAC"]
```

### 2. Alur Siklus Billing Bulanan & Pengecualian Cuti (`Kendali R1 & R2`)

```mermaid
flowchart LR
    A["Admin Pilih Periode Bulan dan Tahun"] --> B["Jalankan Batch Billing Engine"]
    B --> C{"Status Pelanggan"}
    C -- "Cuti atau Isolir" --> D["Lewati Otomatis - 0 Tagihan Fiktif"]
    C -- "Aktif" --> E{"Sudah Ada di unique_customer_period?"}
    E -- "Ya - Idempoten" --> F["Lewati Tanpa Duplikasi SQLSTATE 23000"]
    E -- "Belum" --> G["Terbitkan Invoice INV/YYYYMM/XXXX"]
    G --> H["Kirim Notifikasi WhatsApp Dual-Option"]
    H --> I["Opsi 1 Transfer/QRIS Online atau Opsi 2 Tunai Pas"]
```

### 3. Alur Pelunasan Lapangan & Cetak Struk Bluetooth (`Kendali R3`)

```mermaid
flowchart LR
    A["Kolektor Klik Bayar pada Tagihan"] --> B["Pilih Metode Tunai / Transfer / QRIS"]
    B --> C["Transaksi Atomik DB Status Menjadi Lunas"]
    C --> D["Tampilkan Modal Struk Resmi"]
    D --> E{"Pilih Aksi Keluaran"}
    E -- "Cetak Thermal" --> F{"Bluetooth Terhubung?"}
    F -- "Ya" --> G["Kirim Chunk Buffer ESC/POS 100 Byte"]
    F -- "Putus / Tidak" --> H["Reconnect atau Fallback Cetak Browser 58mm"]
    E -- "Unduh Digital" --> I["Render Struk PNG 3x Retina"]
    E -- "Kirim WA" --> J["Buka Template Kuitansi Resmi via wa.me"]
```

---

## Arsitektur Sistem

Rengganis Net beroperasi secara fleksibel pada server lokal **Laragon Apache/PHP** maupun kontainer **Docker / Vercel Serverless** yang terhubung melalui **TLS** ke klaster basis data terkelola **TiDB Cloud / MySQL 8.0**:

```mermaid
flowchart TB
    subgraph Client["Perangkat Pengguna & Hardware Lapangan"]
        BrowserDesktop["Browser Admin Desktop (Mode Siang / Malam)"]
        BrowserMobile["Browser Smartphone Android Kolektor / Teknisi"]
        ThermalPrinter["Printer Thermal Portabel 58mm / 80mm (BLE ESC/POS)"]
        BrowserMobile ---|"Web Bluetooth API GATT"| ThermalPrinter
    end

    subgraph Edge["Gateway Web & Container Runtime (Vercel / Laragon Apache)"]
        Proxy["Reverse Proxy HTTPS Edge (X-Forwarded-Proto)"]
        Rules["Security Rules .htaccess (Blokir /docs, /config, /includes, .env)"]
        Workers["PHP 8.4 Apache Multi-Instance Workers (Dockerfile)"]
        Proxy --> Rules --> Workers
    end

    subgraph App["Lapisan Aplikasi & Sesi Terpusat"]
        Auth["RBAC & Proteksi CSRF (includes/auth.php)"]
        Session["PdoSessionHandler Persisten (includes/session.php)"]
        Engine["Billing Engine, Reports & WhatsApp Helpers (includes/helpers.php)"]
        API["Endpoint REST AJAX (api/*.php)"]
        Workers --> Auth
        Workers --> Session
        Workers --> Engine
        Workers --> API
    end

    subgraph DB["Basis Data Terkelola (TiDB Cloud TLS / MySQL 8.0)"]
        CoreTables["6 Tabel Inti: users, customers, packages, bills, status_logs, settings"]
        SessionTable["Tabel Persisten: sessions (Multi-Instance State)"]
    end

    BrowserDesktop -->|"HTTPS / Cookie HttpOnly"| Proxy
    BrowserMobile -->|"HTTPS / Cookie HttpOnly"| Proxy
    Auth -->|"PDO Prepared Statements"| CoreTables
    Engine -->|"Transaksi Atomik & Idempoten"| CoreTables
    Session -->|"INSERT ON DUPLICATE KEY UPDATE"| SessionTable
```

---

## Tech Stack

### Technology Stack

| Lapisan | Teknologi & Komponen | Peran dalam Sistem |
|---|---|---|
| **Backend & Core** | **PHP 8.4 Native**, PDO MySQL | Rendering SSR, logika *batch billing* atomik, ekspor laporan, dan REST API internal tanpa *overhead* framework. |
| **Database & Cloud DB** | **MySQL 8.0 / TiDB Cloud Serverless** | Penyimpanan relasional 6 tabel bisnis + tabel `sessions`, lengkap dengan *foreign keys* & koneksi TLS (`DB_SSL_MODE=required`). |
| **Autentikasi & Sesi** | **Bcrypt (`password_hash`)**, CSRF Token, `PdoSessionHandler` | Perlindungan kredensial, otorisasi RBAC 3 role, OTP Email, serta persistensi sesi lintas kontainer Vercel. |
| **Frontend & Styling** | **Tailwind CSS** (`darkMode: 'class'`), CSS Neo-Skeuomorphic, **Vanilla JS ES6+** | Antarmuka modern responsif desktop & HP Android, tema Mode Siang/Malam, dan simulator struk 58mm *real-time*. |
| **Ikon, Font & Rendering** | FontAwesome 6, Plus Jakarta Sans, JetBrains Mono, **html2canvas** | Tipografi kode invoice monospace, ikon jelas, dan konversi kuitansi digital menjadi gambar PNG 3x Retina. |
| **Integrasi Hardware** | **Web Bluetooth ESC/POS** API + `@media print` | Pencetakan nirkabel langsung ke printer thermal mini 58mm/80mm dengan proteksi anti-hang dan fallback browser. |
| **Server & Container** | **Laragon** Apache, **Docker** (`Dockerfile` PHP 8.4 Apache), Vercel | Kemudahan pengembangan lokal di Windows serta portabilitas kontainer untuk deployment produksi. |
| **Pengujian & Validator** | `tests/test_all_requirements.php`, `kit/tools/validate.py` | Verifikasi otomatis 12 kriteria kebutuhan PRD (36 sub-tes) dan audit konsistensi 16 dokumen spesifikasi. |

*Kata kunci stack:* `PHP`, `MySQL`, `Tailwind CSS`, `Web Bluetooth ESC/POS`, `Laragon`.

---

## Project Structure

### Struktur Proyek

```text
rengganis.net/
├── .github/                  # Workflow GitHub Actions CI & template Pull Request
├── api/                      # Endpoint REST internal untuk interaksi asinkronus (AJAX)
│   ├── auth.php              # API autentikasi dan verifikasi OTP pemulihan sandi email
│   ├── bills.php             # API pelunasan tagihan, template WhatsApp, & data modal struk
│   ├── customers.php         # API manajemen pelanggan, ubah status cuti, & audit status_logs
│   ├── dashboard.php         # API agregasi metrik omzet bulanan & collection rate
│   └── packages.php          # API manajemen paket layanan internet & tarif
├── assets/                   # Berkas statis antarmuka pengguna
│   ├── css/custom.css        # Gaya Neo-Skeuomorphic, Mode Malam, kontras outdoor, & print 58mm/80mm
│   └── js/
│       ├── app.js            # Interaksi modal, ekspor struk PNG Retina, & alur fallback
│       └── bluetooth-print.js# Driver Web Bluetooth ESC/POS dengan chunk transmission & reconnect
├── config/
│   └── database.php          # Koneksi PDO MySQL dengan dukungan env lokal & TLS TiDB Cloud
├── database/
│   └── schema.sql            # Skema relasional 6 tabel utama beserta data benih awal
├── docs/                     # 14 dokumen spesifikasi rekayasa perangkat lunak & galeri visual
│   └── screenshots/          # 12 tangkapan layar aplikasi nyata untuk dokumentasi GitHub
├── includes/                 # Modul inti bersama
│   ├── auth.php              # Penegakan RBAC multi-role (Admin, Kolektor, Teknisi) & HTTP 403
│   ├── session.php           # PdoSessionHandler (TiDB Cloud / MySQL) & reverse proxy HTTPS detector
│   ├── helpers.php           # Batch billing engine, WA Dual-Option formatter, ekspor CSV/Excel, CSRF
│   ├── header.php            # Layout navigasi AdminLTE, jam WIB, Theme Toggle Siang/Malam, + Pelanggan
│   └── footer.php            # Modal global, status koneksi printer Bluetooth, & inisialisasi script
├── kit/                      # Alat validator spesifikasi proyek (validate.py & template dokumen)
├── tests/
│   └── test_all_requirements.php # Suite pengujian otomatis 12 kriteria kebutuhan (36 sub-tes)
├── bills.php                 # Halaman penagihan bulanan, generate invoice, & tombol bayar/WA
├── customers.php             # Halaman master pelanggan, filter status, & riwayat status_logs
├── Dockerfile                # Image Docker PHP 8.4 + Apache + pdo_mysql untuk Vercel Container
├── forgot-password.php       # Halaman pemulihan kata sandi mandiri via OTP Email
├── index.php                 # Dasbor analitik omzet, piutang, collection rate, & kinerja kasir
├── login.php                 # Halaman masuk sistem dengan session_write_close()
├── logout.php                # Penutup sesi aman & pembersih record sesi database
├── packages.php              # Halaman manajemen paket kecepatan bandwidth
├── print-report.php          # Pratinjau cetak fisik laporan keuangan A4 tersinkronisasi
├── reports.php               # Halaman laporan keuangan filter tanggal & ekspor CSV/Excel
├── settings.php              # Pengaturan profil usaha, rekening bank, & simulator struk live 58mm
├── users.php                 # Halaman manajemen akun pengguna & hak akses (khusus Admin)
├── AGENTS.md                 # Panduan instruksi kerja agen AI saat berkolaborasi
├── README.md                 # Dokumentasi utama repositori proyek
└── SPEC.json                 # Sumber kebenaran tunggal (Single Source of Truth)
```

---

## Getting Started

### Panduan Instalasi Lokal & Cloud

1. **Prasyarat Sistem:**
   - **PHP 8.4** (atau PHP 8.1+) dengan ekstensi `pdo_mysql` aktif.
   - **MySQL 8.0** / MariaDB (tersedia dalam bundel **Laragon** untuk Windows) atau klaster **TiDB Cloud Serverless**.
   - Peramban Chromium (Google Chrome / Microsoft Edge) untuk mendukung **Web Bluetooth API ESC/POS**.

2. **Kloning Repositori:**
   ```powershell
   git clone https://github.com/sipolislam/rengganis-net.git
   cd rengganis.net
   ```

3. **Instalasi / Verifikasi Runtime:**
   ```powershell
   php -v
   ```

4. **Konfigurasi Lingkungan (`.env`):**
   Salin templat konfigurasi menjadi `.env` dan sesuaikan kredensial basis data:
   ```powershell
   Copy-Item .env.example .env
   ```
   ```env
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_NAME=rengganis_net
   DB_USER=root
   DB_PASS=
   # Aktifkan untuk deployment cloud TiDB Cloud Starter / Serverless:
   # DB_SSL_MODE=required
   ```

5. **Inisialisasi Skema Basis Data:**
   Buat database dan impor berkas [`database/schema.sql`](database/schema.sql):
   ```powershell
   mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS rengganis_net CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   mysql -u root -p rengganis_net < database/schema.sql
   ```
   *(Tabel `sessions` akan otomatis dibuat oleh `includes/session.php` saat pertama kali login).*

6. **Menjalankan Aplikasi:**
   - **PHP Built-in Dev Server:**
     ```powershell
     php -S 127.0.0.1:8080
     ```
     Lalu buka `http://127.0.0.1:8080/login.php`.
   - **Laragon Apache:** Letakkan di `D:\laragon\www\rengganis.net` dan buka `http://localhost/rengganis.net/`.
   - **Docker / Vercel Container:** Gunakan [`Dockerfile`](Dockerfile) bawaan dengan *Environment Variables* mengarah ke TiDB Cloud.

7. **Akun Pengujian Bawaan (Default Accounts):**
   | Peran (`Role`) | Username | Password Default | Hak Akses Utama |
   |---|---|---|---|
   | **Admin Pengelola** | `admin` | `admin123` | Akses penuh seluruh modul, Laporan Keuangan, Pengaturan, & Manajemen Pengguna |
   | **Kolektor / Kasir** | `kolektor` | `kolektor123` | Dashboard, Pelanggan, Tagihan, Terima Bayar, Kirim WA, & Cetak Struk |
   | **Teknisi Lapangan** | `teknisi` | `teknisi123` | Monitoring Pelanggan, Status Layanan, & Paket Bandwidth |

---

## Scripts and Commands

### Pengujian & Kualitas Kode

Daftar perintah verifikasi resmi proyek yang selaras antara lingkungan lokal, dokumen evaluasi ([`docs/EVALS.md`](docs/EVALS.md)), dan GitHub Actions ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)):

| Perintah | Fungsi | Cakupan Verifikasi |
|---|---|---|
| `php -v` | Cek Runtime / Instal | Memastikan ketersediaan runtime PHP & ekstensi |
| `php -l index.php` | Validasi Sintaks (Lint) | Memastikan berkas PHP bebas galat sintaks |
| `php tests/test_all_requirements.php` | Pengujian Kebutuhan (Test) | Menjalankan **12 Kelompok Kriteria PRD (36/36 Sub-tes PASS)** |
| `php -v` | Verifikasi Build | Memastikan aplikasi siap jalan tanpa kompilasi bundler |
| `php -S 127.0.0.1:8080` | Server Pengembangan (Dev) | Menjalankan server web lokal mandiri |
| `python kit/tools/validate.py --root . --strict` | Validasi Dokumen & Kit | Memeriksa **21 gerbang integritas dokumen & spesifikasi** |

**Ringkasan Cakupan Pengujian Otomatis (`tests/test_all_requirements.php`):**
- **Integritas DB & Skema (Kriteria 01):** Verifikasi 6 tabel relasional, *foreign key*, dan `unique_customer_period`.
- **Keamanan Auth & RBAC (Kriteria 02):** Hash Bcrypt 3 peran (`admin`, `kolektor`, `teknisi`) & isolasi hak akses.
- **Master Pelanggan & Paket (Kriteria 03–05):** CRUD paket, validasi WA `08xx`/`628xx`, pencarian cepat, & log `status_logs`.
- **Engine Billing & Kendali R1 (Kriteria 06–09):** Format `INV/YYYYMM/XXXX`, **0 tagihan fiktif cuti**, idempotensi `SQLSTATE 23000`, & reaktivasi cuti.
- **WhatsApp, Pelunasan & Struk ESC/POS (Kriteria 10–11):** Pesan Dual-Option (R2), pelunasan atomik, driver BLE chunked, fallback cetak browser (R3), render PNG, & responsivitas Android (`>= 44px`).
- **Analitik, Ekspor & Pengaturan (Kriteria 12):** Dasbor omzet & *collection rate*, laporan rentang tanggal, ekspor CSV/Excel ber-grand total, & live simulator struk.

---

## Project Roadmap

Status pencapaian seluruh tonggak pengembangan Rengganis Net hingga saat ini (**100% Selesai untuk Rilis v1.0 Cloud-Ready**):

| Fase | Lingkup Pekerjaan | Status | Keterangan |
|---|---|---|---|
| **Fase 0 — Arsitektur & Spesifikasi** | `SPEC.json`, 16 dokumen teknik, 6 ADR, ERD 6 tabel | **Selesai (100%)** | Diselesaikan `2026-10-25` |
| **Fase 1 — Keamanan & Master Data** | `T-001` s/d `T-005`: Audit repo, RBAC + CSRF, DB FK, Pelanggan, Status Logs | **Selesai (100%)** | Diselesaikan `2026-11-03` |
| **Fase 2 — Mesin Billing & WhatsApp** | `T-006` s/d `T-013`: Batch Billing `INV/YYYYMM/XXXX`, Bebas Cuti (R1), Idempotensi, Reaktivasi, Paket, Search, WA R2 & Kuitansi | **Selesai (100%)** | Diselesaikan `2026-11-08` |
| **Fase 3 — Pelunasan, ESC/POS & Analitik** | `T-014` s/d `T-022`: Pelunasan atomik, Modal Struk, Web Bluetooth BLE, Fallback Print (R3), PNG Retina, Dasbor, Laporan, Excel/CSV, Settings | **Selesai (100%)** | Diselesaikan `2026-11-08` |
| **Fase 4 — Pengujian & Mobile UX** | `T-023` s/d `T-026`: 36 Sub-tes Otomatis, Mobile Field Cards Android, Review & Lessons Learned | **Selesai (100%)** | Diselesaikan `2026-11-08` |
| **Fase 5 — Fitur Modern & Cloud Serverless** | Lupa Sandi OTP Email, Mode Siang/Malam, `+ Pelanggan` Mobile, `Dockerfile`, TLS TiDB Cloud, & `PdoSessionHandler` Multi-Instance Vercel | **Selesai (100%)** | Diselesaikan `2026-11-10` |
| **Fase 6 — Rencana Pengembangan Lanjutan (v2.0)** | Integrasi MikroTik RouterOS API (*auto-isolir*), Webhook Payment Gateway QRIS Dinamis, & Notifikasi WhatsApp Gateway Terjadwal | **Terencana (Next)** | Peta jalan pengembangan masa depan |

---

## Project Memory & Development History

Sebagai proyek rekayasa perangkat lunak yang terdokumentasi penuh, Rengganis Net menyimpan seluruh **memori keputusan teknis** dan **riwayat evolusi pengembangan** langsung di dalam repositori:

### 1. Memori Keputusan Arsitektur (Architecture Decision Records)
- **`ADR-001` (Platform Web Responsif + Web Bluetooth):** Dipilih agar kasir & teknisi cukup membuka peramban Chromium Android tanpa kompilasi APK terpisah.
- **`ADR-002` (Tailwind CSS + Vanilla JS + html2canvas):** Menjamin antarmuka *lightweight* cepat dimuat pada ponsel kelas menengah di lapangan tanpa *build step* SPA yang berat.
- **`ADR-003` (PHP 8.4 Native + PDO Prepared Statements):** Eksekusi kueri langsung dengan proteksi anti-SQL Injection dan dukungan transaksi atomik `COMMIT/ROLLBACK`.
- **`ADR-004` (Sesi PHP + Bcrypt + PdoSessionHandler):** Berevolusi dari sesi file lokal menjadi sesi persisten berbasis tabel `sessions` di TiDB Cloud agar kompatibel dengan instans *serverless* Vercel.
- **`ADR-005` (Deployment Hybrid Laragon / Docker / Vercel):** Dapat dijalankan offline di intranet Mini PC/Laragon maupun online di Vercel Container + TiDB Cloud.
- **`ADR-006` (Suite Pengujian Terpadu Mandiri):** Menguji seluruh 12 kriteria kebutuhan PRD secara langsung melalui satu perintah CLI tanpa ketergantungan PHPUnit/Composer.

### 2. Kendali Risiko Operasional Mutlak
- **R1 — Pencegahan Tagihan Fiktif & Tagihan Ganda:** Pelanggan berstatus `cuti` dikecualikan di level kueri dan dibentengi `UNIQUE KEY unique_customer_period` (`SQLSTATE 23000`).
- **R2 — Kejelasan Pembayaran WhatsApp:** Setiap pesan tagihan wajib menyertakan 2 opsi terstruktur (Transfer/QRIS Online & Instruksi Tunai Pas Offline).
- **R3 — Ketahanan Cetak Lapangan Anti-Hang:** Fragmentasi *chunk* 100 byte + jeda 25ms pada GATT BLE agar struk tidak terpotong, disertai fallback cetak browser dan PNG apabila Bluetooth terputus.

### 3. Riwayat Proses Pembuatan Web (Kronologi Lengkap)

| Tanggal | Tonggak / Cabang | Ringkasan Perubahan & Hasil |
|---|---|---|
| `2026-10-25` | **Inisiasi & `T-001`** (`chore/T-001-repo-audit`) | Penyusunan `SPEC.json` & 16 dokumen proyek; audit repositori awal & dukungan `getenv()`. |
| `2026-11-03` | **`T-002` s/d `T-010`** (`feat/T-002` .. `T-010`) | Penguatan RBAC 3 role + CSRF, audit FK 6 tabel, CRUD pelanggan & validasi WA, audit log cuti, Batch Billing `INV/YYYYMM/XXXX`, skip cuti mutlak, idempotensi, reaktivasi cuti, & manajemen paket. |
| `2026-11-08` | **`T-011` s/d `T-022`** (`feat/T-011` .. `T-022`) | Pencarian cepat, template WA Dual-Option & kuitansi, pelunasan atomik, modal struk, driver Bluetooth ESC/POS, fallback browser & PNG 3x Retina, dasbor omzet, laporan rentang tanggal, ekspor CSV/Excel, & pengaturan profil + live simulator 58mm. |
| `2026-11-08` | **`T-023` s/d `T-026`** (`test/T-023` .. `docs/T-026`) | Suite 12 kriteria (36/36 PASS), kartu responsif mobile Android, penyusunan `README.md`, `REVIEW.md`, dan `LESSONS.md`. |
| `2026-11-08` | **Pembaruan UI & Auth Modern** (`feat/forgot-password-email-otp`, `feat/dark-mode-theme-toggle`, `fix/mobile-add-customer-button`) | Penambahan halaman Lupa Sandi OTP Email (`forgot-password.php`), saklar tema Mode Siang/Malam pada bilah atas, & tombol cepat `+ Pelanggan` responsif di ponsel. |
| `2026-11-09` | **Kontainerisasi & Cloud DB** (`Dockerfile`, `config/database.php`) | Penambahan `Dockerfile` PHP 8.4 Apache dan dukungan sertifikat TLS untuk koneksi **TiDB Cloud Serverless**. |
| `2026-11-10` | **Audit & Fix Sesi Vercel** (`fix/vercel-session-persistence`) | Mengatasi *session drop* antar menu di Vercel dengan membangun `PdoSessionHandler` (`includes/session.php`), deteksi `HTTP_X_FORWARDED_PROTO`, & `session_write_close()`. |
| `2026-12-02` | **GitHub Showcase & Dokumentasi Visual** (`docs/github-showcase-readme`) | Pengambilan 12 tangkapan layar aplikasi nyata, penambahan diagram Mermaid Alur & Arsitektur Sistem, Roadmap, serta Project Memory di `README.md`. |

---

## Documentation

### Dokumentasi Pendukung

Tautan lengkap ke seluruh dokumen teknis, arsitektur, dan pelacakan proyek pada direktori `docs/` dan root repositori:

| Dokumen | Fungsi Utama |
|---|---|
| [SPEC.json](SPEC.json) | Sumber kebenaran tunggal (*Single Source of Truth*) spesifikasi sistem |
| [AGENTS.md](AGENTS.md) | Panduan instruksi kerja cepat agen AI coding di setiap sesi |
| [database/schema.sql](database/schema.sql) | Skema SQL 6 tabel relasional MySQL / TiDB Cloud dan data awal |
| [Dockerfile](Dockerfile) | Resep kontainer PHP 8.4 Apache untuk deployment cloud / Vercel |
| [docs/PRD.md](docs/PRD.md) | Kebutuhan produk, persona pengguna, dan *acceptance criteria* fitur F1–F6 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Arsitektur web SSR, skema basis data, dan diagram sistem |
| [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md) | Token desain warna Navy & Amber, tipografi, dan panduan aksesibilitas |
| [docs/SECURITY.md](docs/SECURITY.md) | Model ancaman, hak akses multi-role, dan checklist OWASP Top 10:2025 |
| [docs/CODE_STYLE.md](docs/CODE_STYLE.md) | Standar penulisan kode PHP, konvensi penamaan, dan pola terlarang |
| [docs/TESTING.md](docs/TESTING.md) | Rencana pengujian, checklist uji manual, dan *Definition of Done* |
| [docs/EVALS.md](docs/EVALS.md) | Gerbang evaluasi kelayakan kode otomatis yang dapat dicek mesin |
| [docs/WORKFLOW.md](docs/WORKFLOW.md) | Alur kerja branching git, sesi kerja, dan aturan Pull Request |
| [docs/GUARDRAILS.md](docs/GUARDRAILS.md) | Batasan mutlak keselamatan kode dan kebijakan keamanan agen |
| [docs/TASKS.md](docs/TASKS.md) | Daftar 26 task bertahap dari audit awal hingga penyempurnaan rilis |
| [docs/PROGRESS.md](docs/PROGRESS.md) | Catatan pelacak status pekerjaan yang diperbarui setiap sesi |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Catatan keputusan arsitektur (`ADR-001` s/d `ADR-006`) dan pilihan didelegasikan |
| [docs/REVIEW.md](docs/REVIEW.md) | Daftar periksa peninjauan kode mandiri dan pengesahan *Capstone Sign-off* |
| [docs/LESSONS.md](docs/LESSONS.md) | Refleksi kendala teknis riil dan pelajaran penting pengembangan |

---

## Contributing

Pengembangan sistem Rengganis Net mengikuti alur kerja terstruktur:
1. Ikuti panduan branching dan PR pada [docs/WORKFLOW.md](docs/WORKFLOW.md) (`feat/T-nnn-nama`, `fix/...`, atau `docs/...`).
2. Patuhi konvensi penulisan kode pada [docs/CODE_STYLE.md](docs/CODE_STYLE.md) (PDO prepared statements, CSRF, dan escaping output).
3. Jalankan `php tests/test_all_requirements.php` dan `python kit/tools/validate.py --root . --strict` hingga bernilai **100% PASS** sebelum mengajukan perubahan.
4. Agen AI yang membantu pengembangan wajib mematuhi [AGENTS.md](AGENTS.md) dan [docs/GUARDRAILS.md](docs/GUARDRAILS.md).

---

## AI Usage Disclosure

Proyek tugas akhir ini dirancang dan dikembangkan bersama asisten kecerdasan buatan (AI) **Antigravity / Gemini**. Seluruh keputusan arsitektur, pengendalian risiko operasional lapangan, perancangan basis data, serta implementasi kode ditinjau secara kritis dan diverifikasi langsung oleh penulis. Paket spesifikasi awal dihasilkan dari `SPEC.json` guna menjaga keselarasan antara dokumen dan implementasi kode.

---

## Status

Seluruh **26 task utama (`T-001`–`T-026`)**, pembaruan UI **Mode Siang/Malam**, **Lupa Sandi OTP Email**, tombol mobile **`+ Pelanggan`**, kontainerisasi **Docker**, serta persistensi sesi basis data **Vercel + TiDB Cloud (`PdoSessionHandler`)** berstatus **Selesai 100% (Production-Ready)**. Hasil pengujian terbaru: `php tests/test_all_requirements.php` **12/12 Kriteria (36/36 Sub-tes PASS)** dan `python kit/tools/validate.py --root . --strict` **21 PASS, 0 FAIL, 0 WARN**. Rincian lengkap log pengembangan tersedia pada [docs/PROGRESS.md](docs/PROGRESS.md).
