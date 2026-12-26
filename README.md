# Pengumuman HMPS Informatika

Website pengumuman hasil seleksi wawancara **HMPS Informatika UIN SMH Banten 2025**.
Pengunjung memasukkan NIM untuk melihat apakah mereka lolos dan di divisi apa.

Foto bersama HMPS (`bahan.jpg`) menjadi background full halaman dan tetap
terlihat jelas di belakang panel kaca; tidak ada foto terpisah di bawah.

## Isi repo

- `index.html` — halaman utama beserta data hasil seleksi (28 peserta, 7 divisi)
- `styles.css` — seluruh tampilan; logo HMPS (`aa.jpg`) dan foto bersama
  (`bahan.jpg`) dari file asli di-embed sebagai gambar WebP teroptimasi
  di dalam file ini, jadi situsnya mandiri tanpa file gambar terpisah

## Cara menjalankan

Buka `index.html` di browser, atau aktifkan GitHub Pages
(Settings → Pages → Deploy from a branch → `main` / root) lalu buka
<https://rifqi254.github.io/pengumuman-hmps/>.

## Mengubah data

Data peserta ada di objek `results` di dalam `index.html`,
dikunci berdasarkan NIM. Ubah nama/divisinya di sana.
