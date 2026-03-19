# Fountain Pen Companion App

## Project Overview
Personal fountain pen, ink, and pairing collection manager. Part of the medicalpkm.com ecosystem.

**The app code lives in the portal Worker** (`~/medicalpkm-portal/worker.js`). This repo is for project documentation and future standalone extraction.

## Where Things Live
- **App URL:** https://medicalpkm.com/apps/shared/fountain-pen/
- **App code:** `~/medicalpkm-portal/worker.js` (embedded in portal Worker)
- **Database:** Cloudflare D1 `medicalpkm-fp` (SQLite at the edge)
- **API:** `https://medicalpkm.com/api/fp/*` (served by portal Worker)
- **Obsidian note:** `~/Documents/Schu_Obsidian_2025/+/🖋️ Pen & Ink Pairings — The Living Journal.md`
- **Deploy:** `cd ~/medicalpkm-portal && npx wrangler deploy worker.js --name medicalpkm`

## Current Collection (as of March 19, 2026)
- **58 pens** across 18 brands
- **83 inks** across 15+ brands
- **21 active pairings**
- **9 pens currently inked/in rotation**
- **Total investment:** ~$31,488 USD + ~€3,240 EUR

### Key Brand Corrections (DO NOT confuse these)
- **Fifty4t** (NOT Nahvalur): Slim Jim Bramble, Slim Jim Frozen Bronze, Forged Carbon Fibre
- **Nahvalur**: ONLY Nautilus Dracula and Ti Black Titanium
- **The Good Blue**: R615 Flame Grilled, R615 Super Matte Silver

### Pending Updates
- **Nahvalur Ti Black Titanium**: Nib swapped to 14K M (was Broad titanium). Now in rotation, inked with Platinum Forest Black. Still testing the pairing.

## Data Storage: D1 Database
Data was migrated from browser localStorage to Cloudflare D1 on 2026-03-19.

**D1 Database:** `medicalpkm-fp` (ID: 827127ef-961f-40b2-96c0-80d23d62ded7)

**Tables:**
- `pens` — id, brand, line, model, nib_size, nib_material, nib_grind, filling, price, currency, status, purchase_date, store, notes, url
- `inks` — id, brand, name, color, volume, price, currency, notes, url, properties (JSON)
- `pairings` — id, pen_id, ink_id, rating, verdict, notes, is_active, paired_date
- `dropdowns` — category, value, sort_order

**Query examples:**
```bash
npx wrangler d1 execute medicalpkm-fp --remote --command "SELECT count(*) FROM pens"
npx wrangler d1 execute medicalpkm-fp --remote --command "SELECT brand, count(*) as n FROM pens GROUP BY brand ORDER BY n DESC"
```

## API Endpoints
All at `https://medicalpkm.com/api/fp/` (behind CF Access):
- `GET /pens` — list all pens
- `POST /pens` — create pen
- `PUT /pens/:id` — update pen
- `DELETE /pens/:id` — delete pen
- Same for `/inks`, `/pairings`, `/dropdowns`
- `POST /sync` — bulk import
- `GET /export/obsidian` — Obsidian Markdown export

## How to Add Items Programmatically
With D1, you can now add items via the API (no more Chrome JS injection needed):
```bash
# Add a pen via API (requires CF Access auth)
curl -X POST https://medicalpkm.com/api/fp/pens \
  -H "Content-Type: application/json" \
  -d '{"id":"pen_123","brand":"Visconti","model":"Test","nibSize":"M"}'
```

Or via Chrome JS injection (still works — saves to localStorage + syncs to D1):
```javascript
const pens = JSON.parse(localStorage.getItem('fpens') || '[]');
pens.push({ id: 'pen_123', brand: 'Visconti', model: 'Test', nibSize: 'M', createdAt: new Date().toISOString() });
localStorage.setItem('fpens', JSON.stringify(pens));
location.reload();
```

## Stores
| Store | URL |
|-------|-----|
| Goulet Pens | gouletpens.com |
| Yoseka Stationery | yosekastationery.com |
| Fifty4t | fifty4t.com |
| The Good Blue | thegoodbluefp.com |
| Goldspot Pens | goldspot.com |
| Mountain Pen Hospital | mountainpenhospital.com |
| Amazon | amazon.com |
| Montblanc Store | montblanc.com |

## User Preferences
- Always explain commands before running them (user is learning CLI)

## Roadmap
- [ ] Verify D1 migration (user needs to visit app to trigger)
- [ ] Fix detail view rendering (price/date fields showing "-")
- [ ] Add pairing history (track ink changes over time)
- [ ] Nib grind tracking (CSI, Architect, Stub conversions)
- [ ] Photo gallery per pen
- [ ] Export collection as CSV/PDF
- [ ] Cost-per-use tracking (price ÷ days inked)
- [ ] Extract to standalone Vite/React app (fp.medicalpkm.com)
