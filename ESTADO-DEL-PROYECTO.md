# Malia — web malia-ai-labs.com

**Última actualización:** 2026-12-30 (Manuel vuelve a «Consultoría de IA para pymes»: `index.html` recupera los textos de antes de `a1308ef`; respaldo en `.impeccable/mocks/index-antes-consultora-2.html`; PUBLICADO). Antes: 2026-12-15 (cambio de nombre del servicio: «Consultoría de IA» → «Software con IA a medida para tu negocio» en `index.html`: título, metas, JSON-LD, hero, FAQ y mensajes de WhatsApp; PUBLICADO, `master` en `a1308ef`). Antes: 2026-12-04 (malia pasa a consultora de IA: PUBLICADO, `master` en `bb39329`)

> **2026-12-12 — blog OCULTO (pedido y publicado por Manuel).** Fuera «Blog» del menú (home, aviso legal y privacidad), fuera del `sitemap.xml`, y `/blog` y `/blog/*` redirigen a la home con redirección temporal en `vercel.json`. Los posts siguen en `blog/`: para volver a mostrarlo, deshacer esos 5 archivos. Los workflows de n8n que escribían en el blog (posts y cita semanal) están borrados.

> **2026-12-04 — malia pasa a ser una consultora de IA.** Respuestas de Manuel (no volver a preguntar): servicios = **diagnóstico de IA + implantación** (sin formación ni acompañamiento aparte); público = **las mismas pymes locales**; alcance = **mismo diseño, textos nuevos + sección «Servicios»**; Instagram = **@malia__ai**.
> - Home: título, descripción, OG, Twitter y JSON-LD como «Consultoría de IA para pymes»; H1 «Te digo dónde la IA le ahorra tiempo a tu negocio, y la pongo a trabajar.» (bloque del hero ensanchado a 880 px para que quede en 3 líneas); mensajes precargados de WhatsApp nuevos; «Servicios» en el menú (oculto en móvil).
> - Sección nueva `#servicios` (papel, entre el problema y los casos): «Primero entiendo tu negocio. Después pongo la IA a trabajar.», dos columnas Diagnóstico de IA → Implantación separadas por filete con flecha, y botón «Pide tu diagnóstico por WhatsApp». El bloque del problema pasa a `id="problema"`. Token nuevo `title-lg` en DESIGN.md para los títulos de esas columnas.
> - Cómo trabajo: pasos 2-4 = «Analizo tu negocio», «Te doy el plan», «Lo implanto y lo probamos»; el chat de ejemplo cuenta lo mismo («Diagnóstico y plan.pdf»).
> - Preguntas: nueva «¿Qué hace exactamente una consultoría de IA?»; «¿Cuánto cuesta?» habla del presupuesto después del diagnóstico.
> - En las 22 páginas (home, legales, blog, `_template.html`): Instagram @malia__ai y firma del pie «Quien te contesta, analiza tu negocio e implanta la IA». El kit de n8n no contiene el Instagram antiguo.
> - Respaldo previo: `.impeccable/mocks/index-antes-consultora.html`. Verificado con capturas a 1440 y 390 px y detector (solo avisos ya aceptados).
> - **El diagnóstico es GRATIS** (Manuel, 2026-12-04): «primera consulta gratis» pasa a «el diagnóstico es gratis» en la home (hero, Servicios con «Gratis» en negrita, botón, paso 2, chat, preguntas y pie) y en el pie y la llamada final de las 21 páginas del blog y las legales. PUBLICADO: `5fa5569`.
> - **2026-12-05:** pregunta nueva «¿Es legal usar IA en mi negocio?» (resumen del Reglamento Europeo de IA tras el Ómnibus Digital, Reglamento (UE) 2026/1744: riesgo mínimo para lo que hace malia, aviso de «soy una IA» en asistentes que hablan con clientes, alto riesgo para decisiones sobre personas, RGPD). Pedida y publicada por Manuel.
> - **2026-12-05:** sección nueva `#pregunta-a-tu-ia` «Pregúntale a tu IA por malia.» (crema, entre Preguntas y el pie): texto para copiar en una caja de noche con botón «Copiar» (portapapeles; si falla, selecciona el texto y lo avisa), y botones «Abrir en ChatGPT» (`chatgpt.com/?q=`) y «Abrir en Claude» (`claude.ai/new?q=`) con el texto ya escrito en el enlace (funcionan sin JS). El texto explica malia solo con datos de PRODUCT.md (diagnóstico gratis, implantación, 4 casos con cifras, contacto) y pide a la IA que pregunte por el negocio y diga qué haría la IA, si encaja con malia y qué preguntar en el diagnóstico. Si cambian la oferta o los casos, hay que cambiar también este texto (y los dos enlaces, que llevan una copia codificada). Publicada a petición de Manuel.
> - **2026-12-05 (después):** por petición de Manuel, la caja del prompt pasa a la PORTADA (eligió «caja del prompt en portada» frente a un segundo botón o atajos): la portada deja de estar centrada y pasa a dos columnas (≥1021 px): titular, entradilla, WhatsApp y nota a la izquierda; a la derecha la caja de noche (#0A0A16, borde crema translúcido) con «Pregúntale a tu IA por malia» + «Copiar», el texto (máx. 260 px con scroll) y un pie con la frase de uso y «Abrir en ChatGPT» / «Abrir en Claude». La línea vertical de la cruz cae entre las dos columnas. En ≤1020 px una columna (caja debajo) y sin línea vertical. H1 a `clamp(32px, 4.2vw, 60px)` (DESIGN.md actualizado). Se quitó la sección de abajo (el ancla `#pregunta-a-tu-ia` vive ahora en la caja). Respaldo: `.impeccable/mocks/index-antes-prompt-portada.html`. Publicada a petición de Manuel.
> - **2026-12-05 (al final): DESHECHO lo de la portada.** A Manuel no le gustó la caja a la derecha ni una versión centrada debajo («déjalo como al principio, en la parte de abajo»). `index.html` y `DESIGN.md` vuelven exactamente a `a2d3720` (sección «Pregúntale a tu IA por malia» entre Preguntas y el pie, portada centrada como antes). No volver a proponer el prompt en la portada. Publicado a petición de Manuel.
> - **Pendiente de Manuel:** (1) ~~lo que entrega el diagnóstico~~ confirmado por Manuel el 2026-12-05, se queda como está; (2) ~~imagen para compartir~~ rehecha el 2026-12-05 con el titular nuevo y «Diagnóstico gratis»: `uploads/og-image-consultora.jpg` (nombre nuevo para saltarse la caché de un mes de `/uploads` y la de WhatsApp/Facebook), usada en la home y el blog; origen editable en `.impeccable/mocks/og-image.html`; la anterior en `.impeccable/mocks/og-image-titular-antiguo.jpg`; (3) el menú y los títulos del blog siguen hablando de automatización (lo genera el kit de n8n); (4) ~~commit y push~~ hecho: `bb39329`, comprobado en malia-ai-labs.com.

> **2026-11-26 — Manuel descarta «Tortuga» y todo lo hecho con Impeccable en la home y el blog.** Vuelve al diseño del principio (commit `204b4ff`, 2026-11-04, antes de Impeccable). Hecho en local:
> - `index.html` y `uploads/2.mp4` sacados de `204b4ff`.
> - Blog: `git pull --ff-only` trajo 4 posts nuevos de n8n (hasta `08fdd1c`); a todo `blog/` se le quitó el retoque de Impeccable (sombra teñida y fuente del `.kicker`), así que queda como en `204b4ff` más esos 4 posts.
> - Respaldo de «Tortuga» en `.impeccable/mocks/tortuga-respaldo/` (home y blog con `blog.css`).
> - Sin tocar: `automatizaciones/`, páginas legales, logos nuevos de `uploads/` (la home antigua no los usa).
> - Ojo: `DESIGN.md`, `PRODUCT.md` y `.impeccable/` siguen describiendo «Tortuga»; no valen para este diseño.
> - Después (sin commit aún): franja «Nuestros clientes» con 6 logos — se añadieron BarbateHomes, Barlovento (SVG, necesita `width` fijo: clase `.is-svg`) y Rosado Pescados (`uploads/rosado-logo.png`, lo pasó Manuel). Clase `.is-wide` para logos alargados; gap 40/48px. Verificado en 1440 y 600 px. Manuel: «perfecto».
> - **Mejora del original (2026-11-26, sin commit, local):** Manuel eligió «Mejorar el original» (Tortuga falló por perder identidad, ser frío/técnico y difícil de entender). Se mantienen el vídeo de humo, la esfera y el wordmark, los colores, Space Grotesk + Inter y los 6 logos. Novedades:
>   - botón de WhatsApp en el hero, con la línea «Te atiendo yo, Manuel»;
>   - sección «Ya funciona en negocios de Barbate», con 4 casos y sus cifras reales (35, 6, 24 y 21);
>   - «Cómo trabajo contigo», en 5 pasos más el precio cerrado y la cuota fija;
>   - biblioteca con las cifras 19/14/5;
>   - 6 preguntas frecuentes;
>   - contacto con WhatsApp primero y enlaces legales;
>   - en móvil, el menú queda en «Casos», «Blog» y una píldora de WhatsApp;
>   - fuera «Con qué trabajamos».
>
>   Revisor final: correcciones aplicadas. Queda pendiente de Manuel decidir si cambia las 4 ventajas: «Disponible 24/7» y «Crece sin contratar» no tienen respaldo en PRODUCT.md. `DESIGN.md` y `design.json` están reescritos para este diseño (metáfora «La noche con humo», sin confirmar). n8n no usa marcadores en la home.
> - **Rediseño por partes (2026-11-26):** 1) Logos + problema HECHO: cinta de logos en movimiento (bucle de 42 s, se para al pasar el ratón, quieta si se pide menos movimiento) y bloque «A mano / Con malia» con 4 tareas reales en lugar de las 4 ventajas (adiós a «Disponible 24/7» y «Crece sin contratar»). También menos espacio entre secciones (máx. 88 px). Después, por «mucho espacio vacío»: todo compactado (secciones máx. 72 px, problema en contenedor de 1180 px con columnas 5/7 sin línea central, biblioteca en dos columnas, botón de WhatsApp bajo el título de preguntas, pie más corto); la página pasa de 6150 a ~5100 px. Más cambios del 26-11: titular del problema = «¿Cuántas horas a la semana se te van en esto?»; quitada la pantalla de carga del logo; imagen de espera del vídeo = primer fotograma (`uploads/hero-humo-poster.webp`); quitado el bloque de la biblioteca y «Automatizaciones» del menú (quedan los «Ver cómo funciona» de cada caso); casos: probadas 3 opciones (`.impeccable/mocks/casos-opciones.html`), Manuel eligió la B: fondo oscuro con Barlovento destacado (35 + recorrido factura → IA → persona → Holded) y 3 tarjetas pequeñas (6, 24, 21), sin enlaces a la biblioteca; al pulsar una tarjeta pequeña, ese negocio pasa a destacado con animación (sale el anterior, entra el nuevo y la cifra crece) y el anterior ocupa su hueco; cada negocio tiene su recorrido propio; «Cómo trabajo» rehecho (opción B de `.impeccable/mocks/trabajo-opciones.html`): «Tú cuentas el problema. Yo hago el resto.», tabla de 5 pasos con fila «Tú» (en oscuro) y fila «Yo, Manuel», más 3 píldoras de precio; en móvil, cada paso con «Tú:» y «Yo:». Logos de los casos: Rosado + Barlovento juntos, Mavimar + Vidal Malia juntos, versiones recortadas `motodest-recorte.png`, `vidal-malia-recorte.png` y `mavimar-claro.png`. Menú: logo más compacto (58 px) y enlaces a 16 px. Preguntas: diseño de filas con líneas (se probó otro con tarjetas y no gustó), 7 preguntas con respuestas largas basadas en PRODUCT.md (nueva: «¿Qué tareas se pueden automatizar?»). Pie: opción A de `.impeccable/mocks/pie-opciones.html`, «¿Hablamos?» enorme sobre el fotograma del humo, botón de WhatsApp, contactos en línea y legales con logo («¿Hablamos?» reducido a máx. 104 px). Blog: el primer bloque de `blog/index.html` lleva el mismo fondo de humo, y el pie nuevo (clase `pie-nuevo`) está en `blog/index.html`, `blog/_template.html` y los 17 posts. El menú del blog sigue siendo el antiguo (Servicios, Automatizaciones…). Siguientes partes por decidir: hero, casos, cómo trabajo, biblioteca, preguntas, pie.
> - Manuel quiere SOLO la landing; él decide luego por dónde seguir. Las secciones §5–§7ter quedan como historia.

## 1. De qué va

Web principal de Manuel: "malia — Automatización con IA para pymes | Barbate, Cádiz". Automatizaciones de IA a medida para comercios, hostelería y servicios.

- Sitio estático: `index.html` + `blog/` + `automatizaciones/` (sin build ni framework).
- Repo git `ManuelMaliaIA/malia-landing`, proyecto Vercel `malia-landing`. Cada push a la rama por defecto se publica solo.
- SEO: `sitemap.xml`, `robots.txt`. Guías propias en la raíz: `seo-optimizer.md`, `web-rebuilder.md`, `scroll-video.md`.

## 2. Relación con otros kits (IMPORTANTE)

- **`automatizaciones/`** la alimenta el kit de n8n (`IMPORTANTES/kit-automatizaciones-n8n`, skill `automatizaciones-n8n`, Pasos 4 y 4.5), que hace commit y push automáticos. No reorganizar esa carpeta ni `_template.html` sin revisar antes esa skill.
- **`blog/`** la alimenta el workflow de blog de n8n (ver `kit-automatizaciones-n8n/Blog/ESTADO-DEL-PROYECTO.md`).
- El 2026-10-28 la carpeta se movió de `Proyecto/WEB/Malia` a `IMPORTANTES/kit-impeccable/Malia`; las rutas del kit de n8n ya están actualizadas.

## 3. Estado actual

- Últimos commits: traducción de títulos del blog al español y paginación de la lista del blog (4 por página).
- (Resuelto el 2026-11-05: todo commiteado.) Cambios sin commit a 2026-10-28: `index.html` modificado y logos nuevos sin subir (`MOTODEST vacio.png`, `MOTODEST_HORIZONTAL_negro.webp`, `mavimar.png`, `mavimar vacio.png`, `vidal malia vacio.png`). Preguntar al usuario antes de commitear.

## 4. Diseño (Impeccable)

- `PRODUCT.md` creado el 2026-11-05 (`/impeccable init`): cliente = pymes locales de Cádiz; diferencias = automatizaciones reales, trato directo con Manuel, a medida, sin cuotas SaaS; MOTODEST, Mavimar y Vidal son clientes reales con testimonios (aún no en el repo: no inventar citas).
- `DESIGN.md` + `.impeccable/design.json` creados el 2026-11-05 (`/impeccable document`). North Star: «El Taller a la Vista». Colores: Arena `#F2EFE3` y Tinta Nocturna `#13141F` (sistema de dos tintas, sin acento). Tono de componentes: cercano y tranquilo (píldoras, tarjetas de 16px, sombras ≤10%). Firma: retícula en cruz de 1px.
- Corregido el 2026-11-05 (sin commit): hover y foco visible en los botones y enlaces de la home; sombra del hover `rgba(10,10,22,0.3)` en lugar de negro en las 25 páginas del blog y la biblioteca (plantillas incluidas); todos los kickers en Space Grotesk 600; `PRODUCT.md`, `DESIGN.md` y `.impeccable/` añadidos a `.vercelignore`.
- Avisos del detector previos, sin tocar (para `critique`): Inter y Space Grotesk son fuentes «sobreusadas», el fondo crema es un patrón típico de IA y varios tamaños de letra (11, 12, 14, 22, 24, 26 y 42px) están fuera de la escala de `DESIGN.md`.
- Modo de la home: Persuade (landing comercial). Blog: Read.
- **Critique + audit de `index.html` hechos el 2026-11-05** (snapshot en `.impeccable/critique/2026-11-05T10-10-53Z__index-html.md`). Nielsen 19/32 (Aceptable) · audit técnico 9/20 (Pobre). Los avisos de fuentes y fondo crema chocan con el brief: se ignoran. P1: la home no enseña pruebas (banner de la biblioteca comentado, l.693-709; cifras 11/3 verificadas), hero sin CTA ni Manuel, «Agenda una llamada» es un `mailto`, vídeo y animaciones sin pausa ni `reduced-motion`, navbar que desaparece y con enlaces diminutos en móvil. Pendiente de que Manuel elija prioridad y alcance.

## 5. Plan de la crítica aplicado (2026-11-05, publicado con push el 2026-11-05, `master` en `811d826`)

Hecho en una pasada sobre `index.html` (reescrita) y `uploads/`:

- **Conversión:** CTA principal WhatsApp (`wa.me/34611459336` con mensaje precargado) en hero, navbar, pie y botón flotante en móvil; email como opción secundaria en el pie. «Agenda una llamada» (mailto) eliminado.
- **Pruebas:** nueva sección `#casos` con el caso MOTODEST (4 automatizaciones reales sacadas de la biblioteca, enlace a `/automatizaciones/motodest/`); banner de la biblioteca reactivado con 11 automatizaciones / 3 proyectos (sin kicker ni «Stack»).
- **Copy:** voz en primera persona («Te atiendo yo, Manuel, desde Barbate»); «Disponible 24/7» → «Trabaja cuando tú no estás»; herramientas a 30px → bloque «Sin cuotas por cada tarea» con chips pequeños; sin números 01–04; H3 del pie → H2.
- **Navbar:** sólida al bajar, se esconde al bajar y vuelve al subir; enlaces de 15px con 44px de alto; menú desplegable en ≤900px.
- **Harden:** skip link, `<header>`/`<main>`, alts sin duplicar, `.reveal` visible sin JS, reduced-motion completo, preloader solo 1.ª visita (0,9s, `aria-hidden`), vídeo con botón de pausa, pausa fuera de pantalla y sin carga con reduced-motion o ahorro de datos.
- **Optimize:** `uploads/hero-1280.mp4` (1,27 MB) y `hero-480.mp4` (0,38 MB) en lugar de `2.mp4` (2,35 MB); póster `hero-poster.webp`; `favicon-64.png` (5 KB) y `apple-touch-icon.png`; `logo-inverted.png` 1 MB → 168 KB y `avatar-round-6b2aa1c8.png` 906 KB → 224 KB (redimensionados en el sitio, mejora también blog y biblioteca); logo de MOTODEST recortado y sin fondo (`uploads/motodest-horizontal.webp`), adiós al `scale(1.6)`.
- **Typeset/extract:** variables CSS en `:root`, escala de DESIGN.md, Space Grotesk 500 quitada, CSS muerto eliminado. `DESIGN.md` actualizado (navbar, botón ghost, lista de caso, motion).
- Verificado con capturas a 1440, 820 y 390 px y con el detector (solo quedan los avisos de fuentes/crema, que chocan con el brief, y el falso positivo del hero).

## 6. Polish (2026-11-05)

- Borrado `uploads/2.mp4` (sin uso). El `2.mp4` de la raíz se conserva: es el original, no está en git y Vercel lo ignora.
- Menú móvil: enlaces a todo el ancho y WhatsApp centrado; relleno superior del titular del problema en móvil; enlace de email del pie con zona de pulsación de 44px.
- La crítica del 2026-11-05 queda cerrada (el archivo cambió).

## 7. Rediseño completo (decidido el 2026-11-05, sin empezar)

Manuel quiere rediseñar la web entera para que quede «más profesional», manteniendo la esencia. Respuestas ya dadas (no volver a preguntar):

- **Alcance:** home + blog + biblioteca de automatizaciones. Implica tocar los `_template.html` que usa el kit de n8n: revisar antes cómo los usa ese kit (`kit-automatizaciones-n8n`, Pasos 4 y 4.5 y el workflow del blog) para no romper la publicación automática.
- **Dirección:** Manuel no la tiene clara → preparar 2-3 direcciones visuales para que elija **antes de programar** (flujo `shape` + `new-work` de Impeccable).
- **Esencia que no se toca:** los colores arena `#F2EFE3` y tinta `#13141F`, y el vídeo de humo del hero.
- **Se puede cambiar:** el logo de semitonos y el wordmark en su uso (no el logo en sí sin preguntar), y las tipografías (Space Grotesk e Inter).
- **Referencias:** ninguna; decide Claude a partir de `PRODUCT.md`.
- Cuando se elija la dirección, reescribir `DESIGN.md` (es un rediseño, no un pulido).

### 7.1 Exploración de direcciones (2026-11-05)

Bocetos en `.impeccable/mocks/decision/` (HTML) y capturas enviadas a Manuel. **Descartadas:** Pizarra, Carta Náutica, Retícula de taller, Tique de caja, Almadraba, Muro de catálogo, Documento a medida, Rótulo de comercio, Horario de mareas, Estándar del sector, «Plano del flujo» (`r3-plano.html`, inspirado en la muestra Tortuga de la galería de impeccable.style: «mucho ruido») y la versión limpia `r4-limpio.html`.

**Decisión de Manuel:** partir del **diseño actual**, sobre todo del **hero** (vídeo de humo a pantalla completa, titular centrado en Space Grotesk, retícula en cruz, botones píldora). El hero se conserva como base. El rediseño completo se aplica al resto de secciones, al blog y a la biblioteca, en el mismo lenguaje que el hero.

**Idea que sí gustó:** mostrar un flujo tipo n8n con los 5 pasos para implantar una automatización (Me escribes → Vemos la tarea → Diseño el flujo → Lo monto y probamos → Funciona solo). Debe ir limpio, sin nodos de relleno ni adornos técnicos. Es candidato a sección «Cómo trabajo» justo después del hero.

**Confirmado por Manuel (2026-11-05):** la home lleva este orden: hero actual pulido → Cómo trabajo (flujo de 5 pasos) → Casos reales → Biblioteca (con `#automatizaciones-destacadas`) → Contacto. Después vienen el blog y la biblioteca con el mismo lenguaje. Es un rediseño completo de todas esas partes.

### 7.2 Home rediseñada (2026-11-05, sin commit)

Contrato de dirección en `.impeccable/surfaces/index-html.md`. Cambios en `index.html` (se mantienen el hero, el header y todo el JS anterior):
- `#servicios` → sección **Cómo trabajo** (`.metodo`) sobre tinta. Lleva el flujo n8n `ol.flow#flow` de 5 nodos, que se encienden en secuencia con IntersectionObserver; con movimiento reducido o sin JS se ven todos encendidos. Debajo va «Sin cuotas por cada tarea» con la pila n8n/Easypanel/Hostinger y el CTA «Empieza por el paso 1». Se han quitado las 4 tarjetas de ventajas.
- `#casos` sobre arena: cabecera con los 3 logos (desaparece la franja de logos suelta) y el caso MOTODEST en filas regladas con icono. Los textos del caso no cambian.
- **Biblioteca:** sección `#automatizaciones-destacadas` (la que el kit de n8n esperaba y no existía). Lleva 3 `a.automation-card` en filas, entre `<!-- AUTOMATION_CARDS_START/END -->`. Una card nueva copia la estructura: `span.icon` con svg, `h3`, `p`, `svg.go`.
- **Pie:** fondo tinta con la línea de la cruz. Superficies del navegador: selección invertida en secciones oscuras, `scrollbar-color` y `caret`.
- **Verificado:** capturas a 1440 y 390 sin desbordes. Ojo: Chrome headless no baja de 504 px, así que el móvil se captura dentro de un iframe de 390. El detector solo da avisos aceptados: los nodos con icono son el flujo n8n pedido, arena y fuentes están fijadas, y radios y colores nuevos van al futuro `DESIGN.md`.
- La copia de la home anterior está en git (`master`).

**Objetivo de Manuel (2026-11-05): una web «40/40»,** es decir, la puntuación máxima en `impeccable critique` (10 heurísticas × 4). Hay que hacer el ciclo critique → arreglar → critique en home, blog y biblioteca hasta llegar a 36-40 («Excellent») y apuntar la evolución, que guarda `.impeccable/critique/`. La skill avisa de que un 4 es «excelente de verdad» y que lo normal es 20-32.

**Evolución home:** 19/32 (10:10, antes del rediseño) → **29/40** (14:50, home rediseñada; `.impeccable/critique/2026-11-05T14-50-32Z__index-html.md`). Nueve heurísticas en 3 y la de ayuda en 2. Para subir: P1 ejemplos por sector (hostelería y comercio) + una línea real de Mavimar y Vidal; P1 FAQ de 4 preguntas (precio o presupuesto, plazo, mantenimiento, datos) con respuestas de Manuel; P1 foto real de Manuel; P2 WhatsApp flotante (borde y que no tape); P2 coherencia (MOTODEST, nav «Servicios», WhatsApp del pie sin mensaje, CTA en escritorio, «o llámame», cierre del menú móvil). Además, falta aviso legal y privacidad (LSSI).

**Arreglos tras la crítica de 29/40 (2026-11-05, sin commit):**
- **Respuestas de Manuel (no volver a preguntar):**
  - Presupuesto cerrado antes de empezar, con cuota mensual de mantenimiento.
  - El plazo depende de la carga.
  - Mantenimiento semanal, mínimo dos días por semana.
  - Los datos están en un VPS de Hostinger, donde corre n8n.
  - Titular: Manuel Malia Vidal, NIF 77174426L.
  - Teléfono para llamar: el mismo de WhatsApp.
  - Mavimar y Vidal son «consultoría y asesoría» (proyectos `Contabilidad`, `AdministracionFincas` y `Anonimizador` del kit de n8n).
  - Clientes nuevos que se pueden nombrar: **Pescados Rosados** (facturas de compra → Holded, unas 35 al día, con aprobación previa) y **BarbateHomes** (web, catálogo y panel; enlace a barbatehomes.es).
- **Casos:** cabecera con entradilla (sin franja de logos; el de MOTODEST va encima de su caso) y bloque «Y otros negocios de la zona» con filas de Mavimar y Vidal, Pescados Rosados y BarbateHomes.
- **Sección nueva `#tu-negocio`** sobre tinta, entre Casos y Biblioteca: ejemplos para bar, tienda y asesoría, cada uno con su enlace de WhatsApp con mensaje precargado.
- **Sección nueva `#preguntas`** («Antes de escribirme») tras la biblioteca, con 5 `<details>`.
- **Páginas nuevas `aviso-legal/index.html` y `privacidad/index.html`**, enlazadas desde el pie. Domicilio completo puesto: Avda. del Mar, 108, 3.º C, Barbate (Cádiz). La foto de Manuel queda para más adelante, cuando él la aporte; no hay que volver a pedirla en cada crítica.
- **Coherencia:**
  - El menú dice «Cómo trabajo».
  - MOTODEST va en mayúsculas en todas partes.
  - El WhatsApp del pie lleva mensaje precargado.
  - «¿Prefieres llamar? 611 459 336» bajo los botones del hero.
  - Sin CRM ni chips n8n/Easypanel/Hostinger en la home. El paso 3 se llama «Te dibujo el plan».
- **Navegación:**
  - En escritorio no se esconde.
  - Marca la sección actual (`aria-current`).
  - El botón del menú móvil cambia a «Cerrar», y el menú se cierra al tocar fuera o al hacer scroll.
- **Otros arreglos:**
  - WhatsApp flotante con borde.
  - `text-wrap: pretty` en los párrafos.
  - Fuera el JS `.reveal` que no se usaba.
  - `areaServed` pasa a Provincia de Cádiz.
  - Token `tinta-alzada`.
  - Valores nuevos apuntados en `DESIGN.md` (sección «Home rediseñada»).
- **Verificado:** capturas a 1440 y 390 sin desbordes; detector solo con avisos aceptados (flujo n8n, filas de la biblioteca del kit, falsos positivos de relleno, fuentes y arena del brief).
- **Siguiente:** nueva `critique` de la home (hilo nuevo) para medir la subida. Sigue faltando la foto de Manuel, lo único que queda del P1.

**Re-critique (2026-11-05 15:21): 28/40** (`.impeccable/critique/2026-11-05T15-21-35Z__index-html.md`). Ha bajado un punto respecto al 29, pero no es una comparación exacta: los evaluadores son distintos y este fue más estricto con los arreglos de la tanda anterior. El detector no da ningún problema real; solo hay 4 viudas tipográficas (l.1012, 1021, 1031 y 1058).
- **P1 contacto:** no dice quién contesta ni cuándo, ni qué incluye la primera consulta. Falta el email junto al CTA en escritorio y un texto oculto «(abre WhatsApp)».
- **P1 biblioteca:** «3 proyectos» (la cifra es correcta) choca con los 5 negocios de Casos, y 2 de las 3 filas no son clientes. Reescribir el texto de l.1078.
- **P2:** el titular «Sin cuotas por cada tarea» (l.952) contradice la cuota fija.
- **P2:** el bloque «Y otros negocios» es denso y con jerga, y la FAQ dice «VPS/Hostinger».
- **P3:** la cruz del hero atraviesa el texto.
- **Notas bajas:** H7 Flexibilidad (la navegación no enlaza a «Tu negocio» ni a «Preguntas») y H9 Recuperación de errores (no hay alternativa a wa.me en escritorio).
- **Decisiones de Manuel tras el 28/40 (no volver a preguntar):**
  - Compromiso de respuesta: «Te contesto yo mismo, normalmente el mismo día laborable». La primera consulta es gratis.
  - Biblioteca: se reescribe la entradilla de l.1078 para distinguir los casos de clientes de los flujos propios de malia. Las filas del kit no se tocan.
  - Alcance: todo, de P1 a P3, más los detalles menores y las 4 viudas tipográficas.
- ~~Siguiente: aplicar los arreglos~~ → hecho, ver abajo.

**Arreglos tras el 28/40 (2026-11-05 tarde, sin commit):**
- **Contacto:** bajo los botones del hero, «Te contesto yo mismo, normalmente el mismo día laborable» + qué incluye la primera consulta, y la línea «¿Sin WhatsApp? Llámame al 611 459 336 o mándame un email» (enlaces con zona de 44px). La misma promesa en el pie. Nueva pregunta en la FAQ, la primera: «¿Qué pasa cuando te escribo?».
- **WhatsApp:** los 8 enlaces llevan un texto oculto «(abre WhatsApp)» (`.sr-only`). Los enlaces por sector llevan el icono de WhatsApp en lugar de la flecha, y la entradilla dice que se abre WhatsApp. Quitado el WhatsApp repetido de la lista de contacto del pie.
- **Biblioteca:** entradilla nueva: «11 automatizaciones: las que usa MOTODEST cada día y las que montamos para malia, como el blog que se escribe solo». Sin «3 proyectos». Filas del kit sin tocar.
- **Precio:** el titular pasa a «Precio cerrado, sin pagar por uso». En la FAQ, el precio «depende de lo que haya que montar».
- **Sin jerga:** «mandato de representación/matriculación» → «autorización para matricular»; fuera «asientos» (clientes y sector asesoría) y «VPS/Hostinger» (FAQ). Las filas de «Y otros negocios» son más cortas y llevan el título de cada trabajo en su propia línea, en Space Grotesk.
- **Navegación:** Cómo trabajo · Casos · Tu negocio · Biblioteca · Preguntas · Blog · WhatsApp (todo anclas salvo el blog; fuera «Contacto»). El menú desplegable entra a ≤1080px (antes 900) porque en escritorio no cabían 7 entradas.
- **Polish:** la cruz del hero se abre alrededor del texto con una máscara; el hueco vertical lo ajusta un JS a la altura real del texto. Fuera la coma del H1. Flechas «→» de texto cambiadas por SVG. `text-wrap: pretty` también en los `li` (viudas). En móvil, las marcas de la cruz de «Tu negocio» y del pie van al lateral, como en «Cómo trabajo».
- **Verificado:** capturas a 1440, 1000 y 390 sin desbordes. El detector da 15 avisos, todos ya aceptados: icon-tile del flujo y de las filas, relleno, fuentes y arena.
- **Siguiente (hilo nuevo):** re-critique de la home. Queda pendiente la foto de Manuel.

**Publicado el 2026-11-05 (commit `d307e7d` en `master`, con push):** los arreglos tras el 28/40 y la biblioteca con los clientes.

**Biblioteca con los clientes y sus logos (2026-11-05 tarde). Decisiones de Manuel (no volver a preguntar):**
- Quitar de la home las filas «Blog de malia» y «Vigilancia de marketplace». Siguen en `/automatizaciones`.
- Quitar de «Casos» el bloque «Y otros negocios». Casos se queda con MOTODEST en detalle.
- Crear ya las páginas de la biblioteca de los clientes que no la tenían.
- Usar el logo de Barlovento: **Pescados Rosados = PESCADOS BARLOVENTO, S.L.** En la web sale como «Pescados Barlovento».

**Hecho:**
- **Home `#automatizaciones-destacadas`:** 4 filas `a.automation-card.has-logo` con el logo del cliente en lugar del icono:
  - MOTODEST.
  - Mavimar y Vidal Malia, con los dos logos. Son las dos marcas de la gestoría de Pedro.
  - Pescados Barlovento.
  - BarbateHomes.

  La entradilla dice «19 automatizaciones, 14 de ellas en negocios de la zona». Los marcadores `AUTOMATION_CARDS_START/END` siguen igual: una fila nueva del kit de n8n con `span.icon` sigue funcionando.
- **Logos en `uploads/`:**
  - `mavimar-logo.webp`, recortado sin los sellos OCA.
  - `vidal-malia-logo.webp`.
  - `barlovento-logo.svg`, copiado de `kit-automatizaciones-n8n/pescados-rosados/`.
  - `barbatehomes-logo.webp`.
- **Biblioteca:** 3 páginas de grupo nuevas, hechas a partir de la de MOTODEST, y 8 fichas hechas con `_template.html`. También están en el índice (detrás de MotoDest) y en `sitemap.xml`.
  - `mavimar-vidal-malia`: `-contabilidad-ia`, `-impuestos-informes`, `-administracion-fincas` y `-anonimizador`.
  - `pescados-barlovento`: `-facturas-compra` y `-comprobacion-diaria`.
  - `barbatehomes`: `-web-catalogo` y `-panel-inmuebles`.
- **Textos sacados de los ESTADO de cada proyecto, sin nombres de personas ni CIF.**
  - **Confirmado por Manuel (2026-11-05):** las facturas de Barlovento y el panel de BarbateHomes ya funcionan en real. Los textos de las fichas se quedan como están.
- **Verificado:** capturas a 1440 y 390 de la home, del índice, de un grupo y de una ficha. Las páginas nuevas de la biblioteca arrastran los avisos de la plantilla antigua (tamaños de letra fuera de escala y contraste de las etiquetas), como las 11 que ya existían. Se resolverán con el rediseño de la biblioteca.
- **Pendiente:** contar al kit de n8n (Paso 4 de su skill) que las filas de cliente de la home ahora llevan logo (`.has-logo` + `span.logo`).

**Pendiente del rediseño:**
- Blog: `blog/index.html`, `blog/_template.html` y los 13 posts.
- Biblioteca: `automatizaciones/index.html`, páginas de grupo, `_template.html` y 11 fichas. Todo con el mismo lenguaje y sin tocar los marcadores ni las clases del kit de n8n.
- Después: finish reviewer, reescribir `DESIGN.md` (documenter) y commit/push solo si Manuel lo pide.

**Siguiente paso (histórico):**
1. Confirmar con Manuel la lista de secciones de la home.
2. Escribir el contrato de dirección en el surface brief (`seed:f9eca3b5b7ae3e9d`).
3. Leer `craft-floor.md` y construir.

## 7bis. NUEVO RUMBO: web desde cero (decidido el 2026-11-05, noche; sustituye al rediseño del §7)

A Manuel no le gusta la web actual (la publicada en `d307e7d`) y quiere crearla **desde cero**. Respuestas ya dadas (no volver a preguntar):
- **Alcance:** toda la web, es decir, home, blog y biblioteca. Hay que respetar los marcadores y las clases que usa el kit de n8n para publicar solo (`AUTOMATION_CARDS_*`, `GROUPS_*`, `GROUP_ITEMS_*`, los `_template.html` del blog y de la biblioteca). Revisar ese kit antes de tocar las plantillas.
- **Se conserva:** solo los colores arena `#F2EFE3` y tinta `#13141F`, y el contenido (textos, clientes, casos, FAQ, páginas legales, fichas de la biblioteca).
- **No se conservan:** el vídeo de humo del hero, el logo de semitonos en su uso actual y las tipografías. Antes de quitar o cambiar el logo, preguntar.
- **Lo que no le gusta:** se ve genérica y no transmite IA ni tecnología.
- **Referencias:** ninguna. Claude propone 2-3 direcciones visuales para que elija **antes de programar** (`/impeccable shape` + new-work). Al elegir, reescribir `DESIGN.md` y el surface brief.
- La versión actual queda en git (`d307e7d`) por si hay que recuperar algo.
- **`PRODUCT.md` actualizado el 2026-11-05** a partir de los ESTADO de MOTODEST, Contabilidad (gestoría de Pedro), Fincas, Anonimizador, Pescados Rosados (Barlovento) y BarbateHomes. Ahora recoge el canal WhatsApp, el precio cerrado más la cuota, el principio «la IA prepara, la persona decide», las cifras reales de cada cliente y la regla de privacidad de los clientes. Siguiente paso: `/impeccable shape` en un hilo nuevo.

### 7bis.1 Shape: dos tandas de direcciones descartadas (2026-11-05)

- **Tanda 1** (bocetos `.impeccable/mocks/decision/r5-*.html`, payload `payload-7bis.json`), descartada entera: Plano de líneas (red de metro, cada cliente una línea), Panel de la lonja (LED ámbar sobre tinta) y Caja de ritmos (secuenciador de pasos). En el catálogo también salieron, como descartadas: tren constructivista, cartel de serie B, ASCII, ciudad dormida y telar Jacquard.
- **Tanda 2** (`r6-etiqueta.html`, `r6-mesa-revision.html`), descartada: Etiqueta de trazabilidad (código de barras, ficha por automatización) y Mesa de revisión (factura ↔ datos, «Tú decides»). En el catálogo también salieron, como descartadas: cabina de avión, algorave, identidad cafetería de los 90, libro futurista y papel recortado de Łowicz. Tampoco se eligió el «estándar del sector».
- **Decisión de Manuel:** él mismo elegirá un modelo de la web de Impeccable (impeccable.style, galería o mundos del catálogo). Al retomar, pedirle el enlace o el nombre del modelo, tomarlo como dirección fijada por el usuario (manda sobre el sorteo) y seguir con el brief de shape y el contrato de dirección en `.impeccable/surfaces/index-html.md`.
- Sin imágenes generadas en este equipo: la construcción va por código (sin comps).
- **Elegido por Manuel (2026-11-05, noche):** le gustan 5 modelos de impeccable.style (capturas en el hilo, no guardadas en el repo): Orbitron (detector de partículas, oscuro), Eventide (agujero negro), Lumen Hall (sol interior ámbar), **Suimen (tinta que fluye sobre papel)** y Aurelia (borde de nube iridiscente). Idea común: un fenómeno observado como un instrumento científico (visual vivo grande + titular + ficha de datos en directo). **Manda Suimen**: arena como papel, tinta como única tinta (con sus aguadas), simulación de tinta en canvas en el hero (un documento cae y su tinta se reparte hacia Holded/Odoo/CeConta), nav lateral, fichas de datos con cifras reales. De Orbitron, la ficha de datos; de Aurelia, la línea de tiempo «Qué está pasando». Brief de shape presentado, pendiente de confirmar.
- **Prototipo para verlo antes de decidir** (Manuel no decide sin verlo; 2026-11-05): `.impeccable/mocks/r7-suimen-prototipo.html`, una sola página, fuera de la web real. Contiene: hero estilo Suimen con tinta en vivo (canvas) que va de «Factura que entra» a Holded/CeConta/Odoo/Notion; columna lateral con la hora real y el próximo aviso de Barlovento; margen de cifras reales; «Lo que ya no se hace a mano» (volúmenes por cliente, estilo Orbitron); «Cinco pasos» como selector (estilo Eventide); «Un día normal» (línea de tiempo, estilo Aurelia); casos con selector de cliente (estilo Lumen Hall); «La IA prepara, una persona decide»; contacto sobre tinta. Fuente de prueba: Commissioner. Capturas en `.impeccable/review/r7-*.png`.
- **Pendiente de Manuel:** horas reales de tiempo ahorrado por cliente. Manuel quiere cifras de ahorro, pero PRODUCT.md prohíbe inventarlas; en el prototipo van como «— h · Dato pendiente».

## 7ter. RUMBO ACTUAL: mejorar la web actual con lo aprendido (decidido el 2026-11-05, noche; sustituye al §7bis)

El prototipo Suimen (`r7`) no convenció: **a Manuel le gusta más su web actual** (`d307e7d`: hero con vídeo de humo, Space Grotesk, arena y tinta), pero la ve **muy monótona**. Es una mejora de la web actual, no un rediseño: se conservan su identidad, sus textos y su funcionamiento (y los marcadores del kit de n8n). Respuestas ya dadas (no volver a preguntar):
- **Ideas elegidas de los modelos (las cuatro):**
  1. **Cifras grandes por cliente** (tipo instrumento, Orbitron): ~35 facturas/día Barlovento, 24 empresas Mavimar·Vidal, 6 automatizaciones MOTODEST, 21 inmuebles BarbateHomes; las horas ahorradas como «dato pendiente» hasta que Manuel las dé (no inventarlas).
  2. **Ficha «ahora mismo» en el hero:** hora real y próximo aviso de Barlovento (20:00, L–S).
  3. **Selectores interactivos** para los 5 pasos y para los casos de clientes (en vez de listas fijas).
  4. **Línea de tiempo «Un día normal»** con horas reales.
- **Color:** Manuel quiere **verlo con y sin un acento ámbar** (reservado para lo vivo: ficha «ahora mismo», paso activo, WhatsApp) y decidir después.
- La monotonía también es de ritmo: variar escala, composición y fondos entre secciones, dentro del mismo lenguaje.
- Referencia de cómo quedaron estas piezas: `.impeccable/mocks/r7-suimen-prototipo.html` (traducirlas al estilo de la web actual, no copiar el aspecto Suimen).
- ~~Siguiente paso: `/impeccable bolder index.html`~~ → hecho, ver §7ter.1.

### 7ter.1 Bolder aplicado en `index.html` (2026-11-05 noche, sin commit)

- **Hero:** ficha «Ahora en Barbate» abajo a la izquierda (en móvil, bajo los botones): hora real de Europe/Madrid y «Próxima comprobación de facturas de Pescados Barlovento: hoy/mañana/el lunes a las 20:00». Sin JS solo muestra el horario fijo.
- **Cómo trabajo:** los 5 nodos son pestañas (flechas, Inicio/Fin). El elegido se rellena y su detalle (texto ampliado + «Paso N de 5» + nota) cuelga debajo unido por una línea de 1px. En móvil (≤899px) no hay selector: el flujo vertical enseña el texto de cada paso. El pie (precio + CTA) pasa a 1240px para alinearse con el flujo.
- **Sección nueva `#cifras` «Lo que ya no se hace a mano»** (arena, tras Cómo trabajo): una fila por cliente con la cifra a 76–156px (35 facturas/día, 24 empresas, 6 automatizaciones, 21 inmuebles) y «Tiempo recuperado · Dato pendiente».
- **Sección nueva `#un-dia` «Un día normal»** (tinta): eje horario 08:00–21:00 sobre la línea de la cruz, 5 hitos alternos arriba/abajo; lo pasado se rellena, lo siguiente late y una línea «Ahora · HH:MM» marca la hora real. En móvil, lista vertical. **Texto:** «Las horas son orientativas, salvo la comprobación de las 20:00» (solo las 20:00 está documentada).
- **Casos:** selector de los 4 clientes (marcador = nodo del flujo, relleno en el elegido). MOTODEST conserva su texto; los otros 3 paneles salen de PRODUCT.md, sin jerga ni datos privados. Entradilla: «Elige uno y mira lo que tiene automatizado».
- **Acento ámbar** `#E9A23B` (sobre arena, `#B8741A` solo en marcadores): botones de WhatsApp, ficha «ahora», paso y cliente elegidos, hito siguiente y línea «Ahora». **Conmutador TEMPORAL** abajo a la izquierda («Acento ámbar: sí/no», también `?acento=ambar`): quitar botón + CSS `.acento-toggle` + JS marcado «TEMPORAL» cuando Manuel decida.
- **Verificado:** capturas a 1440 (con y sin acento) y 390 sin desbordes. El detector solo da avisos ya aceptados (fuentes, arena, bandas con gutter) y valores nuevos que hay que apuntar (cifra gigante, radios 5–6px del marcador, hover ámbar `#F0B457`).
- **Barra lateral en escritorio (≥1081px), pedida por Manuel a partir de una captura de una app de transporte («a la izquierda y más innovador»):** panel flotante de tinta de 248px (radio 28px) con logo, navegación como flujo (cada sección es un nodo unido por una línea; lo recorrido queda en arena, el nodo actual en `--vivo` y el tramo que sale de él se llena según lo leído), «Inicio» añadido al menú, píldora de WhatsApp y abajo «Próxima comprobación · Pescados Barlovento» + hora de Barbate. En escritorio la ficha «Ahora» del hero se oculta (su contenido vive en la barra). El contenido y la cruz se desplazan 280px; las bandas siguen a sangre. En ≤1080px sigue la barra superior con menú. El conmutador de acento pasa arriba a la derecha.
- **Hero tipo observatorio (pedido por Manuel con una captura de Eventide, «así pero con mi fondo»):** se mantiene el vídeo de humo. H1 alineado a la izquierda en Space Grotesk 300 (se carga el peso 300). Debajo, el panel «Funcionando ahora» (cliente con 3 datos reales) y 4 botones de cliente (Barlovento, Gestoría, MOTODEST, BarbateHomes). A la derecha (≥1081px) un dial de 24 h en SVG: jornada 08–21, hito de las 20:00, aguja con la hora real, textos en arco «La IA prepara · una persona decide» y «Barbate · 36,19° N · 5,92° O»; la cruz se cruza en su centro. En ≤1080px no hay dial ni cruz en el hero. La ficha «Ahora» del hero se ha eliminado (su contenido vive en la barra y en el panel).
- **Quitado por Manuel (2026-11-05):** el panel «Funcionando ahora» del hero y sus 4 botones de cliente (no le gustó). El hero queda con el texto a la izquierda y el dial a la derecha.
- **Pendiente de Manuel:** (1) con o sin ámbar; (2) horas ahorradas por cliente (sustituyen «Dato pendiente»); (3) horas reales del día de Barlovento y MOTODEST, si quiere quitar «orientativas»; (4) revisar los textos de los paneles de Mavimar, Barlovento y BarbateHomes; (5) commit/push solo cuando lo pida. Después: `/impeccable polish`.

### 7ter.2 SIGUIENTE (hilo nuevo): aplicar un modelo de la galería de Impeccable (decidido el 2026-11-05, noche)

- A Manuel le gusta mucho este diseño y quiere aplicarlo: https://impeccable.style/gallery/?model=gpt-6-sol&niche=01-observability&sample=1fa79279fe619e6e#01-observability (galería de Impeccable, nicho «01 Observability», modelo gpt-6-sol).
- **Al empezar el hilo nuevo:** abrir el enlace (agente web-fetch o captura que aporte Manuel) y describir el modelo. Como en §7bis.1, es una dirección fijada por el usuario: manda sobre el sorteo de new-work. Después, preguntar una sola vez qué se conserva del estado actual (§7ter.1: barra lateral, dial del hero, selectores, cifras, «Un día normal», acento ámbar) y si se aplica a la home o a toda la web.
- Lo que no cambia, salvo que Manuel diga lo contrario: el contenido real y las reglas de PRODUCT.md (no inventar cifras ni citas, privacidad de los clientes), los marcadores del kit de n8n (`AUTOMATION_CARDS_*` y demás) y el vídeo de humo, que Manuel pidió mantener («con mi fondo»).
- El estado actual de `index.html` (sin commit) es la base de partida. La versión publicada sigue en `d307e7d`.

### 7ter.3 Aplicado el modelo «Tortuga» (2026-11-05 noche, sin commit)

- **APROBADO por Manuel (2026-11-06):** «me gusta, quedémonos con ella, solo el landing y el blog». Es la versión definitiva de la home y el blog; `automatizaciones/` y las legales se quedan como están. Lo siguiente es el commit y el push, cuando él lo pida.

- **Modelo:** galería de Impeccable, nicho Observability, gpt-6-sol, muestra `1fa79279fe619e6e` («Tortuga»): plano técnico u hoja de ingeniería. El HTML está en `impeccable.style/gallery/examples/1fa79279fe619e6e/index.html`.
- **Respuestas de Manuel (no volver a preguntar):** solo la **home y el blog**; **quitar la pestaña de automatizaciones** del menú (se ha quitado «Biblioteca»/«Automatizaciones» del menú de la home y del blog; la carpeta `automatizaciones/` y la sección `#automatizaciones-destacadas` de la home se quedan, porque las alimenta n8n); **no conservar nada** del §7ter.1 (barra lateral, dial, selectores, cifras, «Un día normal», ámbar y su conmutador); **sin acento** (solo arena y tinta); **tipografía del modelo:** Barlow Condensed (titulares en mayúsculas), Public Sans (texto) y Roboto Mono (datos y rótulos).
- **Home (`index.html`, reescrita):** cabecera de tinta fija; hero de tinta con el vídeo de humo, H1 condensado a la izquierda y a la derecha una «hoja de plano» con el recorrido real de una factura de Pescados Barlovento (PDF → la IA la lee → una persona aprueba → Holded, con las ramas «Aviso a las 20:00», «Aviso de error» y «Control de stock»), sello «Funciona en real» y selector A/B («Todo lo que hace» / «Cada factura»; en la B, las ramas pasan a discontinuo y se rellena el nodo de la persona). Las uniones se dibujan una vez al cargar. Después: Cómo trabajo (5 pasos en filas regladas + ficha de precio en mono), Casos sobre tinta (4 columnas regladas), Tu negocio (filas), Biblioteca (hoja con filas; los marcadores `AUTOMATION_CARDS_*` están intactos), Preguntas y Contacto de tinta. El WhatsApp flotante solo aparece en ≤1080px.
- **Blog:** hoja de estilos compartida nueva, `blog/blog.css`. `blog/index.html` (hero de tinta con el último post como hoja, cita de la semana, temas, el primer post como hoja grande y el resto en filas con paginación), `blog/_template.html` y los 13 posts se han rehecho con un script que conserva el contenido. Verificado: los 10 marcadores `__…__` de la plantilla, la línea `#posts-grid` con `BLOG_POSTS_*` y el bloque `#quotes-data` siguen idénticos. El CTA de los posts ahora va por WhatsApp (antes era «Agenda una llamada» por email).
- **Copias de seguridad** de la versión anterior (§7ter.1) en `.impeccable/mocks/`: `index-7ter1-respaldo.html`, `blog-index-respaldo.html` y `blog-template-respaldo.html`.
- **Verificado:** capturas a 1440 y 390 de la home, el listado y un post, sin desbordes. Detector: solo quedan avisos aceptados (arena, cuadrícula del plano, `DESIGN.md` antiguo).
- **Revisión final (revisor de Impeccable, veredicto «fix», ya aplicado):** el sector de cada cliente va debajo del nombre (no encima); los pasos llevan «1/5» a la izquierda del título; el post ya no sale dos veces en el blog (la hoja del hero del listado es ahora la cita de la semana y la etiqueta de tema de las tarjetas está oculta); los temas en móvil van en una fila con scroll; el paso a discontinuo de la vista B se anima (fundido entre trazo continuo y discontinuo); el pie del plano lleva `aria-live`. Segunda ronda de capturas hecha. Quedan como ideas, no como fallos: más lenguaje de plano en Cómo trabajo, Casos y la cabecera de los posts (cotas, cartelas, sellos).
- **`DESIGN.md` reescrito** desde la web construida (y `.impeccable/design.json`), por decisión de Manuel.
- **Pendiente:** (1) confirmar la metáfora «La hoja de plano» y los nombres de colores de `DESIGN.md`; (2) que Manuel lo vea en el navegador; (3) commit y push solo cuando lo pida; (4) opcional: llevar el mismo lenguaje a `automatizaciones/` (sus plantillas las usa el kit de n8n).

## 8. Pendiente

- Revisar malia-ai-labs.com en navegador y móvil (vídeo, menú, botón flotante de WhatsApp).
- Comprobar que el próximo post que publique n8n sale con la sombra tintada: los 6 posts del 2026-11 salieron con la plantilla antigua (`rgba(0,0,0,0.18)`) y se corrigieron a mano. Si vuelve a pasar, actualizar la plantilla en el kit de n8n.
- Foto real de Manuel para el hero o el pie (ahora solo hay texto; el «avatar» es el logo de semitonos).
- Testimonios literales de MOTODEST, Mavimar y Vidal; un caso de hostelería cuando exista.
- Opcional: llevar la navbar nueva (WhatsApp + menú móvil) al blog y la biblioteca; toca los `_template.html` que usa el kit de n8n.

> - **2026-11-26 (tarde):** «Tú cuentas el problema» ahora es una conversación de WhatsApp de EJEMPLO (marcada «Ejemplo», aspecto real: cabecera verde, burbujas, checks, PDF del plan) con los 5 pasos; sustituye a la tabla Tú/Yo. Logo de malia recortado (uploads/malia-esfera.*, uploads/malia-wordmark-recorte.*) en menú y pie de home y blog. Pie con degradado suave (smootherstep, 190 px) desde el crema. Blog: menú igual que la home + «Inicio», fondo de humo en el primer bloque, pie nuevo. Todo sin commit.
> - **2026-11-27:** «Tú cuentas el problema» rehecho otra vez: móvil inclinado en 3D (280 px, pantalla de 480 px) con el chat de WhatsApp de ejemplo; 5 botones de pasos a la izquierda y flechas ← → dentro del móvil; avanza solo cada ~5 s al verlo y se para si el usuario toca. Sección compactada. Sin commit.
> - **2026-11-27, cierre del día (todo sin commit):**
>   - **Home:**
>     - frase del hero en primera persona («Monto automatizaciones…»);
>     - «Manuel» enlaza a su LinkedIn (www.linkedin.com/in/manuel-malia-vidal-921778224), que también está en el pie y en el `sameAs` del JSON-LD;
>     - tabla «A mano / Con malia» con 4 filas (Pescados Rosado, Mavimar y Vidal Malia, MOTODEST unida, BarbateHomes con enlace a barbatehomes.es);
>     - cifra destacada «+50 h al mes» de Pescados Rosado, a partir de 1.000 facturas/mes × 3 min estimados, con la estimación dicha en el texto;
>     - sin «Barbate» en los textos visibles (sí en los metadatos SEO);
>     - avatar del chat = brillo en CSS (los puntos no se ven a 42 px).
>   - **Blog:** el CTA de cada artículo y de la plantilla pasa a «Escríbeme por WhatsApp»; LinkedIn en el pie.
>   - **Legales:** cabecera oscura con el menú nuevo y el pie nuevo.
>   - **`uploads/og-image.jpg`:** nueva (humo + titular); la anterior está en `.impeccable/mocks/og-image-anterior.jpg`.
>   - **Detector:** corregidos el contraste y los textos de 10,5 px del chat. Quedan avisos aceptados: marca crema, cinta de logos y puntos de «escribiendo» pedidos por Manuel, y la retícula del diseño original.
>   - **Pendiente:** probar en un móvil real; commit y push cuando Manuel lo pida.> - **2026-11-27:** foto de Manuel (`uploads/manuel.jpg` / `.webp`) en la firma del pie con enlace a LinkedIn. **Biblioteca `automatizaciones/` ELIMINADA** por decisión de Manuel: 27 archivos borrados, 26 URL fuera del sitemap y de robots.txt, y `vercel.json` nuevo que redirige `/automatizaciones` y `/automatizaciones/*` a la home (301). Avisado en el ESTADO del kit de n8n y en el CLAUDE.md del kit. Sin commit.
> - **2026-11-27, revisión Impeccable (crítica 23/32 + auditoría 13/20) y arreglos técnicos:** firma del pie arreglada en móvil (22 páginas); vídeo: `uploads/2-movil.mp4` (290 KB) en móvil, carga al abrir y no se reproduce con «menos movimiento»; `<main>` + «Saltar al contenido» en home y blog; el menú escondido vuelve al usar el teclado; chat con botón «Pausar» y aviso por voz solo de «Paso n de 5»; cinta de logos con botón «Pausar»; sin `<h3>` dentro de botones; favicon ligero (`favicon-64.png` + `apple-touch-icon.png`); logo de 120 px (`malia-esfera-120.*`); sitemap con los 18 posts y `lastmod`; `vercel.json` con caché de un mes para `/uploads`; blog con «menos movimiento» y portadas con carga diferida y proporción fija. «+50 h» cambiado por «1.000 facturas al mes» (dato real). Pendiente para el kit de n8n: portadas propias y meta en español (anotado en su ESTADO). Sin commit.
> - **2026-11-27, doctor + informes + polish:** `doctor` quitó de DESIGN.md la ruta muerta `automatizaciones/` (quedan avisos: DESIGN.md largo → `design-compact`, hook de diseño sin instalar, sidecar `design.json` a refrescar con `document`). Informes guardados en `.impeccable/critique/2026-11-27T18-02-33Z__index-html.md` (23/32) y `.impeccable/audit/2026-11-27T18-02-33Z__project.md` (13/20, antes de los arreglos). Polish: `text-wrap` equilibrado en todas las páginas, píldoras de precio como lista con punto (ya no parecen botones), unidades bajo las cifras de las tarjetas de casos. `concept-seed` y la marca visual de fallos en el navegador NO se ejecutaron (ver hilo). Sin commit.
> - **2026-11-27:** vigilante de diseño de Impeccable instalado (`hooks on` desde la raíz del kit, cableado en `.claude`): a partir de la próxima sesión pasa el detector solo tras cada edición de la web. DESIGN.md resumido por `design-compact` (de 23,6 KB a 7 KB); el original completo está en `.impeccable/design-full.md`.
> - **2026-11-27: PUBLICADO.** Commit `af75d35` en `master` con push (75 archivos). Vercel lo despliega solo.
> - **2026-11-27:** fuentes alojadas en `/fonts/` (Space Grotesk e Inter variables, `fonts/fonts.css`), sin Google Fonts en ninguna página. Privacidad: «no usa cookies de ningún tipo ni guarda información en tu navegador». No hace falta aviso de cookies (sin analítica ni seguimiento). PUBLICADO: `3e7590c`.
> - **2026-11-27: SEO del blog arreglado y PUBLICADO (`f248312`).** 17 posts con título de búsqueda de 60 caracteres como máximo y descripción en español (meta, OG, Twitter y JSON-LD), descripción rota reparada y JSON-LD `Blog` en la portada del blog. Avisado en el kit de n8n.
