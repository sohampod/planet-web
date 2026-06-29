# PlaNet — IT-Infrastruktur & Netzwerktechnik

Static website for PlaNet, an IT consulting company based in Wadgassen.

## Quick Start

```bash
npx serve . -p 3060
```

Open [http://localhost:3060](http://localhost:3060).

## Structure

```
├── index.html                        Homepage
├── leistungen/                       Services overview + 4 detail pages
│   ├── it-infrastruktur/
│   ├── it-support/
│   ├── netzwerkinstallation/
│   └── technische-beratung/
├── projekte/                         Reference projects
├── ueber-uns/                        About / Team
├── kontakt/                          Contact form
├── rechtliches/                      Legal (Impressum, Datenschutz, AGB)
└── assets/
    ├── css/style.css                 Design system
    ├── js/main.js                    Mobile nav, scroll animations, form
    └── img/                          Logo SVGs + favicon
```

## Design System

- **Fonts:** Instrument Sans (headings + body), Geist Mono (UI labels)
- **Colors:** Paper-warm palette with wood and yellow accents
- **Layout:** 1280px max-width, responsive at 1024px and 768px breakpoints

## Deployment

Pure static HTML — deploy to any static hosting provider (Netlify, Vercel, Cloudflare Pages, GitHub Pages, or any web server).
