# Reporte de sync: 2026-09-25 (incremental)

## Docs actualizados

| Doc | Cambio |
|---|---|
| `context` | Fila de Supabase actualizada (tabla compartida `public.leads`, no `okroot-waitlist`); nueva nota sobre runners efímeros self-hosted `[self-hosted, build, lumina-w]` y workflows compartidos en `lumina-w/agents@v4`; disparadores ampliados del agente dev (`@claude`, reintento en CI roja, label `dev-ft-small`) |
| `status` | Tabla de repos con HEAD/commits/último commit al día (`daa56e5`, `8611039`, `765d773`); "Trabajo reciente" ampliado con la migración de CI a runners self-hosted y la migración del waitlist a `public.leads` |
| `roadmap` | Dos filas nuevas en "Hecho recientemente": migración del waitlist a `public.leads` (`f304686`) y migración de CI a runners efímeros (`ee73ae0`...`765d773`) |
| `product` | Sección "Landing" actualizada: el waitlist ya no pide condición de salud, pide consentimiento obligatorio, y guarda vía `/api/lead` en la tabla compartida `public.leads` (solo en producción) |

Ningún cambio en `data-model` ni `design`: no están en el alcance de este sync y los commits revisados no los tocan.

## Desincronizaciones corregidas

| Doc | Qué decía | Qué dice el repo | Acción |
|---|---|---|---|
| `context` (Integraciones externas) | Supabase: "Tabla `okroot-waitlist`" | `okroot-page` reemplazó el insert directo desde el navegador por la función Vercel `api/lead.ts`, que escribe `public.leads` (tabla compartida con TerraCore y Lúmina W, solo en producción) | Fila reescrita |
| `product` (Landing) | "Waitlist en Supabase con `EARLY_ACCESS_SPOTS = 17`" sin más detalle | El formulario ya no pide condición de salud, agrega consentimiento obligatorio y honeypot, y solo guarda si `VERCEL_ENV=production` | Párrafo agregado, `EARLY_ACCESS_SPOTS = 17` se mantiene (no cambió) |
| `status`/`roadmap` | SHAs y conteos de commits al 2026-09-23 | Los tres repos avanzaron (back 128→131, front 111→113, page 51→56 commits) | Tabla y footers actualizados |

## Inconsistencias en los repos (solo reportar)

- Ninguna nueva detectada en los archivos de este incremento. Las once inconsistencias ya listadas en `status` (macros `kcal`/`calories`, precios Free/Pro, URLs `root.wavival.dev`, etc.) no fueron tocadas por estos commits y siguen abiertas.
- Nota menor: los tres `CLAUDE.md` documentan la tabla "Moved to `[self-hosted, build, lumina-w]` / Still on `ubuntu-latest`" con formato ligeramente distinto entre back, front y page (columnas y filas no son consistentes entre sí), pero el contenido no se contradice.

## Dudas para la usuaria

- Ninguna. Los cambios de este incremento (migración del waitlist a `public.leads` y migración de CI a runners self-hosted) están completamente documentados en los repos fuente (`CLAUDE.md`, `README.md`, `api/lead.ts`, `supabase/leads.sql`) y no requieren verificación externa.

*Sincronizado: 2026-09-25 | Commits revisados: okroot-back daa56e5, okroot-front 8611039, okroot-page 765d773*

## Generado por script

- Modo: incremental
- Docs asignados a Claude: context, status, roadmap, product
- Docs generados por script: changelog-2026-09-25.md
