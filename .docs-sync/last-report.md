# Reporte de sync: 2026-11-08 (full)

## Docs

Sin commits nuevos: los HEAD siguen en back `d7cc29f` (138 commits), front `392f1db` (120) y page `f19c377` (59), los mismos de las auditorías del 2026-10-25 y 2026-11-01. Los clones solo traen `origin/dev`. Revisé los seis docs contra los repos y todo sigue cuadrando. Ningún doc se renombró.

| Doc | Estado |
|---|---|
| `context` | Sin cambios |
| `status` | Sin cambios (HEADs y conteos iguales; 505 tests back en 34 archivos y 15 modelos, otra vez comprobados; hallazgos #1, #2, #9, #10, #11, #12, #17 y #18 siguen abiertos en el código) |
| `roadmap` | Sin cambios |
| `data-model` | Sin cambios (15 modelos) |
| `product` | Sin cambios |
| `design` | Sin cambios |

## Desincronizaciones

Ninguna.

## Inconsistencias en los repos (solo reportar)

Siguen las mismas del 2026-11-01:

- Macros: el back guarda `kcal` y el front lee `calories` (`scannerMapper.ts:15-19`) (#1).
- Precio Pro: back y app USD 4.99, landing COP 59.900 / 449.000 anual (#2).
- El docstring de `Subscription` (`apps/payments/models.py`) dice que `scans_used` nunca se decrementa, pero `refund_scan_quota` lo decrementa (#9).
- Queda voseo en el back: "Sos OKroot" (`apps/scanner/services.py:146`) y "renovala" (`apps/payments/services.py:503`) (#10).
- `okroot-back/CLAUDE.md:1` se sigue titulando "Root Backend".
- `appleboy/ssh-action@master` sin versión fija (`cd-production.yml:132`, `deploy-on-dispatch.yml:85`).
- `DESIGN-SYSTEM.md` dice "solo 3 sombras", pero `globals.css` mantiene `--shadow-elevated` y `--shadow-floating`.
- Conteos de tests desactualizados en los docs de los repos (back 494/503 contra 505 estáticos; front 205/304 contra 279).
- La landing en `dev` publica cuota y montos (`src/lib/consts.ts`), lo que choca con el bloqueo de `docs/commercial-2026-10-02.md`.
- `business-model` (doc protegido) no existe en este repo, así que no se pudo contrastar.

## Dudas para la usuaria

1. ¿Ya existen `DEPLOY_ENABLED`, los entornos `staging`/`production` y el DNS? Sigue No verificado.
2. ¿La landing puede mostrar precios y cuota mientras siga vigente el bloqueo de `commercial`?
3. Los tres repos no tienen commits en `dev` desde el 2026-10-02 (cinco semanas). ¿El desarrollo se mudó a otras ramas o está pausado?

*Sincronizado: 2026-11-08 | Commits revisados: okroot-back d7cc29f, okroot-front 392f1db, okroot-page f19c377*

## Generado por script

- Modo: full
- Docs asignados a Claude: context, status, roadmap, data-model, product, design
- Docs generados por script: ninguno
