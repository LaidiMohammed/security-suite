# Nocturne — Design Rules (Projet A)

> Context file — paste with `DESIGN-base.md` before any UI brief.
> Repo: `suparalph-audit/` · App: audit de sessions JWT & RLS · Status: **as-built baseline, 2026-11-07**
> French-first, bilingual FR/EN. Reads like a case file, not a hacker terminal.

You are designing Nocturne: a session-security auditor. Findings are evidence, not alerts.
Calm, evidentiary, nocturnal. A dossier on a night desk — not a movie scene.

Default stack: Next.js 14 (App Router), TypeScript strict, Tailwind CSS v3, Lucide icons.

---

## 0. Before you write any code

1. Audience: pentesters and a jury. Desktop, focused, often at night.
2. One action: run a diagnostic against an authorized target and read **the finding with its HTTP proof**.
3. Personality: forensic, nocturnal, precise. (Not "modern, clean, dark". Not cyberpunk.)
4. Reference feeling: an autopsy report / a lab notebook — not a terminal, not a newspaper (that's Camac).
5. Signature element: **the Token Trace** — a decoded JWT rendered as a segmented horizontal strip; click a segment to reveal its claim. `[to build]`

---

## 1. Banned "AI look" (on top of base §1)

- Matrix green, glitch text, skulls, "ACCESS GRANTED".
- Fake terminal chrome (fake dots, fake prompts) as decoration.
- Re-theming to bone/lime ("acid") palettes — the app is committed to the navy/signal system below.
- Moving the marquee ticker or hero theatrics into the console (`/[locale]/app`) — landing only.
- Severity by color alone (always the outlined chip with dot + label, as-built).
- CRT overlays, scanlines, grain above `opacity: 0.055` in console context.

---

## 2. Tokens (as-built — `tailwind.config.ts`)

| Token | Value | Use |
|---|---|---|
| `paper` | `#0D1420` | page background — navy graphite |
| `paper-deep` | `#111B2E` | section band |
| `surface` | `#151F33` | cards, finding items |
| `deep` | `#0A101C` | deepest bands, evidence well |
| `ink` | `#E9ECF2` | primary text — cold off-white |
| `ink-soft` | `#A7B2C6` | secondary text |
| `accent` | `#FF6B3D` | signal orange — primary action, live/signature moments |
| `accent-hover` | `#FF8560` | hover state |
| `accent-ink` | `#FF9E6E` | accent as text on dark |
| `onaccent` | `#1A120B` | text on accent fills |
| `critical` | `#FF5A4E` | severity |
| `high` | `#FF8A3C` | severity |
| `medium` | `#E3B341` | severity |
| `pass` | `#43D890` | severity ok |
| `info` | `#93A9C9` | severity info / low |

Extras: `rounded-hard` = 2px · `tracking-signage` = 0.22em · `shadow-dossier` = 1px top hairline + deep drop · `max-w-content` = 1240px · hairlines: `rgba(233,236,242,0.14)` · body grain: fixed fractal-noise SVG, opacity 0.055, z-60, pointer-events none.

Selection = `#FF6B3D` on `#1A120B`. Focus-visible = 2px `#FF6B3D` outline, offset 3px, radius 2px.

## 3. Typography (as-built — `next/font`)

| Role | Face | Notes |
|---|---|---|
| Display / headlines | **Fraunces** (`--font-fraunces`) | editorial serif; hero, dossier titles, verdict theater |
| Body / UI | **Space Grotesk** (`--font-space-grotesk`) | all UI text |
| Data | **IBM Plex Mono** (`--font-plex-mono`) | IDs, tokens, HTTP, timestamps, coordinates; 10px chips use signage tracking |

Headings tracking-tight. Body 60–70ch in reading contexts. All-caps only ≤ 3 words at ≥ 0.22em.

## 4. Layout

Two surfaces, deliberately different:

**Landing (`/[locale]`)** — may be cinematic: full-width hero, marquee ticker (36s linear loop, edge-masked), method/evidence/detections sections, big Fraunces display type, `bg-dossier`/`bg-dossier`-style imported SVG background. This is the only place motion and scale are allowed.

**Console (`/[locale]/app`)** — calm and dense:

- Max container `1240px`; two zones: control column (scan form, history) + findings column.
- Findings = **dossier list**, not cards: expandable `<article>` rows (severity chip · ID · title · validation glyph · chevron). Expanded row reveals the HTTP proof in a syntax-tinted mono block (`ResponseBlock`): status line emerald/red, methods in accent, headers in sky-300/80.
- History/export rail on the side; report export as secondary action (icon + label).
- One grid-break per page: the Token Trace band (full width, sits above the findings column) — console only, `[to build]`.
- No hero, no ticker, no marquee here. `py-4`/`py-6` density.

## 5. Imagery & icons

No photos, ever. Icons: Lucide 16px, stroke 1.5 — used where a label alone is ambiguous (`BadgeCheck` validated / `Eye` not validated, chevron, copy, download, shield-ish only in nav context if any — prefer no icon).
The verdict **Stamp** (double border, `rotate(-8deg)`, fractal-noise mask, uppercase mono, signage tracking) is the one pictographic accent — verdicts only, never decoration.
The Token Trace is drawn in SVG, not an image: one `<g>` per segment, clickable.

## 6. Motion (as-built + budget)

- `marquee` 36s linear infinite — landing ticker only.
- `stampIn` 0.5s cubic-bezier(0.22,1,0.36,1) with fractal mask — console verdict moments only, once.
- `riseIn` 0.5s — landing section entrances.
- `blink` 1.1s steps(2) — "running" indicator only, console.
- **Token Trace reveal** `[to build]`: segments reveal left→right, 400ms total, stagger 40ms, `cubic-bezier(0.22,1,0.36,1)`, once per completed scan. Reduced-motion: trace appears fully formed.
- `prefers-reduced-motion` already resets animations globally — keep it that way; new motion must join the same media query.

## 7. Components (status as-built)

- `SeverityBadge` — outlined chip: dot + mono 10px uppercase label; colors via `critical|high|medium|info|pass`. Never color alone.
- `Stamp` — tones `accent|pass|critical`; `animate` prop gates `stampIn`.
- `FindingItem` — expandable row; `aria-expanded`; HTTP proof block; validated (✓ check) / not validated (eye) glyph pair.
- `ScanForm` — single target URL + token field + one primary action ("Run diagnostic"); never two primaries.
- `Console` — orchestrates async mock engine (`lib/mock/engine.ts`, 12 findings: 5 JWT + 7 RLS, realistic HTTP proofs, latency filter, `x-suparalph-mock` contract on API stubs).
- `HistoryPanel` — past scans list; local, no credentials stored (results only).
- `LangToggle`, `Logo` — landing chrome.
- States: idle / scanning (`blink` + trace anim) / error (inline plain language) / success ("Report ready" + export). Empty = one sentence + the one action.
- `[to build]` Token Trace (§6) and its claim side-panel (click segment → claim name + value + flag explanation, mono).

## 8. Copywriting

- FR-first with EN dictionaries (`lib/i18n/dictionaries.ts`, typed, single source of truth). No hardcoded strings.
- Headlines are noun phrases: "Session diagnostic", "Finding 03 — JWT signature not verified".
- Evidence sentences are report-grade: "The backend does not verify the signature; any token can be forged with any key."
- Legal line, always visible near the form: targets must be on `scope.txt`, referenced by authorization — this is product chrome, not fine print.
- Forbidden: "hacker", "pwned", "PWNED!!!", emoji, "vulnerability detected!!". Write what you'd sign.

## 9. Code quality

- Tokens only (`bg-surface`, `text-ink-soft`, `border-white/14`-style hairlines via the `.hairline` class) — no raw hex in components; if missing, add the token first.
- One `h1` per page (landing: brand/promise; console: page title). `nav`/`main` landmarks. Skip link n/a (no persistent overlay).
- Focus-visible everywhere (accent outline); `Enter` toggles findings; `Esc` collapses any expanded row.
- Finding expansion must not shift layout sideways (no scrollbar jump: `overflow-y: scroll` on the findings column or stable gutter).
- Lighthouse ≥ 90 target; mock engine keeps LCP trivial.
- `lib/mock` is the demo backbone: keep the API contract (`x-suparalph-mock: true`, same response shape) so the FastAPI switch is an env change, not a rewrite.

## 10. Checklist before delivery

- [ ] Reads like a dossier, not a hacker movie?
- [ ] Severity = chip with dot + label, never color alone?
- [ ] Console free of landing theatrics (ticker/marquee)?
- [ ] Stamp used only for verdicts, once animated?
- [ ] Token Trace (if in scope) is SVG, runs once, reduced-motion safe?
- [ ] Raw hex count in components = 0?
- [ ] Scope/authorization line visible near the scan form?
- [ ] `prefers-reduced-motion` respected?
- [ ] Empty/loading/error/success states written?
- [ ] No banned pattern from base §1 / this file §1?
