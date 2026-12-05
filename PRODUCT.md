# Product

<!-- impeccable:product-schema 1 -->

Última revisión: 2026-12-04 (malia pasa a ser una consultora de IA; antes, 2026-11-05, a partir de los ESTADO de cada proyecto de cliente).

## Platform

web

## Users

Dueños y gerentes de pymes locales de la provincia de Cádiz (Barbate y alrededores): comercios, hostelería, negocios de servicios, gestorías, mayoristas e inmobiliarias. Llevan el negocio ellos mismos, van justos de tiempo y repiten a mano las mismas tareas cada día (facturas, papeleo, altas de clientes, documentos, avisos, actualizar la web). Llegan a la web para entender si la IA les sirve a *ellos* y por dónde empezar y para decidir si hablan con Manuel. No son perfiles técnicos: muchos llevan años trabajando igual y desconfían de lo que suena a "tecnología".

## Product Purpose

Malia es una **consultora de IA para pymes** (decidido por Manuel el 2026-12-04). Ofrece dos servicios, y solo esos dos: **diagnóstico de IA** (ver cómo trabaja el negocio, dónde se pierde el tiempo y qué merece la pena hacer con IA, con un plan por prioridades y presupuesto cerrado de cada mejora) e **implantación** (montar a medida automatizaciones, herramientas y webs sobre los programas del cliente, probarlas con casos reales y mantenerlas). No ofrece formación ni acompañamiento mensual aparte del mantenimiento. Público: el mismo, pymes locales. La web existe para convertir visitas en una primera conversación (consulta inicial gratuita y sin compromiso). Éxito: el visitante escribe por WhatsApp (o llama, o manda un email).

## Positioning

- **Automatizaciones reales, no demos:** una biblioteca pública (`automatizaciones/`) enseña, paso a paso, flujos que ya funcionan en negocios con nombre.
- **Trato directo con Manuel:** quien escucha el problema es quien lo construye y quien lo mantiene; sin comerciales ni intermediarios. Contesta él mismo, normalmente el mismo día laborable.
- **Hecho a medida:** se adapta al programa y al proceso que ya tiene el negocio (Notion, Odoo, Holded, CeConta, su correo…), no se fuerza una herramienta genérica.
- **La IA prepara, una persona decide:** en lo delicado (contabilidad, facturas, datos personales) la IA hace el trabajo pesado y una persona del negocio revisa y aprueba antes de que nada cuente.
- **Precio claro:** presupuesto cerrado antes de empezar y una cuota mensual fija de mantenimiento. No hay licencias que suban con el uso: corre en un servidor privado propio, no en una plataforma que cobra por tarea.
- **Mantenimiento de verdad:** Manuel revisa las automatizaciones al menos dos días por semana y arregla él los fallos.
- **Cercanía local:** está en Barbate y trabaja con negocios de la zona.

## Operating Context

- Canal principal: **WhatsApp** (`wa.me/34611459336`, con mensaje precargado). También teléfono (611 459 336, el mismo número) y email (`manuelmaliaempr@gmail.com`). Instagram `@malia__ai` (desde 2026-12-04; antes `@malialabs_`).
- Proceso en 5 pasos: me escribes → analizo tu negocio (primera consulta gratis) → te doy el plan, por prioridades y con presupuesto cerrado → lo implanto y lo probamos con casos reales → funciona solo, con mantenimiento semanal.
- **El diagnóstico es gratis** (decidido por Manuel, 2026-12-04); sustituye a la «primera consulta gratis» en toda la web. Confirmado por Manuel (2026-12-05) lo que entrega (en la web: tareas por prioridad, qué se puede hacer con lo que ya usa, lo que no merece la pena y presupuesto de cada mejora).
- Tecnología (para contar solo si ayuda, nunca como gancho): n8n autoalojado en un VPS de Hostinger con Easypanel, IA (Claude) para leer documentos, y herramientas locales en el ordenador del cliente cuando los datos no deben salir de allí.
- La biblioteca de automatizaciones y el blog los publica automáticamente el kit de n8n (`IMPORTANTES/kit-automatizaciones-n8n`), que hace commit y push al repo.

## Capabilities and Constraints

- Sitio estático (HTML/CSS/JS, sin framework ni build), repo `ManuelMaliaIA/malia-landing`, desplegado en Vercel; cada push a `master` se publica.
- `automatizaciones/` y `blog/` (incluidos sus `_template.html`) los genera el kit de n8n: no reorganizar carpetas, plantillas, marcadores (`AUTOMATION_CARDS_*`, `GROUPS_*`, `GROUP_ITEMS_*`) ni clases sin actualizar ese kit.
- SEO: `sitemap.xml`, `robots.txt`, metadatos Open Graph; dominio `malia-ai-labs.com`.
- Legal: páginas `/aviso-legal/` y `/privacidad/` (titular Manuel Malia Vidal).
- Idioma: español de España, tuteo.

## Brand Commitments

- Nombre: **malia** (en minúscula en la marca y el wordmark; "Malia" en textos legales). Handle de Instagram: `@malia__ai`.
- Colores de marca que se conservan: arena `#F2EFE3` y tinta `#13141F`.
- Voz: directa, cercana, en primera persona ("Te atiendo yo, Manuel, desde Barbate"), sin jerga técnica ni contable; habla del tiempo perdido y del tiempo recuperado ("Automatiza lo repetitivo…", "Esto no es una demo: ya está funcionando").
- Recursos: wordmark y logo en `uploads/` (`malia-wordmark-blanco`, `logo-inverted`), avatar (`uploads/avatar-round-*`), logos de clientes (`motodest-horizontal.webp`, `mavimar-logo.webp`, `vidal-malia-logo.webp`, `barlovento-logo.svg`, `barbatehomes-logo.webp`). Aún no hay foto real de Manuel.

## Evidence on Hand

Clientes reales que se pueden nombrar, con lo que tienen funcionando (fuente: el ESTADO de cada proyecto en el kit de n8n y en `kit-impeccable/BarbateHomes`):

- **MOTODEST** (concesionario y taller de motos). 6 automatizaciones en producción que conectan Notion (ventas y citas), n8n y Odoo (CRM):
  - Carta de entrega y mandato de representación en PDF, generados con un botón desde la ficha de la venta y archivados en Notion. Si faltan datos, deja un aviso en la ficha y no genera nada.
  - Alta de cada cliente en Odoo al vender una moto o al pedir cita en el taller, comprobando el DNI para no duplicarlo (cientos de citas procesadas).
  - Enlaces de descarga fijos para todos los documentos, también los del sistema antiguo.
  - Revisiones de mantenimiento periódicas con registro de cada sesión.
- **Mavimar Consultores y Vidal Malia** (gestoría y asesoría de Barbate, dos marcas de la misma oficina; fiscal, contable, laboral y administración de fincas):
  - Herramienta de contabilidad en uso diario en la oficina: lee con IA facturas recibidas, nóminas y extractos del banco, propone las cuentas según las normas de la gestoría y genera el fichero que se importa en CeConta. Lleva unas 24 empresas cliente, funciona en varios ordenadores en red y tiene unas 230 pruebas automáticas.
  - Impuestos e informes: cifras de los modelos (IVA, retenciones, resumen anual de trabajadores), pérdidas y ganancias, balance y una auditoría que avisa de descuadres y de diferencias con lo ya presentado.
  - Administración de fincas: saldos y extractos de cada propietario sacados de la contabilidad de la comunidad, y archivo de la documentación de cada comunidad.
  - Anonimizador de PDF: detecta y elimina de verdad nombres, DNI, teléfonos, correos y direcciones (también de los metadatos) antes de usar un documento con IA, todo en el propio ordenador y sin conexión.
- **Pescados Barlovento** (Pescados Barlovento, S.L., mayorista de pescado de Barbate; en el kit el proyecto se llama "Pescados Rosados"). Funciona en real:
  - Facturas de compra leídas con IA y llevadas a Holded: unas 35 al día (1.000-1.100 al mes) de lonjas, pescadores y mayoristas, el 95 % en PDF. Pantalla de revisión con los datos a un lado y el documento al otro; nada entra en la contabilidad sin que una persona lo apruebe.
  - Aviso por Telegram si un día no entra ninguna factura (de lunes a sábado a las 20:00) y aviso de errores.
  - Próximo paso acordado con el cliente: control de stock.
- **BarbateHomes** (inmobiliaria de Barbate, `barbatehomes.es`). Funciona en real:
  - Web y catálogo que se generan solos a partir de la lista de inmuebles (unos 21 anuncios), con ficha por inmueble, dossier, calculadora y WhatsApp con mensaje precargado.
  - Panel en español para que la agencia publique, cambie o retire inmuebles sin tocar código; cada cambio se publica solo.
- **Proyectos propios de malia** (en la biblioteca, no son clientes): el blog que se investiga, redacta y publica solo, y una vigilancia de tendencias de un marketplace con informe semanal.
- **Cifras de la biblioteca:** 19 automatizaciones explicadas paso a paso, 14 de ellas de clientes (MOTODEST 6, Mavimar y Vidal Malia 4, Pescados Barlovento 2, BarbateHomes 2) y 5 propias. Deben coincidir siempre con la biblioteca real.
- **Decidido por Manuel (2026-11-05):** el anonimizador se presenta dentro de Mavimar y Vidal Malia. Su uso real con expedientes municipales no se puede contar, porque no se puede nombrar al ayuntamiento como cliente. Las empresas pesqueras del padre tampoco salen como clientes.
- **No inventar:** no hay testimonios literales todavía (usar solo citas que aporte Manuel, nunca parafrasearlas como cita), ni precios publicados, ni métricas de ahorro en horas o euros, ni prensa. Los volúmenes de arriba (35 facturas al día, 24 empresas, 6 workflows) sí son reales y se pueden usar.
- **Privacidad de los clientes:** no publicar nombres de personas de los clientes, CIF, cuentas, importes contables ni datos de sus clientes finales.

## Product Principles

1. **Enseñar en vez de prometer:** cada afirmación se apoya en una automatización real o en un cliente real con nombre.
2. **Hablar el idioma del dueño de la pyme:** tiempo, errores, clientes y dinero, no herramientas ni tecnicismos.
3. **Cercanía como ventaja:** una persona concreta y local que responde y mantiene, no una plataforma anónima.
4. **La IA trabaja, la persona decide:** en lo delicado, siempre hay una revisión humana antes de que algo cuente.
5. **Lo justo para el negocio:** soluciones a medida, precio cerrado y sin costes que crecen con el uso.
6. **Un solo siguiente paso claro:** todo lleva a la primera consulta gratuita por WhatsApp.
