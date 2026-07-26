# Rewear.id — Modern Preloved Marketplace & Escrow System

<div align="center">

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED.svg?logo=docker&logoColor=white)
![Next.js](https://img.shields.io/badge/Frontend-Next.js%2016-000000.svg?logo=next.js&logoColor=white)
![Laravel](https://img.shields.io/badge/Backend-Laravel%2013-FF2D20.svg?logo=laravel&logoColor=white)

**Platform E-Commerce Customer-to-Customer (C2C) Modern untuk Jual Beli Pakaian Preloved Berkualitas dengan Sistem Rekber (Escrow) yang Aman**

</div>

---

## 📑 Table of Contents (Daftar Isi)

- [BAB I — Pendahuluan (Non-Teknis)](#bab-i---pendahuluan-non-teknis)
  - [1.1 Latar Belakang](#11-latar-belakang)
  - [1.2 Problem Statement](#12-problem-statement)
  - [1.3 Mengapa Proyek Ini Dibuat (Why This Project)](#13-mengapa-proyek-ini-dibuat-why-this-project)
- [BAB II — Tentang Rewear.id (Non-Teknis)](#bab-ii---tentang-rewearid-non-teknis)
  - [2.1 Deskripsi Produk & Fungsi Utama](#21-deskripsi-produk--fungsi-utama)
  - [2.2 Masalah yang Diselesaikan](#22-masalah-yang-diselesaikan)
  - [2.3 Fitur Utama (MVP)](#23-fitur-utama-mvp)
- [BAB III — Alur Sistem & Proses Bisnis (Semi-Teknis)](#bab-iii---alur-sistem--proses-bisnis-semi-teknis)
  - [3.1 Gambaran Umum Alur C2C](#31-gambaran-umum-alur-c2c)
  - [3.2 Siklus Transaksi Escrow (Rekber)](#32-siklus-transaksi-escrow-rekber)
- [BAB IV — Arsitektur Teknis (Teknis)](#bab-iv---arsitektur-teknis-teknis)
  - [4.1 Gambaran Arsitektur](#41-gambaran-arsitektur)
  - [4.2 Tech Stack Utama](#42-tech-stack-utama)
  - [4.3 Struktur Direktori Monorepo](#43-struktur-direktori-monorepo)
- [BAB V — Instalasi & Menjalankan Aplikasi (Teknis)](#bab-v---instalasi--menjalankan-aplikasi-teknis)
  - [5.1 Prasyarat](#51-prasyarat)
  - [5.2 Menjalankan Backend (Laravel)](#52-menjalankan-backend-laravel)
  - [5.3 Menjalankan Frontend (Next.js)](#53-menjalankan-frontend-nextjs)
- [BAB VI — Rencana Pengembangan / Roadmap (Non-Teknis)](#bab-vi---rencana-pengembangan--roadmap-non-teknis)
- [BAB VII — Lisensi & Kontribusi (Teknis)](#bab-vii---lisensi--kontribusi-teknis)

---

## BAB I — Pendahuluan (Non-Teknis)

### 1.1 Latar Belakang
Industri fesyen adalah salah satu penyumbang limbah terbesar di dunia. Di sisi lain, budaya *thrifting* atau jual-beli barang bekas (preloved) semakin diminati oleh kalangan muda di Indonesia karena menawarkan barang bermerek (*branded*) dengan harga terjangkau sekaligus mendukung keberlanjutan lingkungan (*sustainable fashion*). Namun, transaksi barang preloved antar individu (*Customer-to-Customer*) seringkali dihantui oleh masalah kepercayaan, penipuan, dan kondisi barang yang tidak sesuai dengan deskripsi.

### 1.2 Problem Statement
Platform marketplace umum saat ini kurang menonjolkan aspek estetik dan spesifik untuk barang fesyen preloved. Selain itu, transaksi C2C di luar platform resmi (misalnya melalui media sosial) sangat rawan penipuan karena tidak ada pihak ketiga yang menengahi pembayaran. Pembeli takut tertipu barang tidak dikirim, sedangkan penjual takut sudah mengirim barang tetapi tidak dibayar.

### 1.3 Mengapa Proyek Ini Dibuat (Why This Project)
Rewear.id dibangun sebagai solusi *middle-man* yang aman dan estetik:
1. **Sistem Rekber (Escrow)**: Memberikan keamanan finansial bagi kedua belah pihak. Dana baru akan diteruskan ke penjual setelah pembeli mengonfirmasi pesanan sesuai.
2. **Fokus pada Estetika**: Antarmuka *monochrome-premium* yang membuat barang bekas tetap terlihat bernilai tinggi dan berkelas.
3. **Pengalaman Pengguna Sederhana**: Alur *checkout* kilat yang realistis, menyingkirkan fitur-fitur kompleks yang tidak esensial untuk memfasilitasi transaksi yang cepat.

---

## BAB II — Tentang Rewear.id (Non-Teknis)

### 2.1 Deskripsi Produk & Fungsi Utama
**Rewear.id** adalah platform *e-commerce C2C* modern yang dirancang khusus untuk memfasilitasi jual beli barang preloved fesyen. Aplikasi ini menggabungkan tampilan antarmuka yang elegan dengan sistem pembayaran penengah (Escrow) yang menjamin keamanan transaksi 100%.

### 2.2 Masalah yang Diselesaikan

| Permasalahan | Solusi dari Rewear.id |
| :--- | :--- |
| **Rawan Penipuan Transaksi Online**<br>Pembeli ragu mentransfer uang langsung ke penjual anonim di internet. | **Sistem Escrow / Rekening Bersama**<br>Platform menahan dana pembayaran. Dana hanya akan dicairkan ke dompet (*wallet*) penjual setelah pembeli menerima barang dengan baik. |
| **Katalog Produk Berantakan**<br>Penjual kesulitan menampilkan produk preloved-nya secara menarik. | **Jelajah Pintar & Estetik**<br>Desain UI yang *clean* dan galeri gambar bergaya *sticky sidebar* memaksimalkan daya tarik visual dari pakaian bekas. |
| **Manajemen Penjualan Sulit**<br>Penjual C2C bingung melacak pesanan dan menghitung profit. | **Seller Dashboard Terpadu**<br>Sistem manajemen inventaris (CRUD) mandiri, simulasi pencairan saldo dompet, dan pelacakan metrik penjualan dalam satu dasbor. |

### 2.3 Fitur Utama (MVP)
1. **Jelajah Pintar & Estetik** (Beranda & Produk): Menampilkan visual pakaian dengan gaya *monochrome-premium*.
2. **Checkout Kilat & Realistis**: Menyediakan estimasi pengiriman dan tarif transaksi secara transparan.
3. **Escrow Timeline**: Pelacakan status pemesanan secara detail (Pembayaran -> Ekspedisi -> Dana Diteruskan).
4. **Seller Dashboard**: Dasbor terpadu untuk mengelola katalog baju (CRUD), melacak pesanan, dan mencairkan saldo *wallet*.

---

## BAB III — Alur Sistem & Proses Bisnis (Semi-Teknis)

### 3.1 Gambaran Umum Alur C2C
Platform ini menghubungkan Pengguna A (sebagai Pembeli) dan Pengguna B (sebagai Penjual). Setiap pengguna yang terdaftar dapat bertindak sebagai pembeli maupun penjual melalui **Seller Dashboard** tanpa perlu membuat akun terpisah.

### 3.2 Siklus Transaksi Escrow (Rekber)
Untuk menjamin keamanan, transaksi di Rewear.id tunduk pada alur Escrow berikut:
1. **Pesanan Dibuat & Dibayar**: Pembeli melakukan *checkout*. Status pesanan: `Menunggu Pembayaran`. Setelah dibayar, status menjadi `Dibayar / Diproses Penjual`. Dana ditahan di rekening platform.
2. **Barang Dikirim**: Penjual memperbarui resi pengiriman. Status pesanan: `Sedang Dikirim`. Pembeli dapat melacak pengiriman.
3. **Barang Diterima & Konfirmasi**: Pembeli menerima barang dan menekan tombol konfirmasi. Status pesanan: `Selesai`.
4. **Pencairan Dana (Settlement)**: Sistem secara otomatis melepaskan dana (dipotong biaya admin platform) ke *Wallet* Penjual. Penjual dapat menarik dana ke rekening pribadinya.

---

## BAB IV — Arsitektur Teknis (Teknis)

### 4.1 Gambaran Arsitektur
Arsitektur Rewear.id dibangun secara **Decoupled (Headless)** memisahkan antarmuka pengguna (Frontend) dengan pengolah logika bisnis dan database (Backend). Komunikasi antar-sistem dilakukan melalui RESTful API berformat JSON.

### 4.2 Tech Stack Utama
| Lapisan | Teknologi | Deskripsi |
| :--- | :--- | :--- |
| **Frontend Web** | Next.js 16 (App Router), React 19, Tailwind CSS v4, Zustand | Antarmuka berkinerja tinggi (*Fast Refresh < 100ms*), arsitektur *Feature-Sliced Design*, State Management lokal, UI Shadcn & Radix. |
| **Core Backend** | Laravel 13+ (PHP 8.3+) | Layanan REST API yang tangguh, memproses autentikasi, transaksi, dan integrasi Swagger UI untuk dokumentasi API. |
| **Database** | MySQL / SQLite | Penyimpanan data relasional terpusat (dikonfigurasi pada sisi Backend). |

### 4.3 Struktur Direktori Monorepo
Proyek ini mengadopsi struktur **Monorepo** untuk menyatukan ekosistem Frontend dan Backend dalam satu payung repositori utama:

```
rewear.id-fullstack/
├── rewear.id-frontend/          # Aplikasi Web Frontend (Next.js 16)
│   ├── src/                     # Source code (widgets, shared, entities)
│   ├── app/                     # Rute aplikasi (Route Groups: (main), (dashboard))
│   ├── package.json             # Dependensi Frontend (npm/turbopack)
│   └── README.md                # Dokumentasi spesifik Frontend
├── rewear.id-backend/           # Core API Backend (Laravel 13)
│   ├── app/                     # Controller, Model, Middleware (Domain Logic)
│   ├── routes/                  # Definisi rute API (api.php)
│   ├── composer.json            # Dependensi Backend (PHP/Composer)
│   └── README.md                # Dokumentasi spesifik Backend
└── README.md                    # Dokumentasi Monorepo Global (File Ini)
```

---

## BAB V — Instalasi & Menjalankan Aplikasi (Teknis)

### 5.1 Prasyarat
- **Node.js**: Versi 18.17+ (direkomendasikan v20+)
- **PHP**: Versi 8.3+
- **Composer**: Versi terbaru
- Git untuk kloning repositori

### 5.2 Menjalankan Backend (Laravel)
Masuk ke direktori backend dan jalankan perintah setup bawaan:
```bash
cd rewear.id-backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```
Backend API akan berjalan di `http://localhost:8000`. Akses dokumentasi Swagger di `/api/documentation`.

### 5.3 Menjalankan Frontend (Next.js)
Buka terminal baru, masuk ke direktori frontend, instal dependensi menggunakan npm terbaru (dengan *turbopack*):
```bash
cd rewear.id-frontend
npm install
npm run dev
```
Frontend akan berjalan di `http://localhost:3000`.

---

## BAB VI — Rencana Pengembangan / Roadmap (Non-Teknis)

```
[Fase 1: MVP & UI/UX] ---> [Fase 2: Integrasi API Backend] ---> [Fase 3: Payment Gateway]
                                                                        |
[Fase 5: Native Mobile App] <--- [Fase 4: Real-time Chat & Nego] <------+
```

| Fase | Fokus Utama |
| :---: | :--- |
| **Fase 1** | **Rilis MVP (Minimum Viable Product)**: Menyelesaikan *mockup* antarmuka C2C Escrow dengan arsitektur Next.js Client-Side (Tanpa ketergantungan Backend). |
| **Fase 2** | **Integrasi Backend Laravel**: Menghubungkan logika transaksi, manajemen produk, dan registrasi pengguna dengan database nyata via REST API. |
| **Fase 3** | **Payment Gateway & Logistik**: Mengintegrasikan sistem pembayaran otomatis (Midtrans/Xendit) dan pelacakan resi ekspedisi (RajaOngkir). |
| **Fase 4** | **Fitur Sosial & Negosiasi**: Menambahkan sistem perpesanan *real-time* (Socket.io) dan fitur 'Tawar Harga' antar pengguna. |
| **Fase 5** | **Ekspansi Multi-platform**: Membangun aplikasi seluler asli (React Native/Expo) untuk menjangkau pengguna *mobile*. |

---

## BAB VII — Lisensi & Kontribusi (Teknis)

### Lisensi
Repositori ini dilisensikan di bawah **MIT License**. Lihat `LICENSE` untuk detail lebih lanjut.

### Panduan Kontribusi
Kami menerima kontribusi! Silakan lakukan *Fork* pada repositori ini, buat *branch* khusus fitur (`feature/NamaFitur`), *commit* perubahan Anda, lalu buat *Pull Request* ke *branch* utama.

<div align="center">

**© 2026 Rewear.id Team**<br>
*Platform jual-beli fesyen berkelanjutan untuk masa depan yang lebih baik.*

</div>
