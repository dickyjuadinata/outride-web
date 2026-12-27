# Outride Web (`outride-web`)

Website resmi, panduan instalasi, dan halaman legal untuk **Outride**.

## Struktur (Selaras Fortis Web)
- `index.html` — Halaman utama & unduhan
- `install-guide.html` — Panduan instalasi iOS & Android
- `terms.html` — Ketentuan Layanan
- `privacy.html` — Kebijakan Privasi
- `assets/outride_icon.jpg` — Ikon resmi (21 KB, `512x512` JPEG Q82)
- `vercel.json` — Konfigurasi keamanan & headers Vercel

## Catatan Perubahan
- **2026-12-27**:
  - Memindahkan dan mengonversi `outride-icon.png` → `assets/outride_icon.jpg` (21 KB) agar struktur folder & ukuran aset selaras dengan **Fortis Web** (`assets/fortis_logo.jpg`, 23 KB).
  - Memperbarui seluruh referensi di file HTML (index.html, install-guide.html, terms.html, privacy.html).

## 2026-12-27: Pembersihan Istilah Teknis & Sinkronisasi Bahasa Tunggal
- Mengganti **2** istilah teknis internal di `index.html` menjadi bahasa fitur umum (tanpa menyebut stack backend).
- Menyembunyikan toggle bahasa redundan pada halaman turunan (install-guide.html, terms.html, privacy.html) agar seluruh halaman otomatis mengikuti pilihan bahasa di `index.html` via `localStorage`.

## 2026-12-27: Komunikasi Beta Release & Pembersihan Tombol Header
- Mengganti penekanan *Free Trial / Uji Coba Gratis* menjadi **Public Beta / Beta Release — Coming Soon** agar selaras dengan gaya komunikasi **Fortis Web**.
- Menyembunyikan tombol download pada header/nav sehingga pengguna fokus ke area download utama yang lebih rapi.

## 2026-12-27: Penyeragaman Penuh `styles.css` dengan Fortis Web
- Menyalin `styles.css` milik **Fortis Web** ke **Outride Web** dan menautkannya di `index.html`, `install-guide.html`, `terms.html`, serta `privacy.html` agar desain, tipografi, kartu, dan tombol identik.

## 2026-12-27: Visual Parity Akhir dengan Fortis Web
- Mengubah badge menjadi `BETA RELEASE • COMING SOON TO GOOGLE PLAY`.
- Menyelaraskan area Download/CTA ke kartu horizontal gradasi amber dengan tombol sejajar (`Download Android (.APK)` amber & `Download iOS (.IPA)` gelap).
- Merapikan footer menjadi gaya ringkas satu baris seperti Fortis Web.
