# 💵 Expense Tracker (Pencatat Keuangan Harian)

Aplikasi web sederhana namun fungsional untuk **mencatat pemasukan dan pengeluaran harian**. Dilengkapi dengan kalkulasi total saldo otomatis serta penyimpanan data lokal via `localStorage` agar riwayat transaksi tetap tersimpan saat halaman dimuat ulang.

---

### 🌐 Live Demo
Coba dan gunakan aplikasinya secara langsung di sini:  
👉 **[https://hmmdzky.github.io/expense-tracker/](https://hmmdzky.github.io/expense-tracker/)**

---

### ✨ Fitur Utama

- 💰 **Kalkulasi Saldo Real-Time:** Menghitung total pemasukan, pengeluaran, dan sisa saldo secara otomatis.
- 💾 **Penyimpanan Lokal (LocalStorage):** Data transaksi aman tersimpan di browser tanpa memerlukan database server.
- ➕ **Manajemen Transaksi:**
  - Tambah transaksi baru (Pemasukan / Pengeluaran) beserta keterangan dan tanggal.
  - Hapus item transaksi tertentu.
  - Hapus seluruh riwayat transaksi sekaligus.
- 📱 **Desain Modern & Responsif:** Tampilan *Dark Mode* bersih dan nyaman digunakan di HP maupun Laptop menggunakan Tailwind CSS.

---

### 🛠️ Tech Stack

- **HTML5:** Struktur antarmuka pengguna (UI).
- **Tailwind CSS (via CDN):** Styling tampilan yang elegan dan responsif.
- **JavaScript (ES6):** Logika manipulasi DOM, array transaksi, format mata uang (Rupiah), dan integrasi `localStorage`.

---

### 📁 Struktur File

```text
expense-tracker/
├── index.html     # Kode utama (HTML, CSS Tailwind, & JS Logika)
└── README.md      # Dokumentasi projek
