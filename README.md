# Outride Web (`outride-web`)

Website resmi, panduan instalasi, dan halaman legal untuk **Outride**.

## Struktur
- `index.html` — Halaman utama & unduhan
- `install-guide.html` — Panduan instalasi iOS & Android
- `terms.html` — Ketentuan Layanan
- `privacy.html` — Kebijakan Privasi
- `outride-icon.png` — Ikon resmi (dioptimasi)
- `vercel.json` — Konfigurasi keamanan & headers Vercel

## Catatan Perubahan
- **2026-12-27**:
  - Mengoptimasi ukuran `outride-icon.png` dari 896 KB menjadi 283 KB (`512x512`, `optimize=True`) agar loading halaman jauh lebih cepat.
  - Menambahkan `README.md` dan mengaudit penggunaan `.innerHTML =`.
