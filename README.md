# Ecuador Beer Map

A personal map of breweries, brewpubs, craft pubs and bottle shops, with ratings and photos.
It's free, has no server and needs no API keys.

```
Google Sheet  ──(Publish to web as CSV)──►  index.html on GitHub Pages  ──►  anyone with the link
  (you edit)                                  (Leaflet draws the map)
```

## Requirements
- A Google account (for the Sheet, plus Drive for photos)
- A GitHub account (for free hosting)
- Nothing to install. Leaflet, PapaParse and the CARTO/OSM basemap load from CDNs.

## Setup (≈15 min)
1. **Sheet.** Create a Google Sheet and import `beer_map_template.csv` (File → Import). Delete the demo rows.
   - Format the `coords` column as **Plain text** (Format → Number → Plain text).
   - Optionally, add dropdowns (Data → Data validation) for `venue_type`, `status`, `go_back` and the score columns.
2. **Publish.** Go to File → Share → Publish to web, choose the tab, pick **CSV**, then Publish. Copy the link.
3. **Code.** Paste that link into `CSV_URL` at the top of `index.html`.
4. **Host.** Create a public GitHub repo (for example `beer-map`), upload `index.html`, then go to Settings → Pages → Deploy from branch `main` / root.
   Your map goes live at `https://<user>.github.io/beer-map/`.

## Adding a place (on your phone, at the bar)
1. In Google Maps, long-press the spot and copy the coordinates (for example `-0.2085, -78.4889`).
2. In the Google Sheets app, add a row: paste the coords, fill in the scores (1–5, half points allowed) and the tags.
3. Photos: upload them to a Drive folder shared as "Anyone with the link can view", copy each file's link,
   and paste the links into `photos` separated by `|`. Drive links are converted to thumbnails automatically.
   Any direct image URL also works.

The published CSV refreshes within about 5 minutes, and the map picks it up on the next page load.

## Columns
| Column | Values |
|---|---|
| name, city | free text |
| venue_type | `brewery`, `brewpub`, `pub`, `bottle_shop` |
| coords | `lat, lon` pasted from Google Maps |
| status | `open` / `closed` (closed places are hidden unless toggled) |
| visit_date | `YYYY-MM-DD` |
| beer | brewing quality (brewery/brewpub) **or** curation (pub/shop), 1–5 |
| condition, service, ambience, value | 1–5 |
| food | 1–5, optional, not counted in the overall score |
| go_back | `yes` / `maybe` / `no` |
| must_try, best_for, getting_there, review | free text |
| styles, local_ingredients | comma-separated |
| flight, takeaway, vibe, payment, pet_friendly | free text |
| pint_price, pint_ml | numbers; the map computes $ per 500 ml |
| photos | URLs separated by `|` |
| link | website or Instagram |

The overall score is a weighted average computed in the page, so the Sheet stays plain data.
To change the weights, edit `CONFIG.WEIGHTS` in `index.html`. A missing score is skipped rather than counted as 0.

## Field log (`tools/field-log.html`)
This is the source of the phone form you use at the bar. The live version runs on claude.ai, where your visits are saved.
Opened from GitHub Pages or from disk, it only keeps a draft and cannot save, so don't link to it from the map.
Use **Copy all as CSV** in the live form, or ask Claude to export your visits, and paste the rows into the Sheet.

## Maintenance
- **Revisit:** update the row's scores and `visit_date`. Keep one row per place.
- **Place closed:** set `status` to `closed`. Don't delete the row; it keeps your history.
- **Backup / open data:** use the "Download GeoJSON" button in the map, or File → Download → CSV, and commit it to the repo now and then.
- **Change the look:** edit `TYPES` (icons and labels) and the `color()` thresholds in `index.html`.
