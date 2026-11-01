# Reporte de sync: 2026-11-01 (full)

## Docs

Sin commits nuevos: los HEAD siguen en back `d7cc29f`, front `392f1db` y page `f19c377`, los mismos de la auditoría del 2026-10-25. Revisé los seis docs contra los repos y todo sigue cuadrando. Ningún doc se renombró.

| Doc | Estado |
|---|---|
| `context` | Sin cambios |
| `status` | Sin cambios (HEADs, 138/120/59 commits, 505 tests back en 34 archivos, 279 front en 54 archivos, 15 modelos; hallazgos #1, #2, #9, #10, #11, #12, #17 y #18 siguen abiertos en el código) |
| `roadmap` | Sin cambios |
| `data-model` | Sin cambios (15 modelos, Dexie v5, `public.leads`) |
| `product` | Sin cambios (Free 30/mes; Pro USD 4.99 en back/app y COP 59.900 / 449.000 en la landing) |
| `design` | Sin cambios (primary `#9433ea`) |

## Desincronizaciones

Ninguna.

## Inconsistencias en los repos (solo reportar)

Siguen las mismas del 2026-10-25:

- Macros: el back guarda `kcal` y el front lee `calories` (`scannerMapper.ts:15-19`) (#1).
- Precio Pro: back y app USD 4.99, landing COP 59.900 / 449.000 anual (#2).
- El docstring de `Subscription` dice "never decremented" (`apps/payments/models.py:53-55`), pero `refund_scan_quota` decrementa (#9).
- Queda voseo en el back: "Sos OKroot" (`apps/scanner/services.py:146`) y "renovala" (`apps/payments/services.py:503`) (#10).
- `okroot-back/CLAUDE.md:1` se sigue titulando "Root Backend".
- `appleboy/ssh-action@master` sin versión fija (`cd-production.yml:132`, `deploy-on-dispatch.yml:85`).
- `DESIGN-SYSTEM.md:138` dice "solo 3 sombras", pero `globals.css:195-196` mantiene `--shadow-elevated` y `--shadow-floating`.
- Conteos de tests desactualizados en los docs de los repos (back 494/503 contra 505 estáticos; front 205/304 contra 279).
- La landing en `dev` publica cuota y montos (`src/lib/consts.ts`), lo que choca con el bloqueo de `docs/commercial-2026-10-02.md`.
- `business-model` (doc protegido) no existe en este repo, así que no se pudo contrastar.

## Dudas para la usuaria

1. ¿Ya existen `DEPLOY_ENABLED`, los entornos `staging`/`production` y el DNS? Sigue No verificado.
2. ¿La landing puede mostrar precios y cuota mientras siga vigente el bloqueo de `commercial`?
3. Los tres repos no tienen commits desde el 2026-10-02. ¿El desarrollo se mudó a otras ramas (`stg`, `main` o ramas de feature) que el clon no trae?

*Sincronizado: 2026-11-01 | Commits revisados: okroot-back d7cc29f, okroot-front 392f1db, okroot-page f19c377*

## Generado por script

- Modo: full
- Docs asignados a Claude: context, status, roadmap, data-model, product, design
- Docs generados por script: ninguno
