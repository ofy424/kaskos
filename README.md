# KasKos

KasKos membantu penghuni hunian mencatat pemasukan, pengeluaran, saldo, dan iuran bulanan dalam satu dashboard.

**Demo langsung:** [Buka KasKos di GitHub Pages](https://ofy424.github.io/kaskos/?demo=1)<br>
**Showcase:** [Lihat gambar showcase](docs/showcase-promo.jpg) · [Lihat CTA demo](docs/demo-button.png)

![Showcase KasKos](docs/showcase-promo.jpg)
[![Live Demo Interaktif KasKos](docs/demo-button.png)](https://ofy424.github.io/kaskos/)

## Akun demo

- Username: `admin.demo`
- Password: `123456`

Demo memakai data simulasi di `localStorage` browser. Perubahan data hanya tersimpan di browser yang sedang digunakan; demo tidak mengakses backend maupun database produksi. Pada halaman login, pilih **Isi Otomatis Akun Demo** untuk mengisi kredensial.

## Fitur

- Ringkasan saldo dan arus kas.
- Pencatatan pemasukan, pengeluaran, dan iuran penghuni.
- Pengelolaan penghuni dan kategori transaksi.
- Laporan serta ekspor CSV, Excel, dan PDF.
- Penyimpanan lokal untuk penggunaan demo.

## Teknologi

HTML, Tailwind CSS, JavaScript, Chart.js, SheetJS, jsPDF, Lucide, dan GitHub Pages.

## Menjalankan secara lokal

Jalankan server statis dari folder proyek:

```powershell
python -m http.server 8000 --directory public
```

Buka <http://localhost:8000/?demo=1>. Parameter `?demo=1` mengaktifkan mode simulasi secara eksplisit; host `*.github.io` juga selalu menjalankan mode demo. Aset menggunakan path relatif agar berfungsi pada subpath project Pages.

## Deploy ke GitHub Pages

1. Push branch `main` ke repository publik `ofy424/kaskos`.
2. Pastikan **Settings → Pages → Build and deployment → Source** menggunakan **GitHub Actions**.
3. Workflow `.github/workflows/pages.yml` mengunggah folder `public` dan menerbitkannya. Perubahan di folder tersebut akan memulai deploy otomatis.
4. Setelah workflow selesai, buka <https://ofy424.github.io/kaskos/?demo=1>.

Source Apps Script yang terkait dengan konfigurasi backend produksi sengaja tidak disertakan. Demo Pages tidak memerlukan endpoint atau token backend. Jangan menaruh rahasia di JavaScript yang dikirim ke browser.
