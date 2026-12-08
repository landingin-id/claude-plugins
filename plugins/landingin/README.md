# Landingin

Plugin resmi Landingin untuk Claude. Setelah dipasang, Claude bisa bekerja langsung di akun Landingin Anda: mencari template yang cocok dengan bisnis Anda, membuat situs atau halaman baru, menulis ulang copy agar lebih menjual, mengatur judul dan meta description untuk SEO, lalu mempublikasikan halaman setelah Anda setuju.

## Isi

- **Connector MCP `landingin`** (remote, `https://app.landingin.id/mcp`): tools untuk situs, halaman, template, isi halaman (teks, link tombol, gambar), SEO, dan publikasi.
- **Skill `buat-landing-page`**: alur membuat landing page dari nol sampai siap publikasi.
- **Skill `audit-landing-page`**: audit halaman yang sudah ada dan usulan perbaikan sebelum → sesudah.

## Pemasangan (Claude Code)

```
/plugin install landingin --marketplace landingin/claude-plugins
```

Saat pertama dipakai, jalankan `/mcp`, pilih **landingin**, lalu **Authenticate**. Browser akan membuka halaman login Landingin: masuk, lalu klik **Izinkan**. Tidak perlu API key atau Node.js.

Akses yang diberikan hanya untuk situs, halaman, template, dan publikasi. Billing, domain, kredit AI, dan pengaturan akun tidak bisa diakses. Akses bisa dicabut kapan saja di dashboard Landingin, menu **Hubungkan Claude → Aplikasi terhubung**.

## Contoh permintaan

- "Buatkan landing page jualan kopi susu gula aren di Bandung, tombolnya ke WhatsApp 0812xxxx."
- "Halaman promo kursus saya sepi pendaftar, tolong audit dan perbaiki copy-nya."
- "Tambahkan halaman pendaftaran webinar ke situs saya, lalu publikasikan."

Claude selalu meminta persetujuan Anda sebelum mempublikasikan halaman.
