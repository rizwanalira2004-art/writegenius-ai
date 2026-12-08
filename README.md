# WriteGenius AI — SaaS Landing Page

A clean, modern, premium single-page landing website for **WriteGenius AI**, an
AI-powered writing assistant. Tagline: *"Write Smarter. Create Faster."*

> **Note:** This is a Standard-package practice project (learning simulation).
> No real order or payment is attached to it. Testimonials on the page are
> clearly labelled as demo/fictitious content.

## What's inside

| File | Purpose |
|---|---|
| `index.html` | Page structure — nav, hero, interactive demo, features, How It Works, pricing, testimonials, FAQ, signup CTA, footer |
| `css/style.css` | All styling — brand colours, responsive layout, animations |
| `js/script.js` | Mobile menu, demo tabs + typewriter Generate, copy button, FAQ accordion, signup form, scroll-reveal |

## Brand

- **Colours:** primary purple `#6558E8`, indigo `#4338CA`, white `#FFFFFF`,
  light grey `#F8FAFC`, dark navy `#172033`, grey `#64748B`, cyan accent `#22D3EE`
- **Font:** Inter (self-hosted variable font in `css/fonts/` — no external requests)
- **Logo:** purple rounded-square with a white sparkle (inline SVG)

## Features

- Sticky navigation with smooth scrolling + working mobile hamburger menu
- Interactive AI-writing demo: 3 tabs (Blog / Social / Email) with a Generate
  button that types out a realistic sample draft, plus word count and Copy
- Pricing: Free ($0/month), Pro ($19/month, highlighted), Enterprise ($49/month)
- FAQ accordion, signup form with validation (demo — no backend, no data sent)
- Fully responsive — desktop, tablet and mobile (390px, no horizontal overflow)
- No images and no external dependencies at all — the Inter font is
  self-hosted, so nothing can 404 and the page works fully offline.

## Open locally

```bash
# Option 1 — just open the file
open index.html        # macOS
xdg-open index.html    # Linux

# Option 2 — local server (recommended, same behaviour as hosting)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

**GitHub Pages**
1. Create a repo and push this folder's contents to the `main` branch.
2. Repo → Settings → Pages → Source: Deploy from branch → `main`, `/ (root)`.
3. Your site goes live at `https://<username>.github.io/<repo>/`.

**Netlify**
1. Drag this folder onto [app.netlify.com/drop](https://app.netlify.com/drop),
   or connect the repo — no build command needed, publish directory is `.`
   (the folder root).
2. Netlify gives you a live URL instantly.

## Tech

Static website only — HTML, CSS and JavaScript. No PHP, no backend, no database,
no login, no payments. All files are clean, editable source files.
