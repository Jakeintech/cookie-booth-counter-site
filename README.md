# cookie-booth-counter-site

Website for **Cookie Booth Counter**, an iPhone app for adult troop volunteers running a cookie booth.
*Tally, cash box & shift split.*

The pages assume GitHub Pages at <https://jakeintech.github.io/cookie-booth-counter-site/> (from `main` /), the same pattern as the other `*-site` repos. If the address changes, replace that base URL in every page's `canonical` and `og:url`, in `robots.txt`, in `sitemap.xml`, and the `/cookie-booth-counter-site/` prefix in `404.html`.

| Page | URL |
|---|---|
| Home (App Store marketing URL) | `/` |
| Support and FAQ (App Store support URL) | `/support.html` |
| Privacy Policy (App Store privacy URL) | `/privacy-policy.html` |
| Terms of Use | `/terms.html` |
| Not found | `/404.html` |

Terms live at `terms.html`, as on flood-window-site. There is no `terms-of-service.html`; every page links to `terms.html`.

## Slots to fill

| Slot | Where | What to do |
|---|---|---|
| App Store link | `<!-- store-cta -->` comment in `index.html` | Replace the "Coming to the App Store" span with the real link. No app id exists yet. |
| Smart App Banner | `<!-- appmeta -->` comment in `index.html` | Add `<meta name="apple-itunes-app" content="app-id=...">` on every page. |
| Screenshots | `<!-- screenshots slot -->` comment in `index.html` | Add real captures of the running app, with alt text. None exist yet. |
| Link preview image | `<!-- og:image slot -->` comment in `index.html` | Add `assets/og.png` (1200 x 630), then `og:image` and `twitter:image` on every page and switch `twitter:card` to `summary_large_image`. |
| Icon | `assets/icon.svg`, `assets/apple-touch-icon.png` | Both are placeholders (a tally of five on an open box). Replace with the real app icon when it exists. |

## Content rules

- **Never state a price.** The App Store shows it. Say "free for two booths" and "one-time in-app purchase".
- **Trademarks.** The youth organization's name appears only in the one disclaimer line in the footer of `index.html` and `support.html`. No organization logo or imagery, no level names, no real cookie variety names, no competitor app names. Use generic words for varieties if any are needed.
- **Money.** The app never takes, holds or moves money. The "Pay here" screen only shows a QR image the troop adds.
- **Privacy.** Data Not Collected. If the app ever changes, update `privacy-policy.html` and its effective date first.

## How it is built

Plain HTML and one stylesheet, `style.css`. No build step, no JavaScript (the one `<script>` in `index.html` is JSON-LD), no web fonts: the system font stack only, so the site makes no third-party requests.

- **Look:** warm paper ground `#F5F0E6`, near-black ink `#1A1814`, body text `#36322B`, one accent, deep green `#1E5A3C`. Heavy headings, large unboxed numerals with tabular figures. Built for a phone in daylight. All colours are custom properties at the top of `style.css`.
- **404:** GitHub Pages serves `404.html` for a missing path at any depth, so its links start with `/cookie-booth-counter-site/`. Preview it from a server that serves this folder at that path.
- **robots.txt:** on a project site, crawlers only read the file at the root of the host. It takes effect on a custom domain.

## Contact

info@jakeawilliams.com
