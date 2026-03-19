# Fountain Pen Companion App

## Project Overview
Single-page web app for managing a fountain pen, ink, and pairing collection. Part of the medicalpkm.com ecosystem, embedded in a Cloudflare Worker.

## Architecture
- **App URL:** https://medicalpkm.com/apps/shared/fountain-pen/
- **Hosting:** Cloudflare Worker (monolithic ~271KB `worker.js`)
- **Data storage:** Browser localStorage (keys: `fpens`, `finks`, `fpairings`, `fdropdowns`)
- **Deploy:** `npx wrangler deploy worker.js --name medicalpkm`
- **Source file:** `worker.js` (symlinked from `~/kol-brief-generator/worker.js`)
- **Portal domain:** medicalpkm.com + www.medicalpkm.com

## Account IDs
- Cloudflare Account: 720188182d247df529ed121b3ddb59e6
- Cloudflare Zone: be92d1c4d36e3d63e7f8211234b59e0f
- Cloudflare Worker name: medicalpkm

## Related Projects
- **KOL Brief Generator** (`~/kol-brief-generator/`) — shares the same Worker and Cloudflare account
- **Obsidian Vault** — pen collection synced to: `/Users/bschubsky_personal/Documents/Schu_Obsidian_2025/+/🖋️ Pen & Ink Pairings — The Living Journal.md`

## Current Collection (as of March 18, 2026)
- **58 pens** across 18 brands
- **83 inks** across 15+ brands
- **21 active pairings**
- **9 pens currently inked/in rotation**
- **Total investment:** ~$31,488 USD + ~€3,240 EUR

### Top Brands by Investment
| Brand | Pens | Investment |
|-------|-----:|----------:|
| Visconti | 12 | $11,350 |
| Montblanc | 7 | $9,060 |
| Pilot | 5 | $2,224 |
| Gravitas | 5 | €1,910 |
| Scribo | 3 | $1,820 |
| Sailor | 1 | $1,600 |
| Pelikan | 2 | $1,368 |
| Fifty4t | 3 | €1,330 |
| Lamy | 5 | $1,214 |

### Key Brand Corrections (DO NOT confuse these)
- **Fifty4t** (NOT Nahvalur): Slim Jim Bramble, Slim Jim Frozen Bronze, Forged Carbon Fibre
- **Nahvalur**: ONLY Nautilus Dracula and Ti Black Titanium
- **The Good Blue**: R615 Flame Grilled, R615 Super Matte Silver

## Worker Code Structure

The fountain pen app is embedded within the larger medicalpkm Worker. Key code locations in `worker.js`:

### Data Manager (appears twice — ~line 1410 and ~line 4828)
- `load()` — reads from localStorage, merges with defaults
- `save()` — writes to localStorage + creates backup copies
- Safely checks for existing data before overwriting (no data loss on page load)

### Auto-Backup System
- On every `save()`: creates `fpens_backup`, `finks_backup`, `fpairings_backup`
- On `load()`: if main data is missing but backup exists, auto-restores

### localStorage Keys
| Key | Contains |
|-----|----------|
| `fpens` | Array of pen objects |
| `finks` | Array of ink objects |
| `fpairings` | Array of pairing objects |
| `fdropdowns` | Dropdown options (brands, nib sizes, etc.) |
| `fpens_backup` | Auto-backup of pens |
| `finks_backup` | Auto-backup of inks |
| `fpairings_backup` | Auto-backup of pairings |

## How to Add Items Programmatically

Use Chrome JavaScript injection (`mcp__Claude_in_Chrome__javascript_tool`) for bulk entry — much faster than the UI.

### Pen object schema:
```javascript
{
  id: genId(),           // Date.now().toString(36) + Math.random().toString(36).substr(2,9)
  brand: 'Visconti',
  line: 'Homo Sapiens',
  model: 'Bronze Age',
  nibSize: 'Medium',     // Fine, Medium, Broad, Stub 1.1mm, Flex Fine, etc.
  nibMaterial: '18K Gold',
  nibGrind: '',          // CSI, Architect, etc.
  filling: 'Vacuum',
  price: '956',
  currency: 'USD',       // or 'EUR'
  status: 'In Collection', // 'In Rotation', 'Not in Rotation', 'In Collection'
  purchaseDate: '2025-02-26',
  notes: '',
  url: 'https://www.gouletpens.com',
  createdAt: new Date().toISOString()
}
```

### Ink object schema:
```javascript
{
  id: genId(),
  brand: 'Pilot Iroshizuku',
  name: 'Ku-Jaku',
  color: '',
  volume: '50ml',
  price: '25.60',
  currency: 'USD',
  notes: '',
  url: '',
  properties: [],        // ['Waterproof', 'Shimmer', etc.]
  createdAt: new Date().toISOString()
}
```

## Deployed Features
- **Pens/Inks/Pairings tabs** with full CRUD
- **Value tab** — Investment by Brand bar chart, price timeline, total investment
- **Dashboard** — pen/ink/pairing counts + total investment
- **Nib size display** — "B" shows as "Broad" (not "Bold")
- **Auto-backup** — prevents data loss on rapid operations

## Obsidian Integration
- **File:** `~/Documents/Schu_Obsidian_2025/+/🖋️ Pen & Ink Pairings — The Living Journal.md`
- Contains: rotation status, pairing ratings with verdicts, philosophy section, investment summary, ink arsenal, nib grind notes, store loyalty
- Linked via `[[📥 Inbox 2025 - Schubsky]]` wikilink
- Update whenever significant collection changes are made

## Stores
| Store | URL | Notes |
|-------|-----|-------|
| Goulet Pens | gouletpens.com | Primary US store |
| Yoseka Stationery | yosekastationery.com | Japanese pens |
| Fifty4t | fifty4t.com | European artisan |
| The Good Blue | thegoodbluefp.com | R615 line |
| Goldspot Pens | goldspot.com | Visconti, misc |
| Mountain Pen Hospital | mountainpenhospital.com | Montblanc LE |
| Amazon | amazon.com | Lamy, Kaweco, inks |
| Montblanc Store | montblanc.com | 149, 149 Flex |

## Pending Issues

### Purchase Price/Date not showing in detail view — UNRESOLVED
- Data correctly in localStorage (`price: '237'`, `purchaseDate: '2026-03-01'`)
- Detail view renders "-" for both fields
- Root cause: Likely field name mismatch in detail view template
- Need to investigate the Worker's detail view rendering function

## Roadmap
- [ ] Fix detail view rendering (price/date fields)
- [ ] Add pairing history (track ink changes over time)
- [ ] Nib grind tracking (CSI, Architect, Stub conversions)
- [ ] Photo gallery per pen
- [ ] Export collection as CSV/PDF
- [ ] Server-side storage (move from localStorage to KV or D1)
- [ ] Cost-per-use tracking (price ÷ days inked)

## Session Continuity
When starting a new Claude Code session:
1. This CLAUDE.md has all context — read it first
2. The app runs on medicalpkm.com (Cloudflare Worker)
3. Data lives in browser localStorage — use Chrome JS injection for bulk operations
4. Always update the Obsidian note after significant changes
5. Deploy with: `npx wrangler deploy worker.js --name medicalpkm`
6. The worker.js is symlinked from ~/kol-brief-generator/worker.js
