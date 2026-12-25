---
name: audit-landing-page
description: Audit dan perbaiki copy landing page yang sudah ada di akun Landingin pengguna (headline, CTA, alur section, SEO). Gunakan saat pengguna bilang halamannya sepi pembeli, konversinya rendah, minta review atau saran perbaikan halaman Landingin, atau minta copy-nya dibuat lebih menjual.
---

# Audit landing page di Landingin

## 1. Ambil isi halaman

1. `list_sites`, lalu pastikan situs dan halaman mana yang dimaksud. Tanyakan bila ada lebih dari satu kandidat.
2. `get_business` untuk nomor WhatsApp, produk, dan harga asli, lalu cocokkan dengan isi halaman. `get_page_content` untuk seluruh isi halaman dan `check_page` untuk temuan otomatis (foto dan teks bawaan template, tanda `[...]`, tombol tanpa link, teks yang bertumpuk atau meluber). `get_site` memberi URL live dan status publikasi. Untuk menilai tampilan, lihat halamannya dengan `preview_page` (desktop dan mobile), lalu periksa detailnya (kontras CTA, ukuran judul, tema gelap/terang) dengan `inspect_page` dan `inspect_elements`; perbaikannya diterapkan dengan `edit_elements` setelah pengguna setuju.
3. Tanyakan konteks yang belum diketahui: produk, target pembeli, aksi utama yang diinginkan, dan sumber traffic (iklan Meta/TikTok, Google, organik, atau bio Instagram). Pengunjung dari iklan butuh pesan yang sama persis dengan iklannya.

## 2. Nilai dengan daftar periksa

Beri setiap poin status ✅ baik, ⚠️ perlu perbaikan, atau ❌ masalah besar, disertai kutipan teks aslinya:

1. **Kejelasan 5 detik**: apakah headline dan subheadline menjelaskan apa yang dijual, untuk siapa, dan manfaat utamanya?
2. **CTA**: apakah ada satu aksi utama yang jelas di hero dan diulang setelah bagian penting? Apakah teksnya berupa kata kerja + hasil? Apakah `href` setiap tombol terisi dan mengarah ke tujuan yang benar (bukan `#` kosong atau link contoh template)?
3. **Sisa teks template**: masih ada lorem ipsum, nama bisnis contoh, nomor contoh, atau testimoni contoh?
4. **Alur persuasi**: masalah → solusi → manfaat → bukti → penawaran → jawaban keberatan (FAQ) → CTA. Bagian mana yang hilang atau urutannya janggal?
5. **Manfaat vs fitur**: apakah copy bicara hasil untuk pelanggan, atau hanya daftar spesifikasi?
6. **Bukti**: apakah ada testimoni, angka, atau jaminan yang nyata? Tandai klaim yang terdengar dikarang karena itu merusak kepercayaan.
7. **Keberatan**: harga, ongkir, garansi, cara pesan, dan waktu proses. Sudah terjawab?
8. **SEO**: `title` (≤ 60 karakter, ada kata kunci produk) dan `description` (120–160 karakter).
9. **Foto**: apakah foto masih bawaan template atau tidak sesuai produk? Usulkan penggantinya lewat `find_photos` + `set_images`, atau minta foto asli dari pengguna.
10. **Sisa template**: apakah FAQ (`items` pada elemen `accordion`) dan hitung mundur (`countdown`) masih berisi isi bawaan template atau urgensi tanpa promo nyata? Perbaiki lewat `items`/`countdown`, atau sembunyikan dengan `hidden: true`.
11. **Konsistensi mobile**: elemen dengan `hiddenOn` berpasangan. Apakah versi desktop dan mobile menyampaikan pesan yang sama?

## 3. Usulkan perbaikan

- Urutkan dari dampak terbesar, biasanya headline, CTA, lalu bukti.
- Untuk setiap perbaikan, tampilkan teks **sebelum → sesudah** dan alasan singkatnya.
- Jaga panjang teks mendekati aslinya (±30%) agar komposisi desainnya terjaga.
- Jangan mengarang testimoni, angka, atau sertifikasi. Pakai tanda `[...]` untuk data yang harus diisi pengguna.
- Perubahan struktur (menambah, mengganti, atau memindah section) dilakukan dengan `add_library_section` dan `arrange_sections`. Sertakan `editorUrl` bila pengguna ingin merapikan sendiri di editor.

## 4. Terapkan bila disetujui

1. Setelah pengguna setuju (semua usulan atau sebagian), kirim satu `update_page_content`, lalu `set_images` dan `update_page_seo` bila perlu. Jalankan `check_page` lagi untuk memastikan tidak ada yang tertinggal.
   Masalah alur (bagian hilang atau urutan janggal) diperbaiki dengan `add_library_section` dan `arrange_sections`; masalah tampilan (warna tidak konsisten, kontras rendah) dengan `apply_brand_kit`. Setiap perubahan menyimpan versi riwayat, jadi bisa dibatalkan dengan `restore_version`.
2. Ingatkan pengguna untuk menutup editor situs itu selama perubahan diterapkan.
3. Perubahan tersimpan sebagai draf. Tawarkan `publish_page` dan jalankan hanya setelah pengguna setuju.
4. Sarankan cara mengukur dampaknya: bandingkan konversi sebelum dan sesudah di menu Analytics Landingin, atau uji dua versi dengan fitur A/B testing (Experiments) bila pengguna punya traffic yang cukup.
