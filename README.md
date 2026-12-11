# AmpIQ Website

Marketing site for [AmpIQ](https://ampiq.tech), an independent, hardware-agnostic EV charging consulting firm.

## Hosting

GitHub Pages with the custom domain `ampiq.tech`.

## Structure

```
├── index.html                              # Home
├── services.html                           # Services
├── about.html                              # About
├── site-screen.html                        # Pre-Acquisition Site Screen
├── feasibility-study.html                  # Charging Feasibility Study
├── incentives.html                         # Incentives guide
├── tesla-supercharger-for-business.html    # Tesla Supercharger for Business guide
├── assets/
│   ├── styles.css                          # Shared design system
│   ├── main.js                             # Shared behavior
│   ├── ampiq-logo.png                      # Wordmark
│   ├── ampiq-icon.png                      # Icon
│   └── *.webp, *.jpg                       # Photography
├── sitemap.xml, robots.txt
├── CNAME                                   # Custom domain config
└── docs/                                   # Marketing material and historical specs
```

Internal tool pages (`tools.html` and the pages it links to) are `noindex` and not part of the public site. They use `assets/internal.css` on top of the shared stylesheet.

See `CLAUDE.md` for the design system and brand rules.

## Local Development

```bash
npx serve .
```
