# Claude Code · Casa Colorines

Contexto para Claude Code cuando trabaje en este repo.

## Qué es

Landing page single-file de la propiedad **EB-WM6420 · Casa Colorines · $26.9M MXN** (Los Colorines, San Pedro Garza García) para Montana Realty Co. Derivada del template base [Casa-Carrizalejo](https://github.com/jairmaldonador8/Casa-Carrizalejo). La meta es captar leads pre-calificados y mandarlos directo a WhatsApp.

- **Cliente:** Montana Realty Co.
- **WhatsApp destino:** 528123532365
- **Precio:** $26,900,000 MXN

## Stack & convenciones

- **NO usar build tools.** Un solo `index.html` con CSS y JS inline. Deploy = archivos estáticos.
- **NO instalar dependencias npm.** Nada de React, Tailwind ni compilación.
- **Tipografías:** Fraunces (display) + Outfit (body), vía Google Fonts CDN.
- **Paleta «atardecer»:** `#FAF6EF` (bg crema) + `#2E2A25` (tinta café) + `#B65C2E` (terracota); secciones oscuras en cafés cálidos (`#1D130C`). Variables CSS en `:root`.
- **Estilo:** editorial premium cálido, sin emojis. Diferencia clave vs. Carrizalejo: paleta terracota y secciones oscuras cálidas (la casa tiene muros naranjas y alberca con faroles).

## Diferencias vs. el template Carrizalejo

- **No hay videos.** El hero usa `img/sala-doble-altura.jpg` con animación Ken Burns; la sección `reel` fue reemplazada por `signature` (marco cinemático 21:9 con `alberca-noche.jpg`).
- El lightbox se abre haciendo clic en los items del carrusel (con guardia anti-drag).
- Rangos de presupuesto del formulario calibrados al precio: $20M–$27M / $27M–$35M / $35M+.

## Estructura del HTML (orden de las secciones)

1. `<nav>` con enlaces ancla
2. `<section class="hero">` — foto Ken Burns + título
3. `<section class="ribbon">` — 7 stats
4. `<section class="signature">` — alberca nocturna en marco cinemático
5. `<section class="section overview">` — vestíbulo + 4 pilares
6. `<section class="section gallery">` — carrusel de 13 imágenes
7. `<section class="section spec">` — ficha técnica + features grid
8. `<section class="section tour">` — 6 espacios con auto-scroll
9. `<section class="section location">` — mapa embed
10. `<section class="cta">` — formulario de 3 pasos
11. `<footer class="foot">` + `<a class="wa-fab">`

## Lógica del formulario (lead-filter)

Igual que el template: 3 pasos, chips, score A/B/C (urgencia + forma de pago + presupuesto), arma mensaje y abre `wa.me/528123532365?text=<encoded>`. **No hay backend.**

## Tareas comunes

- **Cambiar el WhatsApp:** search & replace `528123532365` (FAB, footer, `submitLead`).
- **Cambiar el precio:** buscar `$26,900,000` en el hero y `$26.9` en paso 3 del form.
- **Cambiar una foto:** reemplazar el archivo en `img/` (mismo nombre) o actualizar el `src` + `alt` + label. JPG calidad 82 progressive.
- **Stats:** ribbon (7 items) y `spec` (4 bloques de `spec__list`).

## Qué NO hacer

- No agregar tracking/analytics sin permiso explícito del cliente.
- No reemplazar el formulario por servicios de terceros — el flujo WhatsApp directo es la decisión arquitectónica clave.
- No comprimir más las fotos (vienen de un PDF; ya están al límite. Si se consiguen las originales de la sesión, reemplazarlas 1:1).
- No agregar service workers ni PWA — es una landing, no una app.
