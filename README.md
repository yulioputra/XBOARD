# X BOARD

Papan tulis digital: menulis, menggambar bentuk, menempel gambar, zoom, dan menyimpan banyak papan.
Bisa dipakai di HP (mode miring), tablet, smartboard, dan desktop. ©2026 Yulio

## Fitur
- Pensil, spidol, stabilo, bentuk, teks, penghapus, tempel gambar
- Zoom dan geser papan: cubit dua jari, tombol + / − di kanan bawah, roda mouse, atau alat Geser
- Undo/Redo untuk semuanya: coretan, gambar, teks, dan latar
- Banyak papan: buat, beri nama, pindah, duplikat, hapus. Tersimpan otomatis di perangkat (IndexedDB)
- Bundaran kecil di samping logo = pengaturan cepat (warna, ukuran, opasitas, kehalusan)
- Tombol Unduh = simpan tampilan papan sebagai gambar PNG

## Isi paket
- `index.html` : aplikasinya (satu file)
- `manifest.json` dan `sw.js` : supaya bisa diinstal dan jalan tanpa internet
- `icons/` : ikon aplikasi dan logo buletan (`logo.png`)

## Pasang sebagai aplikasi
- **Android (Chrome):** menu ⋮ → **Instal aplikasi** (bukan "Tambahkan ke layar utama" biasa, karena itu hanya jalan pintas dan ikonnya bisa jadi logo Chrome). Hapus dulu jalan pintas lama kalau ada.
- **Laptop (Chrome/Edge):** klik ikon instal di kanan kolom alamat.
- **iPhone/iPad (Safari):** Bagikan → Tambah ke Layar Utama.

Kalau sudah terpasang sebagai aplikasi, layar otomatis penuh dan tulisan "Untuk keluar dari layar penuh..." dari Chrome tidak muncul lagi.

## Jadikan APK
Pakai https://www.pwabuilder.com : tempel alamat website, **Package for stores → Android**, lalu unduh `.apk`.

## Memperbarui
Setelah mengubah file, naikkan angka versi di `sw.js` (`xboard-v3` → `xboard-v4`) lalu upload ulang.

## Mengganti logo
Timpa file di `icons/` dengan nama yang sama: `logo.png`, `icon-192.png`, `icon-512.png`, `maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`, `favicon-48.png`.
