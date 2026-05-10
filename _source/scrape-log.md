# Nuffield Health Brand Scrape Log

Agent: portal.research.brand-scout
Date: 2026-05-10
Tool: firecrawl MCP (`mcp__firecrawl__firecrawl_scrape`, `mcp__firecrawl__firecrawl_search`) + curl for binary downloads.

---

## URLs visited

| # | URL | Status | What was extracted |
|---|-----|--------|--------------------|
| 1 | https://www.nuffieldhealth.com | 200 | Branding format (full); rawHtml (515 kB cache); links list (≈300) |
| 2 | https://www.nuffieldhealth.com/about-us | 200 | Branding format |
| 3 | https://www.nuffieldhealth.com/corporate-healthcare | 200 | Branding format + links |
| 4 | https://www.nuffieldhealth.com/health-assessments | 200 | Branding format + links (canonical 360 product page hub; specific products under /health-assessments/360-health-assessment, /360-plus-health-assessment) |
| 5 | https://www.nuffieldhealth.com/about-us/media-centre/press-releases | 200 | Branding format (no `/brand`, `/styleguide`, `/brand-centre` paths exist on Nuffield's site — confirmed via firecrawl_search) |
| 6 | https://www.nuffieldhealth.com/downloads/ar19-brand-leadership | 200 (PDF) | "Brand leadership" annual report section — text only, no swatches |
| 7 | https://www.nuffieldhealth.com/assets/dist/images/logo_inverse.svg | 200 | SVG logo, downloaded via curl |
| 8 | https://www.nuffieldhealth.com/assets/dist/fonts/NuffieldSans-Regular-7f88adab.woff | 200 | Custom font, downloaded |
| 9 | https://www.nuffieldhealth.com/assets/dist/fonts/NuffieldSans-Bold-fa61a48a.woff | 200 | Custom font, downloaded |
| 10 | https://www.nuffieldhealth.com/local/1b/fb/.../how-you-feel-tomorrow-starts-today-1.jpg | 200 | OG hero image, downloaded |

`firecrawl_search` for `site:nuffieldhealth.com brand OR press OR media OR styleguide` returned 8 hits — none are a public brand-asset/style-guide download (no `/brand`, `/brand-centre`, `/press-kit`, `/styleguide`). The closest is a "Using our brand identity in PowerPoint" PDF (`/downloads/fusion-network-...`) which is locked to a different topic, and the text-only AR19 brand-leadership chapter cited above.

---

## Raw findings per page

### Homepage (firecrawl `branding` extractor — confidence 0.925)

```json
{
  "colorScheme": "light",
  "fonts": [
    { "family": "Poppins", "role": "body" },
    { "family": "Nuffield", "role": "heading" }
  ],
  "colors": {
    "primary":     "#3E7D34",
    "secondary":   "#005C6B",
    "accent":      "#00A200",
    "background":  "#FFFFFF",
    "textPrimary": "#00A200",
    "link":        "#00A200"
  },
  "components.buttonPrimary": {
    "background": "#3E7D34", "textColor": "#FFFFFF",
    "borderRadius": "48px"
  },
  "components.input": {
    "borderRadius": "38px", "textColor": "#5F6062"
  }
}
```

### Corporate-healthcare page (`branding` extractor — confidence 0.925)
Identical primary/secondary/accent palette. `buttonPrimary.background` here is `#00A200` (the brighter accent green) with **0px** border-radius — used on enquiry CTAs. Hints at a two-button system: rounded forest-green pill (consumer/gym CTA) and square bright-green rectangle (corporate enquiry CTA).

### Health-assessments page
Same palette. `buttonPrimary` reverts to `#3E7D34` rounded-48px pill. h2 set to 30px on this layout (vs 36px on home/corporate).

### Media Centre / Press Releases page
Same palette confirmed across this page too.

### Logo SVG inspection
`logo_inverse.svg` — viewBox `0 0 145 48`, single `fill="#FEFEFE"` group (white). This is the **inverse / white-on-dark** lock-up. It's the only logo file referenced in the live site; the dark-on-light variant is not exposed at a guessable path. Generator metadata says **Sketch 41 (35326)**.

---

## Raw colour evidence pulled from rendered homepage HTML/CSS

Counts of literal hex codes found in the page source (from cached firecrawl rawHtml, 515 KB):

| Hex | Count | Notes |
|-----|-------|-------|
| `#333333` | 2 | dark grey body text fallback |
| `#f4f4f4` | 2 | light grey background utility |
| `#ffffff` | 2 | white |
| `#00a200` | 1 | accent / link green |
| `#ffc82c` | 1 | yellow accent (secondary CTA / highlight) |
| `#008700` | 1 | darker green (likely hover state for #00a200) |

`rgb(...)` colour usages observed in inline styles / SVG fills:

| RGB | Hex | Count | Likely role |
|-----|-----|-------|-------------|
| `rgb(10, 92, 106)` | `#0A5C6A` | 3 | deep teal — primary brand colour (largest count) |
| `rgb(0, 92, 107)` | `#005C6B` | 1 | matches firecrawl-detected `secondary` value |
| `rgb(62, 125, 52)` | `#3E7D34` | 1 | matches firecrawl-detected `primary` (forest green) |
| `rgb(255, 161, 87)` | `#FFA157` | 1 | warm orange accent (peach / coral) |
| `rgb(200, 132, 143)` | `#C8848F` | 1 | dusty pink |
| `rgb(200, 133, 144)` | `#C88590` | 1 | dusty pink (variant) |
| `rgb(235, 242, 254)` | `#EBF2FE` | 1 | very pale blue tint |
| `rgba(172, 53, 0, 1)` | `#AC3500` | 1 | burnt orange (likely error/alert) |
| `rgb(81, 81, 81)` | `#515151` | 1 | mid-grey |
| `rgb(217, 217, 217)` / `rgb(230, 230, 230)` / `rgb(250, 250, 250)` | greys | greyscale neutrals |

> Pattern: the "deep teal" (`#0A5C6A` ≈ `#005C6B`) appears 4× across rgb+hex paths in the homepage source — strongest single colour signal. The forest green `#3E7D34` is the live primary CTA colour. The bright `#00A200` is the link / accent colour. Yellow `#FFC82C` and peach `#FFA157` are tertiary highlights.

---

## Typography raw evidence

- `font-family: Arial, sans-serif` — **fallback only** (1 occurrence, in a small inline style).
- Custom font files served from the Nuffield CDN:
  - `https://www.nuffieldhealth.com/assets/dist/fonts/NuffieldSans-Regular-7f88adab.woff`
  - `https://www.nuffieldhealth.com/assets/dist/fonts/NuffieldSans-Bold-fa61a48a.woff`
- The firecrawl LLM-driven branding extractor reports the heading family as `"Nuffield"` (= NuffieldSans, the custom face) and the body family as `"Poppins"` (Google Fonts) — but I found **no** `fonts.googleapis.com` link in the cached HTML. Body Poppins is most likely loaded via the same self-hosted `assets/dist/fonts/` directory or an inline `<link>` outside the cached fragment. **Treat "Poppins" as inferred / probable rather than confirmed.**
- No further `@font-face` blocks are present in the inlined HTML; they live in the bundled CSS file (not retrievable in the raw scrape).
- Type scale (from firecrawl): h1 48px, h2 30–36px, body 20px. Border-radius pill buttons 48px; input pills 38px. Implies a **rounded, friendly, generous-vertical-rhythm** system.

---

## Logo + imagery URLs captured

- **Primary logo (white / inverse lock-up):** `https://www.nuffieldhealth.com/assets/dist/images/logo_inverse.svg`
  - Saved locally to `_source/logo_inverse.svg` (10 KB SVG, viewBox 145×48, fill `#FEFEFE`).
- **Favicon:** `https://www.nuffieldhealth.com/favicon.ico` → saved to `_source/favicon.ico`.
- **OG / hero exemplar image:** `https://www.nuffieldhealth.com/local/1b/fb/bd86141e4565a22297a44994a6b3/how-you-feel-tomorrow-starts-today-1.jpg` → saved to `_source/og-hero.jpg`. Strapline: *"How you feel tomorrow starts today"*. This single image is the OG card across the entire site, so it's the canonical hero reference.

Other content imagery URLs captured (not downloaded — referenced for photographic-style guidance):
- `https://www.nuffieldhealth.com/local/c1/a3/91cca7c64baf920ecf9e4fa7a6cd/health-assessments.png` — health-assessments lifestyle shot
- `https://www.nuffieldhealth.com/local/fd/5d/5a2aa9ec415f9bfc40c141d46a7b/physiotherapy.jpg` — physio session
- `https://www.nuffieldhealth.com/local/ca/6b/72936a9c4bb591fbac6f46c4d01c/programmes-for-all.png` — group fitness shot
- `https://www.nuffieldhealth.com/local/d2/01/571af01241a6af87658e8edaa5ac/blood-tests.png` — clinical scene
- `https://www.nuffieldhealth.com/local/04/a0/c2cb83214bf48e7cf71aa47ec04b/join-now-and-get-your-first-three-months-half-price.png` — gym / promotional

Style cues across these: bright daylit photography, real members (not stock-perfect models), a mix of clinical and active-lifestyle scenes, warm skin-tone retouching, generally horizontal compositions.

Section icons captured (white SVG line-icons used on the dark teal hero panels):
- `/local/50/6b/.../hospital.svg`
- `/local/73/f3/.../services.svg`
- `/local/77/ab/.../advice.svg`
- `/local/85/47/.../gyms.svg`

---

## Files saved to `_source/`

```
_source/
├── _extract.py                  # ad-hoc regex script used to mine the cached rawHtml
├── NuffieldSans-Bold.woff       # 27 KB — custom bold heading face
├── NuffieldSans-Regular.woff    # 28 KB — custom regular heading face
├── favicon.ico                  # 1 KB
├── logo_inverse.svg             # 10 KB — white-on-dark wordmark
└── og-hero.jpg                  # 629 KB — canonical OG hero (member portrait)
```

No dark-on-light logo variant was found at any guessable path; brand-extractor will need to either invert this SVG (recolour `#FEFEFE` → brand teal) or request the original from Nuffield's marketing team.
