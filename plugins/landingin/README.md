# Landingin

Plugin resmi Landingin untuk Claude. Setelah dipasang, Claude bisa bekerja langsung di akun Landingin Anda: memilih template yang cocok dengan bisnis Anda, membuat situs atau halaman baru, menulis copy yang menjual, menyesuaikan tampilan dengan Brand Kit dan section buatan desainer, mengatur SEO, lalu mempublikasikan halaman setelah Anda setuju.

Claude tidak menggambar desain dari nol. Ia memakai template, gaya siap pakai, section pustaka, serta koleksi Elemen dan Teks buatan desainer Landingin, dan bisa menyesuaikannya sampai ke properti tiap elemen (warna, ukuran, posisi per breakpoint) dengan pemeriksaan tata letak otomatis, jadi hasilnya tetap rapi di desktop, tablet, dan mobile. Setiap perubahan menyimpan versi riwayat lebih dulu dan bisa dipulihkan kapan saja, dan tidak ada yang tampil live sebelum Anda menyetujui publikasi.

## Isi plugin

- **Connector MCP `landingin`** (remote, `https://app.landingin.id/mcp`, login OAuth, tanpa API key).
- **Skill `buat-landing-page`**: alur membuat landing page dari nol sampai siap publikasi.
- **Skill `audit-landing-page`**: audit halaman yang sudah ada, usulan perbaikan sebelum → sesudah, lalu menerapkannya.

## Tools (29)

**Situs dan halaman**
- `list_sites`: daftar situs, halaman, status publikasi, URL live, dan link editor.
- `get_site`: detail satu situs dan halamannya.
- `list_templates`: cari template resmi per kata kunci atau kategori bisnis.
- `create_site`: buat situs baru, langsung dari template; subdomain dibuat otomatis dari nama.
- `create_page`: tambah halaman ke situs yang sudah ada.
- `apply_template_to_page`: ganti seluruh isi halaman dengan template lain.

**Isi dan SEO**
- `get_page_content`: ringkasan isi halaman per section (teks, tombol, gambar, FAQ, hitung mundur).
- `update_page_content`: ubah teks, link tombol, gambar, isi FAQ, hitung mundur, atau sembunyikan elemen. Semua perubahan disimpan sekaligus atau tidak sama sekali.
- `update_page_seo`: nama, slug, judul SEO, dan meta description.

**Foto dan pemeriksaan**
- `find_photos`: cari foto stok gratis dari Unsplash, lengkap dengan pratinjau, supaya Claude bisa memilih foto yang cocok.
- `set_images`: ganti foto elemen, latar kartu, atau latar section dengan foto pilihan atau URL dari Anda.
- `preview_page`: lihat draf halaman sebagai gambar di desktop, tablet, atau mobile, per section atau seluruh halaman, supaya Claude bisa menilai hasilnya seperti pengunjung melihatnya.
- `check_page`: periksa halaman sebelum dilaporkan: foto dan teks yang masih bawaan template, tanda `[...]`, tombol tanpa link, serta teks yang diperkirakan bertumpuk atau meluber di desktop, tablet, dan mobile.

**Desain**
- `get_brand_kit` / `apply_brand_kit`: warna brand, font, logo, atau 8 gaya siap pakai untuk seluruh situs.
- `list_section_library` / `add_library_section`: cari dan sisipkan section pustaka (hero, testimoni, harga, FAQ, CTA, dll.), atau ganti desain section dengan teks lama ikut dibawa.
- `arrange_sections`: urutkan ulang, sembunyikan, atau hapus section.

**Edit per elemen**
- `inspect_page`: kerangka halaman: latar halaman, tone gelap/terang tiap section, warna dan font yang dipakai, serta setiap elemen dengan posisi dan ukurannya.
- `inspect_elements`: properti lengkap seperti panel Inspector editor (gaya, posisi, efek, override tablet/mobile, dan nilai efektifnya) untuk satu section atau beberapa elemen.
- `get_edit_catalog`: skema setiap operasi edit dan katalog jenis elemen, gaya, font, dan efek.
- `search_elements`: cari koleksi Elemen (tombol, bingkai foto, mockup, stiker) dan Teks (kombinasi font) Landingin.
- `edit_elements`: ubah gaya dan posisi, ubah latar section, latar halaman, dan navbar, hapus elemen, tambah elemen baru atau dari koleksi, dalam satu panggilan. Semua langkah disimpan sekaligus atau tidak sama sekali, lalu masalah tata letak baru (teks bertumpuk, tak terbaca, keluar batas) dilaporkan.

**Riwayat versi**
- `list_versions`, `save_version`, `restore_version`: lihat, simpan, dan pulihkan versi situs atau satu halaman.

**Publikasi**
- `publish_page`, `publish_site`, `unpublish_page`: tayangkan atau turunkan halaman, selalu setelah Anda setuju.

## Pemasangan

**Claude Code**

```
/plugin marketplace add landingin-id/claude-plugins
/plugin install landingin@landingin
```

Saat pertama dipakai, jalankan `/mcp`, pilih **landingin**, lalu **Authenticate**. Browser akan membuka halaman login Landingin: masuk, lalu klik **Izinkan**.

**Claude di web, desktop, atau HP**: tambahkan connector kustom dengan URL `https://app.landingin.id/mcp`. Petunjuknya ada di dashboard Landingin, menu **Hubungkan Claude**.

## Keamanan dan privasi

Akses yang diberikan hanya untuk situs, halaman, template, desain, riwayat versi, dan publikasi. Billing, pembayaran, domain, kredit AI, tim, dan pengaturan akun tidak bisa diakses, dan situs tidak bisa dihapus lewat Claude. Akses bisa dicabut kapan saja di dashboard Landingin, menu **Hubungkan Claude → Aplikasi terhubung**. Kebijakan privasi: https://app.landingin.id/legal/kebijakan-privasi

## Contoh permintaan

- "Buatkan landing page jualan kopi susu gula aren di Bandung, tombolnya ke WhatsApp 0812xxxx."
- "Pakai warna brand saya #8a4b2a dan font Playfair Display untuk seluruh situs."
- "Ganti semua foto contoh dengan foto sneakers yang cocok, lalu cek apakah halamannya sudah siap."
- "Ganti desain bagian testimoni dengan yang lebih modern, lalu pindahkan ke atas bagian harga."
- "Ubah tema halaman ini dari gelap jadi terang."
- "Tambahkan stiker 'Promo' di samping harga, dan perbesar judul di mobile."
- "Halaman promo kursus saya sepi pendaftar, tolong audit dan perbaiki copy-nya."
- "Kembalikan halaman ke versi kemarin."

Bantuan: info@landingin.id
