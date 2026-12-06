# Fashion Pre-Order

> Platform e-commerce fashion berbasis Laravel untuk **pre-order** & **custom order** — belanja fashion dengan ukuran pas dan desain sesuai keinginan, lengkap dengan panel admin multi-role (Admin & Super Admin), analitik penjualan interaktif, pembayaran online (Midtrans), login sosial (Google/GitHub), dan integrasi WhatsApp.

![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.x-06B6D4?logo=tailwindcss&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-3.x-8BC0D0?logo=alpinedotjs&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-4.x-FF6384?logo=chartdotjs&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Tentang Project

**Fashion Pre-Order** adalah aplikasi web toko fashion yang memungkinkan pelanggan untuk:

- Menjelajahi katalog produk & koleksi fashion
- Membeli produk ready-stock, melakukan **pre-order**, atau mengajukan **custom order** dalam satu halaman produk
- Custom order dengan upload gambar referensi, pilihan ukuran, dan deskripsi desain
- Berbelanja via keranjang dan checkout (ongkir, pajak 11%, gratis ongkir)
- Membayar via **Midtrans** (bank transfer, kartu kredit, e-wallet) atau transfer manual
- Memantau **status & tracking pesanan** (timeline)
- Login cepat via **Google / GitHub**
- Menghubungi toko langsung via **WhatsApp**

Admin memiliki panel lengkap (multi-role: **Admin** & **Super Admin**) untuk mengelola produk, kategori, koleksi, pesanan, pre-order, custom order, stok, pembayaran, galeri, testimoni, pesan kontak, laporan, serta **analitik penjualan interaktif**.

---

## ✨ Fitur

### 🛍️ Frontend (Customer)
- **Home** — hero, keunggulan, kategori, produk unggulan, koleksi unggulan, produk terbaru, galeri, testimoni, social proof, newsletter
- **Katalog Produk** — pencarian, filter kategori, sorting (terbaru/harga/nama), pagination
- **Detail Produk** — galeri gambar + thumbnail, **3 mode pembelian (Beli / Pre-Order / Custom)**, pemilih ukuran dengan info stok & harga per ukuran, indikator stok, produk terkait
- **Koleksi** — daftar & detail koleksi beserta produknya
- **Galeri** — grid gambar dengan lightbox
- **Pre-Order** — form pre-order (ukuran, kuantitas, alamat, telepon, catatan) + halaman sukses
- **Custom Order** — form custom (ukuran, kuantitas, deskripsi, upload gambar referensi max 2MB, alamat, telepon) + halaman sukses
- **Keranjang** — mini cart di header + halaman keranjang penuh dengan update qty & hapus item
- **Checkout** — alamat pengiriman, metode pengiriman (standar/express/same day), metode pembayaran, catatan, ringkasan (subtotal, ongkir, pajak 11%, total)
- **Pembayaran** — Midtrans Snap + upload bukti transfer manual
- **Akun Customer** — profil (info pribadi, alamat, ubah password), pesanan saya (tab: reguler, pre-order, custom order), detail pesanan, tracking pesanan (timeline status)
- **Autentikasi** — login, register, lupa & reset password, **social login Google & GitHub**
- **Halaman Statis** — Tentang Kami, Kontak (form), Kebijakan Privasi, Syarat & Ketentuan
- **WhatsApp Floating Button**

### 🔧 Admin Panel
- **Dashboard** — 6 stat card (pesanan, revenue, P.O pending, produk, pelanggan, selesai), 2 chart (penjualan & jumlah terjual 30 hari), pesanan terbaru, produk terlaris
- **Analitik** — KPI (visitors, conversion, AOV, retention), sales trends, quantity sold, category performance (doughnut), customer demographics, order stats, payment methods
- **Analisis Chart Interaktif** — filter tahun/bulan/periode (7–365 hari), **zoom & pan**, **fullscreen**, **export PNG**, summary cards (total/avg/highest)
- **Manajemen Produk** — CRUD + SKU auto-generate, koleksi, is_featured, **sizes pivot (stock, min_stock, price per ukuran)**, multi-image upload, hapus gambar
- **Manajemen Stok** — update stok per produk & terpusat, indikator "Stok Aman"/"Stok Rendah" berdasarkan `min_stock`
- **Manajemen Pre-Order** — daftar + filter, proses (status: pending → processing → production → shipped → completed/cancelled, estimasi selesai, catatan admin), detail
- **Manajemen Custom Order** — daftar + filter, proses (status: pending → review → design → production → shipped → completed/cancelled, `price_quote`, estimasi selesai, catatan), detail
- **Manajemen Kategori** — CRUD + hierarki parent category + status aktif
- **Manajemen Koleksi** — CRUD + upload gambar + status aktif
- **Manajemen Galeri** — CRUD + title, category, order, description, status
- **Manajemen Testimoni** — CRUD + nama, email, avatar, rating (1–5), konten, status aktif
- **Manajemen Pesan Kontak** — daftar + filter status/search, detail + balas via email
- **Manajemen Pembayaran** — verifikasi & refund
- **Laporan** — Laporan Pesanan (filter tanggal), Laporan Penjualan (filter tahun/bulan, chart + top products + per kategori), Laporan Stok (dengan **low stock alert**)
- **Pencarian Global** — cari di Products, Orders, Users, Messages sekaligus
- **Help Center** — Panduan Admin, Panduan Super Admin, FAQ, panduan Midtrans

### 👑 Super Admin (akses tambahan)
- **Manajemen User** — tambah/edit/hapus user, atur role (`admin`, `super_admin`, `customer`), aktif/nonaktifkan akun, reset password
- **Pengaturan Sistem** — informasi toko, zona waktu, mata uang
- **Pengaturan Pembayaran** — konfigurasi Midtrans (Server Key, Client Key, mode sandbox), aktif/nonaktifkan, atur metode pembayaran
- **Pengaturan Pengiriman** — metode & biaya pengiriman
- **Laporan & Analitik** — akses penuh + export CSV

---

## 👥 Role & Hak Akses

| Role | Akses |
|---|---|
| `customer` | Frontend: belanja, pre-order, custom order, keranjang, checkout, profil, pesanan |
| `admin` | Panel admin: produk, stok, pre-order, custom order, kategori, koleksi, galeri, testimoni, pesan, pembayaran, laporan |
| `super_admin` | Semua akses admin + manajemen user + pengaturan sistem/pembayaran/pengiriman |

---

## 🛠️ Tech Stack

| Kategori | Teknologi |
|---|---|
| Backend | Laravel <!-- GANTI: mis. 11.x -->, PHP <!-- GANTI: mis. 8.2+ --> |
| Frontend | Blade + Blade Components, Tailwind CSS v4, Alpine.js |
| Build Tool | Vite |
| Chart | Chart.js + chartjs-plugin-zoom |
| Lightbox | Lightbox2 (CDN) |
| Payment Gateway | Midtrans Snap |
| Social Login | Laravel Socialite (Google, GitHub) |
| Database | MySQL <!-- GANTI jika PostgreSQL --> |
| Notifikasi | Toast (custom) + WhatsApp (wa.me) |

---

## 🧩 Blade Components

Project ini memiliki *design system* berbasis Blade Components yang reusable:

### Form Components
`x-form.input`, `x-form.textarea`, `x-form.select`, `x-form.checkbox`, `x-form.radio` — semua mendukung `old()`, `$errors`, `required`, `disabled`, `readonly`, `autofocus`, `hint`.

### UI Components
`x-ui.button`, `x-ui.badge`, `x-ui.card`, `x-ui.dropdown`, `x-ui.modal`, `x-ui.loader`, `x-ui.toast`, `x-ui.pagination`, `x-ui.filters`.

### Section Components
`x-sections.hero`, `features`, `categories-grid`, `product-grid`, `product-card`, `product-details`, `featured-collections`, `gallery-showcase`, `testimonials`, `social-proof`, `newsletter`, `cart-item`, `checkout-summary`, `pre-order-form`, `custom-order-form`, `purchase-mode-tabs`, `size-selector`.

---

## 📋 Prasyarat

- PHP >= <!-- GANTI: mis. 8.2 -->
- Composer
- Node.js >= <!-- GANTI: mis. 18 --> & npm
- MySQL / MariaDB <!-- GANTI jika PostgreSQL -->
- Akun Midtrans (opsional, untuk pembayaran online)
- OAuth App Google & GitHub (opsional, untuk social login)

---

## 🚀 Instalasi

```bash
# 1. Clone repository
git clone https://github.com/<!-- GANTI: username -->/<!-- GANTI: repo-name -->.git
cd <!-- GANTI: repo-name -->

# 2. Install dependency PHP
composer install

# 3. Salin file environment
cp .env.example .env

# 4. Generate application key
php artisan key:generate

# 5. Konfigurasi database di .env, lalu migrasi + seeder
php artisan migrate --seed

# 6. Buat symlink storage (untuk gambar produk/galeri/referensi/testimoni)
php artisan storage:link

# 7. Install dependency frontend & build
npm install
npm run dev   # atau: npm run build untuk production

# 8. Jalankan server
php artisan serve
