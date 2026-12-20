# X BOARD

Papan tulis digital: menulis, menggambar bentuk, menempel gambar, zoom, dan menyimpan banyak papan.
Bisa dipakai di HP (mode miring), tablet, smartboard, dan desktop. ©2026 Yulio

## Fitur
- Pensil, spidol, stabilo, bentuk, teks, penghapus, tempel gambar
- Zoom dan geser papan: cubit dua jari, tombol + / − di kanan bawah, roda mouse, atau alat Geser
- Undo/Redo untuk semuanya: coretan, gambar, teks, dan latar
- Banyak papan: buat, beri nama, pindah, duplikat, hapus. Tersimpan otomatis di perangkat (IndexedDB)
- Ketuk alat (Pensil, Spidol, Stabilo, Bentuk, Teks, Hapus): opsinya muncul di bawah menu (warna, ukuran, opasitas, kehalusan, font, dll). Ketuk opsi untuk mengaturnya, ketuk alat lagi untuk melipat
- Di layar besar menu dibuat sempit dan tinggi (semua tombol dekat bundaran, alat tersering paling dekat); di HP menu melebar. Besar menu, kotak penunjuk, dan zoom diatur lewat Pengaturan → **Skala**
- Ketuk layar **4× cepat** di mana saja: bundaran, kotak penunjuk, dan zoom otomatis pindah ke sisi itu (bisa dimatikan di Pengaturan → Tampilan)
- Tombol **Bantuan** (?): penjelasan lengkap semua fitur
- Tombol **Latar**: warna papan, pola (kosong/garis/kotak/titik), jarak pola
- Tombol **Penunjuk**: aktifkan, lalu muncul kotak kecil di kanan bawah (zoom naik ke atasnya). Geser jari di kotak itu untuk menggerakkan penunjuk di papan, ketuk untuk menekankan. Pilih bentuk (panah, jari, lingkaran, titik laser, bidik), warna, ukuran, dan posisi kotak (kiri/kanan bawah, zoom ikut pindah), dan ukuran kotak; kotak bisa diletakkan di mana saja dengan menahan tombol geser di samping atas kotak (tanpa menahan, kotak tidak bergeser); ganti bentuk penunjuk cepat lewat deretan ikon di atas kotak
- Tombol **Pengaturan**: opasitas bundaran (ada contoh langsung), ukuran bundaran, opasitas menu, **Cadangan** (cadangkan semua papan dan pengaturan ke satu file, pulihkan dari file), input jari/pena, kursor, animasi, sensitivitas dan gerak halus penunjuk, mode kotak (Geser seperti touchpad, atau Miniatur layar untuk IFP), pasang aplikasi, dan **Zona bahaya** (Perbarui aplikasi = hapus cache lama lalu muat versi terbaru, papan tetap aman; Kembalikan pengaturan awal)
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
Setelah mengubah file, naikkan angka versi di `sw.js` (`xboard-v10` → `xboard-v11`) lalu upload ulang.

## Mengganti logo
Timpa file di `icons/` dengan nama yang sama: `logo.png`, `icon-192.png`, `icon-512.png`, `maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png`, `favicon-48.png`.
