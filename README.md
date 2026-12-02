# Rengganis Net

> Sistem informasi manajemen operasional, penagihan WiFi bulanan bebas tagihan fiktif cuti, dan cetak struk Bluetooth ESC/POS.

[![PHP 8.4](https://img.shields.io/badge/PHP-8.4%20Native-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL / TiDB Cloud](https://img.shields.io/badge/Database-MySQL%208.0%20%7C%20TiDB%20Cloud-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Tailwind CSS](https://img.shields.io/badge/UI-Tailwind%20CSS%20%7C%20Day%2FNight-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Web Bluetooth](https://img.shields.io/badge/Hardware-Web%20Bluetooth%20ESC%2FPOS-0082FC?style=for-the-badge&logo=bluetooth&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)
[![Docker & Vercel](https://img.shields.io/badge/Deploy-Laragon%20%7C%20Docker%20%7C%20Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](Dockerfile)
[![Automated Tests](https://img.shields.io/badge/PRD%20Tests-36%2F36%20PASS%20(100%25)-10B981?style=for-the-badge&logo=checkmarx&logoColor=white)](tests/test_all_requirements.php)

---

## About

**Rengganis Net** adalah sistem informasi berbasis web untuk mendigitalisasi operasional penyedia layanan internet lokal (RT/RW Net). Sistem ini menggantikan proses penagihan manual pintu ke pintu dengan otomatisasi tagihan bulanan bebas tagihan fiktif bagi pelanggan berstatus **Cuti**, pengiriman tagihan dan kuitansi terformat via WhatsApp (Opsi Transfer/QRIS Online & Tunai Pas Offline), analitik omzet *real-time*, serta pencetakan struk fisik instan melalui printer thermal **Web Bluetooth ESC/POS** (58mm/80mm) maupun unduhan struk digital PNG. Aplikasi ini dirancang untuk tiga peran operasional: **Admin Pengelola**, **Kolektor / Kasir Lapangan**, dan **Teknisi Lapangan**.

---

## Pratinjau Antarmuka Aplikasi (Live UI Showcase)

Seluruh tangkapan layar di bawah ini diambil langsung dari aplikasi Rengganis Net yang berjalan nyata (*Neo-Skeuomorphic UI*, dukungan **Mode Siang & Malam**, serta tata letak responsif ponsel lapangan).

### 1. Autentikasi Multi-Role & Pemulihan Sandi OTP Email
<table>
  <tr>
    <td width="50%" align="center">
      <strong>Halaman Login Multi-Role & Akses Cepat</strong><br>
      <sub>Proteksi CSRF, hashing Bcrypt, serta quick-demo untuk peran Admin, Kolektor, dan Teknisi</sub>
      <br><br>
      <img src="docs/screenshots/01-login.png" alt="Tampilan Login Rengganis Net" width="100%">
    </td>
    <td width="50%" align="center">
      <strong>Lupa Kata Sandi dengan Verifikasi OTP Email</strong><br>
      <sub>Alur pemulihan akun mandiri menggunakan kode verifikasi 6 digit via email</sub>
      <br><br>
      <img src="docs/screenshots/02-forgot-password.png" alt="Tampilan Lupa Sandi OTP Email Rengganis Net" width="100%">
    </td>
  </tr>
</table>

### 2. Dasbor Analitik & Tema Siang / Malam (Day & Night Mode)
<table>
  <tr>
    <td width="50%" align="center">
      <strong>Dasbor Utama — Mode Siang (Light Mode)</strong><br>
      <sub>KPI Omzet Lunas, Piutang Tertunggak, Collection Rate, Metode Bayar, & Rekap Kasir</sub>
      <br><br>
      <img src="docs/screenshots/03-dashboard-light.png" alt="Dashboard Utama Mode Siang Rengganis Net" width="100%">
    </td>
    <td width="50%" align="center">
      <strong>Dasbor Utama — Mode Malam (Dark Mode)</strong><br>
      <sub>Pengalih tema Siang/Malam di bilah atas dengan persistensi localStorage & pencegahan FOUC</sub>
      <br><br>
      <img src="docs/screenshots/04-dashboard-dark.png" alt="Dashboard Utama Mode Malam Rengganis Net" width="100%">
    </td>
  </tr>
</table>

### 3. Manajemen Pelanggan WiFi & Mesin Penagihan Anti-Tagihan Fiktif
<table>
  <tr>
    <td width="50%" align="center">
      <strong>Database Pelanggan WiFi & Status Cuti</strong><br>
      <sub>Filter status Aktif/Cuti/Isolir, pencarian cepat, tautan WhatsApp, & audit trail status</sub>
      <br><br>
      <img src="docs/screenshots/05-customers.png" alt="Halaman Manajemen Pelanggan WiFi" width="100%">
    </td>
    <td width="50%" align="center">
      <strong>Tagihan Bulanan & Proteksi Cuti / Idempotensi</strong><br>
      <sub>Penomoran INV/YYYYMM/XXXX, pengecualian mutlak pelanggan cuti, Kirim WA, & Bayar</sub>
      <br><br>
      <img src="docs/screenshots/06-bills.png" alt="Halaman Tagihan dan Billing WiFi" width="100%">
    </td>
  </tr>
</table>

### 4. Modal Struk Thermal ESC/POS Bluetooth & Laporan Keuangan
<table>
  <tr>
    <td width="50%" align="center">
      <strong>Modal Bukti Pelunasan & Struk Thermal 58mm/80mm</strong><br>
      <sub>Cetak Bluetooth ESC/POS, fallback Cetak Browser, unduh gambar PNG, & kirim Kuitansi WA</sub>
      <br><br>
      <img src="docs/screenshots/07-receipt-modal.png" alt="Modal Struk Pembayaran Thermal ESC/POS" width="100%">
    </td>
    <td width="50%" align="center">
      <strong>Rekapitulasi Laporan Keuangan & Ekspor Excel/CSV</strong><br>
      <sub>Filter rentang tanggal & siklus bulanan, tren harian, ekspor Excel/CSV, & Cetak A4</sub>
      <br><br>
      <img src="docs/screenshots/08-reports.png" alt="Halaman Laporan Keuangan dan Audit Kas" width="100%">
    </td>
  </tr>
</table>

### 5. Pengaturan Profil Usaha (Live Simulator) & Tampilan Mobile Lapangan
<table>
  <tr>
    <td width="68%" align="center">
      <strong>Pengaturan Profil Usaha & Pratinjau Struk Real-Time 58mm</strong><br>
      <sub>Konfigurasi identitas provider, tanggal jatuh tempo, rekening transfer, & catatan kaki struk</sub>
      <br><br>
      <img src="docs/screenshots/09-settings.png" alt="Halaman Pengaturan Profil Usaha dan Simulator Struk" width="100%">
    </td>
    <td width="32%" align="center">
      <strong>Antarmuka Mobile Lapangan</strong><br>
      <sub>Responsif Android, tombol tema Siang/Malam, & tombol + Pelanggan di bilah atas</sub>
      <br><br>
      <img src="docs/screenshots/10-mobile-field.png" alt="Tampilan Mobile Android Rengganis Net" width="100%">
    </td>
  </tr>
</table>

---

## Riwayat Proses Pembuatan Web (Development Timeline)

Proyek ini dibangun secara bertahap dan terukur menggunakan alur kerja *feature-branch*, pengawasan gerbang kualitas otomatis (`EVALS.md`), serta dokumentasi arsitektur lengkap:

| Tahap / Tanggal | Tonggak Pengerjaan | Ringkasan Pencapaian Teknis |
|---|---|---|
| **Fase 0** <br><sub>25 Okt 2026</sub> | **Inisiasi, Spesifikasi & Arsitektur** | Penyusunan `SPEC.json` (*Single Source of Truth*), paket 16 dokumen teknik (`PRD.md`, `ARCHITECTURE.md`, `SECURITY.md`, `DESIGN_SYSTEM.md`), 6 *Architecture Decision Records* (`ADR-001`–`ADR-006`), dan desain skema relasional 6 tabel MySQL. |
| **Fase 1** <br><sub>25 Okt – 3 Nov 2026</sub> | **Fondasi Keamanan & Master Data** <br><sub>(`T-001` s/d `T-005`)</sub> | Audit repositori, otentikasi `password_hash` Bcrypt & RBAC 3 peran + proteksi CSRF (HTTP 403), audit skema & indeks relasional, CRUD pelanggan + validasi nomor WhatsApp `08xx`/`628xx` & IPv4, serta pencatatan audit perubahan status ke tabel `status_logs`. |
| **Fase 2** <br><sub>3 – 8 Nov 2026</sub> | **Batch Billing Cerdas & Integrasi WhatsApp** <br><sub>(`T-006` s/d `T-013`)</sub> | Mesin penagihan bulanan `INV/YYYYMM/XXXX` berbasis transaksi, **Kendali R1 (Nol Tagihan Fiktif Cuti)**, idempotensi anti-dobel (`SQLSTATE 23000`), reaktivasi cuti otomatis terbit tagihan bulan berjalan, manajemen paket WiFi, pencarian cepat multi-kriteria, dan pesan WhatsApp Dual-Option (**Kendali R2**) + kuitansi pelunasan. |
| **Fase 3** <br><sub>8 Nov 2026</sub> | **Pelunasan, Bluetooth ESC/POS & Analitik** <br><sub>(`T-014` s/d `T-022`)</sub> | Pelunasan multi-metode atomik anti-dobel, desain modal struk digital & thermal 58mm/80mm, driver Web Bluetooth API (fragmentasi *chunk* 100 byte), fallback `@media print` + reconnect anti-hang (**Kendali R3**), unduh struk PNG 3x Retina (`html2canvas` & Canvas 2D), dasbor omzet & *collection rate*, laporan keuangan + ekspor CSV/Excel BOM UTF-8, serta pengaturan profil usaha & simulator live struk. |
| **Fase 4** <br><sub>8 Nov 2026</sub> | **Pengujian Otomatis, Mobile UX & Capstone** <br><sub>(`T-023` s/d `T-026`)</sub> | Restrukturisasi pengujian otomatis 12 kelompok kriteria PRD (**36/36 sub-tes PASS**), antarmuka kartu mobile Android (*touch target* >= 44px, kontras tinggi di luar ruangan), serta pengesahan `REVIEW.md` dan `LESSONS.md`. |
| **Fase 5** <br><sub>8 – 10 Nov 2026</sub> | **Pembaruan Fitur Modern & Cloud Serverless** <br><sub>(Pasca-Capstone)</sub> | Penambahan fitur **Lupa Sandi OTP Email** (`forgot-password.php`), **Mode Siang & Malam (Dark Mode Toggle)** di bilah atas, tombol cepat **`+ Pelanggan`** di tampilan HP, kontainerisasi **`Dockerfile`** PHP 8.4 Apache, integrasi TLS/SSL **TiDB Cloud**, dan implementasi **`PdoSessionHandler`** (`includes/session.php`) agar sesi login tetap persisten pada arsitektur *stateless* multi-instance Vercel. |

---

## Features

Seluruh 6 fitur utama (`F1`–`F6`) beserta 3 kendali risiko mutlak (`R1`–`R3`) dan pembaruan operasional terbaru telah selesai diimplementasikan dan terverifikasi:

- **F1 - Autentikasi, otorisasi multi-role & persistensi sesi cloud (must)** — *Selesai & Terverifikasi*
  - Kontrol akses berbasis peran (RBAC) 3 tingkat: **Admin Pengelola**, **Kolektor/Kasir**, dan **Teknisi Lapangan**.
  - Enkripsi kata sandi `password_hash` Bcrypt, token proteksi anti-CSRF pada seluruh form & AJAX API, serta penolakan sisi server HTTP `403 Forbidden`.
  - Fitur pemulihan kata sandi mandiri menggunakan kode **OTP 6-digit via Email** (`forgot-password.php`).
  - Penyimpanan sesi persisten berbasis basis data (`PdoSessionHandler` di `includes/session.php`) dengan deteksi *reverse proxy HTTPS* agar login tetap stabil di server lokal maupun deployment *serverless* multi-instance (**Vercel + TiDB Cloud**).
- **F2 - Kelola data pelanggan dan status layanan (must)** — *Selesai & Terverifikasi*
  - Manajemen master pelanggan (kode otomatis `RNG-XXX`, nama, kontak, alamat, paket bandwidth, IPv4 statis).
  - Tiga status siklus langganan: `aktif`, `cuti` (libur sementara), dan `isolir` (nonaktif tunggakan).
  - Validasi nomor WhatsApp Indonesia (`08xx` / `628xx`) terhubung tautan instan `wa.me` dan pencatatan riwayat audit ke `status_logs`.
  - Pencarian cepat multi-parameter, tombol cepat `+ Pelanggan` responsif di desktop maupun HP, serta tampilan dwimode (*Desktop Table* & *Mobile Field Cards*).
- **F3 - Pembuatan tagihan bulanan otomatis (must)** — *Selesai & Terverifikasi*
  - Mesin *batch billing* bulanan berformat nomor invoice resmi `INV/YYYYMM/XXXX` dengan tanggal jatuh tempo dinamis.
  - **Kendali Risiko R1 (0 Tagihan Fiktif):** Pelanggan berstatus `cuti` dikecualikan secara mutlak dari penerbitan tagihan baru.
  - **Idempotensi Penuh:** Proteksi aplikasi + constraint database `(customer_id, period_month, period_year)` (`SQLSTATE 23000`) mencegah tagihan ganda.
  - **Reaktivasi Cuti:** Mengaktifkan kembali pelanggan cuti otomatis menerbitkan tagihan bulan berjalan.
- **F4 - Notifikasi tagihan dan pembayaran WhatsApp (must)** — *Selesai & Terverifikasi*
  - **Kendali Risiko R2 (Dual-Option):** Template pesan WhatsApp memuat rincian tagihan, **Opsi 1 Transfer/QRIS Online**, dan **Opsi 2 Tunai Pas Offline**.
  - Tombol kirim sekali-klik langsung ke WhatsApp Web / aplikasi seluler, serta template **Kuitansi Pelunasan Sah** setelah pembayaran terverifikasi.
- **F5 - Pencatatan pelunasan dan cetak struk Bluetooth (must)** — *Selesai & Terverifikasi*
  - Pelunasan multi-metode atomik (Tunai, Transfer Bank, QRIS, Dompet Digital) lengkap dengan stempel waktu & identitas kasir.
  - Modal struk modern dengan pratinjau kartu digital dan kertas thermal 58mm/80mm.
  - Driver **Web Bluetooth ESC/POS** bawaan dengan *chunked transmission* (100 bytes) untuk printer thermal portabel.
  - **Kendali Risiko R3 (Anti-Hang & Fallback):** Tombol sambung ulang (*reconnect*), fallback cetak browser `@media print`, dan unduh gambar struk PNG resolusi 3x Retina (`html2canvas` & Canvas 2D).
- **F6 - Laporan keuangan, analitik & ekspor data (should)** — *Selesai & Terverifikasi*
  - Dasbor analitik *real-time*: total omzet, sisa tunggakan, persentase tertagih (*collection rate*), ringkasan saluran pembayaran, dan kinerja kolektor.
  - Filter laporan rentang tanggal kustom (*date range*) & siklus bulanan, filter metode/kolektor, cetak laporan fisik A4 tersinkronisasi, dan ekspor ke **CSV / Microsoft Excel** (`.xls`) lengkap dengan ringkasan KPI & Grand Total.
  - Antarmuka mendukung **Mode Siang & Mode Malam (Day/Night Theme Toggle)** dengan optimalisasi kontras tinggi di lapangan.

---

## Tech Stack

Sistem Rengganis Net dibangun dengan tumpukan teknologi ringan, cepat, dan siap produksi:

- **Backend:** PHP 8.4 Native dengan PDO MySQL, database-backed session handler (`PdoSessionHandler`), dan `password_hash` Bcrypt.
- **Database:** MySQL 8.0 / TiDB Cloud Serverless (skema relasional 6 tabel utama: `users`, `packages`, `customers`, `bills`, `status_logs`, `settings`, ditambah tabel pendukung `sessions`).
- **Frontend:** Tailwind CSS (Play CDN dengan dukungan `darkMode: 'class'`), Neo-Skeuomorphic Modern UI, Vanilla JavaScript ES6+, FontAwesome 6, Google Fonts (*Plus Jakarta Sans* & *JetBrains Mono*), dan `html2canvas`.
- **Integrasi Hardware:** Web Bluetooth API (GATT Service ESC/POS) untuk printer thermal mini 58mm & 80mm.
- **Lingkungan Server & Deployment:** Laragon Apache / PHP Built-in Server / Docker (`Dockerfile` PHP 8.4 Apache) / Vercel Container Runtime & Linux VPS.
- **Kata Kunci Stack:** `PHP`, `MySQL`, `Tailwind CSS`, `Web Bluetooth ESC/POS`, `Laragon`.

---

## Getting Started

Langkah-langkah menjalankan proyek di mesin lokal (Laragon / Windows / Linux) maupun deployment cloud:

1. **Prasyarat Sistem:**
   - PHP 8.4 (atau PHP 8.1+) dengan ekstensi `pdo_mysql` aktif.
   - MySQL 8.0, MariaDB, atau klaster **TiDB Cloud** (dapat menggunakan paket Laragon di Windows).
   - Peramban modern berbasis Chromium (Google Chrome / Microsoft Edge) untuk fitur cetak **Web Bluetooth ESC/POS**.

2. **Kloning Repositori:**
   ```powershell
   git clone https://github.com/sipolislam/rengganis-net.git
   cd rengganis.net
   ```

3. **Instalasi / Cek Runtime:**
   ```powershell
   php -v
   ```

4. **Konfigurasi Lingkungan (`.env`):**
   Salin `.env.example` menjadi `.env` (atau atur *Environment Variables* di Vercel/Docker):
   ```powershell
   Copy-Item .env.example .env
   ```
   Sesuaikan kredensial koneksi basis data (lokal maupun TiDB Cloud TLS):
   ```env
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_NAME=rengganis_net
   DB_USER=root
   DB_PASS=
   # Opsional untuk TiDB Cloud Serverless:
   # DB_SSL_MODE=required
   ```

5. **Inisialisasi Database:**
   Buat database dan impor skema beserta data awal ke MySQL / TiDB Cloud:
   ```powershell
   mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS rengganis_net CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   mysql -u root -p rengganis_net < database/schema.sql
   ```
   *(Tabel `sessions` akan dibuat secara otomatis oleh `includes/session.php` saat aplikasi pertama kali diakses).*

6. **Menjalankan Server Pengembangan:**
   ```powershell
   php -S 127.0.0.1:8080
   ```
   Atau letakkan proyek pada `D:\laragon\www\rengganis.net` dan akses melalui `http://localhost/rengganis.net/` atau `http://127.0.0.1:8080`.

7. **Kredensial Masuk Awal (Default Accounts):**
   - **Admin Pengelola:** Username: `admin` | Password: `admin123`
   - **Kolektor / Kasir:** Username: `kolektor` | Password: `kolektor123`
   - **Teknisi Lapangan:** Username: `teknisi` | Password: `teknisi123`

---

## Scripts and Commands

Daftar perintah resmi proyek yang berlaku identik di seluruh panduan agen, pengujian, dan CI:

| Perintah | Fungsi | Keterangan |
|---|---|---|
| `php -v` | Instal / Cek Runtime | Memastikan ketersediaan lingkungan runtime PHP pada mesin |
| `php -l index.php` | Validasi Sintaks (Lint) | Memeriksa apakah ada galat sintaks pada berkas PHP utama |
| `php tests/test_all_requirements.php` | Pengujian Kebutuhan (Test) | Menjalankan seluruh 12 kelompok pengujian fungsional otomatis (36 sub-pengujian) |
| `php -v` | Verifikasi Build | Memastikan lingkungan siap rilis tanpa proses kompilasi SPA |
| `php -S 127.0.0.1:8080` | Server Pengembangan (Dev) | Menjalankan web server lokal mandiri untuk pengujian |

---

## Project Structure

```text
rengganis.net/
├── .github/                  # Workflow GitHub Actions CI & template Pull Request
├── api/                      # Endpoint REST internal untuk permintaan AJAX
│   ├── auth.php              # API autentikasi dan pemulihan OTP email
│   ├── bills.php             # API bayar tagihan, WhatsApp template, & pratinjau struk
│   ├── customers.php         # API pembaruan status langganan dan audit log
│   ├── dashboard.php         # API agregasi metrik omzet dan collection rate
│   └── packages.php          # API varian paket layanan bandwidth
├── assets/                   # Berkas statis frontend
│   ├── css/                  # custom.css (Neo-Skeuomorphic, Dark Mode, print @media)
│   └── js/                   # Driver Bluetooth ESC/POS (bluetooth-print.js) & logika app.js
├── config/                   # Konfigurasi koneksi PDO MySQL & TLS TiDB Cloud (database.php)
├── database/                 # Skema basis data 6 tabel dan data benih (schema.sql)
├── docs/                     # 14 dokumen spesifikasi, arsitektur, & tangkapan layar
│   └── screenshots/          # Galeri tangkapan layar antarmuka aplikasi (UI Showcase)
├── includes/                 # Modul bersama (auth RBAC, session DB handler, helpers, header, footer)
├── kit/                      # Alat validator spesifikasi proyek (validate.py)
├── tests/                    # Skrip verifikasi otomatis 12 kriteria kebutuhan (test_all_requirements.php)
├── bills.php                 # Antarmuka penagihan bulanan, pencarian invoice, & aksi pelunasan
├── customers.php             # Antarmuka manajemen pelanggan, filter paket, & audit status cuti
├── Dockerfile                # Konfigurasi kontainer PHP 8.4 Apache untuk cloud deployment
├── forgot-password.php       # Halaman pemulihan kata sandi via OTP Email
├── index.php                 # Dasbor analitik omzet, collection rate, & ringkasan kasir
├── login.php                 # Halaman autentikasi masuk multi-role berproteksi CSRF
├── logout.php                # Skrip penutup & pembersihan sesi database
├── packages.php              # Antarmuka manajemen paket bandwidth WiFi dan tarif
├── print-report.php          # Pratinjau cetak fisik laporan keuangan tersinkronisasi
├── reports.php               # Antarmuka laporan keuangan, filter tanggal, & ekspor CSV/Excel
├── settings.php              # Pengaturan identitas usaha, due date, & simulator struk 58mm
├── users.php                 # Antarmuka manajemen akun pengguna & peran (Admin only)
├── AGENTS.md                 # Panduan kerja agen AI saat berkolaborasi di repositori
├── README.md                 # Dokumentasi utama repositori proyek ini
└── SPEC.json                 # Sumber kebenaran tunggal (Single Source of Truth)
```

---

## Documentation

Tautan lengkap ke seluruh dokumen proyek pada folder `docs/` dan root:

| Dokumen | Fungsi Utama |
|---|---|
| [SPEC.json](SPEC.json) | Sumber kebenaran tunggal (*Single Source of Truth*) spesifikasi sistem |
| [AGENTS.md](AGENTS.md) | Panduan instruksi kerja cepat agen AI coding di setiap sesi |
| [docs/PRD.md](docs/PRD.md) | Kebutuhan produk, persona pengguna, dan *acceptance criteria* fitur F1–F6 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Arsitektur web SSR, skema 6 tabel database, dan diagram sistem |
| [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md) | Token desain warna Navy & Amber, tipografi, dan panduan aksesibilitas |
| [docs/SECURITY.md](docs/SECURITY.md) | Model ancaman, hak akses multi-role, dan checklist OWASP Top 10 |
| [docs/CODE_STYLE.md](docs/CODE_STYLE.md) | Standar penulisan kode PHP, konvensi penamaan, dan pola terlarang |
| [docs/TESTING.md](docs/TESTING.md) | Rencana pengujian, checklist manual, dan *Definition of Done* |
| [docs/EVALS.md](docs/EVALS.md) | Gerbang evaluasi kelayakan kode yang dapat dicek mesin |
| [docs/WORKFLOW.md](docs/WORKFLOW.md) | Alur kerja branching git, sesi kerja, dan aturan Pull Request |
| [docs/GUARDRAILS.md](docs/GUARDRAILS.md) | Batasan mutlak keselamatan kode dan kebijakan keamanan agen |
| [docs/TASKS.md](docs/TASKS.md) | Daftar 26 task bertahap dari audit hingga penyempurnaan rilis |
| [docs/PROGRESS.md](docs/PROGRESS.md) | Catatan pelacak status pekerjaan dan riwayat sesi pengembangan |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Catatan keputusan arsitektur (`ADR-001` s/d `ADR-006`) dan usulan asisten |
| [docs/REVIEW.md](docs/REVIEW.md) | Daftar periksa peninjauan kode mandiri dan pengesahan rilis capstone |
| [docs/LESSONS.md](docs/LESSONS.md) | Refleksi kendala teknis riil dan pelajaran penting pengembangan |

---

## Contributing

Pengembangan sistem Rengganis Net mengikuti alur kerja yang teratur:
1. Ikuti panduan cabang pada [docs/WORKFLOW.md](docs/WORKFLOW.md) (`feat/T-nnn-nama-singkat`, `fix/...`, atau `docs/...`).
2. Tulis kode yang rapi sesuai standar [docs/CODE_STYLE.md](docs/CODE_STYLE.md).
3. Pastikan seluruh pengujian otomatis pada [docs/EVALS.md](docs/EVALS.md) (`php tests/test_all_requirements.php`) bernilai **100% PASS** sebelum mengajukan Pull Request.
4. Agen AI yang membantu pengkodean wajib membaca dan mematuhi panduan [AGENTS.md](AGENTS.md) dan [docs/GUARDRAILS.md](docs/GUARDRAILS.md).

---

## AI Usage Disclosure

Proyek tugas akhir ini dirancang dan dikembangkan dengan bantuan alat kecerdasan buatan (AI) Antigravity / Gemini. Seluruh keputusan arsitektur, pemilihan logika bisnis, pengendalian risiko operasional, dan pengkodean ditinjau secara kritis dan dipahami sepenuhnya oleh penulis. Paket dokumen spesifikasi awal dihasilkan dari `SPEC.json` untuk menjamin konsistensi dokumentasi teknis dan integritas sistem.

---

## Status

Seluruh **26 task utama (`T-001` hingga `T-026`)**, penyempurnaan antarmuka **Mode Siang/Malam**, pemulihan sandi **OTP Email**, optimalisasi tombol mobile lapangan **`+ Pelanggan`**, kontainerisasi **Docker**, serta persistensi sesi basis data **Vercel + TiDB Cloud (`PdoSessionHandler`)** telah selesai 100% dan terverifikasi. Pengujian otomatis `php tests/test_all_requirements.php` menghasilkan **100% PASS** (12/12 kriteria PRD & 36/36 sub-pengujian sukses) dan validasi spesifikasi `kit/tools/validate.py` bersih (**21 PASS, 0 FAIL, 0 WARN**). Rincian lengkap riwayat sesi pengerjaan dapat dilihat pada [docs/PROGRESS.md](docs/PROGRESS.md).
