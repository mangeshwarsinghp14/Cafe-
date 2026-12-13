# Garcha Cafe Planner

Plan a café from just a location. Paste a Google Maps link, coordinates or a place name. The app scans 2–10 km of OpenStreetMap data and builds the plan with fixed rules, no AI:

- **Competitors & gaps** — every café and restaurant nearby, the food types and services the area lacks
- **Concept & menu** — format, size, price level, opening hours from expected footfall, and a starter menu marked fresh / frozen / ready-gravy / bought-in
- **Best spots** — the top 3 pockets to rent inside the circle
- **Sourcing** — nearby markets, wholesalers, dairy, frozen food, gravies, packaging and LPG suppliers
- **Staff** — roster, pay, shifts, staffing agencies and hotel-management institutes
- **Money** — investment, monthly profit, payback and break-even (every figure editable)
- **Franchise** (v2) — Indian brands ranked by fit for the location, costs by head, franchise vs own café comparison, step-by-step route and red flags
- **Licences, permissions & funding** (v2) — FSSAI (April 2026 rules), GST, Shop & Establishment, trade, fire, police, signage, music, delivery apps, staff registrations, insurance; Mudra, PMEGP, Stand-Up India, CGTMSE
- **Share** — copy a WhatsApp summary, download the report (.html) or competitors (.csv), print to PDF

## Use / install

Open the live app: **https://mangeshwarsinghp14.github.io/Cafe-/**

- **Laptop (Chrome / Edge):** open the link → click the install icon in the address bar (or the **Install app** button in the header).
- **Android (Chrome):** open the link → ⋮ menu → **Add to Home screen / Install app**.
- **iPhone (Safari):** open the link → Share → **Add to Home Screen**.

The app opens offline once installed, but scanning a location needs internet (map data is fetched live).

## Files

| File | What it is |
|---|---|
| `index.html` | Current app (v4) |
| `versions/garcha_cafe_planner_v1.html` | v1 — own-café plan only |
| `versions/garcha_cafe_planner_v2.html` | v2 — adds franchise, permissions & funding, installable app |
| `versions/garcha_cafe_planner_v3.html` | v3 — "Location received, scanning now" message with a progress bar |
| `versions/garcha_cafe_planner_v4.html` | v4 — Compare sites tab (every scan saved on the phone, side-by-side table) and a clear warning when map data is thin |
| `manifest.webmanifest`, `sw.js`, `icons/` | Installable-app files |

## Data & accuracy

Map data © OpenStreetMap contributors (ODbL). Geocoding by Nominatim / Photon. Coverage is uneven in smaller towns, so treat counts as a minimum. Franchise figures come from public listings as of Nov 2026, and money figures are editable planning estimates. Verify everything on the ground and in writing before investing.

© mangeshwarsinghp14 — All rights reserved. Contact: mangeshwarsinghp14@gmail.com
