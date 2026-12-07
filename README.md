# NJ Setup Planner

An interactive page for companies considering an office, warehouse, manufacturing or R&D facility in New Jersey. It estimates year-one running costs, matches current NJEDA programmes against their eligibility rules (without estimating award values), and points to relevant events on the NJ Business Events Directory.

Prepared by Choose New Jersey, UK & Ireland. This tool is for information purposes only and should not be construed as legal, financial, accounting or tax advice.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: HTML, CSS, JavaScript and data in one file. No build step. |
| `vercel.json` | Vercel settings: clean URLs, basic security headers, no caching of the page so updates show at once. |
| `.gitignore` | Keeps local and Vercel files out of the repo. |

## Deploy

1. Create a new GitHub repository (for example `nj-setup-planner`) and upload these files to the root.
2. In Vercel, choose **Add New → Project**, import the repository and keep the defaults:
   - Framework preset: **Other**
   - Build command: none
   - Output directory: none (the root)
3. Click **Deploy**. Every push to the main branch redeploys.

To preview locally, open `index.html` in a browser, or run `npx serve .` in the folder.

## Views

- Default view: for clients.
- CNJ notes: there is no button; add `#cnj-notes` to the URL. Shows hand-off questions, flags and full sources. Send clients the URL without the hash.

## Updating the data

All figures sit near the top of the `<script>` block in `index.html`:

| What | Constant | Source | As of |
|---|---|---|---|
| Office rents ($/sq ft/yr: overall, Class A) | `OFF` | Cushman & Wakefield NJ Office MarketBeat; Philadelphia Suburban Office for South NJ | Q3 2026 |
| Industrial rents (manufacturing, R&D/flex, warehouse) | `IND` | Cushman & Wakefield NJ Industrial MarketBeat; Philadelphia Industrial for South NJ | Q3 2026 |
| NJ totals used as a fallback | `NJTOT` | Cushman & Wakefield | Q3 2026 |
| Mean hourly wages by role type and area | `ROLES` | BLS OEWS metro releases (NY–Newark–Jersey City, Trenton–Princeton, Philadelphia–Camden–Wilmington) | May 2025 |
| Programme rules and statuses | `PROGS` | njeda.gov and NJEDA programme documents | 5 Dec 2026 |

When Cushman & Wakefield publishes a new quarter, update `OFF`, `IND` and `NJTOT` and the "Q3 2026" labels. Search the file for `Q3 2026` and `5 Dec` / `5 December 2026` to find every date label.

Programme details change often. Executive Order 28 (10 Nov 2026) started a review of NJ incentives, so recheck `PROGS` in early 2027.

## Map

The New Jersey county outlines are built into `index.html` (constant `NJMAP`), drawn from the `us-atlas` package (US Census Bureau cartographic boundaries, 1:10m), along with the New York, Pennsylvania and Delaware outlines, so the map needs no outside tiles. Pin positions for each location are approximate and set in `LOCXY`; county label offsets are in `OFFS`.

## Film, TV and digital media

When the sector is "Film and digital media", extra inputs appear and five programmes are checked: Film Tax Credit (Legacy), Film-Lease Production Company, Digital Media Tax Credit, Post-Production Tax Credit and Studio Partner designation. Rules come from the NJEDA Film and Digital Media Tax Credit FAQ (2026) and NJEDA flyers, checked against njeda.gov/film on 7 Dec 2026. The digital media allocation was oversubscribed at that date.

## CSV export

The cost section has **Download CSV** (saves `NJ-setup-costs-<company>.csv`, opens in Excel with UTF-8) and **Copy CSV** (copies tab-separated rows to paste into Excel or Google Sheets). Downloads work on the Vercel site and in the claude.ai preview (which may ask the viewer to confirm the save).
