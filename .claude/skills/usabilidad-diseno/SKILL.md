---
name: usabilidad-diseno
description: Revisa y mejora la usabilidad, el diseño visual y la accesibilidad de prototipos (dashboards o cuadros de mando en HTML, apps, artefactos) antes de pasarlos al equipo de desarrollo. Úsalo cuando el usuario pida "revisa la usabilidad", "mejora el diseño", "audita este dashboard", "prepara el prototipo para entregar" o cuando se vaya a construir una interfaz nueva y haya que decidir su dirección de diseño.
---

# Usabilidad y diseño de prototipos

Skill propio para prototipos que el usuario crea y luego entrega a un equipo de desarrollo.
El objetivo es doble: que el prototipo sea claro y usable, y que el equipo reciba una entrega
fácil de entender y llevar a producción.

El usuario no programa: explica los hallazgos en lenguaje llano, sin jerga, y arregla
directamente lo que pueda arreglar. Responde en español.

## Modo 1: Dirección de diseño (antes de construir)

Antes de escribir código, fija por escrito (máx. 6 líneas):

1. **Objetivo**: qué trabajo resuelve la interfaz.
2. **Usuario**: quién la usa, con qué frecuencia y qué necesita ver primero.
3. **Tono**: sobrio y denso (herramientas de operaciones), editorial, divulgativo, etc.
   Un dashboard de uso diario debe ser tranquilo y escaneable, no una landing llamativa.
4. **Acción principal**: lo más importante que debe poder hacer el usuario.
5. **Pantallas/dispositivos**: escritorio, móvil, pantalla grande.
6. **Restricciones**: sistema de diseño de la empresa, marca, tecnologías.

Si el equipo de desarrollo ya tiene sistema de diseño, úsalo (colores, tipografías,
componentes) en lugar de inventar uno.

## Modo 2: Auditoría (sobre un prototipo existente)

Puntúa de 0 a 10 cada dimensión, con ejemplos concretos y el arreglo propuesto:

| # | Dimensión | Qué mirar |
|---|---|---|
| 1 | Jerarquía visual | Lo importante se ve primero; títulos > subtítulos > texto |
| 2 | Escaneabilidad | Se entiende en 5 segundos; KPIs clave arriba |
| 3 | Claridad del contenido | Etiquetas comprensibles, unidades, fechas y periodos visibles |
| 4 | Gráficos y datos | Tipo de gráfico adecuado, ejes rotulados, sin adornos engañosos |
| 5 | Navegación y flujo | Pocos clics para la acción principal; el usuario sabe dónde está |
| 6 | Feedback y estados | Ver "Estados" más abajo |
| 7 | Coherencia | Colores, espaciados y componentes similares se ven iguales |
| 8 | Responsive | Funciona en móvil y pantalla grande sin desbordes |
| 9 | Accesibilidad | Ver "Accesibilidad" más abajo |
| 10 | Pulido | Hover, foco, transiciones útiles, sin animaciones gratuitas |

Termina con: puntuación media, **los 3 problemas más graves** y qué se ha corregido.

### Estados que todo prototipo debe cubrir

Para cada pantalla con datos, comprueba (o marca como "no probado"):

- **Cargando**: estructura estable y señal de progreso.
- **Vacío**: explica por qué no hay datos y qué hacer.
- **Error**: mensaje concreto y forma de recuperarse.
- **Parcial**: muestra lo disponible e indica qué falta.
- **Éxito**: confirma la acción y dice qué viene después.
- **Sin permiso**: explica el límite de acceso y a quién pedirlo.

## Accesibilidad mínima (WCAG 2.2 nivel AA)

- Contraste de texto **4,5:1** (3:1 para texto grande e iconos/controles).
- Elementos clicables de al menos **24×24 px**.
- Todo se puede usar con teclado y el foco se ve claro.
- Los iconos que actúan como botón tienen etiqueta; las imágenes tienen texto alternativo.
- No usar solo el color para transmitir información (añadir icono o texto).
- Formularios: cada campo con su `<label>`, errores específicos enlazados al campo.
- Usar elementos HTML nativos (`<button>`, `<a>`, `<table>`) antes que `<div>` con clic.
- La página sigue funcionando con zoom al 200–400 %.

## Patrones de "diseño genérico de IA" que hay que evitar

Degradados morado-azul por todas partes, tarjetas dentro de tarjetas, efecto cristal sin
motivo, esquinas redondeadas en todo, animaciones al hacer scroll, cabecera gigante con
texto centrado, tipografía sin personalidad, paleta de un solo color. En un dashboard,
lo primero que se ve debe ser el dato, no la decoración.

## Verificación visual

Siempre que sea posible, **no te fíes solo de leer el código**: abre el HTML en el navegador
(Playwright/Chromium están disponibles), haz capturas en escritorio (1440 px) y móvil
(390 px), y comprueba que no hay textos cortados, solapes ni desbordes. Si no se puede
comprobar, dilo claramente en el informe.

## Entrega al equipo de desarrollo

Al terminar, deja una nota breve de traspaso con:

1. **Qué hace** el prototipo y para quién (3 líneas).
2. **Decisiones de diseño** y su motivo (colores, tipografías, espaciados como variables CSS).
3. **Estados cubiertos** y cuáles no se han probado.
4. **Datos**: cuáles son reales y cuáles de ejemplo; de dónde deberían venir.
5. **Pendiente para producción**: lo que el prototipo simula (login, API, permisos) y
   desarrollo tiene que implementar.
6. **Resultado de la auditoría** (puntuación y problemas abiertos).

## Piezas de ECC que complementan este skill (si el plugin `ecc@ecc` está activo)

- `/ecc:design-system` — extrae el sistema de diseño de un prototipo (`DESIGN.md` + tokens) y detecta "diseño genérico de IA".
- `accessibility` y `frontend-a11y` — detalle técnico de accesibilidad (ARIA, foco, teclado).
- `frontend-design-direction` — criterio de diseño para interfaces de producción.
- `dashboard-builder` — construcción de cuadros de mando.
- `/ecc:plan-prd` — documento de requisitos para acompañar la entrega.
