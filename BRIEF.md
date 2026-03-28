# UNREEL TALENT WEBSITE — BRIEF

## What This Is
Landing page for unreeltalent.ai — selling AI persona services to enterprise brands (Tommy Hilfiger, Brands for Less, fashion/retail/beauty companies in GCC).

## Target Audience
- VP of Marketing at fashion/retail brands
- GCC Regional Managers
- Brand managers with $50K-500K/month influencer budgets
- Marketing agencies

## What They Care About
- ROI — "is this cheaper than influencers?"
- Brand safety — "will this embarrass us?"
- Scalability — "can we do this across markets?"
- Proof — "show me results"

---

## Page Sections (in order)

| # | Section | Purpose | Can Edit Content? |
|---|---------|---------|-------------------|
| 1 | Nav | Logo + links + CTA | ✅ Link text |
| 2 | Hero | Hook — "Influencer marketing without the problems" | ✅ Headline, subline |
| 3 | What We Do | 4 feature cards | ✅ Card text |
| 4 | The Roster | Nadia + Layla talent cards | ✅ Names, niches, stats |
| 5 | Case Study | Nadia's real numbers | ✅ Stats (keep accurate!) |
| 6 | How It Works | 3-step process | ✅ Step descriptions |
| 7 | Comparison | Traditional vs UNREEL table | ✅ Table content |
| 8 | Pricing | $2,500 / $5,000 / Custom | ✅ Prices, features |
| 9 | For Creators | The Unreel Method course | ✅ Description |
| 10 | FAQ | Enterprise questions | ✅ Q&A text |
| 11 | CTA | Book a Strategy Call | ✅ Button text, email |
| 12 | Footer | Company info + links | ✅ Links, address |

---

## Brand Guidelines

### Colors
- Background: `#000000` (black) / `#0a0a0a` / `#111111`
- Gold accent: `#C9A96E` (CTAs, highlights, key numbers)
- Text: `#FFFFFF` (headings), `rgba(255,255,255,0.5)` (body)
- Never use bright colors, neons, or light backgrounds

### Fonts
- Headings: **Space Grotesk** (500/700 weight) — Google Fonts
- Body: **Inter** (300-700 weight) — Google Fonts
- Never use serif fonts

### Tone
- Professional but not corporate-boring
- Confident, not salesy
- Data-driven — use numbers, not adjectives
- Luxury agency meets tech startup

### Logo
- File: `logo-unreel-white.png` (white on transparent)
- Use in nav (~60px height) and footer
- Never use a text-based substitute — always the real PNG

---

## Images Needed (replace placeholders)

Currently the site uses CSS gradient placeholders. Replace with real images:

1. **Nadia roster card** — Best podcast shot or lifestyle image (4:5 ratio)
2. **Layla roster card** — When avatar is ready (4:5 ratio)
3. **Case study section** — 2-3 Nadia Instagram screenshots or grid preview
4. **Hero background** — Optional: subtle dark image of the podcast studio

Image specs:
- Format: WebP or PNG
- Max width: 1200px
- Optimize for web (compress before uploading)

---

## How To Edit

1. Open `index.html` in VS Code or any text editor
2. Search for the text you want to change
3. Edit the text between HTML tags (don't touch the tags themselves)
4. Save and open in browser to preview
5. Commit and push to GitHub

### Things NOT to touch:
- `<style>` block (all the CSS) — unless you know CSS
- `<script>` block at the bottom (animations)
- Class names or IDs
- The `<head>` section (meta tags, fonts)

### Things TO change:
- Any visible text between tags
- Image `src` attributes (when you have real images)
- `mailto:` email addresses
- Link URLs (skool, instagram, etc.)

---

## Deployment

The site deploys to Vercel. Once DNS is pointed:
- Push to `main` branch → auto-deploys to unreeltalent.ai
- Preview any branch at a Vercel preview URL

DNS setup (Sunny handles):
- Add A record: `@` → `76.76.21.21` on GoDaddy
- Or change nameservers to: `ns1.vercel-dns.com` + `ns2.vercel-dns.com`

---

## Contact
- **Content questions** → Raj
- **Design questions** → Tiffany
- **Technical / deployment** → Raven (via Sunny)
- **Final approval** → Sunny

---

*Last updated: March 28, 2026*
