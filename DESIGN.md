---
name: Hector Reyes Portfolio
colors:
  primary: "#ff0844"
  on-primary: "#fbfbfb"
  primary-dark: "#ff3869"
  
  background: "#fbfbfb"
  surface: "#efefef"
  on-surface: "#1e1e29"
  
  background-dark: "#121218"
  surface-dark: "#1e1e29"
  on-surface-dark: "#fbfbfb"
  
  text-secondary: "#484753"
  text-secondary-dark: "#a6a6b5"
  
  border: "#a6a6b5"
  border-dark: "#484753"
  
  accent: "#6b42df"
  accent-light: "#987aef"

typography:
  display:
    fontFamily: Eudoxus Sans
    fontSize: 48px
    fontWeight: 800
    lineHeight: 1.2
  headline-lg:
    fontFamily: Eudoxus Sans
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.3
  body-md:
    fontFamily: Eudoxus Sans
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Eudoxus Sans
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4

rounded:
  full: 24px
  md: 12px

spacing:
  base: 8px
  container: 24px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
  button-primary-hover:
    backgroundColor: "#ff3869"
  button-secondary:
    backgroundColor: "{colors.on-surface}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-md}"
    rounded: "{rounded.full}"
    padding: "12px 24px"
---

# Design System: Portfolio Hector Reyes

Este documento define el lenguaje visual y el sistema de diseño para el portafolio personal de Hector Reyes, construido con Astro. El sistema prioriza la legibilidad, el dinamismo visual a través de gradientes y una experiencia coherente entre modos claro y oscuro.

## Propósito
El diseño busca transmitir profesionalismo, atención al detalle y un enfoque en "Product Engineering". Utiliza una estética moderna con bordes redondeados y tipografía geométrica para crear una interfaz amigable pero técnica.

## Colores
El sistema utiliza una paleta vibrante centrada en el color `primary` (#ff0844). Se emplean gradientes lineales de 45 grados para elementos destacados.

- **Primario:** Utilizado para llamadas a la acción (CTAs) y acentos clave.
- **Superficies:** Fondos limpios en modo claro y profundos en modo oscuro para reducir la fatiga visual.
- **Gradientes:** Mezclas de Rojo a Naranja y Púrpura para dar profundidad y dinamismo.

## Tipografía
**Eudoxus Sans** es la fuente única del sistema. Es una sans-serif geométrica que ofrece excelente legibilidad tanto en títulos grandes como en cuerpo de texto.

- **Display:** Para títulos de secciones principales.
- **Body:** Para descripciones y contenido de blog, optimizado para lectura larga.

## Componentes

### Botones
Los botones utilizan una forma de "cápsula" (`rounded-full`) para un look moderno y suave.
- **Main:** Fondo sólido con el color primario.
- **Border:** Fondo transparente o neutro con borde del color de énfasis.

### Tarjetas
Las tarjetas de proyectos y servicios utilizan bordes redondeados (`rounded-md`) y transiciones sutiles en hover para indicar interactividad.

## Layout
El sistema de espaciado se basa en una escala de 8px.
- Los contenedores mantienen un padding lateral de `24px` en móvil para asegurar que el contenido no toque los bordes físicos de la pantalla.
- Se utiliza un sistema de grid flexible que se adapta de 1 a 3 columnas según el tamaño de pantalla.

## Do's and Don'ts
- **DO:** Usar el gradiente principal para elementos de alta jerarquía.
- **DO:** Mantener el contraste alto entre el texto y el fondo (WCAG AA).
- **DO:** Utilizar `rounded-full` para todos los botones.
- **DON'T:** Mezclar más de dos pesos de fuente en un mismo bloque de contenido.
- **DON'T:** Usar sombras pesadas; preferir bordes sutiles o cambios de color de superficie.
- **DON'T:** Modificar la escala de redondeado de las tarjetas de forma inconsistente.
