# Changelog — Basis 0

Alle structurele, visuele en tekstuele wijzigingen worden eerst in `basis-0/` doorgevoerd en hier vastgelegd voordat varianten worden bijgewerkt.

## Conventies voor entries en checkboxes
- Elke entry heeft een **datum**, een **auteur** (mens of agent) en een **reden**. Live-wissels registreren bovendien: vóór-/nástatus, artefact (deploy-commit), approver, routecontrole en rollbackdoel.
- **Sync-checkboxsemantiek:** `[ ]` = sync/test voor die variant is nog niet uitgevoerd; `[x]` = uitgevoerd, met vermelding van het type (`bronwijziging`, `documentatie-sync`, `staging-geverifieerd`, `live-deployed`). Wie de wijziging doorvoert, vinkt af — met verwijzing naar de commit of PR waar dat vastligt.
- Een open `[ ]`-vinkje bij een variant **blokkeert** een live-wissel naar die variant totdat de sync is uitgevoerd en afgevinkt (zie het wissel-overzicht in `STATUS.md`, stap 1).

## [2026-11-29] - Klantkopie gestart vanuit de template
### auteur
- Vibe (regisseur-agent), in opdracht van Ben TurnOK (projecteigenaar).
### reden
- Eerste inrichting van de klantkopie voor OiCoi: template-main overgenomen en de Fase-1-placeholderinvulling doorgevoerd (audit-ronde eerder gerapporteerd; go voor Route 2 gegeven door Ben).
### Toegevoegd
- Volledige kopie van `agency-starter-4layers` main d94cc443607078f7c09cbf85f8487b4dcc3aaac8 (alle bestanden, tree-pariteit).
- Placeholderinvulling: klantnaam `OiCoi`, DNS-neutraal live-domein `www.oicoi.example`, org/repo-URL's naar `BBsSolutions-Hosting-FreemiumApps/oicoi-4layers`, CODEOWNERS-comment op klantkopie-stand, README-sectie "Zo start je een klantkopie" vervangen door "Herkomst".
- `STATUS.md` en `CHANGELOG.md` gereset naar klantkopie-start (nul live-varianten; 1-Live-regel van kracht).
- `variant-a-edge/src/guard.mjs`: klantkopie-fix uit de proef (BSsS-proef-final-4) doorgevoerd — een interne veldwaarde die als substring in een publieke whitelist-waarde voorkomt is géén lek (voorkomt false positive op de klantnaam in paginatitels). Open: terugvoeren naar de template-repo in een aparte ronde.
### Governance-check
- Geen live-wissel: `live_variant: none` ongewijzigd; geen DNS-mutatie. Basis 0 inhoudelijk ongewijzigd t.o.v. de template behalve `meta.brandName`/`meta.domain` en documentatie-URL's.
### Sync-status naar varianten
- [x] Variant A (Edge / Node-renderer) — documentatie-sync (klantkopie-start; geen bronwijziging)
- [x] Variant B (WordPress/CrocoBuilder) — documentatie-sync (klantkopie-start; geen bronwijziging)
- [x] Variant C (Next.js / App) — documentatie-sync (klantkopie-start; geen bronwijziging)

## [2026-11-29] - Fase 2: OiCoi-palet en OiCoi-content in Basis 0
### auteur
- Vibe (regisseur-agent), in opdracht van Ben TurnOK (projecteigenaar).
### reden
- Fase 2 van de klantkopie: het OiCoi-ontwerp (donker studio-palet uit de Astro-one-pager in 1evibecodemistral-bewerkt-astro-html) en de OiCoi-content in Basis 0 brengen; alleen bestaande sectietypes.
### Gewijzigd
- `basis-0/tokens/tokens.json`: kleurgroep vervangen door het OiCoi-palet (bg/ink #090b0e, surface/panel #151a21, text/paper #f3eee4, textMuted #8d887c, primary/brass #c9a36a met donkere contrasttekst #090b0e, border #2c323b); radius-lg → 22px en containerMax → 1180px (OiCoi-paneelradius en -breedte); shadow- en z-waarden naar het donkere thema. `tokens.css` geregenereerd met de generator (enige bron = tokens.json; drift-check lokaal groen).
- `basis-0/content/pages.json`: OiCoi-content op alle vijf pagina's met alleen de bestaande sectietypes (hero, highlights, page-header, contact-block) — teksten letterlijk overgenomen uit de Astro-one-pager; cta's "Start een project" (/contact) en "Bekijk diensten" (/diensten); titel home "OiCoi — Hosting & webdesign studio".
- Bewust niet overgenomen (geen sectietype voor, geen uitvinding): Google Fonts via CDN (standaard = system-ui-stack; zelf gehoste woff2 alleen op expliciete vraag), ticker/noise/drawer/modals, prijsblokken (pakketten) en het contact-e-mailadres (zit niet in het sectieschema). Die vallen onder de custom HTML-blok-regel bij Variant B, of een aparte schema-uitbreiding in een eigen ronde.
### Governance-check
- Geen live-wissel: `live_variant: none` ongewijzigd; geen DNS-mutatie. Basis 0-bronwijziging; de renderer van Variant A leest tokens/pages rechtstreeks (geen codewijziging nodig).
### Sync-status naar varianten
- [x] Variant A (Edge / Node-renderer) — bronwijziging; theme.css blijft op de gedeelde tokens draaien (geen codewijziging nodig)
- [ ] Variant B (WordPress/CrocoBuilder) — n.v.t. in deze fase; conversie via de Novamira-workflow volgt pas bij een staging-opdracht
- [ ] Variant C (Next.js / App) — n.v.t. (STANDBY)

## [2026-11-29] - Fase 4-route vastgelegd: staging via Cloudflare Pages
### auteur
- Vibe (regisseur-agent), in opdracht van Ben TurnOK (projecteigenaar).
### reden
- Fase 4 van de klantkopie: staging-omgeving voor Variant A vastleggen. Route (net als bij de proef-klantkopie): Cloudflare Pages, productie-tak main, staging op het Pages-subdomein, noindex via meta én _headers; de renderer maakt root-absolute links, dus hosten op domein-root (Pages-subdomein is geschikt, een subpad niet).
### Gewijzigd
- `STATUS.md`: frontmatter `variants.a.preview_url` en de tabel-URL van Variant A zijn nu de echte staging-URL (zie STATUS.md); geen DNS-neutrale placeholder meer voor variant A. B en C blijven DNS-neutraal.
- `docs/index.html` en `variant-a-edge/README.md`: staging-URL synchroon doorgevoerd.
- `scripts/validate-governance.mjs`: allowlist-uitzondering voor de staging-host met commentaar (noindex, geen klantdomein).
- `scripts/test/validators.test.mjs`: e2e-naalden synchroon met de nieuwe preview-URL.
### Governance-check
- Geen live-wissel: `live_variant: none` ongewijzigd; geen DNS-mutatie op het klantdomein (het Pages-subdomein is Cloudflare-infrastructuur). Staging-URL's blijven noindex volgens het renderer-contract (build zonder --production zet meta-robots én _headers).
### Sync-status naar varianten
- [x] Variant A (Edge / Node-renderer) — documentatie-sync in deze PR (geen codewijziging)
- [ ] Variant B (WordPress/CrocoBuilder) — n.v.t. in deze fase
- [ ] Variant C (Next.js / App) — n.v.t. (STANDBY)
