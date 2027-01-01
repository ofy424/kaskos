# KasKos

Aplikasi web dan Progressive Web App (PWA) untuk mencatat kas hunian, transaksi pemasukan dan pengeluaran, iuran penghuni per kamar, serta laporan arus kas dalam format CSV, Excel, dan PDF.

**Live Demo:** [ofy424.github.io/kaskos](https://ofy424.github.io/kaskos/)

![Tampilan utama KasKos pada laptop dan ponsel dalam Mode Demo](docs/images/kaskos-hero.png)

## Daftar Isi

- [Mode Demo dan Kredensial](#mode-demo-dan-kredensial)
- [Fitur Aplikasi](#fitur-aplikasi)
- [Teknologi yang Dipakai](#teknologi-yang-dipakai)
- [Struktur Proyek](#struktur-proyek)
- [Cara Menjalankan di Lokal](#cara-menjalankan-di-lokal)
- [Deploy GitHub Pages](#deploy-github-pages)
- [Keterbatasan yang Diketahui](#keterbatasan-yang-diketahui)
- [Lisensi](#lisensi)

## Mode Demo dan Kredensial

Halaman GitHub Pages berjalan dalam **Mode Demo Terisolasi** menggunakan data simulasi lokal di `localStorage` browser, tanpa terhubung ke backend atau database produksi. Klik **"Isi Otomatis Akun Demo"** pada halaman login atau masuk dengan akun berikut:

| Keterangan | Nilai |
|---|---|
| Username | `admin.demo` |
| Password | `123456` |

## Fitur Aplikasi

### 1. Beranda dan Ringkasan Kas

![Halaman Beranda KasKos pada tampilan ponsel dan desktop](docs/images/kaskos-fitur-beranda.png)

Beranda menampilkan saldo kas saat ini, total pemasukan dan pengeluaran pada bulan berjalan, serta ringkasan aktivitas terbaru. Periode laporan mengikuti bulan berjalan, termasuk saat pergantian tahun, dan diperbarui otomatis jika demo tetap terbuka. Pengguna dapat langsung berpindah ke riwayat transaksi atau laporan dari kartu pintasan.

### 2. Pencatatan dan Riwayat Transaksi

![Halaman Riwayat KasKos dengan daftar pemasukan dan pengeluaran](docs/images/kaskos-fitur-riwayat.png)

Menu **Riwayat** mencatat seluruh pemasukan dan pengeluaran lengkap dengan kategori, tanggal, nominal, metode pembayaran, dan keterangan. Pengguna dapat menambah transaksi baru melalui tombol tambah serta menyaring riwayat berdasarkan jenis atau kata kunci.

### 3. Manajemen Penghuni dan Iuran Kamar

![Halaman Penghuni KasKos dengan daftar kamar dan status pembayaran iuran](docs/images/kaskos-fitur-penghuni.png)

Menu **Penghuni** menyimpan daftar penghuni beserta nomor kamar, kontak simulasi, dan nominal iuran bulanan. Pengelola dapat memeriksa siapa yang sudah melunasi iuran bulan berjalan dan siapa yang masih memiliki tunggakan.

### 4. Laporan Grafik dan Ekspor Rekap

![Halaman Laporan KasKos dengan grafik arus kas dan tombol ekspor](docs/images/kaskos-fitur-laporan.png)

Menu **Laporan** membandingkan arus kas bulanan dalam bentuk grafik menggunakan Chart.js. Pengguna dapat menyalin ringkasan teks untuk dibagikan ke WhatsApp atau mengunduh rekap laporan ke format CSV, Excel (`.xlsx`), dan PDF.

## Teknologi yang Dipakai

- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (`public/index.html`)
- **Ikon & Grafik:** Lucide Icons, Chart.js
- **Ekspor Dokumen:** SheetJS (`xlsx`), jsPDF
- **PWA:** Web App Manifest (`public/manifest.json`) dan Service Worker (`public/sw.js`)
- **Konfigurasi Opsional:** `public/config.example.js` (kosong untuk Mode Demo)

## Struktur Proyek

```text
.
├── .github/workflows/pages.yml   # Workflow deploy folder public/ ke GitHub Pages
├── docs/
│   ├── images/                   # Gambar showcase utama dan fitur (1600x900)
│   ├── screenshots/              # Screenshot sumber Mode Demo (1440x900 & 390x844)
│   └── templates/                # Template HTML & script render PNG
├── public/
│   ├── config.example.js         # Contoh konfigurasi endpoint backend (kosong = Mode Demo)
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── index.html                # Aplikasi SPA KasKos
│   ├── manifest.json             # Web App Manifest
│   ├── mess-hero.jpg
│   └── sw.js                     # Service Worker PWA
└── .gitignore
```

## Cara Menjalankan di Lokal

Prasyarat: Python 3 (atau server statis lain seperti `npx serve`).

1. Clone repository ini:
   ```powershell
   git clone https://github.com/ofy424/kaskos.git
   cd kaskos
   ```
2. Jalankan server statis pada folder `public/`:
   ```powershell
   python -m http.server 8000 --directory public
   ```
3. Buka `http://localhost:8000/?demo=1` di browser, lalu klik **Isi Otomatis Akun Demo** dan masuk. Parameter `?demo=1` mengaktifkan mode simulasi lokal (juga aktif otomatis pada domain `*.github.io`).

## Deploy GitHub Pages

Workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml) otomatis memublikasikan folder `public/` ke GitHub Pages setiap kali ada perubahan di `public/**` pada branch `main`. Konfigurasi produksi lokal (`public/config.js` dan `Code.gs`) dikecualikan melalui `.gitignore`.

## Keterbatasan yang Diketahui

- **Belum ada test otomatis:** Repository belum memiliki unit test maupun end-to-end test; verifikasi dilakukan manual dan lewat inspeksi browser lokal.
- **Berjalan dalam Mode Demo tanpa backend:** URL dan token backend tidak disertakan pada repository publik, sehingga seluruh data demo tersimpan lokal di `localStorage` browser.
- **Ketergantungan CDN saat online:** Tailwind CSS, Chart.js, SheetJS, jsPDF, dan Lucide Icons dimuat dari CDN eksternal.

## Lisensi

Repository ini tidak menggunakan lisensi open-source (hak cipta dilindungi pemilik). Kode dan aset disediakan sebagai portofolio publik untuk keperluan peninjauan karya, bukan untuk disalin atau didistribusikan ulang tanpa izin.
