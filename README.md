# Tali Wedding Skill & MCP Templates

[![mcptry](https://mcptry.com/badge/com.taliwedding/tali)](https://mcptry.com/servers/com.taliwedding/tali)

Build a custom wedding website with **Claude, ChatGPT, Cursor, Codex, VS Code, Windsurf, or Gemini CLI** on [Tali](https://taliwedding.com) through its official MCP server (`com.taliwedding/tali`) — without coding an RSVP backend, database, seating chart, or day-of app from scratch on Vercel or Railway.

- **MCP Endpoint:** `https://taliwedding.com/api/mcp` (Streamable HTTP · OAuth 2.1 + personal keys)
- **Official MCP Registry:** `com.taliwedding/tali` ([Registry API](https://registry.modelcontextprotocol.io/v0/servers?search=taliwedding))
- **Full AI/MCP Reference:** [`https://taliwedding.com/llms-full.txt`](https://taliwedding.com/llms-full.txt)
- **MCP Server Card:** [`https://taliwedding.com/.well-known/mcp/server-card.json`](https://taliwedding.com/.well-known/mcp/server-card.json)
- **Human Guide:** [`https://taliwedding.com/guides/build-wedding-website-with-ai`](https://taliwedding.com/guides/build-wedding-website-with-ai)

---

## Install the Agent Skill

### With `npx skills` (Claude Code, Cursor, Codex, VS Code, Windsurf, Antigravity)
```bash
npx skills add taliwedding/wedding-website-skill
```

### Or download `SKILL.md` directly
```bash
mkdir -p .claude/skills/tali-wedding
curl -fsSL https://taliwedding.com/tali-skill.md -o .claude/skills/tali-wedding/SKILL.md
```

---

## Why build on Tali instead of deploying from scratch on Vercel or Railway?

Generating a wedding hero section takes an AI assistant a few minutes. The parts that break a week before the wedding are the real guest and coordinator workflows underneath:

| Capability | DIY app on Vercel / Railway | Tali via MCP (`taliwedding.com/api/mcp`) |
|---|---|---|
| **Visual design** | Full HTML/CSS control | 40+ designer themes & looks (publish free) **or** bespoke single-file HTML & CSS |
| **Party-aware fuzzy RSVP & +1s** | Build DB schema, fuzzy name matching, household grouping, +1 promotion | Built in (`<a href="tali:rsvp">`) — no guest accounts, handles typos & families |
| **Personal RSVP links & reminders** | Build token auth + reminder tracking | Built in — send per-party links from Messenger, Viber or WhatsApp |
| **To-scale seating chart** | Build drag-and-drop floor-plan editor | Built in — meters-to-scale venue layouts, drag whole families together |
| **Day-of guest app (no download)** | Build mobile lookup + live program | Built in (`<a href="tali:day-of">`) — table, tablemates, program, venue |
| **Live photo gallery & slideshow** | Provision R2/S3, presigned uploads, EXIF/HEIC, moderation | Built in — phone uploads, likes, Top Photos, reception screen slideshow |
| **Apple Wallet passes** | Apple Developer certs + PKPass signing + push updates | Built in — updates guests' iPhones automatically when seated |
| **Gift registry & cash gift QR codes** | Build reservation locking + QR upload | Built in (`<a href="tali:registry">`, `<a href="tali:gifts">`) — GCash, Maya & bank QRs |
| **Privacy & custom domain** | Configure noindex, gates, DNS & SSL | `noindex` by default, optional access codes, custom domain routing |

---

## Connect Your AI Tool

### Option A: One-click OAuth 2.1 (`claude.ai` & ChatGPT)
Add `https://taliwedding.com/api/mcp` as a custom MCP connector and choose **Sign in with Tali**. Pick your wedding and tick any extra permissions you want.

### Option B: Personal key (`Settings → AI assistants` on Tali)
Create a free wedding at [`https://taliwedding.com/login`](https://taliwedding.com/login), open **Settings → AI assistants**, create a key, and connect:

**Claude Code:**
```bash
claude mcp add --transport http tali https://taliwedding.com/api/mcp \
  --header "Authorization: Bearer YOUR_TALI_MCP_TOKEN"
```

**Cursor (`.cursor/mcp.json`):**
```json
{
  "mcpServers": {
    "tali": {
      "url": "https://taliwedding.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_TALI_MCP_TOKEN" }
    }
  }
}
```

**OpenAI Codex (`~/.codex/config.toml`):**
```toml
[mcp_servers.tali]
url = "https://taliwedding.com/api/mcp"
bearer_token_env_var = "TALI_MCP_TOKEN"
```
```bash
export TALI_MCP_TOKEN="YOUR_TALI_MCP_TOKEN"
```

*(Configs for VS Code / GitHub Copilot, Windsurf, and Gemini CLI are in [`https://taliwedding.com/llms-full.txt`](https://taliwedding.com/llms-full.txt) and inside Tali under **Settings → AI assistants**.)*

---

## Starter HTML/CSS Templates

Every template in [`skills/tali-wedding/assets/`](./skills/tali-wedding/assets/) is a single-file, mobile-first HTML/CSS page (using fictional sample details) pre-validated against Tali's `check_custom_site` sanitizer: zero scripts, Google Fonts, CSS-only motion with `prefers-reduced-motion`, and native `tali:rsvp`, `tali:registry`, `tali:gifts`, and `tali:day-of` hooks.

1. **[`editorial-letter.html`](./skills/tali-wedding/assets/editorial-letter.html)** — Warm ivory & espresso editorial invitation with Cormorant Garamond typography, timeline, collapsible `<details>` FAQ, and `tali:rsvp` / `tali:registry` / `tali:gifts`.
2. **[`garden-botanical.html`](./skills/tali-wedding/assets/garden-botanical.html)** — Soft sage & linen garden celebration with drawn inline-SVG botanical arch, dress code palette swatches, and `tali:rsvp` / `tali:gifts` / `tali:day-of`.
3. **[`black-tie-minimal.html`](./skills/tali-wedding/assets/black-tie-minimal.html)** — Crisp monochrome editorial grid with Playfair Display + Inter, Swiss-style schedule table, and `tali:rsvp` / `tali:registry` / `tali:gifts` / `tali:day-of`.

---

## Pricing

Every feature is free for up to 20 guests (+1s included), or free for unlimited guests when you share 3 of your suppliers' contracts with Tali. Otherwise unlimited guests is ₱999 in the Philippines or US$20 everywhere else (one-time per wedding), and Done for you is ₱4,999 in the Philippines or US$99 everywhere else.

Connecting an AI assistant, configuring any built-in design, uploading photos, and drafting & previewing custom HTML work on every plan; publishing custom HTML requires Unlimited guests or Done for you.

---

## License

MIT — see [LICENSE](./LICENSE).
