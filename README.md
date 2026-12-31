# KasKos

Kelola kas hunian dengan lebih mudah. KasKos membantu mencatat pemasukan, pengeluaran, saldo, dan iuran penghuni dalam satu aplikasi.

[![Live Demo Interaktif KasKos](docs/demo-button.png)](https://ofy424.github.io/kaskos/)

![Tampilan KasKos](docs/showcase-promo.jpg)

## Coba demo

Buka [demo KasKos](https://ofy424.github.io/kaskos/) dan masuk menggunakan akun berikut:

| Username | Password |
|---|---|
| `admin.demo` | `123456` |

Di halaman login, tekan **Isi Otomatis Akun Demo** untuk mengisi akun. Demo menggunakan data simulasi yang disimpan di browser Anda. Data tidak dikirim ke backend atau database produksi; perubahan hanya terlihat di browser tersebut.

## Yang bisa dilakukan

- **Pantau kondisi kas.** Lihat saldo, total uang masuk dan keluar, serta ringkasan aktivitas bulan berjalan.
- **Catat transaksi.** Tambahkan pemasukan atau pengeluaran beserta kategori, tanggal, nominal, metode pembayaran, dan keterangannya.
- **Kelola penghuni dan iuran.** Simpan informasi penghuni, atur iuran, dan periksa siapa yang sudah membayar atau masih memiliki tunggakan.
- **Tinjau laporan.** Bandingkan arus kas bulanan melalui grafik dan lihat transaksi terbaru.
- **Bagikan dan simpan rekap.** Salin ringkasan untuk WhatsApp atau unduh laporan dalam format CSV, Excel, dan PDF.
- **Simpan perubahan secara lokal.** Data demo tetap berada di browser yang digunakan dan tidak membutuhkan akun server.

## Menjalankan di komputer sendiri

Pastikan Python tersedia, lalu jalankan perintah berikut dari folder proyek:

```powershell
python -m http.server 8000 --directory public
```

Buka <http://localhost:8000/?demo=1>. Parameter `?demo=1` menyalakan mode simulasi. Mode demo juga aktif otomatis saat aplikasi dibuka dari `*.github.io`.

## Teknologi

HTML, JavaScript, Tailwind CSS, Chart.js, SheetJS, jsPDF, dan Lucide. GitHub Pages menyajikan aplikasi dari folder `public/`.

Demo ini berjalan tanpa backend. URL atau token untuk layanan backend tidak disediakan di konfigurasi publik; jangan menaruh rahasia di kode frontend.
