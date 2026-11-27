# Violet

**ES** — Tema negro y violeta para Kino, en teléfono y Android TV, inspirado en HBO Max: negro profundo con degradado azul-violeta, acento violeta `#6A3DE8`, botones con degradado, brillo suave al enfocar, héroe enmarcado, riel flotante y un logo propio (aro con punto de acento). Proyecto independiente y no oficial, sin relación con HBO ni con Warner Bros. Discovery.

**EN** — A black-and-violet Kino theme for phone and Android TV, HBO Max-inspired: deep black with a blue-violet gradient, `#6A3DE8` violet accent, gradient buttons, a soft glow on focus, a framed hero, a floating rail and its own logo (ring with an accent dot). Independent, unofficial project, not affiliated with HBO or Warner Bros. Discovery.

## Instalar / Install

En Kino: **Plugins ▸ Agregar**, escribe / type: `ElCompitaDanny/kino-plugin-theme-violet`.
Luego activa el tema en **Ajustes ▸ App ▸ Apariencia**.

Requiere Kino 0.9.87 o posterior (`apiVersion` 26); recomendado 0.9.93.
Requires Kino 0.9.87 or later (`apiVersion` 26); 0.9.93 recommended.

## Personalizable / Adjustable

Acento (4 tonos de violeta y azul), redondeo de tarjetas, escala tipográfica y fondo.

> **Nota sobre el color de acento.** Kino descarta el tema si el acento no tiene contraste suficiente con el texto blanco y vuelve al tema por defecto. Usa violetas o azules con contraste de 4.5:1 o más sobre blanco.
> *Kino falls back to its default theme when the accent has too little contrast with white text. Keep any accent at 4.5:1 or higher.*

## Archivos / Files

- `kino-plugin.json`: el tema, como datos (no ejecuta código) / the theme, as data.
- `plugin.js`: entrada mínima que no hace nada / minimal no-op entry.
- `icon.png`: icono del plugin / plugin icon.

## Validación / Validation

Con Node 18+ y el [SDK oficial](https://github.com/kinotvapp/kino-plugin-sdk): `node sdk/validate.mjs .`
Aún pendiente: ejecutar el validador oficial y probar este tema en dispositivo.

## Límite del tema / Scope

Un tema cambia los tokens y capas que Kino expone; no altera el catálogo ni el orden o contenido de las filas.

## Créditos / Credits

Estructura basada en el tema de ejemplo [Crimson](https://github.com/kinotvapp/kino-plugin-theme-crimson), de kinotvapp. El logo vectorial es propio.
