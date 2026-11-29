# Three guides: photo-test intent, green hazel visuals, visual named chart — 29 November 2026

Approved by the owner. Data: Google Search Console 30 Oct–26 Nov 2026, OpenSEO US metrics, live mobile SERP.
URLs, canonicals, og:url/og:image and every existing internal link target are unchanged; no pages added.
All new visuals are inline SVG iris illustrations (one `<symbol id="iris">` per page, colored through CSS custom properties). No photos, no new requests.

## /guides/what-color-are-my-eyes.html

Query: "what color are my eyes" at position 10.1 (559 impressions, 3.9% CTR). The SERP leads with upload-a-photo / free test tools.

| | Old | New |
| --- | --- | --- |
| Title | What Color Are My Eyes? Free Eye Color Test & Daylight Method | unchanged |
| Meta description | What color eyes do I have? Take a free eye color test: scan a photo for your exact shade, or use the daylight method. Blue, green, gray, or hazel. | What color eyes do I have? Upload a photo to the free eye color test for your exact shade in seconds, or use the daylight method. No sign-up. |
| H1 | What color are my eyes? How to tell what color eyes you have | What color are my eyes? Take the free eye color test |

- Above the fold: a photo-test card (iris-in-scanner illustration, three steps, "Upload a photo of my eye" button to `/tools/eye-color-scanner.html`, link to the daylight method).
- Quick answer and intro now lead with the photo test; new section "How the free eye color test works".
- Daylight method kept as the secondary section `#daylight-method` ("No photo? The five-minute daylight method").
- Six color families get iris illustrations.
- JSON-LD: Article headline/description/dateModified; FAQ "What color eyes do I have?" leads with the photo test; new FAQ "Can I find out my eye color from a photo?" (also visible on the page).

## /guides/hazel-vs-green-eyes.html

Queries: "green hazel eyes" at 9.4 (1,073 impressions, 0.3% CTR), "hazel vs green eyes" at 10.3 (1,005 impressions, 0.2% CTR). Visual SERP.

| | Old | New |
| --- | --- | --- |
| Title | Hazel vs Green Eyes: Greenish Hazel or Green? 10-Second Test | Green Hazel Eyes or Green? Hazel vs Green Eyes in Pictures |
| Meta description | Greenish hazel eyes have a gold or brown ring around the pupil; green eyes are one even color. The one-look test for hazel vs green, in 10 seconds. | Green hazel eyes hide a gold or brown ring around the pupil; green eyes are one even color. See all three side by side and test yours in 10 seconds. |
| H1 | Hazel vs green eyes: how to tell the difference | Hazel vs green eyes: green, hazel, or green hazel? |

- Directly under the H1: green, green hazel and hazel irises side by side (replaces the two-card CSS comparison).
- "How to tell the difference in 10 seconds": annotated iris showing where to look, plus three checks (replaces "The one-look test").
- "Green hazel eyes, hazel brown, and everything between": five-step iris strip from green to light brown and a paragraph on green hazel.
- JSON-LD: Article headline/description/dateModified; new FAQs "What are green hazel eyes?" and "Are green hazel eyes rare?" (also visible).

## /guides/eye-color-chart.html

Queries: "eye color chart" at 8.1 (1,379 impressions, 0.1% CTR), "eye color names" at 6.5. Competitors show visual named charts.

| | Old | New |
| --- | --- | --- |
| Title | Eye Color Chart With Names: All 6 Colors, Shades & Percentages | Eye Color Chart: 21 Eye Color Names, Pictures & Percentages |
| Meta description | Eye color chart with names: brown 79%, blue 9%, hazel 5%, amber 5%, green 2%, gray under 1%. All 21 named shades, an eye color pyramid, and the spectrum. | Visual eye color chart with names: 21 shades from ice blue to near-black, each with an iris picture and world share. Brown 79%, gray under 1%. |
| H1 | Eye color chart: every color, shade, and percentage | Eye color chart with names and percentages |

- The text table is replaced by a visual named chart: per color an iris, name, share of the world population (with bar), its named shades as iris swatches, and what creates it. The table's data is all kept.
- The separate 21-shade swatch grid further down is merged into the chart; the shade-by-shade text stays.
- `eye-color-chart.webp` stays on the page (below the chart) for image search and as the og:image.
- JSON-LD: Article headline/description/dateModified; new FAQ "What are the names of the eye colors?" (also visible).

## Also

- `sitemap.xml`: lastmod 2026-11-29 for the three guides.
- `llms.txt`: descriptions of the three guides updated.
- `style.css`: iris illustration and component styles; unused `.versus` and `.shade-grid` rules removed; links inside the quick-answer box use the darker blue with an underline (contrast 4.47 → 6.1).
