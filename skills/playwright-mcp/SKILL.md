---
name: playwright-mcp
description: Referensi Playwright MCP (microsoft/playwright-mcp), server MCP resmi Microsoft untuk otomasi browser oleh agen AI. Pakai saat menyiapkan kendali browser berbasis accessibility snapshot di klien MCP (Claude Code, Cursor, VS Code, Codex) atau membandingkan dengan browser bawaan Muse.
---

# Playwright MCP (referensi library)

Sumber: https://github.com/microsoft/playwright-mcp (Apache-2.0, Microsoft).
Server Model Context Protocol yang memberi agen AI kemampuan otomasi
browser lewat Playwright: buka halaman, klik, ketik, baca hasil.
Agen membaca **accessibility snapshot** terstruktur, jadi tidak butuh
model vision dan aksi menunjuk elemen bernama, bukan piksel.

Syarat: Node.js 18+ (panduan terbaru menyebut 20+) dan klien MCP.
Versi paket masih 0.0.x — nama tool/opsi bisa berubah antar rilis,
selalu cocokkan flag dengan README versi terpasang.

## Konfigurasi standar

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

Contoh per klien:

```bash
claude mcp add playwright npx @playwright/mcp@latest
claude mcp add --scope user playwright -- npx @playwright/mcp@latest --headless --isolated
codex mcp add playwright npx "@playwright/mcp@latest"
```

Opsi berguna: `--headless`, `--isolated` (profil bersih per sesi),
`--port` untuk mode HTTP (default stdio). Image Docker resmi
`mcr.microsoft.com/playwright/mcp` saat ini hanya Chromium headless.

## Catatan lingkungan ini

- Di Muse, pekerjaan browser memakai browser bawaan dan connector resmi;
  skill ini referensi untuk menyiapkan Playwright MCP di klien eksternal,
  bukan pengganti jalur browser Muse.
- Jangan menjalankan server MCP eksternal atau mengubah konfigurasi klien
  user tanpa persetujuan eksplisit; sesi browser terautentikasi adalah
  permukaan sensitif (login, cookie, data akun).
- Untuk pengujian web lokal, padukan dengan skill `webapp-testing` yang
  sudah ada.
