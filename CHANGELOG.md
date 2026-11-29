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
