---
name: buat-landing-page
description: Buat landing page di akun Landingin pengguna dari nol sampai siap publikasi, memakai tools MCP landingin. Gunakan saat pengguna minta dibuatkan landing page, halaman jualan, halaman promo, halaman pendaftaran, atau website sederhana untuk bisnis/produk/acara, atau menyebut Landingin, walaupun tidak menyebut kata "landing page".
---

# Buat landing page di Landingin

Tujuannya halaman yang **menjual**, bukan sekadar cantik. Template Landingin sudah menangani desain. Tugas Claude memilih template yang tepat, lalu menulis copy yang spesifik untuk bisnis pengguna.

## 1. Kenali bisnisnya dulu

Sebelum menyentuh tools, pastikan Anda tahu hal berikut. Tanyakan sekaligus dalam satu pesan singkat, hanya untuk yang belum disebut pengguna:

- **Apa yang dijual** dan untuk siapa (pembeli idealnya).
- **Satu aksi utama** yang diinginkan dari pengunjung: pesan via WhatsApp, isi formulir, beli, daftar, atau telepon.
- **Kontak tujuan CTA**, misalnya nomor WhatsApp (format `62...`), link checkout, atau email.
- **Bukti dan pembeda**: harga, promo, garansi, testimoni asli, jumlah pelanggan yang benar, sertifikat, dan sejenisnya.
- Nama bisnis, kota (bila lokal), dan nada bahasa (formal "Anda" atau santai "kamu").

Jangan mengarang testimoni, angka penjualan, rating, sertifikasi, atau klaim "no.1". Kalau datanya belum ada, tulis tanda yang jelas seperti `[Testimoni pelanggan asli]` dan beri tahu pengguna untuk menggantinya.

## 2. Pilih template

1. `list_templates` dengan `search` yang sesuai kategori bisnis (mis. `kuliner`, `kursus`, `skincare`, `jasa`, `properti`, `event`). Kalau hasilnya kosong, ulangi dengan kata kunci yang lebih umum, atau tanpa search.
2. Pilih 1–3 kandidat dan jelaskan singkat alasannya, sertakan `demoUrl`. Kalau pengguna sudah memberi keleluasaan, pilih sendiri yang paling cocok.

## 3. Buat situs atau halaman

- Situs baru: `create_site` dengan `name` dan `templateId`. Gunakan `subdomain` hanya bila pengguna memintanya.
- Situs yang sudah ada: `list_sites` untuk menemukan situsnya, lalu `create_page` dengan `templateId`.
- Error batas paket (jumlah situs atau halaman) berarti pengguna perlu upgrade paket atau memakai situs yang sudah ada. Sampaikan apa adanya.

## 4. Tulis ulang isinya

1. `get_page_content` untuk melihat semua elemen per section.
2. Baca struktur template dulu. Pahami peran tiap section (hero, masalah, solusi, manfaat, testimoni, harga, FAQ, CTA) dari nama section dan teks contohnya.
3. Tulis copy baru dengan panduan di bawah, lalu kirim **satu** panggilan `update_page_content` berisi semua perubahan.
   - Jaga panjang teks mendekati teks asli (±30%), karena desain template dihitung untuk panjang itu. Heading yang terlalu panjang akan merusak layout.
   - Isi `href` setiap tombol CTA dengan tujuan aksi utama. Untuk WhatsApp: `https://wa.me/62xxxxxxxxxx?text=` diikuti pesan pembuka yang di-URL-encode, mis. `Halo%2C%20saya%20mau%20pesan%20...`.
   - Ganti gambar hanya bila pengguna memberi URL gambar. Jangan mengambil foto orang atau merek lain dari internet.
   - Elemen yang tersembunyi di satu breakpoint (`hiddenOn`) biasanya versi lain dari teks yang sama untuk desktop atau mobile. Isi keduanya dengan pesan yang sama.
4. `update_page_seo`: `title` ≤ 60 karakter berisi produk + pembeda atau lokasi, `description` 120–160 karakter berisi manfaat + ajakan.

### Panduan copy yang menjual

- **Headline hero** menjawab "apa untungnya buat saya" dalam ≤ 10 kata. Spesifik lebih kuat daripada umum: "Kopi susu gula aren, diantar 30 menit di Bandung" lebih kuat daripada "Kopi terbaik untuk Anda".
- **Subheadline** menjelaskan apa, untuk siapa, dan kenapa beda, dalam satu kalimat.
- **Masalah → solusi**: sebut masalah dengan bahasa pelanggan, lalu tunjukkan bagaimana produk menyelesaikannya.
- **Manfaat, bukan fitur**: "Kulit lembap seharian" lebih kuat daripada "Mengandung hyaluronic acid". Fitur boleh menjadi penjelas.
- **CTA** memakai kata kerja dan hasil: "Pesan Sekarang via WhatsApp", "Amankan Kursi Saya", "Coba Gratis 7 Hari". Gunakan teks CTA yang sama untuk aksi yang sama di seluruh halaman.
- **Urgensi dan kelangkaan** hanya bila benar ada (promo dengan tanggal akhir, kuota nyata).
- **FAQ** menjawab keberatan nyata: harga, pengiriman, garansi, cara pesan, dan waktu proses.
- Bahasa Indonesia yang wajar dan tidak terasa terjemahan. Hindari tanda seru berlebihan, huruf kapital semua, dan emoji beruntun.

## 5. Tinjau, lalu publikasikan

1. Tunjukkan ringkasan kepada pengguna: template yang dipakai, headline, CTA beserta tujuannya, judul SEO, bagian yang masih berupa tanda `[...]`, dan `editorUrl` agar mereka bisa melihat dan merapikan sendiri di editor.
2. Ingatkan pengguna untuk tidak membuka editor situs itu selama Claude masih mengedit, agar perubahan tidak tertimpa.
3. **Publikasikan hanya setelah pengguna setuju**: `publish_page` (satu halaman) atau `publish_site` (semua halaman). Lalu berikan URL live-nya.

## Bila tools tidak tersedia

Kalau tools `landingin` tidak muncul, akun pengguna belum terhubung. Arahkan pengguna sesuai aplikasinya:
- **Claude Code**: jalankan `/mcp`, pilih `landingin`, lalu Authenticate. Browser akan membuka login Landingin; login lalu klik **Izinkan**.
- **Claude di web, desktop, atau HP**: tambahkan connector kustom dengan URL `https://app.landingin.id/mcp`. Petunjuknya ada di dashboard Landingin, menu **Hubungkan Claude**.

Sementara itu, Anda tetap bisa menulis draf copy per section supaya bisa ditempel manual di editor.
