# NRSD Essential — Digital Wedding Invitation

**Price: LKR 3,490**

A clean, elegant, romantic single-page wedding invitation built on the shared NRSD core engine. This folder is a production-ready Essential deployment: ivory paper, champagne-gold accents, soft florals, serif headings and refined body copy. It is static, lightweight and ready for a free Cloudflare Pages `*.pages.dev` subdomain.

## Included in Essential

- Mobile-friendly single-page website
- One language: English **or** Sinhala (English sample)
- Couple names and wedding date
- Wedding invitation message
- One event section
- Wedding countdown with correct timezone-aware calculation
- Google Maps venue link and embedded map
- WhatsApp RSVP with a prefilled message
- Photo gallery with a maximum of 3 photos
- Basic scroll animations with reduced-motion support
- NRSD Digital Solutions footer branding
- Free Cloudflare Pages subdomain
- Three months of hosting

## Not included (and not shown)

Animated envelope, background music, bilingual toggle, multiple events, video, custom illustrations, advanced animations, guest-specific links, RSVP database/dashboard and custom domain registration. The package manager removes these at runtime in JavaScript; CSS is never used to hide premium features.

## Project structure

```text
.
├── index.html                    # Deployment root / semantic page shell
├── config/
│   ├── packages.config.js        # Shared package + feature matrix
│   └── wedding.config.js         # ONLY file changed per customer
├── css/                          # Base, theme, layout, components, motion, responsive
├── js/                           # Shared NRSD core engine modules
├── assets/
│   ├── icons/                    # SVG icons and Essential favicon
│   ├── illustrations/            # Champagne floral corner + ornament
│   ├── images/                   # Essential OG cover and 3 gallery placeholders
│   └── music/                    # Unused in Essential
├── docs/
│   ├── DEPLOYMENT.md             # Cloudflare Pages + 3-month hosting notes
│   ├── CUSTOMIZATION.md          # Customer setup and language switch
│   ├── TESTING.md                # QA checklist
│   └── QA-REPORT.md              # Recorded mobile/desktop QA results
└── tests/
    ├── config.test.js            # Config, package and content QA
    └── assets.test.js            # Static integrity checks
```

## Quick start

1. Edit `config/wedding.config.js` with the customer's details. Keep `package: "essential"`.
2. Open `index.html` in a browser, or serve the folder: `python -m http.server 8080`.
3. Run QA: `node --test tests/*.test.js`.
4. Deploy the folder to Cloudflare Pages as described in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## How it works

```text
wedding.config.js + packages.config.js
        ↓
config-loader.js       validates and sanitises every value
        ↓
package-manager.js     enforces Essential limits (1 language, 1 event, 3 photos)
        ↓
content-renderer.js    renders only permitted sections
        ↓
countdown / gallery / RSVP / animations
```

- All customer information comes from `config/wedding.config.js`; no names, dates, phone numbers or photos are hard-coded in HTML/CSS/JS.
- Interface labels live in `js/language-manager.js`; the Essential language control is removed because only one language is licensed.
- The gallery uses `<picture>` when WebP paths are provided, with `loading="lazy"` and explicit dimensions.
- RSVP is honest: it validates locally, builds a `wa.me` link and lets the guest send the message. Nothing is stored by the website.
- `debug.allowPackagePreview` is `false`; keep it that way in production.

## Documentation

- [Deployment](docs/DEPLOYMENT.md)
- [Customisation](docs/CUSTOMIZATION.md)
- [Testing checklist](docs/TESTING.md)
- [QA report](docs/QA-REPORT.md)
"# nrsd-essensial" 
