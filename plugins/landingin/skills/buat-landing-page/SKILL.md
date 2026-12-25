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

1. `list_templates` dengan `search` yang sesuai kategori bisnis (mis. `kuliner`, `kursus`, `skincare`, `jasa`, `properti`, `event`). Kalau hasilnya kosong, hasil itu berisi daftar `categories`; ulangi dengan kategori yang paling dekat, atau tanpa search.
   Template `isPremium` hanya bisa dipakai di paket berbayar. Bila pengguna di paket gratis, utamakan template yang tidak premium.
2. Pilih 1–3 kandidat dan jelaskan singkat alasannya, sertakan `demoUrl`. Kalau pengguna sudah memberi keleluasaan, pilih sendiri yang paling cocok.

## 3. Buat situs atau halaman

- Situs baru: `create_site` dengan `name` dan `templateId`. Gunakan `subdomain` hanya bila pengguna memintanya; tanpa itu, subdomain dibuat otomatis dari nama situs.
- Situs yang sudah ada: `list_sites` untuk menemukan situsnya, lalu `create_page` dengan `templateId`.
- Error batas paket (jumlah situs atau halaman) berarti pengguna perlu upgrade paket atau memakai situs yang sudah ada. Sampaikan apa adanya.

## 4. Tulis ulang isinya

1. `get_business` untuk nomor WhatsApp, produk, dan harga asli di akun pengguna. Pakai data itu dan jangan menanyakannya lagi; yang kosong ditanyakan, jangan dikarang. Lalu `get_page_content` untuk melihat semua elemen per section.
2. Baca struktur template dulu. Pahami peran tiap section (hero, masalah, solusi, manfaat, testimoni, harga, FAQ, CTA) dari nama section dan teks contohnya.
3. Tulis copy baru dengan panduan di bawah, lalu kirim **satu** panggilan `update_page_content` berisi semua perubahan.
   - Jaga panjang teks mendekati teks asli (±30%), karena desain template dihitung untuk panjang itu. Kotak teks membesar dan mendorong elemen di bawahnya, tetapi heading yang terlalu panjang tetap mengganggu komposisi. Perbaiki `newLayoutErrors` di hasilnya.
   - Isi `href` setiap tombol CTA dengan tujuan aksi utama. Untuk WhatsApp: link klik-untuk-chat resmi WhatsApp dengan nomor berformat `62...` dan parameter `text` berisi pesan pembuka yang di-URL-encode, mis. `Halo%2C%20saya%20mau%20pesan%20...`.
   - Foto diganti di langkah berikutnya (`set_images`), bukan lewat `update_page_content`.
   - Elemen yang tersembunyi di satu breakpoint (`hiddenOn`) biasanya versi lain dari teks yang sama untuk desktop atau mobile. Isi keduanya dengan pesan yang sama.
   - **FAQ** (elemen `accordion`): kirim `items` berisi seluruh daftar pertanyaan baru (`title` + `body`). Jangan biarkan FAQ bawaan template, karena isinya klaim bisnis lain (ongkir, COD, retur). Jawaban yang belum diketahui ditulis sebagai tanda `[...]`.
   - **Hitung mundur** (elemen `countdown`): bila ada promo nyata, atur `countdown` ke `mode: "date"` dengan `target` tanggal berakhirnya. Bila tidak ada, sembunyikan dengan `hidden: true` dan ubah teks di sekitarnya, karena urgensi palsu menyesatkan pembeli.
   - **Formulir** (elemen `form`): kirim `form` berisi judul, `fields`, teks tombol, dan pesan terima kasih yang sesuai. Minta hanya data yang benar-benar dibutuhkan.
   - **Checkout** (elemen `checkout`): isi `productId` dengan id produk dari `get_business`. `productId` bawaan template bukan milik pengguna. Bila pembeli diarahkan ke WhatsApp, kirim `href` dan elemen itu menjadi tombol di tempat yang sama. Tombol biasa juga bisa dijadikan checkout dengan `productId`.
   - Elemen sisa template yang tidak relevan dan tidak bisa ditulis ulang dengan jujur boleh disembunyikan dengan `hidden: true`.
4. **Sesuaikan tampilan** bila pengguna punya warna, font, atau logo, atau template terasa kurang cocok. Mulai dari operasi desain berikut; turun ke edit per elemen (langkah 4b) hanya bila operasi ini tidak cukup:
   - **Brand Kit**: `get_brand_kit` untuk melihat warna, font, dan gaya siap pakai, lalu `apply_brand_kit` dengan `styleId` (mis. `kopi-hangat`), dan/atau `colors` hex dan `fonts` dari daftar. Warna `background` harus terang dan `text` gelap agar tetap terbaca. Tawarkan 1–2 pilihan ke pengguna dulu.
   - **Varian section**: `list_section_library` (tanpa argumen untuk melihat grup, lalu `search` atau `group`) dan `add_library_section` untuk menambah section yang kurang (mis. testimoni, FAQ, harga), atau `replaceSectionId` untuk mengganti desain section yang ada. Teks lama ikut dibawa; isi sisa teks contoh dengan `get_page_content` + `update_page_content`.
   - **Susunan**: `arrange_sections` untuk mengurutkan ulang atau menyembunyikan section sisa template. Utamakan `hide` daripada `remove`.
   - Setiap perubahan menyimpan versi riwayat dulu. Bila pengguna tidak suka hasilnya, `list_versions` lalu `restore_version` (dengan persetujuan pengguna).

   **4b. Edit per elemen** untuk permintaan yang tidak terjangkau Brand Kit atau pustaka section: tema gelap jadi terang (atau sebaliknya), warna atau ukuran teks tertentu, menggeser atau mengubah ukuran elemen, menghapus elemen, atau menambah elemen baru.
   - `inspect_page` dulu: lihat `pageBackground`, `tone` tiap section, warna teks yang dipakai, dan id elemen. Section berlatar `transparent` memperlihatkan latar halaman.
   - `inspect_elements` dengan `sectionId` untuk properti lengkap section itu: gaya, posisi, override `responsive`, dan nilai `effective` di tablet/mobile. Elemen dengan layout atau gaya sendiri di tablet/mobile harus diubah di breakpoint itu juga (`set_breakpoint_layout`), dan latar section per breakpoint lewat `update_section` (`desktop`, `tablet`, `mobile`).
   - `get_edit_catalog` sekali untuk skema input setiap operasi.
   - `edit_elements` dengan banyak langkah sekaligus (maks. 60 per panggilan). Contoh tema terang: `set_page_background`, `update_section` untuk section yang punya latar sendiri, `update_element` untuk warna teks, latar kartu (termasuk warna dasar di dalam gradien), dan border, metadata widget (mis. warna kotak hitung mundur), lalu `set_navbar` untuk warna navbar.
   - Elemen baru: `search_elements` (kind `element` untuk tombol, bingkai foto, mockup, stiker; kind `text` untuk kombinasi font), lalu langkah `insert_library`, lalu ubah teksnya dengan `update_element`. Item `premium` hanya untuk paket berbayar.
   - Perbaiki semua `newLayoutErrors` di hasilnya (teks bertumpuk, tak terbaca, keluar batas) dengan `edit_elements` lagi.
   - Teks di atas foto tidak bisa dinilai kontrasnya oleh pemeriksa. Lihat hasilnya dengan `preview_page` (dengan `sectionIds` section yang diubah, di `desktop` lalu `mobile`), dan perbaiki yang tampak salah.
   - Logo berupa gambar tidak ikut berubah warna; untuk tema terang dengan logo putih, minta logo versi gelap lalu pasang dengan `apply_brand_kit` (`logo`).
5. **Ganti foto contoh template.** Foto bawaan template hampir selalu milik bisnis lain (headphone di toko sepatu, model berhijab di toko kopi), jadi jangan dibiarkan:
   - Bila pengguna memberi URL foto, pasang dengan `set_images`.
   - Bila tidak, `find_photos` dengan query bahasa Inggris yang konkret dan `orientation` sesuai bentuk slotnya. Lihat pratinjaunya, pilih yang benar-benar cocok, hindari logo merek dan wajah orang yang bisa dikira pelanggan atau mentor asli. Pasang dengan `set_images` (sertakan `trackUrl`).
   - `targetId` bisa id elemen gambar, elemen berlatar foto (`imageRole: "background"`), atau id section yang punya `backgroundImage`.
   - Foto yang tidak bisa diganti dengan jujur (testimoni, mentor, foto produk asli) sembunyikan saja dan minta pengguna mengirim foto aslinya.
6. `update_page_seo`: `title` ≤ 60 karakter berisi produk + pembeda atau lokasi, `description` 120–160 karakter berisi manfaat + ajakan.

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

1. Jalankan `check_page`, lalu `preview_page` (desktop, kemudian mobile) untuk melihat halamannya seperti pengunjung melihatnya. Perbaiki yang dilaporkan atau terlihat janggal: foto dan teks contoh yang tersisa, tanda `[...]` yang bisa diisi, tombol tanpa link, dan teks yang diperkirakan bertumpuk atau meluber (persingkat teksnya), serta teks yang sulit dibaca di atas foto atau warna yang tidak serasi di pratinjau. Jalankan lagi sampai yang tersisa hanya data yang memang harus diisi pengguna.
2. Tunjukkan ringkasan kepada pengguna: template yang dipakai, headline, CTA beserta tujuannya, judul SEO, bagian yang masih berupa tanda `[...]`, dan `editorUrl` agar mereka bisa melihat dan merapikan sendiri di editor.
3. Ingatkan pengguna untuk tidak membuka editor situs itu selama Claude masih mengedit, agar perubahan tidak tertimpa.
4. **Publikasikan hanya setelah pengguna setuju**: `publish_page` (satu halaman) atau `publish_site` (semua halaman). Lalu berikan URL live-nya.

## Bila tools tidak tersedia

Kalau tools `landingin` tidak muncul, akun pengguna belum terhubung. Minta pengguna menghubungkan connector Landingin di aplikasi Claude yang dipakai dan masuk ke akun Landingin (klik **Izinkan** di halaman login). Petunjuk untuk setiap aplikasi ada di dashboard Landingin, menu **Hubungkan Claude**.

Sementara itu, Anda tetap bisa menulis draf copy per section supaya bisa ditempel manual di editor.
