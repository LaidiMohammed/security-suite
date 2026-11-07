# Security Suite — Base Design Rules

Shared rules for the three apps of the Security Suite (Nocturne, Ironclad, Atlas).
Each app has its own theme file (`DESIGN-nocturne.md`, `DESIGN-ironclad.md`, `DESIGN-camac.md`)
which **extends** this file. Paste base + theme as context before any UI brief.

Rules marked `[suite]` apply everywhere. Theme files may tighten them, never loosen them.

---

## 0. Before you write any code

1. `[suite]` Identify which app you are in. Read its theme file next.
2. `[suite]` One primary action per screen. If you need two buttons, the screen is two screens.
3. `[suite]` This is a **work tool**, not a landing page. Start with the work: table, form, map, dossier. Marketing surfaces (landing pages) exist but are secondary and clearly separated.
4. `[suite]` Every screen answers: *what is the one thing the user came to do, and what is the evidence for it?*
5. Signature element per app — do not remove it, do not add a second one:
   - Nocturne → **Token Trace** (decoded JWT as a segmented strip) `[to build]`
   - Ironclad → **Verdict Stamp** (rubber-stamp CONFIRMÉ / INCERTAIN / FAUX POSITIF) `[as-built]`
   - Nocturne also uses the Stamp for scan verdicts `[as-built]`
   - Atlas → **Atlas Graticule** (the map drawn as a printed atlas) + typographic dossier pins `[to build]`

---

## 1. Banned "AI look" — suite-wide

Applies to all three apps, on top of each theme's own list:

- KPI trio at the top ("Scans run / Vulns found / Critical"). Banned.
- Donut charts, gauge meters, speedometers. Banned.
- Animated number counters. Banned.
- SaaS hero on a tool screen (gradient headline, 3 feature bullets, "Get started"). Banned.
- Purple→cyan / cyan→magenta gradients, glassmorphism, blur panels. Banned.
- Matrix-green code rain, glitch text, skull icons, "ACCESS GRANTED" theatrics. Banned.
- Fake "live attack" counters, fake terminal chrome as decoration. Banned.
- Neon-on-black "cyber" palettes: our dark themes are **editorial dark** (warm ink, paper-light text, signal orange), never neon.
- Severity conveyed by color alone. Always label + shape/dot + color.
- Emoji in UI copy. Banned everywhere.
- Exclamation-mark severity theater ("Critical vulnerability detected!!"). Write what a senior pentester would write.

Note for all apps: no stock photos, no mascots, no hooded figures, no padlock stock icons.

---

## 2. Tokens — no raw hex in components

`[suite]` Themes are defined once per app (`tailwind.config.ts` or `@theme` in `globals.css`),
exposed as CSS custom properties or Tailwind tokens. In components you reference **tokens only**
(`bg-surface`, `text-ink`, `border-rule|line`, `text-accent`). A raw hex in a component is a defect.

Token semantics to preserve across themes:

| Role | Meaning |
|---|---|
| `paper` | app base surface (dark for A/B, ivory for C) |
| `surface` (+ elevation step) | elevated rows, drawers, dossier blocks |
| `line` / `rule` / `hairline` | 1px borders and dividers — **prefer rules over shadows** |
| `ink` / `ink-soft` / `muted` / `faint` | text ramp, descending emphasis |
| `accent` (+ `accent-deep`, `on-accent`) | one signal color per app, reserved for the primary action and live/signature state |
| severity ramp | critical / high / medium / low|info / pass |

`[suite]` `::selection` and `:focus-visible` use the accent (outline ≥ 2px, offset ≥ 2px).

---

## 3. Typography

`[suite]` Fraunces (display serif) is the suite's editorial voice — headlines and dossier titles in all three apps.
Mono (IBM Plex Mono or JetBrains Mono) is data: IDs, tokens, HTTP, CVEs, ports, coordinates, timestamps. Tabular figures for numeric table columns.

| App | Display | Body/UI | Mono |
|---|---|---|---|
| Nocturne (A) | Fraunces | Space Grotesk | IBM Plex Mono |
| Ironclad (B) | Fraunces | Manrope | JetBrains Mono |
| Atlas (C) | Fraunces | General Sans | JetBrains Mono |

- Headings: tracking-tight, line-height 1.05–1.15.
- Body: 60–70ch max in reading contexts, line-height 1.55–1.65.
- All-caps only for short labels (≤ 3 words), letter-spacing ≥ 0.08em (stamps/eyebrows may go to 0.22em).
- Numbers in tables: right-aligned, `tabular-nums`.

---

## 4. Layout

`[suite]` Density by purpose:

- **Reading surfaces** (dossier, report, docs): max ~110–1240px container, 65–70ch column, generous spacing (§ spacing scale 4/8).
- **Operations surfaces** (tables, consoles): compact rows (`py-2`–`py-3`), dense sections (`py-4`–`py-6`), sticky filter bar, rules everywhere.
- One intentional grid-break per page, maximum — e.g. a full-width band above the reading column.
- Navigation: quiet fixed rail/sidebar or slim top bar with numbered sections. No mega-nav, no marketing nav inside tools.
- Detail views: side drawer or split pane (A, B), or editorial left panel (C). Never a new page for a finding.

---

## 5. Imagery & icons

`[suite]` No photography. No illustration kits. No gradients-as-decoration.
Icons: Lucide (A, B) or Phosphor regular (allowed in C), 16px, stroke 1.5–2, always with a label or an `aria-label`.
One pictographic accent per app maximum (stamp / pin / trace). Everything else is typography and rules.

---

## 6. Motion

`[suite]` One signature animation per app. That's the budget.

- ≤ 400–600ms total, runs once (on scan complete / on first load), easing `cubic-bezier(0.22,1,0.36,1)` or `ease-out`.
- Everything else: instant, or 150ms opacity. Drawer/pane transitions ≤ 200ms.
- No bounce, no spring, no looping shimmer, no skeleton screens — use a plain status label ("Indexing…", "Scanning…", "Loading…").
- `prefers-reduced-motion: reduce` — all animation collapses to instant (existing apps already reset animations via media query; new apps must ship it).

---

## 7. Component conventions

`[suite]` Semantic HTML, one `h1` per page, `focus-visible` on every interactive element.

- **Buttons**: one accent-filled primary action per screen; secondary = outline/ghost; destructive = red text variant. Icon + label, never icon alone.
- **Severity chips/badges**: label + shape/dot/color — never color alone.
  - Nocturne (as-built): outlined chip, mono 10px uppercase, small dot, colors `critical/high/medium/info-as-low/pass`.
  - Ironclad (as-built): outlined chip, mono 10px uppercase, `critical/high` in `danger`, text-only label.
  - Atlas (new): status dots ● open / ◐ weak / ○ secured with labels.
- **Stamps** (A and B): double-bordered rubber stamp, uppercase mono, letter-spacing ~0.22em, `rotate(-8deg)`, used for verdicts only (CONFIRMÉ/INCERTAIN/FAUX POSITIF, or pass/critical). Never decorative.
- **Evidence blocks**: mono 12px, dark sub-surface, 1px border, `pre-wrap`, syntax-tinted HTTP lines, copy button, line numbers beyond ~10 lines.
- **Tables**: semantic `<table>`, `<thead><th scope="col">`, hover = surface fill, click opens drawer/detail, no shadows.
- **Filter chips**: outline → filled (ink) when active. Max 4 visible; overflow behind "More filters".
- **Empty states**: one plain sentence + one action. No illustration.
- **Error states**: what failed, what is still valid, what to do next. Plain language, no stack traces (unless the user asked).
- **Loading**: plain status text in the cell/panel. Never shimmer.

---

## 8. Copywriting

`[suite]` The voice of a senior operator writing a report — calm, evidentiary, specific.

- Headlines are noun phrases: "Session diagnostic", "Finding 03 — JWT signature not verified".
- Severity sentences are factual and complete: "The backend does not verify the signature; any token can be forged." Not: "CRITICAL VULNERABILITY".
- Errors are plain with context: "ECLIPSE timed out after 300s. Results from other scanners are complete."
- Legal/scope notes are first-class copy (A, B: scope.txt + authorization reference; C: OSINT disclaimer), never fine print.
- Forbidden vocabulary: revolutionary, seamless, AI-powered (as a badge), game-changing, best-in-class.
- No fear-mongering. No emoji. Bilingual FR/EN is welcome (A ships both; B is French-first; C English-first OK).

---

## 9. Code quality

`[suite]`

- Tokens only; if a value is missing, add a token — don't inline one.
- Contrast: WCAG AA for body text on its surface (verify `ink-soft`/`muted`/`faint` on `paper`, especially in dark themes).
- One `h1`, landmark regions (`nav`, `main`, `aside`), skip-link if the sidebar is long.
- Keyboard: Tab order logical; `Esc` closes drawer/pane/dialog; `Enter` activates list items; arrow keys in evidence viewers optional.
- No layout shift when panes/drawers open (reserve space or overlay with fixed size).
- Lighthouse ≥ 90 on dossier/report pages; ≥ 80 acceptable on map-heavy pages (C tiles cost).
- Respect `prefers-reduced-motion`; test with the OS setting, not by eye.

---

## 10. Pre-delivery checklist (suite)

- [ ] Theme file for the app was read and applied (tokens, typography, signature element).
- [ ] One primary action on screen; no KPI trio, no donut, no animated counter.
- [ ] Severity = label + shape + color, never color alone.
- [ ] Rules/borders instead of shadows; no raw hex in components.
- [ ] `focus-visible` everywhere; keyboard path tested; `Esc` closes overlays.
- [ ] `prefers-reduced-motion` respected.
- [ ] Empty / loading / error / success states all written.
- [ ] Legal/scope note present where relevant.
- [ ] No banned pattern from §1.
