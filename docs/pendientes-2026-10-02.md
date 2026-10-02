# Pendientes de alineación: OKroot

Última actualización: 2026-10-02

Fuente: auditoría del 2026-10-02 contra el código de `okroot-front`, `okroot-back` y `okroot-page` (rama `dev`). Lo que ya se decidió está en `decisions-2026-10-02.md`; aquí va lo que sigue sin aplicar. Este archivo lo mantiene una persona: no es un doc gestionado por el sync diario.

Ya aplicado el 2026-10-02: precios de la landing sin prueba y plan gratuito de 30 escaneos al mes (`okroot-page` y `okroot-front`).

## Precios y cobro

- [ ] El back cobra en USD con Stripe (USD 4.99) y en ARS con MercadoPago (ARS 4999), sin plan anual ni prueba. La landing publica COP 59.900 al mes y COP 449.000 al año. Cobro en COP, plan anual y pasarela: [PENDIENTE] (decisión D2).
- [ ] Stripe: las renovaciones no están manejadas en el back. Hoy `activate_pro` y `expire_subscriptions` cubren la activación y el vencimiento, no el cobro recurrente.
- [ ] Los Términos dicen que el acceso es gratuito para quienes están en la lista de espera. Definir qué pasa con la lista de espera y el early access cuando existan precios.

## Offline

- [ ] El escáner necesita el servidor: un escaneo sin conexión se encola y se procesa al volver la red. Decisión D1: debe funcionar sin conexión. Cómo: veredicto en el dispositivo sin red, o captura guardada y veredicto después ([PENDIENTE], ver `decisions-2026-10-02.md`).
- [ ] Del diario y de las recetas solo se escribe en la caché local; solo el historial de escaneos se lee de Dexie. Leerlos sin conexión.
- [ ] Cerrar sesión no limpia la caché de API de Workbox (`NetworkFirst` sobre `https://app.okroot.co/api/`).
- [ ] Textos de la landing y de las FAQ que dicen "100% offline" o equivalentes: ajustarlos a lo que el producto hace hasta que D1 esté implementada.

## Textos públicos (`okroot-page`)

- [ ] Texto de la FAQ sobre datos de salud frente a lo que el producto guarda.
- [ ] `habeas-data` afirma que la persona puede borrar su cuenta, pero el back no tiene un endpoint para eso.
- [ ] Voseo ("elegí", "tenés") en textos que deben ir en tuteo.
- [ ] Fecha de early access vencida en `public/llms.txt`.
- [ ] Los veredictos del producto ("apto", "no apto") chocan con la regla de `brand` y `commercial` contra afirmaciones absolutas de salud. Revisar el lenguaje antes de publicarlo.

## Documentación de los repos

- [ ] Cloudinary figura como parte del stack en `okroot-back` pero no se usa.
- [ ] Los conteos de pruebas documentados no coinciden con los reales.
- [ ] `docs/commercial.md` de wavival.dev llamaba "offline-first" a OKroot: confirmar que quedó alineado con la descripción del case study.
