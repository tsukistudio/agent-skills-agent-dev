# agent-skills-agent-dev

Meta skill & dev tools untuk AI agent: skill manager/scout, MCP, testing.

Kumpulan 14 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (14)

| Skill | Deskripsi |
|---|---|
| [agent-reach](skills/agent-reach/SKILL.md) | > |
| [anti-slop](skills/anti-slop/SKILL.md) | Filter anti-slop (miqdadbadjuber/anti-slop) untuk menolak hasil AI yang generik pada UI, halaman web, copywriting/caption, visual konten, dan komentar kode. Pak |
| [claude-api](skills/claude-api/SKILL.md) | /- |
| [find-skills](skills/find-skills/SKILL.md) | Find Skills (vercel-labs/skills) untuk menemukan skill agent dari ekosistem terbuka skills.sh — cek leaderboard dulu, cari per kata kunci, verifikasi jumlah ins |
| [mcp-builder](skills/mcp-builder/SKILL.md) | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. Use when b |
| [muse-active-learning](skills/muse-active-learning/SKILL.md) | Muse 在任务卡住、结果不符，或准备降低标准、说做不到、请用户付费或补充信息时使用。先判断问题，技术问题先查记忆，缺少适用方法时按需搜索。新方案经用户确认后使用，验收满意后记录。 |
| [muse-doctor](skills/muse-doctor/SKILL.md) | Health-check a Muse / AI-agent workspace before sharing it — scan for leaked secrets, dangerous instructions, broken skill frontmatter, oversized context files, |
| [muse-skill-scout](skills/muse-skill-scout/SKILL.md) | Find skill repos on GitHub that people on X are recommending for Muse, keep only posts with real engagement, check repos, report ranked list. Report only, never |
| [muse-xkit](skills/muse-xkit/SKILL.md) | Read X (Twitter) without an API key or account cookies — read posts, read comments, scrape account timelines, search X in five languages, track X trends and key |
| [playwright-mcp](skills/playwright-mcp/SKILL.md) | Referensi Playwright MCP (microsoft/playwright-mcp), server MCP resmi Microsoft untuk otomasi browser oleh agen AI. Pakai saat menyiapkan kendali browser berbas |
| [skill-creator](skills/skill-creator/SKILL.md) | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an e |
| [skill_library_curation](skills/skill_library_curation/SKILL.md) |  |
| [varg-video-formats](skills/varg-video-formats/SKILL.md) | Paket format video Varg: birthday, occasion, music video, podcast, mockups, video editing, edit library, publish skill sebagai bab referensi. |
| [webapp-testing](skills/webapp-testing/SKILL.md) | Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend functionality, debugging UI behavior, capturing br |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
