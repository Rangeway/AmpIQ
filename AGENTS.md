# Repository Guidelines

`CLAUDE.md` is the authoritative guide to this site's architecture, design system, and brand voice. Read it first. This file covers working conventions.

## Project Structure

Static marketing site with no build system. Seven public HTML pages share `assets/styles.css` and `assets/main.js`. Internal tool pages (hub: `tools.html`) are `noindex`, disallowed in `robots.txt`, excluded from the sitemap, and add `assets/internal.css` after the shared stylesheet. Never name third-party design or engineering software anywhere in the repo. `CNAME` supports GitHub Pages and must not be removed or renamed.

## Development

- `python3 -m http.server 8000` serves the site at `http://localhost:8000`.
- `npx serve .` is an alternative.

## Coding Style

Use 2-space indentation. Keep markup semantic and reuse existing classes and `:root` tokens before adding new ones. New styles go in `assets/styles.css`, never inline per page. Match the existing breakpoints at 820px and 540px.

## Testing

There is no automated test suite. Check changes at desktop and phone widths. At minimum, verify the header's scroll transition, the mobile menu, external CTA links, image loading, the footer on every page, and the email link.

## Commits and Pull Requests

Recent history uses short, title-case commit messages such as `Maintenance` and `Simplify site navigation`. Pull requests should include a brief summary, the browser checks performed, and before and after screenshots for visible changes. Call out anything that affects deployment or the custom domain.
