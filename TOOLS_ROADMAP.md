# Tools Roadmap

Planned tools to add to tools.thevegamind.com.

## Priority Queue

| # | Tool | Type | Status |
|---|------|------|--------|
| 1 | Image OCR | Non-AI (Tesseract.js) | pending |
| 2 | FAQ Generator | AI (Groq) | pending |
| 3 | Regex Generator | AI (Groq) | pending |

## Developer Utilities (non-AI)

| Tool | What it does | Status |
|------|-------------|--------|
| JSON → TypeScript Types | Paste JSON, get TS interfaces | pending |
| Markdown → HTML | Live preview converter | pending |
| CRON Expression Generator | GUI builder + plain English explanation | pending |
| Diff Checker | Paste two texts, see line-by-line differences | pending |
| Hash Generator | MD5 / SHA1 / SHA256 from text input | pending |
| JWT Decoder | Decode JWT payload and header | pending |
| Word / Character Counter | Count with reading time estimate | pending |

## AI Tools (Groq-powered)

> Groq API key required. Route calls server-side via Astro API routes or n8n webhooks to keep key hidden.

| Tool | What it does | Status |
|------|-------------|--------|
| Code Explainer | Paste any code → plain English explanation | pending |
| SQL Query Builder | Describe what you need → get SQL query | pending |
| Privacy Policy / Terms Generator | Industry + details → legal boilerplate | pending |
| Cold Email Writer | Target + offer → personalized email draft | pending |
| Document Summarizer | Paste long content → TL;DR summary | pending |

## Notes

- AI tools use `llama-3.3-70b-versatile` model on Groq (free tier)
- Keep Groq API key server-side only — never expose in frontend
- Preferred backend: Astro SSR API routes (`src/pages/api/`) or n8n webhooks
