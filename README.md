# Dashboard Kaunseling Unit

One-screen dashboard for the management and staff of a Malaysian counselling unit.
Static HTML, CSS and vanilla JavaScript — no backend, no database, no login.

**Live site:** <https://mohamadfirdausrosli23-dev.github.io/dashboard-kaunseling-unit/>

## What it does

| Region | Purpose |
| --- | --- |
| `01 · Ringkasan Utama` | Jumlah sesi, jumlah klien, sesi bulan ini and a Malaysian-context summary card. |
| `02 · Penapis & Carta` | Filter by jantina / isu / bulan, plus a monthly trend chart and an issue breakdown. A Sesi–Klien toggle switches the chart metric. |
| `03 · Senarai Tracking` | Session records with counsellor, follow-up note and status. Clicking a row toggles it between **Selesai** and **Perlu susulan**. |

All three regions stay on one screen; the tracking table scrolls inside its own panel.

## Data

Every figure is **fictional sample data** — 30 session records across 2026, 18 clients,
4 counsellors, 6 issue categories. Nothing here is a real client record, and the header
says so on every visit. Issue categories follow Malaysian counselling practice
(rujuk: Buku Panduan Perkhidmatan Kaunseling & Psikologi, UiTM; e2PK, KPM).

## Persistence

Filters, the Sesi/Klien toggle and every status change are stored in the browser's
`localStorage` under `dku-state-v1`, so they survive a reload and a browser restart.
The **Set semula data contoh** button in the header clears that state and restores the
untouched sample data.

## Files

```
index.html                      the whole dashboard
assets/hero-banner.svg          header banner artwork
assets/pattern-tile.svg         faint background pattern
prompt-dashboard-kaunseling.md  design specification
```

## Deploy

GitHub Pages serves this repository straight from the `main` branch root. To switch it
on once, open **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` →
Save**. After that, every push to `main` updates the live site automatically.

```
https://mohamadfirdausrosli23-dev.github.io/dashboard-kaunseling-unit/
```