# CN Finance — Website

Onafhankelijke intermediair in hypotheken, zakelijke leningen en vastgoedfinanciering.

Eén statische pagina, volledig opgebouwd volgens het CN Finance huisstijlhandboek (v1.0, mei 2026). Alle styling, fonts en JavaScript zitten in `index.html` — er is geen build-stap of installatie nodig.

## Live zetten met GitHub Pages

1. Upload `index.html` (en eventueel deze `README.md`) naar een nieuwe repository.
2. Ga naar **Settings → Pages**.
3. Kies onder **Source** de branch `main` en map `/ (root)`, en klik **Save**.
4. Na enkele minuten staat de site op:
   `https://<gebruikersnaam>.github.io/<repository-naam>/`

## Lokaal bekijken

Open `index.html` simpelweg in een browser — dubbelklikken volstaat.

## Aanpassen

De volledige huisstijl staat als CSS-variabelen bovenin `index.html`:

```css
--navy: #0a1628;      /* paginaachtergrond */
--navy-mid: #132040;  /* kaarten en vlakken */
--gold: #c9973a;      /* CTA's en accenten */
--gold-light: #e8b85c;/* hover-states */
--cream: #f5f0e8;     /* bodytekst */
--muted: #8a9ab5;     /* subtekst en labels */
```

Lettertypes: Playfair Display (koppen) en DM Sans (body), geladen via Google Fonts.

## Nog in te vullen

- Telefoonnummer
- KvK- en AFM-nummer
- E-mailadres (nu `info@cnfinance.nl`)
- Koppeling contactformulier aan een mailservice

---

© 2026 CN Finance — Alle rechten voorbehouden
