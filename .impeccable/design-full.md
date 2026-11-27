---
name: malia
description: Automatización con IA para pymes de Barbate, contada por la persona que la monta.
colors:
  noche: "#13141F"
  noche-profunda: "#0A0A16"
  noche-alzada: "#2A2C3D"
  noche-tarjeta: "#1D1F2E"
  noche-tarjeta-hover: "#24263A"
  crema: "#F2EFE3"
  papel: "#FAF8F1"
  blanco: "#FFFFFF"
  arena: "#E4DFCC"
  crema-apagada: "#C9C4B2"
  tinta-cuerpo: "#3D3F4C"
  tinta-suave: "#4A4C59"
  tinta-nota: "#5C5E6B"
  filete-claro: "rgba(19,20,31,0.14)"
  filete-noche: "rgba(242,239,227,0.18)"
  reticula-noche: "rgba(242,239,227,0.06)"
  wa-verde: "#008069"
  wa-burbuja: "#D9FDD3"
  wa-fondo: "#EFEAE2"
typography:
  cierre:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(48px, 7vw, 104px)"
    fontWeight: 700
    lineHeight: 0.9
    letterSpacing: "-0.04em"
  display:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(28px, 5vw, 64px)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  figure-lg:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(52px, 5.4vw, 76px)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.04em"
    fontFeature: "tnum"
  figure:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(44px, 5vw, 64px)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.04em"
    fontFeature: "tnum"
  figure-sm:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "52px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.03em"
    fontFeature: "tnum"
  headline:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(30px, 3.6vw, 48px)"
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "19px"
    fontWeight: 600
  title-sm:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "18px"
    fontWeight: 700
  title-xs:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "16px"
    fontWeight: 600
  body-hero:
    fontFamily: "Inter, sans-serif"
    fontSize: "clamp(16px, 1.6vw, 20px)"
    fontWeight: 400
    lineHeight: 1.5
  body-lead:
    fontFamily: "Inter, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  body:
    fontFamily: "Inter, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
  small:
    fontFamily: "Inter, sans-serif"
    fontSize: "14px"
    fontWeight: 400
  note:
    fontFamily: "Inter, sans-serif"
    fontSize: "13px"
    fontWeight: 400
  nav:
    fontFamily: "Inter, sans-serif"
    fontSize: "16px"
    fontWeight: 500
  button:
    fontFamily: "Inter, sans-serif"
    fontSize: "16px"
    fontWeight: 600
rounded:
  focus: "4px"
  paso: "12px"
  card: "20px"
  pantalla: "34px"
  movil: "46px"
  pill: "100px"
spacing:
  chip-gap: "8px"
  card-gap: "14px"
  grid-gap: "20px"
  column-gap: "28px"
  section-y: "clamp(28px, 3vw, 44px)"
  section-y-md: "clamp(48px, 5vw, 72px)"
  footer-top: "clamp(160px, 13vw, 190px)"
  section-x: "6%"
  container: "1180px"
components:
  button-light:
    backgroundColor: "{colors.crema}"
    textColor: "{colors.noche}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: "16px 30px"
  button-dark:
    backgroundColor: "{colors.noche}"
    textColor: "{colors.crema}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: "16px 30px"
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.noche}"
    rounded: "{rounded.pill}"
    padding: "12px 22px"
  caso-destacado:
    backgroundColor: "{colors.crema}"
    textColor: "{colors.noche}"
    rounded: "{rounded.card}"
    padding: "clamp(22px, 2.4vw, 30px)"
  caso-mini:
    backgroundColor: "{colors.noche-tarjeta}"
    textColor: "{colors.crema}"
    rounded: "{rounded.card}"
    padding: "18px 22px"
  caso-mini-hover:
    backgroundColor: "{colors.noche-tarjeta-hover}"
  chip-flujo:
    backgroundColor: "transparent"
    textColor: "{colors.noche}"
    rounded: "{rounded.pill}"
    padding: "8px 14px"
  chip-flujo-persona:
    backgroundColor: "{colors.noche}"
    textColor: "{colors.crema}"
    rounded: "{rounded.pill}"
    padding: "8px 14px"
  paso-boton:
    backgroundColor: "{colors.blanco}"
    textColor: "{colors.noche}"
    rounded: "{rounded.paso}"
    padding: "8px 14px"
  paso-boton-activo:
    backgroundColor: "{colors.noche}"
    textColor: "{colors.crema}"
  nav-whatsapp-movil:
    backgroundColor: "{colors.crema}"
    textColor: "{colors.noche}"
    rounded: "{rounded.pill}"
    padding: "10px 16px"
---

# Design System: malia

> Documenta la **home** (`index.html`) tal y como está construida a 2026-11-27. El blog comparte la cabecera (esfera + wordmark recortados) y el pie «¿Hablamos?» (`footer.pie-nuevo`); el resto del blog conserva estilos propios en línea (la biblioteca de automatizaciones se eliminó el 2026-11-27), no del todo alineados con lo que se describe aquí. Sustituye al sistema «Tortuga» (Barlow Condensed, Roboto Mono, esquinas rectas), descartado el 2026-11-26.

## Overview

**Creative North Star: "La noche con humo"**

malia es una noche azul tinta con humo que se mueve despacio, y una página de crema cálida donde un vecino de Barbate explica, con nombres y cifras, lo que ya funciona en negocios de la zona. La identidad es la original de malia, refinada: sin acento de color, con la esfera de puntos y el wordmark en minúscula como única firma. La voz cercana del texto manda; el diseño se aparta para dejarla hablar.

La página alterna dos materiales en este orden: **noche** (hero con humo), **crema** (cinta de logos, el problema con la comparativa), **noche** (casos, con retícula), **papel** (cómo trabajo, con el móvil), **crema** (preguntas) y **noche profunda** (pie «¿Hablamos?», que nace de la crema con un fundido suave). Sobre la noche, una retícula de 1px y filetes finos dan estructura técnica sin frialdad; sobre la crema, los filetes de 1px separan filas en lugar de cajas. La densidad es media y compacta en las secciones (28–72px de respiro vertical) y se abre solo en el hero y en el cierre.

El color saturado lo ponen los logos de los clientes y, dentro de su maqueta y solo allí, el verde de WhatsApp. Todo lo demás es noche, crema y sus grises intermedios. Rechazos confirmados: la plantilla de ventajas genéricas como prueba principal, los logos de herramientas (n8n, Easypanel, Hostinger) como gancho y el mundo «Tortuga».

**Key Characteristics:**
- Noche #13141F / #0A0A16 y crema #F2EFE3 / papel #FAF8F1 como únicos colores de marca; ningún acento.
- Space Grotesk 600–700 para titulares, cifras y títulos; Inter para todo el texto.
- Botones y chips en píldora (100px); tarjetas de casos de 20px; botones de paso de 12px.
- Filetes de 1px y retícula de 96px sobre la noche.
- Vídeo de humo a sangre en el hero (0,75×) y su póster como fondo del pie.
- Esfera de puntos + wordmark en minúscula, ambos recortados, en cabecera y pie.
- Movimiento con una sola curva (`cubic-bezier(0.16, 1, 0.3, 1)`) y todo desactivado con `prefers-reduced-motion`.

## Colors

Una paleta de dos polos, noche y crema, con grises templados entre ambos y sin acento; el color saturado es siempre prestado (logos de clientes, maqueta de WhatsApp).

### Primary
- **Noche** (`colors.noche`): fondo del hero y de los casos; titulares y enlaces sobre crema; botón oscuro, chip «persona» del flujo, botón de paso activo, selección de texto y anillo de foco sobre claro.
- **Noche profunda** (`colors.noche-profunda`): fondo del pie y de la isla del móvil. Cierra la página un tono más hondo.
- **Noche alzada** (`colors.noche-alzada`): hover de los enlaces sobre crema y brillo superior del marco del móvil.
- **Noche tarjeta** (`colors.noche-tarjeta`): fondo de las tres tarjetas pequeñas de casos; **Noche tarjeta hover** (`colors.noche-tarjeta-hover`) en su hover.

### Neutral
- **Crema** (`colors.crema`): fondo base (body, logos, problema, preguntas); texto sobre la noche; botón claro; tarjeta destacada de casos; arranque del fundido del pie.
- **Papel** (`colors.papel`): un punto más claro; fondo de «Cómo trabajo».
- **Blanco** (`colors.blanco`): solo los botones de paso en reposo sobre papel y el hover de enlaces del pie.
- **Arena** (`colors.arena`): entradilla del hero, pista de la barra de scroll y halo radial del problema.
- **Crema apagada** (`colors.crema-apagada`): texto secundario sobre la noche (entradillas, texto de tarjetas pequeñas, pie, nota del hero).
- **Tinta de cuerpo** (`colors.tinta-cuerpo`): párrafos sobre crema (problema, tarjeta destacada, respuestas del FAQ).
- **Tinta suave** (`colors.tinta-suave`): titular de la cinta de logos.
- **Tinta de nota** (`colors.tinta-nota`): columna «A mano» de la comparativa, «Así lo hace…», pie del ahorro, flechas del flujo y subtítulos de los pasos.
- **Filete claro** (`colors.filete-claro`): líneas de 1px sobre crema (comparativa, ahorro, flujo; 0.16 en el FAQ).
- **Filete noche** (`colors.filete-noche`): cruz del hero (0.18); 0.14 en el filete legal del pie; 0.1 en el borde de las tarjetas pequeñas (0.35 en hover).
- **Retícula noche** (`colors.reticula-noche`): cuadrícula de 96px (0.05 en los casos).

### WhatsApp (solo dentro de la maqueta del móvil)
- **Verde WhatsApp** (`colors.wa-verde`): cabecera del chat y flechas de navegación.
- **Burbuja** (`colors.wa-burbuja`): mensajes del cliente.
- **Fondo de chat** (`colors.wa-fondo`): papel del chat, con un punteado de 14px.
- Los grises propios (#F0F2F5, #54656F, #111B21, #8696A0, el azul de doble check #53BDEB) están en el sidecar. Imitan la app; no forman parte de la marca.

### Named Rules
**La Regla de los Dos Polos.** Toda superficie de marca es noche o crema/papel. No se introduce un tercer color ni un acento; si algo necesita destacar, se destaca con tamaño, peso o inversión noche/crema (como el paso activo o la tarjeta destacada).

**La Regla del Color Prestado.** El único color saturado de la home es el de los logos de clientes y el verde de la maqueta de WhatsApp. Ese verde no sale nunca de la maqueta: ni botones, ni enlaces, ni iconos fuera del móvil.

## Typography

**Display Font:** Space Grotesk 600–700 (con sans-serif)
**Body Font:** Inter 400–600 (con sans-serif)
**Maqueta:** pila del sistema (`-apple-system, Segoe UI, Roboto…`) solo dentro del chat de WhatsApp, para que parezca la app.

**Character:** Space Grotesk aporta un punto geométrico y técnico, contenido por la tracción negativa y el peso 700; Inter mantiene el texto cercano y muy legible. Juntas suenan a taller ordenado, no a laboratorio.

### Hierarchy
- **Cierre** (700, clamp 48→104px, 0.9, −0.04em): solo «¿Hablamos?» en el pie. Es el texto más grande de la página.
- **Display** (700, clamp 28→64px, 1.15, −0.02em): solo el H1 del hero, centrado, máx. 720px.
- **Headline** (700, clamp 30→48px, 1.12, −0.02em, `text-wrap: balance`): título de cada sección.
- **Figure large** (700, clamp 52→76px, 1, −0.04em, tabulares): la cifra de la tarjeta destacada de casos.
- **Figure** (700, clamp 44→64px, 1, −0.04em, tabulares): el «+50 h» del ahorro.
- **Figure small** (700, 52px → 42px por debajo de 900px, 1, −0.03em, tabulares): cifras de las tarjetas pequeñas.
- **Title** (Space Grotesk 600, 19px): preguntas del FAQ. El nombre de cada tarjeta pequeña (700, 19px) existe solo para lectores de pantalla.
- **Title small** (700, 18px): cabeceras de la comparativa; el pie de la cifra destacada va a 18px / 600.
- **Title xs** (600, 16px): nombre de cada paso.
- **Body hero** (400, clamp 16→20px, 1.5, máx. 460px): entradilla del hero. El texto del pie usa 19px / 1.5 (17px en móvil).
- **Body lead** (400, 17px, 1.6, máx. 480–560px): entradillas de sección y párrafo del problema.
- **Body** (400, 16px, 1.5; 1.65 en el FAQ, máx. 640px): celdas de la comparativa y respuestas.
- **Body small** (400, 15px, 1.5): texto de las tarjetas de casos.
- **Small** (14px): chips del flujo y del precio (600), nota del hero, línea legal.
- **Note** (13px): «Así lo hace…», pie del ahorro, subtítulo de los pasos.
- **Nav** (Inter 500, 16px; 12px por debajo de 640px, 14px por debajo de 440px).

### Named Rules
**La Regla de la Cifra.** Las cifras de prueba se componen en Space Grotesk 700, grandes y tabulares, con tracción de −0.03em a −0.04em, y siempre llevan al lado o debajo una frase en Inter que dice qué cuentan. Nunca se inventan: salen de PRODUCT.md.

**La Regla del Titular Sin Etiqueta.** Ningún titular lleva antetítulo (kicker) encima; la sección se presenta con su titular y su entradilla.

## Layout

Contenedor de 1180px centrado (`.wrap`); el pie también llega a 1180px. Las secciones usan 6% de margen lateral. El respiro vertical es compacto: `clamp(28px, 3vw, 44px)` en problema y casos, `clamp(36px, 4vw, 52px)` en «Cómo trabajo», `clamp(48px, 5vw, 72px)` arriba en preguntas, y `clamp(160px, 13vw, 190px)` arriba en el pie para dejar sitio al fundido.

- **Hero:** a sangre, alto mínimo `max(640px, 100vh)`, contenido centrado (máx. 760px) sobre el vídeo, con una cruz de filetes que parte la pantalla en cuatro.
- **Cinta de logos:** marquesina a todo el ancho con los bordes desvanecidos por máscara (8%); logos a 96px de alto con 40px a cada lado (64px y 24px por debajo de 560px).
- **Problema:** una columna; desde 960px, 5/7 columnas (titular, texto, ahorro y botón a la izquierda; comparativa a la derecha), huecos de 40 × 40–72px.
- **Casos:** tarjeta destacada y lista de tres tarjetas pequeñas en 1.05fr / 1fr con 20px de hueco; una columna por debajo de 900px.
- **Cómo trabajo:** texto y pasos 6fr, móvil 5fr (huecos 40 × 56px); una columna por debajo de 900px, con el móvil menos inclinado y a `min(310px, 82vw)`.
- **Preguntas:** 4/7 columnas (huecos 32 × 64px); una columna por debajo de 860px.
- **Pie:** titular grande, fila con texto y botón que se reparte a los extremos, contactos en línea (en columna por debajo de 560px) y línea legal con la marca.
- **Puntos de corte observados:** 440, 560, 640, 860, 900, 960px.

## Elevation & Depth

Sistema plano con capas tonales: la profundidad sale del cambio noche ↔ crema ↔ papel, de los velos de humo, de la retícula y de los filetes. La excepción deliberada es el móvil de «Cómo trabajo», el único objeto con volumen: perspectiva de 1600px, giro en 3D y una sombra larga.

### Shadow Vocabulary
- **Móvil** (`box-shadow: inset 0 0 0 2px rgba(242,239,227,0.08), 30px 40px 60px -24px rgba(19,20,31,0.55), 8px 12px 24px -10px rgba(19,20,31,0.35)`): solo el marco del móvil.
- **Burbuja de chat** (`box-shadow: 0 1px 0.5px rgba(11,20,26,0.13)`): mensajes y separadores dentro de la maqueta.
- **Botón claro en hover** (`box-shadow: 0 10px 24px -8px rgba(0,0,0,0.5)`).
- **Botón oscuro en hover** (`box-shadow: 0 10px 24px -10px rgba(19,20,31,0.55)`).

### Named Rules
**La Regla del Plano Quieto.** Las superficies de marca son planas en reposo. Las sombras aparecen solo en el hover de los botones de relleno, junto con una subida de 2px; las tarjetas pequeñas suben 2px sin sombra.

**La Regla del Único Objeto.** El móvil es el único elemento con volumen real en la página. Ninguna otra tarjeta se inclina ni gana sombra de objeto.

## Shapes

Formas suaves y amables: píldora total (100px) en botones, chips del flujo y del precio y en la píldora de WhatsApp del menú; esquinas de 20px en las tarjetas de casos; 12px en los botones de paso; círculos en los números de paso y en las flechas del chat; 46px en el marco del móvil y 34px en su pantalla; 4px en el anillo de foco. Las filas (comparativa, ahorro, preguntas) no son cajas: se definen con filetes de 1px arriba y abajo.

**La Regla del Filete Único.** Toda línea estructural mide 1px y es noche o crema translúcida; nunca líneas gruesas ni bordes de color.

## Components

### Buttons
Cálidos y seguros: una píldora con una sola acción clara.
- **Shape:** píldora (100px).
- **Claro (principal):** crema sobre noche, Inter 600 16px, 16px × 30px. En el hero lleva el icono SVG de WhatsApp a la izquierda (hueco 10px); en el pie, una flecha «→» al final.
- **Oscuro:** noche con texto crema, mismas medidas; es la llamada de la columna de preguntas.
- **Contorno:** texto noche, borde 1px `rgba(19,20,31,0.3)`, 12px × 22px, 15px / 600; en hover, fondo `rgba(19,20,31,0.06)` y borde 0.5.
- **Hover / Focus:** los rellenos suben 2px con la sombra de su tipo (0.25s, curva de la casa). El foco es un anillo de 2px a 3px de distancia, noche sobre claro y crema sobre noche.

### Chips
- **Flujo:** píldoras de 14px / 600 con borde 1px `rgba(19,20,31,0.25)`, unidas por «→» en tinta de nota; el paso donde decide una persona va invertido (noche con texto crema).
- **Precio:** píldoras de 14px / 600 con borde 1px al 0.3, en fila con 10px de hueco.

### Navigation
- **Estilo:** fija arriba, transparente sobre el hero, 22px × 5% de relleno. A la izquierda la esfera recortada (54px, 44px <640px, 38px <440px) y el wordmark recortado (24 / 20 / 17px) con 8px de hueco. A la derecha enlaces de Inter 500 16px en crema, separados 36px.
- **Comportamiento:** se esconde hacia arriba en cuanto se baja más de 4px (0.35s).
- **Móvil (<440px):** quedan Casos y Blog y aparece una píldora crema «WhatsApp» (10px × 16px, 600). El blog usa la misma marca recortada en `.site-header`.

### Cinta de logos
Seis logos de clientes a color en una marquesina continua (pista duplicada, 42s lineal; 30s en móvil) que se detiene al pasar el ratón. Los bordes se desvanecen con máscara. Cada logo tiene ajustes de escala propios para igualar su peso. Con movimiento reducido se queda quieta, centrada en varias filas y sin duplicados.

### Problema: ahorro y comparativa
- **Ahorro:** entre dos filetes, la cifra «+50 h» en Figure a la izquierda (ocupa dos filas) y a la derecha una frase en 17px / 500 noche con su pie de cálculo en 13px tinta de nota.
- **Comparativa «A mano / Con malia»:** tabla de dos columnas al 50% entre filetes; «A mano» en tinta de nota, «Con malia» en noche 500 con un filete vertical de separación y el «Así lo hace…» del cliente en 13px. Por debajo de 560px cada fila se apila y las etiquetas salen como pequeño titular de 13px / 700.

### Casos (componente firma)
Sobre la noche con retícula, una **tarjeta destacada** crema (20px) muestra logo a color, cifra en Figure large, su pie en 18px / 600, el flujo en chips y un párrafo de 15px. A su lado, **tres tarjetas pequeñas** en noche tarjeta con borde crema al 0.1: cifra en Figure small a la izquierda, logo en blanco (`filter: brightness(0) invert(1)`, opacidad 0.92) y frase de 15px en crema apagada. Al pulsar una, intercambia su sitio con la destacada: el cuerpo entra subiendo 20px y apareciendo (520ms), la cifra crece desde 0.6 (640ms) y la tarjeta pequeña entra desde la derecha 24px (420ms), todo con la curva de la casa. La destacada anuncia el cambio con `aria-live`.

### Móvil de WhatsApp (componente firma)
Un móvil de 320px inclinado en 3D (`rotateY(-16deg) rotateX(6deg) rotateZ(3deg)`, se endereza a la mitad en hover en 0.8s) con marco degradado de noche alzada a noche profunda e isla. Dentro, un chat de ejemplo con cabecera verde, la esfera de malia como avatar y una etiqueta «Ejemplo». Avanza por cinco pasos: los botones de paso de la izquierda (blanco con borde 0.1, 12px; el activo se invierte a noche y su número a crema) y las flechas ← → del pie del chat. Cada mensaje entra subiendo y creciendo desde 0.94 (0.45s); antes de cada respuesta aparecen tres puntos «escribiendo…» durante un segundo, y los checks pasan de gris a azul. Con movimiento reducido el móvil queda plano y los mensajes aparecen sin animar.

### Preguntas
Lista de `details` entre filetes de 1px al 0.16; pregunta en Title con un «+» SVG de 20px que gira 45° al abrir (0.3s); respuesta en 16px / 1.65, máx. 640px. A la izquierda, titular, entradilla y el botón oscuro.

### Pie «¿Hablamos?»
Fondo noche profunda con el póster del humo al 28%, enmascarado para que no asome en los primeros 80px. Encima, un fundido de crema a transparente en 190px escalonado con una curva smootherstep (paradas cada 10px), de modo que la crema de las preguntas se funde en la noche sin borde. Contenido: «¿Hablamos?» en Cierre, texto de 19px en crema apagada con el botón claro a la derecha, contactos subrayados con un filete crema al 0.3 que se vuelve sólido en hover, y la línea legal de 14px con la marca (esfera 60px + wordmark 28px). El blog repite este pie como `footer.pie-nuevo`.

### Hero de humo
Vídeo `uploads/2.mp4` a sangre (silenciado, en bucle, 0,75×, póster `hero-humo-poster.webp`) bajo dos velos de noche (lineal vertical + radial central al 70%) y la cruz de filetes al 18%. Encima: H1 en Display, entradilla en arena, botón claro de WhatsApp y una nota de 14px en crema apagada con el enlace a Manuel.

### Piezas generadas por el kit de n8n
`blog/` lo escribe el kit `kit-automatizaciones-n8n`, que hace commit y push. Cualquier cambio de diseño en esas páginas tiene que conservar:
- En `blog/index.html`: el contenedor `#posts-grid` con `<!-- BLOG_POSTS_START -->` / `<!-- BLOG_POSTS_END -->`, el marcado y la clase de cada `.post-card`, y el `<script type="application/json" id="quotes-data">` de la cita de la semana.
- En `blog/_template.html`: los marcadores `__TITLE__`, `__TITLE_JSON__`, `__META_DESCRIPTION__`, `__META_DESCRIPTION_JSON__`, `__CANONICAL__`, `__COVER_IMAGE__`, `__DATE_ISO__`, `__DATE_HUMAN__`, `__READING_TIME__` y `__CONTENT__`.
- Al alinear estilos se cambia el CSS, nunca los IDs, clases ni marcadores anteriores.

## Do's and Don'ts

### Do:
- **Do** construir cada superficie con noche (#13141F / #0A0A16) o crema/papel (#F2EFE3 / #FAF8F1), y dejar que el color lo pongan los logos de clientes.
- **Do** usar Space Grotesk 700 para titulares y cifras, con tracción negativa (−0.02em a −0.04em), e Inter para todo el texto corrido.
- **Do** dar forma de píldora (100px) a botones y chips, y 20px a las tarjetas.
- **Do** separar filas y columnas con filetes de 1px, y poner la retícula de 96px en las secciones de noche.
- **Do** acompañar cada cifra de una frase que diga qué cuenta, con datos reales de PRODUCT.md.
- **Do** destacar el estado activo invirtiendo noche y crema, como en el paso activo, el chip «persona» y la tarjeta destacada.
- **Do** animar con `cubic-bezier(0.16, 1, 0.3, 1)` y apagar todo movimiento con `prefers-reduced-motion`.
- **Do** llevar cada llamada a la acción principal a WhatsApp con el botón claro.
- **Do** mantener intactos los IDs, clases y marcadores que usa el kit de n8n en `blog/`.

### Don't:
- **Don't** volver a «Tortuga»: nada de Barlow Condensed, Roboto Mono, esquinas rectas ni hojas de plano.
- **Don't** añadir un color de acento ni bordes de color; destacar con tamaño, peso o contraste noche/crema.
- **Don't** sacar el verde de WhatsApp (#008069) ni la pila de fuentes del sistema fuera de la maqueta del móvil.
- **Don't** poner antetítulos (kickers) sobre los titulares de sección.
- **Don't** usar logos de herramientas (n8n, Easypanel, Hostinger) como prueba o gancho.
- **Don't** sustituir el vídeo de humo, la esfera de puntos ni el wordmark en minúscula.
- **Don't** inclinar ni dar sombra de objeto a ninguna tarjeta: el móvil es el único objeto con volumen.
