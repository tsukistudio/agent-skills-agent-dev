# agent-skills-agent-dev

Meta skill & dev tools untuk AI agent: skill manager/scout, MCP, testing.

Kumpulan 13 skill untuk AI agent (Muse, Claude Code, dan agent lain yang membaca format `SKILL.md`). Setiap skill ada di folder `skills/<nama-skill>/` dengan `SKILL.md` sebagai pintu masuknya, plus file pendukung (referensi, script, template) bila ada.

## Cara pakai di agent lain

1. Clone repo ini, atau ambil folder skill yang dibutuhkan saja dari `skills/`.
2. Salin folder skill ke direktori skill agent kamu (mis. `~/.claude/skills/` untuk Claude Code, atau folder custom-skills agent kamu).
3. Agent membaca `name` + `description` di frontmatter `SKILL.md` untuk memutuskan kapan skill dipakai; isi lengkapnya dibaca saat skill terpicu.
4. Skill yang menyebut tool/library eksternal (mis. Blender, ffmpeg, Remotion) butuh tool itu terinstall terpisah; cara install per proyek dicatat di dalam skill-nya, tidak ada script instalasi yang dijalankan otomatis dari repo ini.

## Daftar skill (13)

| Skill | Deskripsi |
|---|---|
| [agent-reach](skills/agent-reach/SKILL.md) | 只读读取各平台内容：搜索、读帖、看评论、取字幕、查行情和职位。 Use when 用户提到或贴出链接：小红书/xiaohongshu、B站/bilibili、Twitter/X、Reddit、 YouTube（字幕、转录）、GitHub、V2EX、雪球/股票行情、LinkedIn/Boss直聘 职位、 Instagram、Facebook、小宇宙播客；或说"帮我搜/看看/读一下这个链接"而自带网页 |
| [awesome-muse-skills](skills/awesome-muse-skills/SKILL.md) | Katalog skill Muse dari aicodedecode/awesome-muse-skills (ribuan SKILL.md orisinal + impor terkurasi). Pakai saat mencari skill siap pakai untuk tugas baru, membandingkan pola skill, atau mengambil sa |
| [claude-api](skills/claude-api/SKILL.md) | Reference for the Claude API / Anthropic SDK — model ids, pricing, params, streaming, tool use, MCP, agents, caching, token counting, model migration. TRIGGER — read BEFORE opening the target file; do |
| [mcp-builder](skills/mcp-builder/SKILL.md) | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. Use when building MCP servers to integrate externa |
| [muse-active-learning](skills/muse-active-learning/SKILL.md) | Muse 在任务卡住、结果不符，或准备降低标准、说做不到、请用户付费或补充信息时使用。先判断问题，技术问题先查记忆，缺少适用方法时按需搜索。新方案经用户确认后使用，验收满意后记录。 |
| [muse-doctor](skills/muse-doctor/SKILL.md) | Health-check a Muse / AI-agent workspace before sharing it — scan for leaked secrets, dangerous instructions, broken skill frontmatter, oversized context files, and dead links, then report a graded fi |
| [muse-skill-manager](skills/muse-skill-manager/SKILL.md) | Muse 技能管理中心。用户说装了太多 Skill 记不清、想盘点已安装技能、做技能管理面板、查哪些技能吃灰/重复/冲突、清理闲置技能时使用。只读扫描系统与自定义技能目录，分类盘点、健康体检（绿黄橙红四色）、生成可视化管理空间；使用数据查不到就标未知绝不编造，清理必须经用户确认、先归档可恢复、绝不擅自删除。 |
| [muse-skill-scout](skills/muse-skill-scout/SKILL.md) | Find skill repos on GitHub that people on X are recommending for Muse, keep only posts with real engagement, check repos, report ranked list. Report only, never install without user approval per repo. |
| [muse-xkit](skills/muse-xkit/SKILL.md) | Read X (Twitter) without an API key or account cookies — read posts, read comments, scrape account timelines, search X in five languages, track X trends and keyword velocity, and pull Chinese-platform |
| [playwright-mcp](skills/playwright-mcp/SKILL.md) | Referensi Playwright MCP (microsoft/playwright-mcp), server MCP resmi Microsoft untuk otomasi browser oleh agen AI. Pakai saat menyiapkan kendali browser berbasis accessibility snapshot di klien MCP ( |
| [skill-creator](skills/skill-creator/SKILL.md) | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a skill |
| [varg-publish-skill](skills/varg-publish-skill/SKILL.md) | Turn your agent skill into a varg how to listing: reads a skill folder or repo, checks it against the varg media skill standard, fills the one card format every listing on varg how to (varg.ai/how-to) |
| [webapp-testing](skills/webapp-testing/SKILL.md) | Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend functionality, debugging UI behavior, capturing browser screenshots, and viewing browser l |

## Atribusi & lisensi

Sebagian skill di repo ini adalah ringkasan pola pemakaian yang ditulis ulang dari repo/dokumentasi pihak ketiga, bukan salinan mentah. Sumber dan lisensi aslinya dicantumkan di [ATTRIBUTION.md](ATTRIBUTION.md) dan di dalam `SKILL.md` masing-masing; hak cipta tetap milik pemilik aslinya. Skill tanpa atribusi pihak ketiga boleh dipakai bebas dengan atribusi ke repo ini. Periksa lisensi asal sebelum pemakaian komersial, terutama skill berlisensi GPL/AGPL dan yang lisensinya source-available.

Bagian dari seri repo klaster skill: lihat indeks di repo `agent-skills-index`.
