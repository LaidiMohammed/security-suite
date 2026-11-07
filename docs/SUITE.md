# Security Suite — vision, architecture et feuille de route

*Document vivant. Dernière mise à jour : 2026-11-07, après audit du workspace réel.*

## 1. Vision

Trois outils, un auteur, un langage : des **dossiers**, pas des tableaux de bord marketing.
Chaque module vise un métier différent de la sécurité :

- **A — Nocturne** — l'auditeur offensif : preuve d'exploitation JWT/RLS, lecture comme un dossier. Dark, nocturne, éditorial.
- **B — Ironclad** — l'opérationnel SOC/DevSecOps : triage de findings multi-scanners avec validation IA. Dark, industriel, console.
- **C — Camac** — le chercheur/journaliste : ce qui est déjà publiquement indexé, en cartouche. Clair, cartographique, ivoire.

ADN commun aux trois : **Fraunces** en display, **mono pour la donnée**, filets 1px plutôt qu'ombres, copies factuelles en français ou bilingue FR/EN, zéro hype. Les modules A et B partagent l'ADN « dark ops + accent signal orange » ; **C contraste volontairement** (clair, ivoire, épingles typographiques) — c'est ce qui donne au trio son identité sans ré-écrire deux codebases existantes.

## 2. Modules — état réel (2026-11-07)

### A — Nocturne (`suparalph-audit/`)

**État — Milestone 1 clos** :

- Frontend Next.js 14 (App Router) + TypeScript strict + Tailwind v3, i18n FR/EN, routes `app/[locale]`.
- Landing publique (nav, hero, ticker marquee, méthode, preuves, détections, FAQ) + console `app/[locale]/app`.
- Console : formulaire JWT/RLS, scan **simulé** côté client (`lib/mock/engine.ts`, catalogue de 12 findings — 5 JWT + 7 RLS — avec preuves HTTP, latence, filtrage), findings expansibles, export rapport MD/JSON.
- Contrats mock `app/api/scan/{jwt,rls}` et `app/api/report/[id]` — même forme que l'API FastAPI prévue, header `x-suparalph-mock: true`.
- Déployé : `suparalph.vercel.app`.
- Honnêteté du catalogue : « 277 vecteurs » = objectif ; **15 vecteurs actifs** prouvés sur lab à ce stade.

**À faire — M3 à M4** :

- ~~Backend FastAPI~~ **fait (2026-11-07, commit `909add2`)** : `suparalph-audit/backend/` — scope.txt enforcée côté serveur (refus avant tout paquet), analyzers JWT (format, alg=none, kid, exp, weak secrets HS + vérification si secret fourni) et sonde RLS/PostgREST en lecture seule (200+lignes ⇒ finding high ; 200+`[]` ⇒ *inconclusif*, jamais un pass), SQLite stdlib (zéro secret persisté — le payload n'est pas stocké), rapport Markdown, **36 tests pytest, tous verts, aucun accès réseau** (transport mocké).
- ~~Lab Supabase~~ ✅ **exécuté le 2026-11-07** (PAT fourni par l'utilisateur) : lab free `suparalph-lab` créé via API (PostgreSQL 17.11), schéma + seed appliqués, **sondes RLS avant/après remédiation** (secrets 3→0 lignes, internal_notes 4→0), revert démo. **Lab supprimé** (limite 2 projets free) — preuve archivée : `suparalph-audit/supabase/RESULTATS-lab-2026-11-07.md` ; lab reproductible en ~2 min depuis les migrations.
- Agents CrewAI (JWT / RLS) + wrapper LLM Groq/Gemini (retry, timeout, **fallback heuristique hors-ligne** — réutiliser le pattern `projetsi2/backend/app/ai`).
- Bascule front : `NEXT_PUBLIC_API_URL` + suppression des stubs mock (le contrat est déjà aligné ; alignement bilingue complet en M4).
- Déploiement : HF Spaces (Docker, FastAPI seul — pas de scanners lourds) avec warm-up avant démo ; repli **local + ngrok** si le Space rame.

### B — Ironclad (`projetsi2/`, AEGIS)

**État — backend réel, frontend complet** :

- Backend FastAPI : plugins **OWASP ZAP** (baseline, image `ghcr.io/zaproxy/zaproxy:stable`), **Nuclei**, **wafw00f + Nmap + Nikto**, **JWT analyzer** (PyJWT). Orchestrateur : normalisation, dédup, timeouts, isolation d'échec (scanner absent → `unavailable`, les autres continuent). `scope.py` (`scope.txt`), SQLite en dev (`aegis.db`, gitignoré), Supabase Postgres via `DATABASE_URL` pour la soutenance.
- Couche IA : validateur **heuristique hors-ligne** + adaptateurs Groq/Gemini ; module **veille NVD** (API 2.0) ; tests pytest (`test_scope`, `test_jwt_check`, `test_ai_heuristic`) ; export PDF (`reports/`, gitignoré) ; cible de scan : **Juice Shop** via `docker-compose.yml`.
- Dashboard Next.js 15 + Tailwind v4 (« ops / blue cyber », commit `b6a2f83`), déployé et lié à Vercel (`.vercel/`), pages : Vue d'ensemble, Nouveau scan, Résultats (+`[id]`), Veille CVE, Rapport. Sans `NEXT_PUBLIC_API_URL`, mode démo (données embarquées) ; avec, le formulaire appelle le vrai backend.
- Substitutions assumées vs cahier des charges initial (cf. `projetsi2/docs/PLAN.md`) : KageSec/ECLIPSE/CyberScan Pro n'existent pas → ZAP / wafw00f+Nmap+Nikto / Nuclei+JWT.

**À faire** :

- Benchmarks Juice Shop (3 runs) : temps de scan, findings, **FP avant/après IA** → chiffres du mémoire.
- Démo live : backend local + **ngrok** (décision déjà prise : ZAP/Docker trop lourds pour HF free Space).
- Mémoire / rapport PDF final.

### C — Camac (repo `LaidiMohammed/camac`, dossier `camac/`, ex-`atlas-suite`)

**État — construit (2026-11-07, commit initial `1a2c860`)** : repo standalone, Next.js 15 + TypeScript + Tailwind v4, **Leaflet** (import dynamique, `ssr: false`), tuiles **Carto Positron** (OpenStreetMap, 0 clé, 0 compte). Build statique vérifié (`npm run build` OK). Front-only, aucune base.

- **Dataset lab** en place : `data/lab-cameras.json` — 30 caméras **fictives** (Paris, Lyon, Marseille, Lille, Nantes, Toulouse), IPs en plages RFC 5737 (documentation, non routables), `indexedAt`, `source: "lab"`.
- UI livrée : masthead, bandeau « WHAT THIS MAP IS » (OSINT / légalité / « it does not knock »), carte + **panneau éditorial 380px** (filtres lieu/appareil/statut, compteurs, dossier caméra avec note méthodo + export Markdown), graticule 0.5px toujours visible, pins typographiques numérotés (max 20 animés au chargement, `prefers-reduced-motion` respecté), liste accessible sous la carte (Tab/Enter/Esc), **note légale permanente** dans le panneau, footer avec crédits OSM/CARTO.
- Sources : lab uniquement par défaut ; **API Shodan (free tier, clé) en option documentée** ; **jamais** de scraping Insecam, **jamais** de flux caméra réel, **jamais** d'accès à un appareil.
- Déployée le 2026-11-07 : **https://camac-hamadalaidi14-gmailcoms-projects.vercel.app** (SSO désactivé → démo publique). Reste : passe Lighthouse, capture pour le mémoire.

## 3. Décisions d'architecture (ADR-lite)

1. **Pas de monorepo.** Repos standalone A/B/C + ce hub documentaire. Raison : migration coûteuse, déploiements déjà liés, aucun gain pour la soutenance. (Le `packages/design-tokens` + `ui-primitives` du brouillon initial est abandonné — voir décision 2.)
2. **Pas de re-thème.** Les `DESIGN-*.md` documentent l'existant (A navy + `#FF6B3D`, B bleu nuit acier + `#E4572E`). Réécrire deux UIs pour coller au brouillon initial aurait coûté 2 à 3 semaines pour zéro fonctionnalité. Seul C est conçu de zéro (clair/cartographique).
3. **Branding suite en présentation uniquement** (docs, landing, rapports) ; les packages/repos gardent leurs noms codebase (`suparalph-audit`, `projetsi2`, `camac`).
4. **LLM toujours dégradable** : Groq/Gemini si clé présente, sinon validateur heuristique hors-ligne. Aucune soutenance ne doit casser sur un rate-limit.
5. **Backend B local + ngrok** en soutenance ; **backend A sur HF Spaces** (FastAPI seul) avec warm-up programmé avant la démo ; repli local + ngrok pour A aussi si nécessaire.
6. **Supabase free tier** se met en veille après ~7 jours d'inactivité : un workflow GitHub Actions de keep-alive est un **contournement documenté**, pas une bonne pratique — à mentionner comme tel dans le mémoire (et non comme « infrastructure »).
7. **Scope strict partout** : cibles uniquement sur `scope.txt` (Juice Shop local, lab), enforced côté serveur sur A et B ; Camac = données lab ou publiques déjà indexées nulle part en direct.
8. **Fallback démo A** : si le backend M2–M4 n'est pas prêt le jour J, la soutenance tourne sur le moteur simulé Milestone 1 (déjà livré et déployé) — le passage au réel est un changement de variable d'env, pas de refonte.
9. **Racine du hub** : ce dépôt versionne `README.md`, `docs/`, `.gitignore` uniquement. Les apps sont des repos imbriqués, volontairement ignorées ici (sinon git les voit comme des gitlinks non résolus).
10. **`CYBERSECURITY-ROADMAP.md` hors suite** : feuille de route perso 12 mois, laissée hors du hub (fichier non versionné ici).

## 4. Feuille de route — 14 semaines, adaptée à l'état réel

Le brouillon initial supposait trois projets greenfield ; la réalité à l'audit du 2026-11-07 était : A front fait + zéro backend (depuis livré — M2), B quasi terminé, C absent (depuis construit). L'ordre des phases suit le chemin critique : **A d'abord**, B en parallèle, C dès que A est lancé.

| Phase | Sem. | Contenu | Jalon |
|---|---|---|---|
| 0 — Hub suite | 1 | ✅ Ce dépôt : README, SUITE.md, règles design de base + 3 thèmes, hygiène git, `site/index.html` | Suite documentée |
| 1 — A, backend M2 | 1–4 | ✅ FastAPI `suparalph-audit/backend/`, scope.txt serveur, analyzers JWT + RLS, **36 tests verts**, rapport MD, DB SQLite | Scan JWT réel (alg=none) + sonde RLS + refus hors-scope vérifiés en smoke-test |
| 2 — A, agents M3–4 | 5–6 | CrewAI, wrapper LLM + fallback heuristique, bascule front via `NEXT_PUBLIC_API_URL`, rapport bilingue | A complet |
| 3 — B, finitions | 2–5 | Harnais `scripts/benchmark_scan.py` + protocole `docs/BENCHMARK.md` ✅ (Docker requis pour l'exécution — absent de la machine d'écriture) ; benchmarks Juice Shop FP avant/après IA, polish, mémoire, warm-up Vercel/ngrok | B soutenance-ready |
| 4 — C, Camac | 4–8 | ✅ Carte + dossier + export + légal band (`camac/`) · **déployée 2026-11-07** — reste : Lighthouse | C déployé |
| 5 — Suite | 9–10 | ✅ `site/index.html` (page statique de la suite) — reste : mise en ligne commune (hub public ou GitHub Pages), vidéo | Suite démontrable |
| 6 — Livrables | 11–14 | Rapports, vidéo portfolio, soutenance, article par module | Soutenance |

Si le temps manque : **réduire A, pas B ni C** — B est le plus proche de la finition, C est le meilleur rapport effort/effet « jury ». A dégradable proprement via fallback démo (décision 8).

## 5. Déploiement

| Composant | Hébergement | Notes |
|---|---|---|
| A — frontend | Vercel (Hobby) | déjà lié, `suparalph.vercel.app` |
| A — backend | HF Spaces (Docker) *ou* local + ngrok | FastAPI seul ; warm-up 5–10 min avant démo ; repli démo simulée |
| B — frontend | Vercel (Hobby) | déjà lié (`.vercel/` dans le repo) |
| B — backend | **local + ngrok** | ZAP + Juice Shop = Docker lourd ; HF free déconseillé |
| B — base | SQLite (dev) → Supabase Postgres (soutenance) | via `DATABASE_URL` |
| C — tout | Vercel (Hobby), projet `camac` | **en ligne** : https://camac-hamadalaidi14-gmailcoms-projects.vercel.app (SSO protection désactivée — démo publique) |
| Hub suite | Vercel (Hobby, projet `security-suite`) | **en ligne** : https://site-hamadalaidi14-gmailcoms-projects.vercel.app |
| Supabase keep-alive | GitHub Actions (cron) | contournement documenté (décision 6) |
| LLM | Groq / Gemini free tiers | + fallback heuristique partout |
| Carte | Leaflet + tuiles Carto Positron (OSM) | aucun compte, aucun frais |

## 6. Légal & éthique (non négociable)

- **Scope strict** : toute cible doit figurer sur `scope.txt` du projet ; refus automatique côté serveur. Cibles : Juice Shop local, lab.
- **Autorisation référencée** à chaque scan (`authorization_ref`), lab reproductible documenté.
- **Lecture d'abord** : aucune opération destructive. Seule écriture possible côté agent RLS : **canari réversible**, avec autorisation explicite de l'utilisateur.
- **Zéro secret persisté** : tokens en mémoire de session, jamais en base, jamais dans les logs.
- **Camac** : cartographie d'**informations déjà publiquement indexées** ou de données **fictives de lab**. Aucun appareil n'est interrogé, testé ou accédé. Aucune image ni flux réel de caméra. La note légale est un élément de design permanent, pas un footer.
- **Réputation** : pas de cible hors périmètre, pas de mode « agressif », rien qui puisse être confondu avec un accès non autorisé ou une violation de la vie privée.

## 7. Carrière (hérité du plan, conservé)

- Org GitHub `security-suite` : 3 repos apps + ce hub (public, propre).
- Un write-up par module : « comment j'ai construit X et ce que j'ai appris sur Y » (FR ou EN).
- Un talk : « Trois interfaces pour trois métiers de la sécurité » (angle design + technique).
- Certifs alignées : OSCP ← A, eWPT ← B, angle OSINT/CTF ← C.

## 8. Maintenance de cette doc

Les `DESIGN-*.md` portent la vérité design au moment où ils ont été écrits (2026-11-07). Si l'UI dévie (tokens modifiés, composant ajouté/supprimé), le DESIGN concerné doit suivre **dans le même commit**. Les balises `[as-built]` / `[to build]` marquent le delta prévu vs réel.
