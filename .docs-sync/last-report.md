# Reporte de sync incremental: 2026-12-02

## Docs

| Doc | Resultado |
|---|---|
| context | Actualizado (`context-2026-12-02.md`) |
| status | Actualizado (`status-2026-12-02.md`) |
| roadmap | Actualizado (`roadmap-2026-12-02.md`) |
| product | Actualizado (`product-2026-12-02.md`): sección "Planeado: catálogo de producto en vivo" |

Commits revisados: okroot-back 3429fbd, okroot-front 5982332, okroot-page 3241486. No se tocaron `business-model`, `changelog` ni `checkpoint`.

## Desincronizaciones

| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| context | CI en runners efímeros `[self-hosted, build, lumina-w]`; deploy de back y front en `okroot-vps` | Back y front en `ubuntu-latest`; solo los jobs `deploy` del back usan `[okroot-vps]` (sin `docker-publish` ahí) | Corregido |
| context | Sin gate de calidad | `product-ci.yml` en los tres repos | Agregado |
| context | health check y validación sin detalle | `Host` en el health check; `validate-production.sh` corre tras fijar el digest | Agregado |
| status | HEADs y conteos de commits anteriores | 171 / 143 / 68 commits | Actualizado |
| roadmap | Deploy en runner con permisos de publicación | VPS solo despliega con tokens de solo lectura | Corregido |

## Inconsistencias en los repos (solo reportar)

- `okroot-page`: mezcla de runners (automerge, claude, claude-code-review y delete-merged-branches siguen en `[self-hosted, build, lumina-w]`; el resto en `ubuntu-latest`). Registrado como hallazgo #23 en status.
- `okroot-back/CLAUDE.md` dice que `*-page` y `*-docs` se quedan en el runner efímero, pero page ya movió varios workflows a `ubuntu-latest`.
- Hallazgos previos (#1, #2, #10, #13, #16, #17, #19 a #22) siguen abiertos; este sync no los tocó.
- `business-model`: no existe en la raíz; no hay nada que contrastar.

## Dudas para la usuaria

- El motivo del bump de Pillow (parche de seguridad) sale solo del título del commit; no se revisó el advisory.
- ¿Page debe pasar también los 4 workflows restantes a `ubuntu-latest`, o la mezcla es intencional?
- El catálogo de producto en vivo solo aparece en READMEs de front y page; no hay contrato ni endpoint en el back.

## Generado por script

- Modo: incremental
- Docs asignados a Claude: context, status, roadmap, product
- Docs generados por script: changelog-2026-12-02.md
