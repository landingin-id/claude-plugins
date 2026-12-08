# Landingin untuk Claude

Marketplace plugin resmi Landingin. Plugin `landingin` menghubungkan Claude ke akun Landingin Anda supaya Claude bisa memilih template, menulis copy yang menjual, mengatur SEO, dan mempublikasikan landing page langsung dari percakapan.

Isi plugin:

| Komponen | Fungsi |
|---|---|
| Connector MCP `landingin` (remote, `https://app.landingin.id/mcp`, login OAuth) | 12 tools: situs, halaman, template, isi halaman, SEO, publikasi |
| Skill `buat-landing-page` | Alur membuat landing page dari nol: wawancara singkat, pilih template, tulis copy, review, publikasi |
| Skill `audit-landing-page` | Audit halaman yang sudah ada dengan daftar periksa konversi, lalu usulan perbaikan sebelum → sesudah |

## Pemasangan (Claude Code)

```
/plugin marketplace add landingin-id/claude-plugins
/plugin install landingin@landingin
```

Lalu jalankan `/mcp`, pilih **landingin**, dan **Authenticate**: login ke Landingin di browser, lalu klik **Izinkan**. Tidak perlu API key atau Node.js.

Pengguna Claude di web, desktop, atau HP tidak perlu plugin: cukup tambahkan connector kustom dengan URL `https://app.landingin.id/mcp` (petunjuknya ada di dashboard Landingin, menu **Hubungkan Claude**).

Alternatif tanpa OAuth (mis. untuk otomasi): paket npm `landingin-mcp` dengan API key, lihat [npm `landingin-mcp`](https://www.npmjs.com/package/landingin-mcp).

## Struktur

```
.claude-plugin/marketplace.json      daftar plugin di marketplace ini
plugins/landingin/
  .claude-plugin/plugin.json         metadata plugin
  .mcp.json                          koneksi ke MCP remote https://app.landingin.id/mcp
  skills/buat-landing-page/SKILL.md
  skills/audit-landing-page/SKILL.md
```
