# Reporte de sync: 2026-10-25 (full)

## Docs actualizados

`_changes.md` no trae commits nuevos, pero la auditoría encontró 17 commits del 2026-09-29 al 2026-10-02 (back 7, front 7, page 3) que no estaban en los docs: los syncs del 2026-10-11 y 2026-10-18 no escribieron cambios. Los seis docs se renombraron a `*-2026-10-25.md`.

| Doc | Cambio |
|---|---|
| `context` | Rebrand a OKroot, staging `stg.okroot.co` aislado, Nginx del host como borde, `DEPLOY_ENABLED`, Google Identity, commitlint de dev-standards v0.6.0, gitleaks, CD en `stg` y `main` |
| `status` | HEADs y conteos al día; trabajo reciente; hallazgos #3, #4, #7 y #8 resueltos; #2 y #10 parciales; nuevos #16 a #18 |
| `roadmap` | Hechos del 2026-09-29 al 2026-10-02; pendientes nuevos (migración v2, colores por confirmar, bottom nav en auth) |
| `data-model` | Sección Landing: `public.leads` reemplaza a `okroot-waitlist` |
| `product` | Login con Google, `/confirm-email`, bottom nav, planes alineados en Free 30/mes y sin prueba |
| `design` | App reescrita con el sistema de diseño v2.0; landing sin cambios |

## Desincronizaciones

| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| `status`, `roadmap`, `context` | Preparación productiva "local pendiente de commit" | En `dev` desde `93a3df0` y `9547339` | Corregido |
| `data-model` | Tabla `okroot-waitlist` | `supabase/leads.sql`: `public.leads` compartida (desde `f304686`) | Reescrito |
| `design` | Paleta deep/violet #7b4fd8, voseo, sin gradientes ni blur | v2.0: primary #9433ea, tuteo, 3 gradientes, nav con blur; skill `root-design` obsoleto | Reescrito |
| `product` | `/upgrade` 5/mes, fallback 10/día, landing con prueba de 7 días | 30/mes en todo; sin prueba | Corregido |
| `status` #3 | URLs del back en `root.wavival.dev`; sin `/confirm-email` | Defaults a `app.okroot.co`; ruta `/confirm-email` existe | Resuelto |
| `status` #4 | Recetas sin filtro por triggers | `apps/recipes/services.py` excluye triggers confirmados | Resuelto |
| `status` #7, #8 | Comentario `/users/subscription/`; dos rutas `*` | Corregidos en `App.tsx` | Resueltos |
| `context` | Nginx del compose con `/etc/letsencrypt`; sin staging | Nginx en `127.0.0.1` + red `okroot-edge`; Certbot en el host; staging y producción aislados | Corregido |

## Inconsistencias en los repos (solo reportar)

- Macros: el back guarda `kcal` y el front lee `calories` (#1, sigue abierto).
- Precio Pro: back y app USD 4.99, landing COP 59.900 / 449.000 anual (#2).
- Docstring de `Subscription` vs `refund_scan_quota` (#9).
- Voseo en el prompt del escáner y en el email de vencimiento del back (#10).
- Conteo de tests distinto en los docs: back 494 y 503 en el mismo `CLAUDE.md` (estático: 505); front 205 en `README.md`, 304 en `CHECKPOINT.md` (estático: 279).
- `okroot-back/CLAUDE.md` se titula "Root Backend"; quedan `railway.json` y `Procfile` heredados.
- `appleboy/ssh-action@master` sin fijar versión en los dos workflows de deploy del back.
- `DESIGN-SYSTEM.md` dice "solo 3 sombras", pero `globals.css` mantiene `shadow-elevated` y `shadow-floating`.
- `docs/commercial-2026-10-02.md` bloquea publicar límites y montos, pero la landing en `dev` muestra "30 escaneos de etiquetas al mes" y los precios en COP (`f19c377`). Si eso ya está en `main` (publicado): No verificado.
- `business-model`: no existe en este repo; no se pudo contrastar.

## Dudas para la usuaria

1. ¿Ya existen `DEPLOY_ENABLED`, los entornos `staging`/`production` y el DNS? Hoy no se puede verificar desde los repos.
2. ¿La landing puede mostrar los precios y la cuota mientras el bloqueo de `commercial` siga vigente?
3. ¿Ocultar la bottom nav en auth y onboarding es intencional? (`okroot-front/.claude/CHECKPOINT.md`)
4. Los syncs del 2026-10-11 y 2026-10-18 no dejaron reporte ni cambios en los docs: conviene revisar el log del job (posible límite de turnos).

*Sincronizado: 2026-10-25 | Commits revisados: okroot-back d7cc29f, okroot-front 392f1db, okroot-page f19c377*

## Generado por script

- Modo: full
- Docs asignados a Claude: context, status, roadmap, data-model, product, design
- Docs generados por script: ninguno
