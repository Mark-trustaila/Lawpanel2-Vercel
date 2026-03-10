# LawPanel — Marketing Site

Static landing page for [lawpanel.com](https://lawpanel.com).

## Stack

Single-file static HTML — no build step required. Deployed via [Vercel](https://vercel.com).

## Deploy

**Vercel (recommended)**
1. Push this repo to GitHub
2. Import the repo at [vercel.com/new](https://vercel.com/new)
3. Vercel auto-detects a static site — no configuration needed beyond `vercel.json`
4. Done. Every push to `main` redeploys automatically.

**Local preview**
```bash
# Any static server works, e.g.:
npx serve .
# or
python3 -m http.server 8080
```

## Files

| File | Purpose |
|---|---|
| `index.html` | Full landing page — self-contained (inline CSS, inline SVG assets) |
| `vercel.json` | Security headers + cache rules |
| `.gitignore` | Standard ignores for macOS, Vercel, editors |

## Brand

- Brand dark: `#0d1b2a`
- Brand teal: `#00D4F0` → `#005FCC` (gradient)
- Fonts: [Fraunces](https://fonts.google.com/specimen/Fraunces) (display) · [DM Sans](https://fonts.google.com/specimen/DM+Sans) (body) via Google Fonts
