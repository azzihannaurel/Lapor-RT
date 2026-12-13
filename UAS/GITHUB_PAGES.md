# Publikasi ke GitHub Pages

- `index.html` dan `style.css` beserta gambar dapat ditampilkan sebagai halaman beranda statis.
- GitHub Pages tidak mengeksekusi PHP dan tidak menyediakan MySQL. Oleh sebab itu login, daftar, sesi pengguna, pengiriman laporan, unggah foto, dashboard, dan API PHP tidak bisa berjalan hanya dengan mengaktifkan GitHub Pages.
- Untuk menjalankan website lengkap, host seluruh folder `UAS` di server PHP 8+ dengan MySQL. Ikuti langkah instalasi di `README.md`.
- Setelah backend ditempatkan pada hosting, pastikan tombol pada `index.html` menggunakan URL backend yang benar apabila frontend dan backend berada di domain/folder yang berbeda.
