# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AmpIQ (ampiq.tech) is the marketing website for an independent, hardware-agnostic EV charging consulting firm. AmpIQ positions itself as the owner-side orchestrator who plans, coordinates, and oversees a property owner's charging project from first question to live chargers. No build tools, no frameworks, no dependencies: static HTML, one shared stylesheet, one shared script.

## Development

```bash
npx serve .
# or
python3 -m http.server 8000
```

No build step. No `npm install`. Serve the directory and open it in a browser.

## Deployment

GitHub Pages, push to `main`. Custom domain mapped via `CNAME` (`ampiq.tech`). Do not modify or delete the CNAME file. The `ampiq.net` to `ampiq.tech` redirect is DNS, registrar, or Cloudflare config, not a repo file.

## Architecture

Public pages share one design system through `assets/styles.css` and `assets/main.js` (the single source of truth; do not re-inline styles or scripts per page):

- `index.html`: home. Photo hero ("Parking, revalued."), orchestrator split panel (`#orchestrator`), services overview, "Start with the decision you are making" guides section, final CTA.
- `services.html`: the six services (site screen, site assessment, system planning, incentive coordination, procurement and installation oversight, commissioning and management), plus property types.
- `about.html`: why AmpIQ and how we work.
- `site-screen.html`: Pre-Acquisition Site Screen. Desk-based decision memo; the first rung of the offer ladder.
- `feasibility-study.html`: Charging Feasibility Study. Flat-fee financial study (cost, utilization, utility rate, lease, incentives, payback, lender coverage); the second rung.
- `incentives.html`: how federal, state, and utility programs layer.
- `tesla-supercharger-for-business.html`: neutral field guide to Tesla Supercharger for Business.
- `assets/styles.css`: the entire design system.
- `assets/main.js`: copyright year, JS-assembled email links, header state on scroll, mobile menu.
- `sitemap.xml` and `robots.txt`: the seven public pages are listed in the sitemap; internal pages are disallowed in robots.

Internal pages (`tools.html`, `calculator.html`, `feeschedule.html`, `one-pager.html`, `proposal-generator.html`, `feasibility-study-brief.html`, `feasibility-intake.html`, `feasibility-report-template.html`, `site-screen-brief.html`, `broker-referral-sheet.html`) are `noindex`, disallowed in `robots.txt`, and excluded from the sitemap. They are not part of the public site. `tools.html` is the hub. Internal pages load `assets/styles.css`, then `assets/internal.css` (document, table, form, tool, and print styles), and `assets/main.js` for email links. Printable documents (fee schedule, one-pager, Feasibility Study brief, intake checklist) must print cleanly; the one-pager must fit one letter page. Margins and markup appear only in `calculator.html`, never in client documents. Never name third-party design or engineering software anywhere in the repo.

Offer ladder, reflected in page copy and cross-links: Site Screen ("is this site worth the next dollar?") then Feasibility Study ("does it pencil?") then orchestration of the build.

Marketing material and history live in `docs/`. The specs in `docs/superpowers/specs/` describe the earlier dark "engineered precision" design and are historical only; do not build from them.

## Design System

Warm paper and ink, editorial and calm, with full-bleed operating photography. Restraint over decoration.

- **Colors** (tokens in `:root`): paper `#f0ede6`, paper-alt `#e8e4da`, ink `#0e1116`, ink-soft `#4a4e56`, ink-mute `#8a8e96`, accent terracotta `#b85c38`, plus `--line`, `--white-line`, `--white-soft`. The accent is for small marks only: numbers, arrows, list markers, selection, focus, and an occasional `.accent` word. No gradients.
- **Typography**: Geist (fallback Inter Tight) via Google Fonts, set in `--font`. Headlines use `.display` (weight 500, tight negative tracking) with size modifiers `--section`, `--panel`, `--compact`. Do not reintroduce Bricolage Grotesque, Hanken Grotesk, IBM Plex Mono, Space Grotesk, Montserrat, Outfit, Inter, or Roboto.
- **Section rhythm**: `.section--paper`, `.section--paper-alt`, and `.section--ink` alternate; content sits in `.section-inner` (max 1400px).
- **Responsive**: breakpoints at 820px and 540px.

## Key Patterns

- Page hero: `.photo-panel.photo-panel--hero` with a full-bleed image and low-left copy (`.kicker`, `h1.display`, `.lede`, `.button-row`). Each page can add a modifier (`--home`, `--tesla`, `--quote`, `--study`) to tune the image overlay.
- Section headers: `.section-header` pairs a kicker and display headline with a `.lede`.
- Kickers: `.kicker` is small uppercase tracked text; `.kicker--light` on dark backgrounds.
- Numbered content: `.service`, `.principle`, `.three-up`, `.decision-card`, and `.process-rail` use accent-colored `01`, `02` numbering.
- Offer pages: `.decision-ledger` (four facts in the hero), `.decision-grid`, `.scope-split` with `.scope-list` and `.scope-list--not`, `.process-rail`, and `.decision-outcome`.
- Two-column comparisons: `.fit-grid` and `.dual-copy`.
- Buttons: `.pill--solid` (white) and `.pill--ghost` (glass) on dark; `.arrow-link` and `.service__link` for text links with an accent arrow.
- Navigation: fixed `.site-header`, transparent over the hero, becoming a floating glass pill after 24px of scroll (`.site-header--scrolled`, toggled in `main.js`). Primary links: How it works, Services, About, plus a Schedule pill.
- Mobile: fullscreen `.mobile-menu` toggled by `[data-menu-toggle]`.
- Footer: identical on every public page, with Site, Guides, and Contact columns. Guides lists the Site Screen, Feasibility Study, Incentives, and Supercharger for Business. When adding a public page, update the footer on every page.
- Each page opens with an HTML comment describing its hero idea (`<!-- HERO: ... -->`).
- Analytics: every public page loads the Tinylytics embed in `<head>`.
- All scheduling CTAs link to `https://cal.com/zakwinnick/ampiq` in a new tab.
- **Email**: links carry `data-user` and `data-domain`, assembled in `main.js`, so Cloudflare Email Address Obfuscation cannot rewrite them to "[email protected]". Verify the live email link after any deploy.

## Brand Voice (enforced in all copy)

No em dashes. Oxford comma always. Complete sentences, plain language. "We" framing without implying staff size. Hardware-agnostic and "right fit"; never claim "unbiased" or "unaffiliated". No markup or margin numbers anywhere public. Service prices appear only where approved: the Feasibility Study shows its flat fee. Incentive and Tesla-program claims stay qualitative and caveated ("based on current availability"). Do not present a design or study fee credited toward construction as savings; AmpIQ's position is that owner-held work preserves competitive bidding. Rangeway appears only as the founder credential. No ChargePoint recommendation or disparagement. The phone number is never public; the public email is info@ampiq.tech.

## Assets

- `assets/ampiq-logo.png`: full wordmark (nav, footer), inverted to white with CSS.
- `assets/ampiq-icon.png`: icon (favicon, OG image).
- Hero and section photos are `.webp` or `.jpg` in `assets/`. Check usage before reusing an image on a new page.
