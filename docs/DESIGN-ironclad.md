# Ironclad — Design Rules (Projet B)

> Context file — paste with `DESIGN-base.md` before any UI brief.
> Repo: `projetsi2/` (AEGIS) · Dashboard: `projetsi2/dashboard/` · Status: **as-built baseline, 2026-11-07**
> French-first. An operations console, not a SaaS page. Industrial, calm under pressure.

You are designing Ironclad (AEGIS): a multi-scanner security orchestrator with AI-validated findings
and a CVE watch feed. It reads like an air-traffic control room or a printing-press control panel:
dense, warm-on-dark, rules everywhere, one signal color.

Default stack: Next.js 15 (App Router), TypeScript, Tailwind CSS v4 (`@theme` in `globals.css`), Fraunces + Manrope + JetBrains Mono via `next/font`.

> **Palette decision (documented):** the initial brief called for a *light* warm-concrete console.
> The implementation shipped a **dark "ops / blue cyber" theme** (commit `b6a2f83`) — kept deliberately
> for demo legibility (projector, evening soutenance). This file documents the as-built system.
> The light/print path survives in the PDF export (`@media print` inverts to white paper). Do not revert.

---

## 0. Before you write any code

1. Audience: security analysts and DevSecOps mid-triage. Desktop, daylight-of-demo or dim room.
2. One action: **run a scan** (Vue "Nouveau scan") — then triage findings in Résultats and export from Rapport.
3. Personality: industrial, operational, no-nonsense. (Not "modern, clean, dark". Not a landing page.)
4. Reference feeling: air-traffic control / industrial signage — structure, numbering, stencil energy.
5. Signature element: **the Verdict Stamp** — rubber-stamp `CONFIRMÉ / INCERTAIN / FAUX POSITIF` on findings and AI validation. `[as-built]`

---

## 1. Banned "AI look" (on top of base §1)

- KPI card trio at top ("Scans run / Vulns / Critical"). Banned.
- Donut charts, gauges, animated counters. Banned.
- Hero on the dashboard ("AI-powered security…"). Banned — Vue d'ensemble opens with the ops panel, not a slogan.
- Neon cyan/magenta; purple gradients; glassmorphism. Banned — the signal orange is the only saturation allowed.
- "AI-powered" as a badge — the AI is a function with a verdict stamp, not marketing.
- Scanlines/CRT/glow. Banned.
- Second signature element. The stamp is the one.

---

## 2. Tokens (as-built — `@theme` in `globals.css`)

| Token | Value | Use |
|---|---|---|
| `paper` | `#0E1621` | page background — night steel blue |
| `surface` | `#151F2E` | cards, panels |
| `sand` | `#1C2839` | raised row/hover surface |
| `line` | `#27364B` | 1px borders — the dashboard is rules, not shadows |
| `line-strong` | `#4A5D78` | emphasized rules |
| `ink` | `#ECE9DE` | primary text — cold paper |
| `muted` | `#A6B2C2` | secondary text |
| `faint` | `#7E8DA1` | tertiary / coordinates / indices |
| `accent` | `#E4572E` | signal — primary action, live scan state, brand period |
| `accent-deep` | `#FF8A5C` | accent as text on dark / hover |
| `olive` | `#7CC07A` | CONFIRMÉ / success |
| `amber` | `#E0A63F` | INCERTAIN / warning |
| `danger` | `#FF6B5E` | critique (and `border-danger/70` for élevée) |

`color-scheme: dark`. Radius: `--radius-sm: 6px`. Body: blueprint grid (minor 22px / major 110px, two layers of `rgba(140,164,198,…)` line gradients) over `paper`, `font-size: 15px`, `line-height: 1.55`.
Selection = `#E4572E` on `#12100E`. Focus-visible = 2px `#FF8A5C`, offset 2px.
`.ops-backdrop` (page Vue d'ensemble only): full-bleed `ops-mesh.svg` vector network art under a 100° gradient veil — **one moment in the product, never repeated elsewhere**.

## 3. Typography (as-built)

| Role | Face | Notes |
|---|---|---|
| Display / headlines | **Fraunces** (`--font-fraunces`) | wordmark (`AEGIS.` with accent period), rapport titles |
| Body / UI | **Manrope** (`--font-manrope`) | all UI text |
| Data | **JetBrains Mono** (`--font-jetbrains`) | CVE ids, IPs, ports, timestamps, indices |

Sidebar wordmark pattern: eyebrow mono 10px uppercase signage ("PFE 2026 — Diagnostic web") → Fraunces black 34px → one-line Manrope muted descriptor. Nav items numbered `01–05`, active = `sand` fill + `line` border.

## 4. Layout (as-built)

- **Fixed left rail, 248px** (`Sidebar.tsx`, hidden on mobile; `MobileNav` below md): identity block, `01 Vue d'ensemble · 02 Nouveau scan · 03 Résultats · 04 Veille CVE · 05 Rapport`, then rail footer (scope reminder).
- Vue d'ensemble: `.ops-backdrop` panel (the single signature visual moment), verdict summary (stamp + counts row), latest findings list, CTA to Nouveau scan.
- Findings tables dense (`py-2`–`py-3` rows, mono numerics right-aligned where numeric), rules `line`, hover `sand`.
- Détail finding opens in-drawer/side panel (or expandable row — keep consistent with existing implementation; do not introduce a third pattern).
- One grid-break per page: the full-width backdrop (Vue d'ensemble) or nothing. Kill any additional full-bleed bands.

## 5. Imagery & icons

None beyond the ops-mesh SVG artwork. Icons: none required by default — hierarchy is typographic. If an icon is unavoidable (status glyphs), 16px Lucide-style, stroke 1.5, with text label.
The Stamp is the one pictographic element. `Stamp.tsx` maps verdicts → `CONFIRMÉ|INCERTAIN|FAUX POSITIF`, `role="status"`, classes `.stamp.stamp-{confirme|incertain|faux_positif}`.

## 6. Motion (as-built budget)

- Page/section entrances: none beyond 150–200ms opacity (or instant). **No** staggered reveals, no counters, no shimmer.
- Stamp entrance: swap only (no `stampIn` cloning from Nocturne — Ironclad stamps appear, they don't slam).
- Drawer/panel: ≤ 200ms ease-out.
- Reduced motion: all transitions become instant.
- Scan running state: quiet — a `blink`-style 1.1s step indicator at most, or a plain "Scanning…" label. No progress bars that lie; no fake ETA.

## 7. Components (status as-built)

- `Sidebar` / `MobileNav` — numbered dossier-style nav.
- `SeverityChip` — outlined, border-current, mono 10px uppercase tracking 0.12em, labels FR (`Critique|Élevée|Moyenne|Basse|Info`). **Note:** chips carry no glyph today — accepted; if you add one, only a leading `●◆▲■` per base §2, never replacing the label.
- `Stamp` — verdict; `role="status"`.
- Evidence blocks (`.evidence`): mono 12px, `#0B111B` well, 1px `line` border, `.hl` accent tint (`#FFB59D`), optional `.hl` bare mode. Used for raw HTTP / nuclei output.
- Buttons: primary = filled `accent` (`#E4572E`) with `on-accent` dark text — exactly one per view (Nouveau scan: "Lancer le scan"; Rapport: "Exporter PDF" as secondary).
- `SeverityChip` + `Stamp` are the only status carriers — no pill rows of icons.
- States: idle / scanning (label + quiet pulse) / partial (one plugin `unavailable` → hatched/dimmed row, others intact) / done (verdict stamp) / error (plain sentence + retry). Empty states: one sentence + the one action.

## 8. Copywriting

- French-first. Operational noun phrases: "Nouveau scan", "Veille CVE", "Rapport d'audit".
- Factual severity sentences: "Injection SQL confirmée sur /login — 3 lignes retournées par le payload." Never "CRITIQUE !!".
- Errors carry context: "Nikto : timeout après 300 s. Résultats ZAP et Nuclei complets."
- Scope line visible before any scan starts (Juice Shop local / scope.txt). This is product chrome.
- Forbidden: "AI-powered", "seamless", "revolutionary", alarmist phrasing, emoji.

## 9. Code quality

- Tokens only — never a hex literal in a component (`globals.css` is the single source; if a shade is missing, add it there).
- Semantic `<table>` with `<th scope="col">` for findings; numerics `tabular-nums` right-aligned.
- One `h1` per page; sidebar `nav` with `aria-label`; `aria-current="page"` on active item.
- Focus-visible everywhere (2px `accent-deep`); drawer `Esc`-closable; arrow-key navigation in findings list recommended, Tab must work.
- No layout shift when the evidence panel opens (fixed-width drawer or overlay).
- Print path (`@media print`): hide rail/nav, white paper, black text, keep stamp — this is the PDF report look. Any change to screen colors must keep the print inversion intact.
- Lighthouse ≥ 90 (dashboard is local/demo — keep it trivial).

## 10. Checklist before delivery

- [ ] Looks like a console, not a landing page?
- [ ] One primary action per view?
- [ ] `.ops-backdrop` used in exactly one place?
- [ ] Stamps only for verdicts?
- [ ] Severity carries a label (and color is never the only signal)?
- [ ] Rules over shadows; no raw hex in components?
- [ ] Raw scan/plugin failure shown as `unavailable` row — not a crash?
- [ ] Scope/authorization line visible before scanning?
- [ ] `prefers-reduced-motion` respected?
- [ ] Print/PDF inversion still works?
- [ ] No banned pattern from base §1 / this file §1?
