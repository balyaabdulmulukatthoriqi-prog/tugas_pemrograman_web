# Timeline video demo (tanpa suara)

Waktu = posisi di `video-demo-pustaka-digital.mp4`. Waktu dalam kurung = posisi di file segmen.
Teks di bawah adalah keterangan yang tampil di layar — pakai sebagai patokan narasi.

## 01-perkenalan  (00:00 – 00:37)
File segmen: `segmen/01-perkenalan.mp4`

- 00:00 Kartu judul (nama, NIM, absensi) → kartu tujuan → halaman utama
- 00:21 (00:21) Halaman utama Pustaka Digital

## 02-beranda-katalog  (00:37 – 01:48)
File segmen: `segmen/02-beranda-katalog.mp4`

- 00:38 (00:01) Beranda: hero, judul, dan tombol ajakan
- 00:43 (00:06) Navigasi menu
- 00:51 (00:14) Daftar buku dimuat dari data/items.json lewat AJAX
- 01:00 (00:23) Pencarian: ketik judul atau penulis
- 01:14 (00:36) Filter kategori
- 01:22 (00:45) Jika tidak ada hasil, tampil pesan "Tidak ada hasil."
- 01:26 (00:49) Tombol "Lihat detail" membuka deskripsi (slideToggle)
- 01:42 (01:04) Tombol "Pinjam" langsung memilih buku di formulir

## 03-formulir-crud  (01:48 – 03:08)
File segmen: `segmen/03-formulir-crud.mp4`

- 01:51 (00:03) Uji 1: kirim formulir kosong → muncul pesan validasi
- 01:57 (00:09) Uji 2: email tidak valid ditolak
- 02:10 (00:22) Uji 3: isi data yang valid
- 02:19 (00:30) Simpan → data tampil di daftar "Data peminjaman"
- 02:29 (00:41) Tambah satu data lagi
- 02:50 (01:02) Refresh halaman → data tetap ada (localStorage)
- 02:58 (01:09) Hapus data → konfirmasi → data hilang

## 04-html-css  (03:08 – 04:56)
File segmen: `segmen/04-html-css.mp4`

- 03:14 (00:05) <header> dan <nav>: kepala halaman dan menu navigasi
- 03:23 (00:14) <main> membungkus isi utama, tiap bagian memakai <section> ber-id
- 03:32 (00:24) Bagian katalog: input pencarian, select filter, wadah kartu
- 03:42 (00:33) <form> dengan <label>, required, type="email", minlength
- 03:51 (00:42) role="status" agar pesan dibacakan pembaca layar
- 04:00 (00:51) <footer> sebagai penutup halaman
- 04:09 (01:00) Script dimuat di akhir body: jQuery lokal lalu app.js
- 04:19 (01:10) CSS Grid: 3 kolom kartu (repeat(3, 1fr))
- 04:28 (01:19) Formulir juga memakai grid 2 kolom
- 04:38 (01:29) Flexbox untuk header dan navigasi
- 04:47 (01:38) Media query ≤700px: grid jadi 1 kolom, hero bertumpuk

## 05-javascript-dom  (04:56 – 06:43)
File segmen: `segmen/05-javascript-dom.mp4`

- 05:02 (00:06) Array: catalog (data JSON) dan records (data pengguna)
- 05:11 (00:15) Membaca localStorage dengan try/catch dan pengecekan Array
- 05:20 (00:24) Fungsi renderCatalog: perulangan for...of untuk tiap buku
- 05:29 (00:33) Percabangan + continue: lewati buku yang tidak cocok filter/pencarian
- 05:39 (00:43) DOM murni: createElement, textContent, append
- 05:49 (00:52) Fungsi save & notify: simpan ke localStorage dan tampilkan pesan
- 05:58 (01:01) addEventListener submit + preventDefault
- 06:07 (01:10) Validasi: checkValidity, field kosong → pesan error + focus
- 06:16 (01:19) Percabangan: buku harus ada di katalog
- 06:25 (01:28) Tambah data baru dengan spread operator lalu render ulang
- 06:34 (01:37) Event input & change untuk pencarian dan filter

## 06-jquery  (06:43 – 08:11)
File segmen: `segmen/06-jquery.mp4`

- 06:49 (00:05) Selector $('#id') dan .val() membaca input
- 06:58 (00:14) .text(), .append(), .attr() untuk membuat kartu
- 07:07 (00:23) .on('click') pada tombol Muat ulang
- 07:16 (00:32) focus / blur: ubah warna border input pencarian
- 07:25 (00:41) Delegasi event + slideToggle untuk detail
- 07:34 (00:50) Delegasi event tombol Pinjam → isi select buku
- 07:43 (00:59) Delegasi event hapus: confirm, filter array, .remove()
- 07:53 (01:10) Demo focus/blur pada input pencarian
- 08:03 (01:20) Demo slideToggle

## 07-ajax-mobile  (08:11 – 09:16)
File segmen: `segmen/07-ajax-mobile.mp4`

- 08:16 (00:05) $.ajax memuat data/items.json; .done saat sukses, .fail saat gagal
- 08:28 (00:17) Klik "Muat ulang": JSON dimuat lagi tanpa reload halaman
- 08:39 (00:28) Simulasi gagal: file JSON tidak bisa diambil → .fail()
- 08:46 (00:35) Koneksi normal lagi → klik Muat ulang → sukses
- 08:55 (00:43) Uji tampilan mobile

## 08-penutup  (09:16 – 09:52)
File segmen: `segmen/08-penutup.mp4`

- 09:16 Rangkuman → repository → terima kasih
