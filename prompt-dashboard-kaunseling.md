# Dashboard Kaunseling Unit — single-screen counselling statistics and session tracking

Build a single-page web app that runs entirely in the browser as one HTML file with plain CSS and vanilla JavaScript (no libraries, no backend, no database, no login, no payments). Three regions are stacked down **one screen** — not tabs, not separate pages. The visitor sees the unit's overall performance at the top, filters and charts in the middle, and the follow-up tracking list at the bottom. Recreate every value, string and asset below exactly.

> **Source of this spec.** Adapted from the "Record Wall" interactive-scene prompt. The *design language* is carried over (Manrope + JetBrains Mono, ink / soft-text tokens, hairline frosted cards, 9 px uppercase mono eyebrows, the `.2,.8,.2,1` easing, ink tooltips). The *subject matter, copy, data and media* are replaced with Malaysian counselling-unit content.

---

## 1. Fonts and tokens

- UI font: **Manrope** (400, 500, 600, 800) from Google Fonts; fallbacks "Helvetica Neue", Arial, sans-serif.
- Mono font: **JetBrains Mono** (400, 500); fallbacks ui-monospace, Menlo, monospace.
- Ink `#14181f`; soft text = ink at 56 % opacity; faint text = ink at 38 % opacity; page background `#eef0f3`.
- Corporate palette (calm, official, Malaysian institutional): navy `#14304f` (primary), navy-deep `#0d2238`, gold `#b0862f` (accent, used sparingly for the active state and the eyebrow rule), slate `#5a6675`.
- Status colours: selesai `#2c6e52` on `#e6f1ec`; perlu susulan `#9a5b12` on `#fbf0de`.
- Card: frosted white (72 % white, 10 px backdrop blur, 1 px hairline border `rgba(20,24,31,.10)`, soft shadow `0 18px 40px −28px rgba(13,34,56,.45)`, 10 px radius).
- Main easing `cubic-bezier(.2, .8, .2, 1)`.
- Eyebrow labels: 9.5 px uppercase JetBrains Mono, letter-spacing `.16em`, slate.
- Text is selectable; the page scrolls only if the viewport is shorter than ~860 px.

---

## 2. Shell and layout

- **Header band** (full width, ~68 px): `assets/hero-banner.svg` (abstract navy gradient with fine concentric arcs) as a `cover` background under a navy-deep scrim, so the type stays legible.
  - Left: a 38 px round navy emblem (inline SVG — two overlapping speech shapes, gold stroke), then the eyebrow **"UNIT KAUNSELING & PSIKOLOGI"**, the title **"Dashboard Kaunseling Unit"** (Manrope 800, 19 px, white) and the sub-line **"Statistik sesi dan tracking susulan klien — satu skrin."** (12 px, white at 72 %).
  - Right: a gold-outlined pill **"DATA CONTOH · BUKAN REKOD SEBENAR"** and, under it, the mono line **"TEMPOH DATA: JANUARI – DISEMBER 2026"**, then an outline button **"SET SEMULA DATA CONTOH"**.
- **Page body**: `height: 100vh` with `min-height: 860px`, max width 1440 px, 20 px side padding, three stacked `<section>` regions with 10 px gaps. Region 3 grows to fill the remaining height, so at a 1440 × 900 viewport the whole page is exactly one screen tall and the tracking table scrolls internally (5 rows visible). Below 860 px of viewport height the page itself scrolls.
- **Responsive rule**: below 1180 px the KPI row wraps to 2 × 2, the chart row stacks to one column, and the tracking table drops the "Kaunselor" and "Nota susulan" columns. Below 720 px the header stacks, the KPI row becomes one column, and the table drops "Jantina" and "Tarikh".

---

## 3. Region 1 — Ringkasan Utama

Purpose: beri gambaran cepat tentang prestasi unit. Main action: pengguna terus nampak prestasi keseluruhan.

- Eyebrow `01 · RINGKASAN UTAMA`, heading **"Prestasi unit secara keseluruhan"**, and a right-aligned mono caption that states the current scope — either `SKOP: SEMUA REKOD` or `SKOP: DITAPIS` followed by the active filter names, with a **"Tetap semula"** link when filtered.
- **Four cards**, equal width:
  1. **Jumlah sesi** — the number of session records in scope (Manrope 800, 34 px, navy). Sub-line: `"daripada {total} sesi keseluruhan"`. Icon: session glyph.
  2. **Jumlah klien** — unique clients in scope. Sub-line: `"klien unik · {n} kaunselor terlibat"`. Icon: people glyph.
  3. **Sesi bulan ini** — sessions in the reference month. Sub-line: `"Disember 2026"` plus `"daripada {n} pada bulan yang sama"` when filtered. Icon: calendar glyph.
  4. **Konteks Malaysia (data contoh)** — a compact definition list, not a big number:
     - `Kaunselor berdaftar` → "{n} orang"
     - `Isu paling kerap` → "{isu} · {n} sesi"
     - `Perlu susulan` → "{n} rekod"
     - Footer line: "Rujukan: Kod Etika Kaunselor (LKM) — kerahsiaan rekod klien diutamakan."
- Cards 1–3 count up over 0.38 s when the scope changes; card 4 is a static list. The very first render sets the values immediately, so the page is never blank.

---

## 4. Region 2 — Penapis & Carta

Purpose: bantu pengguna lihat pola data. Main action: pengguna tapis data untuk lihat trend.

- Eyebrow `02 · PENAPIS & CARTA`, heading **"Lihat pola mengikut jantina, isu dan bulan"**.
- **Penapis** — three chip rows, each a labelled group of real `<button>`s with `aria-pressed`:
  - `Jantina` → Semua · Lelaki · Perempuan
  - `Isu` → Semua · Akademik · Kerjaya · Kewangan · Keluarga · Sosial · Peribadi
  - `Bulan` → Semua · Jan · Feb · Mac · Apr · Mei · Jun · Jul · Ogo · Sep · Okt · Nov · Dis
  - Active chip: navy fill, white text. Inactive: hairline border, ink text. Chips wrap; they never scroll off-screen.
- **View toggle** (the "ubah paparan" control), top-right of the region: a two-segment outlined control in 9.5 px uppercase mono — **"Sesi"** and **"Klien"** — the active segment filled navy with white text. It switches the monthly chart between session count and unique-client count.
- **Carta 1 — trend bulanan**: 12 vertical bars (Jan–Dis 2026), value labels on top, month abbreviations beneath, the reference month marked with a gold tick. Bars are navy; the bar for a selected month is gold. Height animates on every scope change.
- **Carta 2 — pecahan isu**: horizontal bars, one per issue category, sorted by value, each with its label, bar and count. The top category is gold; the rest navy at descending opacity.
- A mono caption under the charts: `"{n} sesi · {m} klien · {k} perlu susulan"` for the current scope, or **"Tiada rekod sepadan dengan penapis ini."** when the scope is empty.

---

## 5. Region 3 — Senarai Tracking

Purpose: urus rekod sesi yang sedang dipantau. Main action: pengguna tanda status selesai atau perlu susulan.

- Eyebrow `03 · SENARAI TRACKING`, heading **"Rekod sesi yang sedang dipantau"**, and a right-aligned hint **"Klik satu rekod untuk tukar status antara Selesai dan Perlu susulan."**
- A real `<table>` inside a scroll area that fills the region's remaining height. Columns: `Kod` · `Klien` · `Jantina` · `Isu` · `Tarikh` · `Kaunselor` · `Nota susulan` · `Status`. The header row is sticky.
- **Each row is clickable**: a click anywhere on the row toggles its status. The status cell holds a real `<button>` pill — **Selesai** (green) or **Perlu susulan** (amber) with a leading dot — so keyboard users get the same action through Enter/Space. Toggling flips the pill immediately and the row background flashes once.
- Rows are sorted by date, newest first. Filtered rows only.
- Footer strip: `"{n} rekod dipaparkan"` on the left, `"{s} selesai · {u} perlu susulan"` on the right.

---

## 6. Data — sample only, Malaysian context

- 30 session records, 18 unique clients, 12 months of 2026, 4 counsellors. Every record is fictional and labelled as sample data on screen.
- Reference codes `K-2026-001` … `K-2026-030`.
- Clients (9 Lelaki, 9 Perempuan) — Ahmad Faiz bin Roslan · Nurul Izzah binti Ismail · Tan Wei Ming · Priya a/p Subramaniam · Muhammad Danish bin Zulkifli · Siti Aisyah binti Razak · Amirul Hakim bin Kamarudin · Lim Mei Ling · Kavitha a/p Rajendran · Mohd Hafiz bin Othman · Dayangku Nurul Huda binti Awangku Besar · Wong Jun Hao · Farhanah binti Shafie · Rajesh a/l Krishnan · Nur Amirah binti Zulkarnain · Khairul Anuar bin Sulaiman · Chong Siew Yan · Ahmad Syazwan bin Idris.
- Issue categories follow Malaysian counselling practice (rujuk: Buku Panduan Perkhidmatan Kaunseling & Psikologi, UiTM; e2PK, KPM): Akademik · Kerjaya · Kewangan · Keluarga · Sosial · Peribadi.
- Counsellors: Pn. Rohani binti Ahmad · En. Faizal bin Karim · Pn. Halimah binti Ismail · En. Jason Lim.
- Follow-up notes are administrative only (temu janji, rujukan unit, semakan jadual) — never a diagnosis or clinical statement.
- Initial status mix: 19 Selesai, 11 Perlu susulan.

---

## 7. Behaviour

1. **Penapis** — choosing any chip in any of the three groups recomputes the KPI cards, the scope caption, both charts and the tracking table. The count-up is driven by `setTimeout`, not `requestAnimationFrame`, so the numbers still land when the tab is in the background.
2. **Tanda status** — clicking a row toggles that row between Selesai and Perlu susulan, and the "Perlu susulan" counter in card 4 and the table footer update immediately.
3. **Kekal dalam pelayar** — filters, the Sesi/Klien view toggle and every status change are written to `localStorage` under `dku-state-v1`, so they survive a reload *and* a browser restart. `sessionStorage` is only a fallback when `localStorage` is unavailable (private mode with storage blocked).
4. **Set semula data contoh** — a small outline button in the header, under the "TEMPOH DATA" line, reads **"Set semula data contoh"**. It clears the saved state and restores the untouched sample data (30 sesi, 18 klien, 19 Selesai / 11 Perlu susulan). The top bar carries no other storage controls.

---

## 8. Accessibility and motion

- Every chip, toggle segment and status pill is a real focusable control with an explicit label; the charts carry an `aria-label` summarising the numbers.
- `prefers-reduced-motion`: bar growth, count-up and row flash become instant.

---

## 9. Media

- `assets/hero-banner.svg` — abstract navy gradient with fine concentric arcs; vector artwork drawn for this project.
- `assets/pattern-tile.svg` — faint node-and-line pattern; used at 5 % opacity behind the page body.
- All icons and the unit emblem are inline SVG drawn for this project. No photographs of people are used anywhere — a counselling dashboard must not imply real clients.