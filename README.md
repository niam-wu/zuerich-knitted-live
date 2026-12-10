# Zürich, knitted live

A live Zürich dashboard drawn as knitting with HTML-in-Canvas. Every stitch takes its colour from the real page underneath: a swisstopo map with the closest EV charging stations, today's weather with a 7-day chart, the Bitcoin price in CHF and USD, and a random cat. When something changes, the new stitches are knitted in row by row. Pull the loose thread (or press Unravel) to unravel the whole thing.

**Live:** https://niam-wu.github.io/zuerich-knitted-live/

Needs Chrome or Edge 157+ (or the Claude desktop app) for the knitting. Other browsers show the same dashboard unknitted.

## Data

- Charging stations: [Bundesamt für Energie via opendata.swiss](https://opendata.swiss/de/dataset/ladestationen-fuer-elektroautos) (`data.geo.admin.ch`)
- Map: [swisstopo](https://www.swisstopo.admin.ch) WMTS tiles in [Leaflet](https://leafletjs.com)
- Weather: [Open-Meteo](https://open-meteo.com), chart with [Highcharts](https://www.highcharts.com)
- Bitcoin: [CoinGecko](https://www.coingecko.com)
- Cats: [TheCatAPI](https://thecatapi.com), pictures passed through [wsrv.nl](https://wsrv.nl) so the canvas may read them (CORS)

The knitting engine (shaders, thread, needles, unravel) comes from the Knitted Page demo.

The **Stitches** switch (bottom left) picks the gauge: Chunky (320×250 stitches), Medium (400×320, default) or Fine (500×400). Finer knits are easier to read.

## Page two: Bewerbung in Tinte

Scroll down (or press the button at the top) and the knitting is washed away by ink: a second HTML-in-Canvas page, drawn with a small fluid simulation, holds an application form (Geschlecht, Name, Vorname, Strasse und Nr., PLZ und Ort, E-Mail, Handy-Nummer, bevorzugte Kontaktaufnahme, Geburtsdatum, Motivationsschreiben, Lebenslauf als PDF, Portfolio-Link, Datenschutz). Drag on the paper to paint with the chosen pigment; `Esc` lets the ink settle. Scroll up to go back.

The form sends its data as `multipart/form-data` with `POST` to a [webhook.site](https://webhook.site) endpoint and shows the server's answer under «Antwort vom Server».

1. Open https://webhook.site and copy **Your unique URL**.
2. Paste it into `const WEBHOOK_URL = '';` near the end of `index.html` (or, for a quick test, under «Endpoint» on the page itself; that is only saved in your browser).
3. On webhook.site, click **Edit** (top right), write a text under **Response body** and turn on the **CORS headers** option, then save. Without CORS headers the data still arrives, but the browser may not show the answer.
4. Send the form and check the request (fields and the PDF) on webhook.site.

Address options: `#nointro` skips the intro, `#flat` shows the plain pages, `#hits` outlines the clickable areas, `#gauge=fine` forces a gauge, `#bewerbung` opens the form directly.
