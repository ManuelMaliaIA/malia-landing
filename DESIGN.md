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
    fontSize: "clamp(32px, 4.2vw, 60px)"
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
  title-lg:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(24px, 2.2vw, 30px)"
    fontWeight: 700
    lineHeight: 1.15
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

<!-- impeccable:design-map -->
Name: malia
Colors: primary: noche #13141F; neutral: crema #F2EFE3; scoped: wa-verde #008069; primary: noche-profunda #0A0A16; primary: noche-alzada #2A2C3D; primary: noche-tarjeta #1D1F2E (+18 more in the sidecar)
Fonts: Space Grotesk (cierre, display, figure-lg, figure, figure-sm, headline, title, title-sm, title-xs); Inter (body-hero, body-lead, body, body-sm, small, note, nav, button)
Spacing: chip-gap 8px, card-gap 14px, grid-gap 20px, column-gap 28px, section-y clamp(28px, 3vw, 44px), section-y-md clamp(48px, 5vw, 72px), footer-top clamp(160px, 13vw, 190px), section-x 6% (+1 more in the frontmatter)
Radius: focus 4px, paso 12px, card 20px, pantalla 34px, movil 46px, pill 100px
North Star: "La noche con humo"
Elevation:
- Móvil: inset 0 0 0 2px rgba(242,239,227,0.08), 30px 40px 60px -24px rgba(19,20,31,0.55), 8px 12px 24px -10px rgba(19,20,31,0.35)
- Burbuja de chat: 0 1px 0.5px rgba(11,20,26,0.13)
- Botón claro en hover: 0 10px 24px -8px rgba(0,0,0,0.5)
- Botón oscuro en hover: 0 10px 24px -10px rgba(19,20,31,0.55)
Don't:
- Don't volver a «Tortuga»: nada de Barlow Condensed, Roboto Mono, esquinas rectas ni hojas de plano.
- Don't añadir un color de acento ni bordes de color; destacar con tamaño, peso o contraste noche/crema.
- Don't sacar el verde de WhatsApp (#008069) ni la pila de fuentes del sistema fuera de la maqueta del móvil.
- Don't poner antetítulos (kickers) sobre los titulares de sección.
- Don't usar logos de herramientas (n8n, Easypanel, Hostinger) como prueba o gancho.
- Don't sustituir el vídeo de humo, la esfera de puntos ni el wordmark en minúscula.
- Don't inclinar ni dar sombra de objeto a ninguna tarjeta: el móvil es el único objeto con volumen.
Do:
- Do construir cada superficie con noche (#13141F / #0A0A16) o crema/papel (#F2EFE3 / #FAF8F1), y dejar que el color lo pongan los logos de clientes.
- Do usar Space Grotesk 700 para titulares y cifras, con tracción negativa (−0.02em a −0.04em), e Inter para todo el texto corrido.
- Do dar forma de píldora (100px) a botones y chips, y 20px a las tarjetas.
- Do separar filas y columnas con filetes de 1px, y poner la retícula de 96px en las secciones de noche.
- (+5 more)
Map: index.html
Map: uploads/2.mp4
Map: blog/
Map: blog/index.html
Map: blog/_template.html
Full: .impeccable/design-full.md (read a section when you need its detail)
