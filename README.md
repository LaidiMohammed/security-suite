# Security Suite — hub documentaire

Suite de trois outils complémentaires de sécurité — un même auteur, une même exigence, trois métiers.
Ce dépôt est le **hub documentaire** de la suite : vision, feuille de route, règles de design.
Le code des apps vit dans des repos git standalone (voir ci-dessous).

| Module | Rôle | Public | Dossier / repo | État (2026-11) |
|---|---|---|---|---|
| A — **Nocturne** | Audit de sessions JWT & RLS (Supabase), rapport prouvé par exploitation | pentesters, jury | `suparalph-audit/` | Frontend complet (M1) ; backend FastAPI + agents à construire (M2–4) |
| B — **Ironclad** | Orchestrateur multi-scanners (ZAP, Nuclei, wafw00f, Nmap, Nikto, JWT) + veille CVE NVD | analyste SOC / DevSecOps | `projetsi2/` (AEGIS) | Backend réel + tests, dashboard Vercel, fin de PFE en cours |
| C — **Atlas** | Cartographie OSINT de caméras IP exposées (données publiques ou fictives) | chercheurs, journalistes, jury | `atlas/` | Construite (Next.js 15 + Leaflet, build statique OK) ; déploiement Vercel restant |

## Docs

- [`docs/SUITE.md`](docs/SUITE.md) — vision, décisions d'architecture, feuille de route 14 semaines, déploiement, éthique & légal
- [`docs/DESIGN-base.md`](docs/DESIGN-base.md) — règles communes aux trois apps (à lire avant tout brief UI)
- [`docs/DESIGN-nocturne.md`](docs/DESIGN-nocturne.md) — thème A (dérivé de `suparalph-audit`)
- [`docs/DESIGN-ironclad.md`](docs/DESIGN-ironclad.md) — thème B (dérivé d'AEGIS / `projetsi2/dashboard`)
- [`docs/DESIGN-atlas.md`](docs/DESIGN-atlas.md) — thème C (nouveau — seule app claire et cartographique)

Les docs design sont en anglais : ce sont des fichiers de contexte pour assistants de code.
La doc de suite est en français : c'est un document de pilotage.

## Utilisation des règles de design

Avant toute génération d'UI : coller `DESIGN-base.md` + le `DESIGN-<thème>.md` concerné comme contexte système, puis le brief fonctionnel (ex. « construis la page Veille d'Ironclad »). Les sections marquées `[as-built]` décrivent le design réellement en place ; `[to build]` ce qui reste à construire.

## Page suite

[`site/index.html`](site/index.html) — page d'accueil statique de la suite, déployée : **https://site-hamadalaidi14-gmailcoms-projects.vercel.app**
(source : repo privé [`LaidiMohammed/security-suite`](https://github.com/LaidiMohammed/security-suite))

Modules déployés :

- **Nocturne** (A) — https://suparalph.vercel.app
- **Ironclad** (B/AEGIS) — https://aegis-diagnostic-securite-web.vercel.app
- **Atlas** (C) — https://atlas-hamadalaidi14-gmailcoms-projects.vercel.app (repo privé [`LaidiMohammed/atlas-suite`](https://github.com/LaidiMohammed/atlas-suite))

## Légal & éthique

Outils à usage autorisé uniquement. Cibles : OWASP Juice Shop local et lab Supabase ; `scope.txt` imposé **côté serveur** ; données Atlas fictives (lab) ou publiquement indexées. Aucune cible non autorisée, aucun appareil n'est accessible via Atlas. Détail : [`docs/SUITE.md`](docs/SUITE.md) §6.
