# Papan Tulis Guru

Papan tulis digital untuk guru: menulis, menggambar bentuk, dan menempel gambar saat menjelaskan materi.
Bisa dipakai di HP (mode miring), tablet, smartboard, dan desktop. ©2026 Yulio

## Isi paket
- `index.html` : aplikasinya (satu file)
- `manifest.json` dan `sw.js` : supaya bisa diinstal dan jalan tanpa internet
- `icons/` : ikon aplikasi (`icon-*.png`, `maskable-512.png`, `apple-touch-icon.png`, `favicon-*.png`) dan logo buletan (`logo.png`)
- `.nojekyll` : biar GitHub Pages menampilkan file apa adanya

## 1. Upload ke GitHub dan jadikan website
1. Buat repository baru di GitHub (misalnya `papan-tulis`), lalu upload **semua isi** zip ini (termasuk folder `icons`) ke bagian paling atas repository, bukan di dalam folder lain.
2. Buka **Settings → Pages**. Di "Branch" pilih `main` dan folder `/ (root)`, lalu **Save**.
3. Tunggu 1–3 menit. Alamatnya: `https://NAMAKAMU.github.io/papan-tulis/`

## 2. Pasang sebagai aplikasi (tanpa APK)
- **Android (Chrome):** buka alamat di atas, lalu menu ⋮ → *Instal aplikasi* / *Tambahkan ke layar utama*. Atau buka Pengaturan → Lainnya di papan lalu ketuk *Pasang sebagai aplikasi*.
- **Laptop (Chrome/Edge):** klik ikon instal di kanan kolom alamat.
- **iPhone/iPad (Safari):** Bagikan → *Tambah ke Layar Utama*.

## 3. Jadikan APK
Cara paling mudah memakai PWABuilder (gratis):
1. Pastikan website sudah jalan di GitHub Pages (langkah 1).
2. Buka **https://www.pwabuilder.com**, tempel alamat websitenya, klik **Start**.
3. Klik **Package for stores → Android**, pilih **Generate** / **Download**.
4. Hasilnya berupa zip berisi file `.apk` (untuk dipasang langsung di HP/smartboard) dan `.aab` (untuk Google Play). Simpan juga file kunci (*signing key*) yang ikut di dalamnya, karena dibutuhkan untuk pembaruan.
5. Salin `.apk` ke perangkat, buka, dan izinkan "instal dari sumber tidak dikenal" jika diminta.

Aplikasi akan terkunci mode miring (landscape) dan tampil layar penuh.

## Memperbarui
Setelah mengubah file, naikkan angka versi di `sw.js` (`papan-tulis-v1` → `papan-tulis-v2`) lalu upload ulang, supaya perangkat yang sudah menginstal ikut mendapat pembaruan.

## Mengganti logo
Timpa file di folder `icons/` dengan nama yang sama: `logo.png` (buletan), `icon-192.png`, `icon-512.png`, `maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`, `favicon-48.png`.
