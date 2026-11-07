# Atlas — Design Rules (Projet C)

> Context file — paste with `DESIGN-base.md` before any UI brief.
> Repo: `LaidiMohammed/camac` (dossier `camac/`, ex-`atlas-suite`) · App: cartographie OSINT de caméras IP exposées · Status: **built 2026-11-07**
> English-first OK (audience: researchers, journalists, jury). Reads like a printed atlas, not a surveillance dashboard.
> Sober, investigative, cartographic.

You are designing Atlas: a map of what is **already publicly indexed** — and a dossier for each entry.
It must never feel like a system that accesses cameras. It doesn't. It maps public/lab data. That difference is the design.

Default stack: Next.js (App Router) + TypeScript + Tailwind, **Leaflet** (`dynamic(..., { ssr: false })`), tiles **Carto Positron** (OpenStreetMap). Static lab dataset by default; **Shodan free-tier API key** documented as an optional source. No backend.

---

## 0. Before you write any code

1. Audience: researchers, journalists, a jury. Desktop, investigative mood, reading over operating.
2. One action: **explore the map → open a dossier → export it**. Nothing else competes with that path.
3. Personality: investigative, cartographic, sober. (Not dark. Not "hacker map". Not a SaaS dashboard.)
4. Reference feeling: a printed atlas / a newspaper's data page / a field notebook with grid coordinates.
5. Signature element: **the Atlas Graticule** — the map styled as a printed map (visible 0.5px graticule lines in `--rule`, typographic numbered pins, no satellite imagery), paired with a dossier entry that reads like a case file. `[to build]`

---

## 1. Banned "AI look" (on top of base §1)

- Dark "hacker map" with neon dots / glowing pins. Banned.
- Google Maps / satellite imagery. Banned — restrained light vector basemap only (Carto Positron). Never Esri/Mapbox-dark.
- Pulsing/animated pins. Banned — pins drop once on first load (max 20 animated), then static.
- Fear-mongering copy ("YOUR CAMERA IS EXPOSED"). Banned.
- Fake "live feed" thumbnails of real cameras. Banned. **No camera imagery whatsoever** — not even blurred.
- Any implication Atlas accesses, scans or interacts with devices. Atlas *maps indexed data* (or fictitious lab data). Banned.
- Cyber/threat-alert chrome: red flashing banners, "THREAT LEVEL" badges, skull glyphs. Banned.

---

## 2. Typography

| Role | Face | Notes |
|---|---|---|
| Display / headlines | **Fraunces** (optical size axis if available) | dossier titles, section heads — editorial, slightly warm |
| Body / UI | **General Sans** | all reading and UI text |
| Data | **JetBrains Mono** | IPs, ports, coordinates, device IDs, indexation dates |

Headlines tracking-tight, line-height 1.05–1.15. Dossier body 65ch max, line-height 1.65. Numbers in the fact-grid: `tabular-nums`. Coordinates always mono.

## 3. Color (tokens)

| Token | Value | Use |
|---|---|---|
| `paper` | `#F3EFE6` | ivory — base surface (map and dossier share it) |
| `ink` | `#17150F` | text — warm near-black |
| `ink-muted` | `#5E574A` | secondary text / metadata |
| `rule` | `#D6CEBE` | graticule, dividers, 1px borders — rules, never shadows |
| `accent` | `#B3362A` | pin red — pins and the one primary action only |
| `secondary` | `#3B5A6B` | desaturated blue — "secured" state, focus-visible fallback, links |
| `secure` | `#3B5A6B` | status: secured |
| `weak` | `#A88B3D` | status: weak credentials |
| `open` | `#B3362A` | status: open / default credentials |

Light mode only. `::selection` = `accent` on `#F3EFE6`. Focus-visible = 2px `secondary`, offset 2px.

## 4. Layout

- **Full-width "What this map is" band above the map** — 3 short paragraphs: (1) what OSINT is, (2) legality & method (public indexing only / lab data), (3) what Atlas does not do. Editorial 3-column text, Fraunces headline. This band **is** the ethical framing — it ships as design, not as a footer.
- Below it: the map experience — **full-bleed map canvas** with an **editorial left panel (380px, fixed)** layered above it (or side-by-side on wide screens; panel is `paper` with a 1px `rule` right border).
  - Panel contents, top→bottom: eyebrow ("FIELD GUIDE — OSINT"), panel title (Fraunces), filters (location, device type, status, source), counts (typographic, no counters animation), the selected **dossier** (case-file entry), and the **permanent legal note** — pinned at the bottom of the panel, always visible:
    > Data shown is from public OSINT sources or a fictitious lab dataset. No device is accessed, scanned, or interacted with by this tool.
- Findings list under the map: **typographic list**, not cards — `IP · location · device · status`, one rule between rows, `py-2`, hover `paper`→`#EDE9DE` tint, `Enter` opens dossier.
- Generous spacing overall: `py-12`+ between bands. This is a reading experience with a map.

## 5. Imagery & icons

None — no photos of cameras, no stock "CCTV" imagery. Graticule lines are drawn (SVG/canvas overlay, 0.5px, `rule` color) and always visible at all zoom levels.
Pins are **typographic**: a serif numeral inside a 28px circle, border + fill tinted by status (`open`/`weak`/`secure`), numeral = entry ID (not a warning sign).
One icon total: a **locate crosshair** button (recenter map), 16px, stroke 1.5, next to the panel title. No other icons anywhere.

## 6. Motion

- One signature animation: **first load pin drop-in** — 300ms per pin, stagger 30ms, max 20 pins animated; beyond 20, pins render instantly. Ease `cubic-bezier(0.22,1,0.36,1)`.
- Map pan/zoom: native Leaflet inertia, no custom easing, no flyTo theatrics (recenter = short `setView`, ≤ 400ms).
- Dossier open: 150ms opacity fade, nothing else moves.
- `prefers-reduced-motion`: pins appear instantly; fades become instant.

## 7. Components

- **Filter panel**: outline chips — location (Paris/Lyon/Marseille/Lille/Nantes/Toulouse) · device (all / router cam / DVR / NVR / IPC) · status (all / open / weak / secured) · source (lab / Shodan). Active chip = filled `ink` with `paper` text. Max 4 visible per group; overflow behind "More".
- **Dossier entry** (case file), top→bottom:
  - eyebrow `ENTRY {ID}` + source tag (`lab` or `shodan · indexed {date}`);
  - title (Fraunces, 2 lines max);
  - fact-grid, 2 cols, mono values: coordinates · IP:port · device · indexed-on · source;
  - status line: `● Open — default credentials` / `◐ Weak credentials` / `○ Secured` (dot + label, never color alone);
  - method note, one sentence, factual and sourced: "Indexed by Shodan on 2026-10-14. Default credentials reported in public dataset." or, for lab: "Fictitious lab entry. No real device exists at these coordinates.";
  - secondary button: **Export dossier (MD)** (icon + label).
- **Export**: per-dossier Markdown; batch export (JSON) optional behind one more secondary button — never a primary.
- **States**: empty (plain sentence — "No entries match these filters." + reset action) · loading (map dims to 60%, plain label "Indexing…", no spinner bars that lie) · error (plain sentence + retry) · success (list populates, pins drop).

## 8. Copywriting

- Editorial headlines: "Exposed cameras, mapped", "A field guide to what is already public". Never imperative alarmism.
- Vocabulary: "indexed", "publicly visible", "exposed", "reported in public datasets". Never "hack", "hacked", "pwned", "vulnerable" as a taunt.
- Method is stated plainly and always: who indexed it, when, from what source. Unsourced = not shown.
- The legal paragraph in the band (above) and the permanent note (in panel) must both ship, verbatim in spirit — they are the product's integrity, not a disclaimer.
- Lab data must be unmistakably labeled as fictitious wherever it appears. Never present lab entries as real findings.

## 9. Code quality

- Tokens only; the two map colors (`rule`, status ramp) are tokens too — no hex in components.
- Leaflet loaded client-side only (`dynamic(() => import('@/components/Map'), { ssr: false })`); tiles `loading="lazy"`; attribution always visible (OSM © + CARTO).
- Map container carries `role="application"` + `aria-label="Carte OSINT des caméras exposées"` (or EN); **the findings list is the accessible equivalent of the map** — full keyboard operation, `Enter` opens dossier, `Esc` clears selection.
- Grid coordinates announced in the dossier as text, not only plotted.
- One `h1` (page title); Fraunces only for display; mono for all data.
- Lighthouse: dossier/list page ≥ 90; map page ≥ 80 (tiles). No layout shift when the dossier opens (panel is fixed-width, map resizes via CSS, not re-init).
- Dataset: versioned JSON in-repo (`data/lab-cameras.json`), schema documented in README (`id, city, lat, lng, ip, port, device, status, source, indexedAt`). Shodan mode (optional) reads `NEXT_PUBLIC_SHODAN_KEY` and labels every entry `source: shodan` with index date — never default-on.
- No external writes. No telemetry beyond what Vercel provides.

## 10. Checklist before delivery

- [ ] Feels like a printed atlas — not a surveillance dashboard? (Test: show a screenshot to someone for 3 seconds, ask what it is.)
- [ ] Basemap is light vector (Carto Positron), no satellite, no Google?
- [ ] Graticule visible at all zooms; pins typographic, status-colored **with** text label?
- [ ] "What this map is" band present above the map?
- [ ] Permanent legal note in the panel, visible without scrolling?
- [ ] Zero camera imagery / zero fake "live feed" anywhere?
- [ ] Empty / loading ("Indexing…") / error / success states written?
- [ ] Lab data labeled fictitious everywhere it can surface?
- [ ] Keyboard path: filters → list → open dossier → export — all reachable, `Esc` clears?
- [ ] `prefers-reduced-motion` respected (pins instant)?
- [ ] Raw hex count in components = 0?
- [ ] No banned pattern from base §1 / this file §1?
