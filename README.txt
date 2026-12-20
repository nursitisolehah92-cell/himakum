HIMAKUM UMKT — Situs HTML Statis
================================
Konversi dari tema WordPress HIMAKUM v1.0.0 ke HTML + CSS + JavaScript murni.
Tidak butuh PHP, database, atau WordPress. Cukup buka index.html di browser,
atau unggah seluruh folder ke hosting statis (GitHub Pages, Netlify, Cloudflare Pages, hosting biasa).

ISI FOLDER
- index.html ........... Beranda
- profil, tentang-himakum, visi-dan-misi, struktur-kepengurusan
- layanan, tanya-jawab, alur-dan-ketentuan-advokasi, formulir-pengajuan-advokasi
- edukasi-hukum, kegiatan, kontak, kebijakan-privasi (.html)
- artikel/ (12 artikel), kategori/ (4 kategori), kegiatan/ (4 detail kegiatan)
- tag.html (arsip tag), cari.html (pencarian), 404.html
- assets/css/style.css, assets/js/{config,data,main}.js, assets/images/

LANGKAH WAJIB SEBELUM PUBLIKASI
1. Buka assets/js/config.js, isi nomor WhatsApp (contoh '6281234567890') dan email.
2. Cek ulang teks draf: visi misi, alur & ketentuan advokasi, kebijakan privasi (sesuaikan SOP resmi).
   Catatan pengelola ada sebagai komentar HTML di file terkait.

FORMULIR (Tanya Jawab & Advokasi)
Situs statis tidak punya server, jadi formulir bekerja begini:
- Pengunjung mengisi formulir -> muncul nomor tiket + pesan siap kirim.
- Jika wa/email diisi di config.js -> tombol "Kirim lewat WhatsApp/Email" muncul.
- Jika formEndpoint diisi (mis. Formspree) -> isian terkirim otomatis ke email pengurus.
- Jika semuanya kosong -> pengunjung diminta menyalin pesan dan mengirimnya manual.
Lampiran file tidak diunggah ke situs; dikirim ke pengurus lewat WhatsApp/email.

MENGUBAH KONTEN
- Teks halaman/artikel: edit langsung file .html-nya (bagian <main>).
- Artikel/kegiatan baru: salin file HTML yang ada, ubah isinya, lalu tambahkan entrinya
  di assets/js/data.js (untuk pencarian, tag, dan daftar kegiatan) dan kartunya di halaman daftar.
- Agenda vs Selesai pada kegiatan otomatis mengikuti tanggal hari ini (berdasarkan field "date" di data.js).
- Header/footer/menu sama di semua file; bila diubah, ubah di tiap file (cari-ganti massal di editor).

BEDA DARI VERSI WORDPRESS
- Dasbor "Pengajuan Masuk", status tiket, dan notifikasi email server tidak ada.
- Komentar artikel tidak ada (butuh server).
- Halaman Edukasi menampilkan semua 12 artikel (tanpa paginasi); filter kategori via JavaScript.
- Teks kebijakan privasi disesuaikan (data tidak disimpan di server situs).
- 404.html memakai tautan relatif; di hosting yang menyajikannya dari sub-folder, atur tautan sesuai domain.
