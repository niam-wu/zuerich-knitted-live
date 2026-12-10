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

Address options: `#nointro` skips the intro, `#flat` shows the plain page, `#hits` outlines the clickable areas, `#gauge=fine` forces a gauge.
