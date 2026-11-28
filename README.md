# Website Portofolio Akademik — Dr. Dedi Rahman Nur

Website statis dwibahasa (Indonesia / English) untuk GitHub Pages.

## Isi

| File | Fungsi |
| --- | --- |
| `index.html` | Tampilan dan teks tetap (profil, riset CVIOLIN, arah 2027–2030) |
| `assets/data.js` | **Semua data yang sering berubah**: publikasi, buku, mata kuliah, dewan redaksi, kegiatan narasumber, ID peneliti |

## Cara memperbarui

1. Buka `assets/data.js` di github.com, klik ikon pensil (Edit).
2. Salin satu blok yang sudah ada (misalnya satu publikasi), tempel di bagian paling atas daftarnya, lalu ganti isinya. Setiap teks punya versi `id` dan `en`.
3. Klik **Commit changes**. Website diperbarui otomatis dalam 1–2 menit.

Atau cukup minta Claude: "tambahkan publikasi baru ke website".

## Tombol bahasa

Tambahkan `#en` di akhir alamat untuk langsung membuka versi English, misalnya `https://dedirahmannur.github.io/#en`.

## Penanda versi

Setiap kali `assets/data.js` atau `assets/photo.jpg` diubah, ganti juga angka `?v=...` pada tag `<script src="assets/data.js?v=...">` dan `<img src="assets/photo.jpg?v=...">` di `index.html` dan `cv.html` (misalnya tanggal dan jam hari itu). Tanpa itu, browser pengunjung bisa menampilkan data lama sampai sekitar 10 menit.
