# App promo strip and band on three pages — 28 December 2026

Approved by the owner. Goal: more App Store visits without changing what search engines and AI answers read.
Data: Google Search Console 28 Nov–25 Dec 2026; these three pages bring 793 of the site's 905 clicks.

## Pages with new sections

| Page | Strip (top) | Band (last item in `main`) |
| --- | --- | --- |
| /tools/eye-color-scanner.html | Replaces the white app box under the tool, same `h3` and text | "Keep every scan. Compare any two." |
| /guides/eye-color-chart.html | New, directly after the quick answer: "Which of these is yours?" | "21 shades. One of them is yours." |
| /guides/what-color-are-my-eyes.html | New, directly after the quick answer: "Scan with your iPhone camera" | "No more “sort of green, I think.”" |

The other five pages get no new sections and serve as the comparison group for the measurement 28 days after release.

- Unchanged on every page: title, meta description, canonical, H1, all headings, quick answer, internal links, JSON-LD, visible dates.
- New on the two guides: one internal link, "Scan online", to `/tools/eye-color-scanner.html`.
- Titles in the new sections are `p`, not headings. New text carries `data-nosnippet`; the scanner's existing text does not.
- Plain HTML and CSS: no script, no overlay. Images have fixed sizes; the phones load lazily.
- New assets: `app-store-badge.svg` (Apple's official badge, unedited), `iphone-emerald-green.webp`, `iphone-ice-blue.webp`.

## App Store campaign links

`https://apps.apple.com/app/apple-store/id6752604522?pt=127544120&ct=<campaign>&mt=8`

| Campaign | Where |
| --- | --- |
| `ecs-boven` | Strip |
| `ecs-onder` | App Store badge in the band |
| `ecs-qr` | QR code in the band (computer only) |
| `ecs-bestaand` | Existing buttons and links (header, homepage, app box inside the guides, footer) on all pages, 404 included |

On the five comparison pages and the 404 page only the address behind these existing links changed.
JSON-LD and `llms.txt` keep the plain App Store address.

## Also

- `sitemap.xml`: lastmod 2026-12-28 for the three pages with new sections. The comparison pages keep theirs, since their content did not change.
