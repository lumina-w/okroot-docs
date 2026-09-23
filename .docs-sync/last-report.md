# Reporte docs-sync: 2026-09-23 (modo full)

## Docs

| Doc | Resultado |
|---|---|
| context | Creado: `context-2026-09-23.md` |
| status | Creado: `status-2026-09-23.md` |
| roadmap | Creado: `roadmap-2026-09-23.md` |
| data-model | Creado: `data-model-2026-09-23.md` |
| product | Creado: `product-2026-09-23.md` |
| design | Creado: `design-2026-09-23.md` |

Primer sync: no había ningún doc previo, así que no hay desincronizaciones contra docs anteriores.

## Desincronizaciones

| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| (todos) | No existían | Estado base back `9b9f4ee`, front `5349806`, page `5c961c8` | Creados desde cero |

## Inconsistencias en los repos (solo reporte)

1. Macros del escáner: el back guarda `kcal`, el front lee `calories` y descarta los macros (`scannerMapper.ts:15-16`).
2. Planes: back 30 escaneos/mes y USD 4.99; `/upgrade` del front dice 5/mes; fallback de `PricingCards` dice 10/día; landing COP 59.900/mes con prueba de 7 días.
3. URLs de email y pagos del back (`root.wavival.dev/reset`, `/confirm-email`, `/billing/*`) no coinciden con las rutas del front (`/reset-password`, `/payments/*`, sin `/confirm-email`) ni con `app.okroot.co`, incluso en `.env.prod.example`.
4. Back `CLAUDE.md` dice que el destino es Railway; hay stack Docker/VPS nuevo. `expire_subscriptions` no tiene cron en el VPS.
5. Front `AGENTS.md`/`README.md` citan `root-api.wavival.dev` y `wavival.dev/root`; build y CSP usan `api.okroot.co`. `docs/AUDIT-2026-05-24.md` del front sigue diciendo Netlify.
6. Conteos de tests desactualizados: front README 163/27 archivos, ahora 51 archivos; back 494 vs 495 funciones (conteo estático).
7. Front: dos rutas `*` (NotFound y redirect a `/login`); comentario `GET /users/subscription/` en `App.tsx` (la ruta real es `/payments/subscription/`).
8. Docstring de `Subscription.scans_used` ("nunca se decrementa") contradice `refund_scan_quota`.
9. Copy de la app mezcla voseo y tuteo; el skill `root-design` exige voseo.
10. `okroot-page/README.md` dice que hay mockups marcados con `TODO`; no hay ningún `TODO` en el repo.
11. Paletas de app (#7b4fd8/#2a1650) y landing (#9433ea/#581c87) distintas; la landing usa gradientes, que el skill de la app prohíbe (puede ser intencional).

## Docs protegidos

`business-model` no existe en el repo de docs. No se creó. No puedo comparar los precios de la landing y el back contra él.

## Dudas para la usuaria

- ¿Cuál es el precio y límite oficial de Free/Pro (30/mes y USD 4.99, o COP 59.900 con prueba de 7 días)?
- ¿Producción del back ya corre en el VPS o sigue en Railway?
- ¿La app debe vivir en `app.okroot.co/root/` o en la raíz del subdominio?
- ¿La copy de la app es voseo (skill) o es-CO con tuteo (`AGENTS.md`)?

## Generado por script

- Modo: full
- Docs revisados por Claude: context, status, roadmap, data-model, product, design
- Docs generados por script: changelog-2026-09-23.md, checkpoint-2026-09-23.md
