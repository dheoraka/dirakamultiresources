# SiMiJel ISCC v4 — Sistem Ketelusuran & Keuangan UCO (PSAK 118)

Aplikasi web statis berbasis HTML (siap **GitHub Pages**) dengan tema *calm* & profesional untuk mengelola ketelusuran minyak jelantah (**ISCC V2.2**) sekaligus pembukuan keuangan otomatis sesuai standar **PSAK 118 (Format DJP)**.

## Pembaruan Utama v4
- **Logo Tersinkronisasi Otomatis**: Upload logo perusahaan sekali di menu **Pengaturan** — otomatis diterapkan pada ikon utama kiri atas, badge profil kanan atas, favicon tab browser, PDF Invoice, Self-Declaration, dan header Laporan Keuangan.
- **Tanda Tangan & Stempel Proporsional**: Ruang tanda tangan diperbesar (`h-28`) agar tanda tangan PIC, tanda tangan pengepul otomatis (`max-h-24`), dan stempel perusahaan transparan (`h-28`) tampil proporsional di PDF Invoice.
- **Chart Modern Dual-Mode + Summary Report**: Toggle **Volume (L)** dan **Keuangan (Rp)** dengan panel **Summary Report** (Omzet, HPP rata-rata tertimbang, Profit, dan Margin %).
- **Modul Keuangan Lengkap (PSAK 118 & DJP)**:
  - **Laba Rugi PSAK 118** dengan 5 kategori wajib (Operasi, Investasi, Pendanaan, Pajak Penghasilan, Operasi yang Dihentikan) serta 3 subtotal wajib.
  - **Arus Kas & Saldo** (otomatis dari transaksi beli/jual + mutasi kas manual).
  - **Neraca Saldo Otomatis (Trial Balance)** terjamin seimbang (*balanced*).
- **Filter Tanggal Global**: Bar periode (`Semua`, `7 Hari`, `30 Hari`, `Bulan Ini`, `Tahun Ini`, atau rentang kustom) otomatis menyinkronkan Dashboard, Summary Report, Supplier, Riwayat, Mass Balance, dan Laporan Keuangan.
- **Format Tanggal Standar**: Seluruh tanggal dan jam ditampilkan dalam format **`dd/mm/yyyy hh:mm`** (WIB).

## Cara Upload ke GitHub Pages
1. Ekstrak file ZIP ini (`index.html`, `manifest.json`, `README.md`, `.nojekyll`).
2. Buat repository baru di GitHub (**New repository** → Public → **Create repository**).
3. Klik **uploading an existing file**, tarik keempat file tersebut, lalu klik **Commit changes**.
4. Buka **Settings → Pages → Branch: main / (root) → Save**.
5. Tunggu 1–2 menit lalu refresh untuk mendapatkan URL aktif GitHub Pages Anda.
