# E1, E2, E3 interne links — 22 december 2026

Geen HTML-wijziging. Alleen `<a>`-tags waren toegestaan, op bestaande woorden, in normale bodytekst. Titles, H1's, meta's, FAQ's, URL's, canonicals en schema zijn ongewijzigd. Scanner- en baby-predictor-pagina's zijn niet aangeraakt.

Per goedgekeurde link: doel hooguit 1× per bronpagina. Overslaan als de bronpagina al een article-body-link naar dat doel heeft, als de ankertekst alleen in een kop of de allereerste zin staat, als die tekst al een link is, of als het een self-link zou zijn.

Bestaande interne links in deze gidsen gebruiken relatieve `href` zonder extra class, bijvoorbeeld `<a href="eye-color-chart.html">eye color chart</a>`.

## Toegepast

Geen. Er was geen anker dat alle SEO-regels haalde.

## Overgeslagen

### E1 — anker `eye colors` → `/guides/eye-color-chart.html`

#### `/guides/hazel-vs-green-eyes.html`

Overgeslagen: de pagina heeft al een body-link naar hetzelfde doel.

Bestaande body-link (ongewijzigd):

```html
  <p>Where your eyes sit on that spectrum is exactly the kind of question <a href="../tools/eye-color-scanner.html">a scan</a> answers better than a mirror. Our <a href="eye-color-chart.html">eye color chart</a> maps all the in-between shades, and if you want to know how uncommon your result is, see <a href="rare-eye-colors.html">rare eye colors ranked</a>.</p>
```

De enige unlinked body-voorkomst van `eye colors` staat in de alinea na de quick-answer box (niet de allereerste zin van de pagina, niet in een kop):

```html
  <p>Hazel and green are the two most confused eye colors, and the confusion is understandable: both can photograph as "greenish", and both shift with lighting. But side by side, the difference is structural, not subtle. Green is a color; hazel is a pattern. Not down to these two yet? Start with <a href="what-color-are-my-eyes.html">what color are my eyes?</a></p>
```

Die zin is niet omgezet, omdat een tweede body-link naar `eye-color-chart.html` de 1×-per-doel-regel zou schenden.

#### `/guides/what-color-are-my-eyes.html`

Overgeslagen: de pagina heeft al twee body-links naar hetzelfde doel, en `eye colors` komt in de article-body alleen voor als deel van een bestaande link (`rare eye colors` → `rare-eye-colors.html`). Geen overlay op bestaande links.

Bestaande body-links naar de chart (ongewijzigd):

```html
  <p>Nearly all eyes fall into six families. The <a href="eye-color-chart.html">full eye color chart</a> covers every shade; here is the short version for identifying yours:</p>
```

```html
    <li>… see the <a href="eye-color-chart.html">shades of blue eyes</a>.</span></li>
```

#### `/guides/rare-eye-colors.html`

Overgeslagen: `eye colors` komt niet voor in normale article-bodytekst. Voorkomens zitten in H1 (`Rare eye colors, ranked…`), breadcrumb, JSON-LD FAQ (niet zichtbare body, FAQ/schema niet aanpassen) en footer. Geen kop- of FAQ-link geplaatst. Er is nog geen article-body-link naar `eye-color-chart.html` (wel related-card en footer); zonder body-anker is er niets om te wrappen.

### E2 — anker `Hazel vs green eyes` (hoofdletterongevoelig, exacte bestaande tekst) → `/guides/hazel-vs-green-eyes.html`

#### `/guides/what-color-are-my-eyes.html`

Overgeslagen: de pagina heeft al een body-link naar hetzelfde doel. De exacte frase `Hazel vs green eyes` staat alleen in een H3 (related card, al een link) en in de footer (al een link). Niet in normale bodytekst.

Bestaande body-link (ongewijzigd):

```html
    <li>… Compare <a href="hazel-vs-green-eyes.html">hazel vs green</a>.</span></li>
```

#### `/guides/rare-eye-colors.html`

Overgeslagen: de pagina heeft al een body-link naar hetzelfde doel. De exacte frase `Hazel vs green eyes` staat alleen in een H3 (related card, al een link) en in de footer (al een link). Niet in normale bodytekst.

Bestaande body-link (ongewijzigd):

```html
  <p>Roughly 2 in 100 people worldwide have truly green eyes, and they cluster strongly in northern and central Europe. Green is a mixed effect: a small amount of melanin, a dose of golden lipochrome, and blue structural scattering combine into green. Many people who say they have green eyes actually have hazel; our <a href="hazel-vs-green-eyes.html">hazel vs green guide</a> shows how to tell in one look.</p>
```

### E3 — anker `what color are my eyes?` → `/guides/what-color-are-my-eyes.html`

#### `/guides/hazel-vs-green-eyes.html`

Overgeslagen: die body-link bestaat al. Geen tweede link naar hetzelfde doel, geen overlay.

Bestaande body-link (ongewijzigd):

```html
  <p>Hazel and green are the two most confused eye colors, and the confusion is understandable: both can photograph as "greenish", and both shift with lighting. But side by side, the difference is structural, not subtle. Green is a color; hazel is a pattern. Not down to these two yet? Start with <a href="what-color-are-my-eyes.html">what color are my eyes?</a></p>
```
