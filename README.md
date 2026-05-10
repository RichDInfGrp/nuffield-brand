# Nuffield Health brand kit

Lightweight, drop-in brand assets for **Nuffield Health** — distilled from `nuffieldhealth.com` (10 May 2026 scrape) and packaged for reuse in design and engineering work.

This repo is **public** so it can be referenced from URL-fetching tools (Claude design, Figma plugins, Linear, etc.) without authentication.

## Quick reference URLs

Tools that consume URLs can pull these directly:

```
https://raw.githubusercontent.com/RichDInfGrp/nuffield-brand/main/palette.json
https://raw.githubusercontent.com/RichDInfGrp/nuffield-brand/main/typography.json
https://raw.githubusercontent.com/RichDInfGrp/nuffield-brand/main/tokens.css
https://raw.githubusercontent.com/RichDInfGrp/nuffield-brand/main/logo.svg
https://raw.githubusercontent.com/RichDInfGrp/nuffield-brand/main/logo-inverse.svg
https://raw.githubusercontent.com/RichDInfGrp/nuffield-brand/main/chiron-mark.png
```

The browser-friendly view of any file is at `https://github.com/RichDInfGrp/nuffield-brand/blob/main/<file>`.

## Contents

| File | Purpose |
|---|---|
| `palette.json` | Primary / secondary / accent / risk colours as hex tokens |
| `typography.json` | Display + body font families, weights, type scale |
| `tokens.css` | Drop-in CSS custom properties — `:root { --brand-primary: ... }` |
| `logo.svg` | Nuffield wordmark — dark teal on transparent (light backgrounds) |
| `logo-inverse.svg` | Nuffield wordmark — white on transparent (dark backgrounds) |
| `chiron-mark.png` | Centaur+caduceus mark (AI-generated, used in the Chiron prototype only) |
| `chiron-mark-inverse.png` | Centaur mark — white variant |
| `_source/` | Provenance: raw scrape log + extracted tokens JSON |

## Brand tokens at a glance

```
Primary    #005C6B    deep teal — surfaces, headers
Secondary  #3E7D34    forest green — primary CTAs
Accent     #00A200    bright green — links, highlights
Ink        #333333    body text
Surface    #F4F4F4    page background
Warm yellow #FFC82C   accent
Peach       #FFA157   tertiary
Rose        #C8848F   tertiary
Risk green  #2F9E63   ok / on-track
Risk amber  #D99A3A   warning
Risk red    #C44E52   urgent
```

## Typography

- **Display + body**: **Poppins** (300, 400, 500, 600, 700) — free on Google Fonts, production-safe.
- Nuffield's site uses a custom paid face called **NuffieldSans**. It is **not redistributed** in this repo for licensing reasons. Use Poppins-Bold as the production substitute for display contexts.

## Drop-in usage

### Vite / React / Tailwind

1. Copy `tokens.css` into your project (e.g. `src/styles/`):
   ```bash
   curl -O https://raw.githubusercontent.com/RichDInfGrp/nuffield-brand/main/tokens.css
   ```
2. Import it BEFORE `@tailwind base`:
   ```css
   @import "./styles/tokens.css";
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```
3. Map Tailwind utilities to the tokens in `tailwind.config.ts`:
   ```ts
   theme: {
     extend: {
       colors: {
         brand: {
           primary: "var(--brand-primary)",
           secondary: "var(--brand-secondary)",
           accent: "var(--brand-accent)",
           ink: "var(--brand-ink)",
           surface: "var(--brand-surface)",
         },
         risk: { green: "var(--risk-green)", amber: "var(--risk-amber)", red: "var(--risk-red)" },
       },
       fontFamily: { display: ["Poppins", "system-ui"], sans: ["Poppins", "system-ui"] },
     }
   }
   ```
4. Load Poppins via Google Fonts in `index.html`:
   ```html
   <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
   ```

### Pointing Claude / GPT / other design tools at the kit

Most URL-fetching tools accept the raw URLs above. For Claude design, paste any of:

- `https://github.com/RichDInfGrp/nuffield-brand` (browse the whole repo)
- `https://raw.githubusercontent.com/RichDInfGrp/nuffield-brand/main/palette.json` (just the palette)
- `https://raw.githubusercontent.com/RichDInfGrp/nuffield-brand/main/tokens.css` (CSS-ready tokens)

### PowerPoint / Keynote / Figma

- Pull hex codes from `palette.json` directly.
- Load Poppins (Figma: free; PowerPoint: install from Google Fonts) for slide-deck consistency.
- Logos: `logo.svg` for white/light slides, `logo-inverse.svg` for dark/teal slides.

## Trademarks & licensing

- **Nuffield Health** is a registered charitable trust (No. 205533). The Nuffield wordmark, logos, and the NuffieldSans typeface are trademarks of Nuffield Health.
- The logos in this kit are extracted from the live public website at `nuffieldhealth.com` and are made available here under fair-use brand-extraction conventions for design fidelity in builds *adjacent to* Nuffield Health. They are **not** an authorised brand-kit handover.
- For any external marketing, customer-facing, or commercial use, you must obtain permission from Nuffield Health's brand / communications team.
- The Chiron centaur marks are AI-generated (OpenAI `gpt-image-1`) for a prototype called Chiron. They are not Nuffield's own brand and are included here only because the kit was extracted alongside the Chiron build.

## Provenance

`_source/scrape-log.md` documents every URL visited during the brand-extract scrape and the raw colour / font tokens observed. `_source/raw-extracts.json` is the structured extract feeding `palette.json` and `typography.json`.

---

Maintained by [Inference Group](https://inferencegroup.com). Issues and PRs welcome.
