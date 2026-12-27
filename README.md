# Myfin v.1.0 [My Personal Financial]
<img width="886" height="475" alt="Screenshot 2026-12-27 235442" src="https://github.com/user-attachments/assets/975b4ff7-165f-47f4-a90d-55d35a6f8870" />
<b>Finly — Pelacak Keuangan Pribadi</b>

> Aplikasi web sederhana untuk mencatat, memantau, dan menganalisis keuangan pribadi sehari-hari.

🔗 **Live Demo:** https://novri3h.github.io/MyFin/
## 📌 Tentang Proyek

**Finly** adalah web app pelacak keuangan pribadi (personal finance tracker) yang membantu pengguna:
- Mencatat pemasukan dan pengeluaran harian
- Memantau saldo bulanan secara real-time
- Menganalisis pola pengeluaran berdasarkan kategori
- Mengimpor/mengekspor data transaksi

## 🧭 Tampilan Utama (Dashboard)

### 🔝 Header & Aksi Cepat
| Elemen | Keterangan |
|---|---|
| Logo | Ikon "F" + nama aplikasi **Finly** |
| Subtitle | "Pelacak keuangan pribadi" |
| Tombol **Impor** | Mengunggah data transaksi dari file eksternal (CSV/JSON) |
| Tombol **Ekspor** | Mengunduh data transaksi ke file |
| Tombol **+ Transaksi** | Aksi cepat untuk menambah transaksi baru |

### 📊 Kartu Metrik Keuangan (3 KPI)

| Kartu | Nilai | Keterangan |
|---|---|---|
| 💳 **Saldo Bulan Ini** | **-** | - |
| 📈 **Pemasukan** | **-** | - |
| 📉 **Pengeluaran** | **-** | - |

> 💡 Warna indikator: hijau untuk pemasukan, merah untuk pengeluaran, abu-abu untuk saldo.

### 📈 Grafik Pengeluaran per Kategori

Grafik batang (bar chart) menampilkan distribusi pengeluaran bulanan berdasarkan kategori:

| Kategori | Estimasi Nilai | Ikon |
|---|---|---|
| 🍜 **Makanan** | - | Mangkuk |
| 🧾 **Tagihan** | - | Dokumen |
| 🛍️ **Belanja** | - | Tas belanja |
| 📚 **Pendidikan** | - | Buku |
| 🎬 **Hiburan** | - | Klapper |
| 🚗 **Transport** | - | Mobil |

- Filter waktu: **Bulan ini** (dapat diubah)
- Sumbu Y: Rp 0 – Rp 0
- Warna batang: gradien dari hitam (terbesar) ke abu-abu terang (terkecil)

### ➕ Form Tambah Transaksi

Panel di sebelah kanan untuk input transaksi baru:

| Field | Tipe | Contoh/Default |
|---|---|---|
| **Tipe Transaksi** | Toggle | Pengeluaran / Pemasukan |
| **Deskripsi** | Text input | "Mis: Makan siang" |
| **Jumlah (Rp)** | Number input | 0 |
| **Kategori** | Dropdown | 🍜 Makanan (dengan ikon) |
| **Tanggal** | Date picker | 27-Dec-2026 |
| **Tombol Simpan** | Submit | "+ Simpan Transaksi" |

## ✨ Fitur Utama

1. **Pencatatan Transaksi** — Tambah pemasukan & pengeluaran dengan kategori
2. **Dashboard Ringkas** — Lihat saldo, total pemasukan, dan pengeluaran dalam satu layar
3. **Visualisasi Kategori** — Grafik batang untuk memahami pola pengeluaran
4. **Perbandingan Bulanan** — Indikator persentase perubahan dari bulan lalu
5. **Impor/Ekspor Data** — Backup dan restore data transaksi
6. **Kategori Berikon** — 6 kategori default: Makanan, Tagihan, Belanja, Pendidikan, Hiburan, Transport

## 🎨 Desain UI

- **Tema**: Light mode dengan aksen warna
  - Hijau (`#10b981`) → Pemasukan
  - Merah (`#ef4444`) → Pengeluaran
  - Hitam/Abu-abu → Netral & grafik
- **Layout**: Grid responsif (3 kolom metrik, 2 kolom konten)
- **Gaya**: Minimalis, card-based, rounded corners
- **Tipografi**: Sans-serif modern

## 🛠️ Tech Stack (Disarankan)

- HTML, CSS, JavaScript (atau React/Vue)
- Chart library: Chart.js / Recharts / ApexCharts
- Penyimpanan: LocalStorage / IndexedDB / Backend API
- Format data: JSON / CSV untuk impor-ekspor

## 📁 Struktur Repo (Contoh)
finly/
├── index.html
├── css/
│ └── style.css
├── js/
│ ├── app.js
│ ├── chart.js
│ └── storage.js
├── assets/
│ └── icons/
└── README.md


## 🚀 Cara Menggunakan

1. Buka aplikasi di browser
2. Klik **+ Transaksi** untuk mencatat pemasukan/pengeluaran
3. Isi deskripsi, jumlah, kategori, dan tanggal
4. Lihat ringkasan otomatis di dashboard
5. Gunakan **Impor/Ekspor** untuk backup data

## 📄 Lisensi

[MIT License](LICENSE)

[![MIT license](https://img.shields.io/badge/License-MIT-blue.svg)](https://lbesson.mit-license.org/) [![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)

## Credit
> 𝕋𝕣𝕚 𝕙𝕒𝕣𝕥𝕠𝕟𝕠


[![My Blogs](https://img.shields.io/badge/Blogger-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://bit.ly/M-UMKM) [![Tik Tok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@_.n.a.d_) [![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/semut.nunggings/) [![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/nadhif.studio/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://www.twitter.com/@ThE_dUduLs/)
