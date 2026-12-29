![Preview](preview.png)


# oicoi-4layers

Klantkopie van de agency starter-template voor OiCoi, met Basis 0 (tokens & content) + 3 varianten (Edge/Node-renderer, WordPress/CrocoBuilder, Next.js/App) — altijd maximaal 1 variant live.

## Aanlooproute
- `AGENTS.md` — vaste workflow- en governanceregels; lees dit eerst (inclusief het goedkeurings- en rollbackpad én de vaste agentrollen en taakvolgorde, sectie 5).
- `STATUS.md` — huidige live-status: machine-leesbare frontmatter, status­tabel en het canonieke wissel-overzicht (status vóór DNS).
- `CHANGELOG.md` — log van wijzigingen, sync-status en live-wissels (incl. checkboxsemantiek).
- `MIGRATION.md` — vast migratie-recept voor het overzetten van een bestaande site (WordPress, headless of statisch) naar Basis 0.
- `basis-0/` — bron van waarheid: `tokens/tokens.json` (enige bron; `tokens.css` is gegenereerd), `content/pages.json` + `pages.schema.json`, `content/README.md` (renderer-contract), `figma/`.
- `variant-a-edge/`, `variant-b-wordpress/`, `variant-c-app/` — de drie varianten (hooguit één `LIVE`, de rest `STANDBY` op staging/preview).
- `.github/` — CI-gate (`workflows/validate.yml`), `CODEOWNERS` en de PR-template; `scripts/` bevat de validators en de tokens-generator (`generate-tokens-css.mjs`, incl. `--check` voor CI).
- `docs/` — statische documentatie-overzichtspagina voor GitHub Pages (`docs/index.html`, `noindex, nofollow`) met interactieve startchecklist (`docs/checklist.html`: afvinken per fase, export als GitHub-issue of download als Markdown); publiceer uitsluitend deze map (Pages-source: `main` / `docs`) zodat `basis-0/`, `scripts/` en variant-code niet publiek bereikbaar zijn.

## Herkomst

Klantkopie van [`BBsSolutions-Hosting-FreemiumApps/agency-starter-4layers`](https://github.com/BBsSolutions-Hosting-FreemiumApps/agency-starter-4layers), main `d94cc443607078f7c09cbf85f8487b4dcc3aaac8` (29-11-2026). Fase 1 (klantkopie + placeholderinvulling) uitgevoerd door Vibe (regisseur) via de GitHub API, op branch `vibe/ronde-1-klantkopie`; merge door de projecteigenaar.

Open punten voor de klantkopie:
1. Fase 2: OiCoi-palet in `basis-0/tokens/tokens.json` + `tokens.css` regenereren, en OiCoi-content in `basis-0/content/pages.json` (alleen bestaande sectietypes; bron: de Astro-one-pager uit `1evibecodemistral-bewerkt-astro-html`).
2. Fase 4/5 (staging en livegang) volgen pas na Fase 2; live-domein blijft DNS-neutraal (`www.oicoi.example`) tot echte provisioning.
3. Branch protection op `main` instellen: CODEOWNERS + required check `Validate` (via ruleset, zie inrichtstandaard).
