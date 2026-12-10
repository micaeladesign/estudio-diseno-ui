# Cómo usar este repo

## Para estudiar

1. **Seguí el [plan](/plan.md):** dice qué hacer cada día.
2. **Leé el resumen** del tema (el `README.md` de su carpeta). Los diagramas son el mapa para ubicarte.
3. **Hacé las fichas** (`fichas.md`): respondé en voz alta antes de abrir la respuesta. Las que no te salgan, repetilas al día siguiente.
4. **Aplicá el mismo día** lo que leíste en el [ejercicio final](/ejercicio.md).
5. **Tildá el [checklist](/checklist.md)** a medida que avanzás.

## El checklist en el sitio

Las casillas se pueden tildar directamente en la versión web y el avance queda guardado **en el navegador que uses**. Si cambiás de compu o borrás los datos del navegador, se pierde. Si querés que quede guardado de forma permanente, cambiá `- [ ]` por `- [x]` en `checklist.md` desde GitHub (lápiz ✏️, y "Commit changes"). El sitio se actualiza solo en uno o dos minutos.

## Qué dejé afuera del apunte original y por qué

El apunte tiene 16 clases y más de 300 páginas. Esta versión se queda con lo que te suma para un perfil que ya domina UX y diseño conversacional:

- **Intro a UI/UX, Design Thinking y pruebas de usabilidad:** ya lo hacés en tu trabajo.
- **Wireframes, grillas y primeros pasos en Figma:** los cubre el curso Figma Design for beginners.
- **Reporte UX avanzado, logo y mockups:** no aportan al objetivo de las próximas semanas.

Si más adelante querés profundizar, el apunte completo sigue en la carpeta del proyecto.

## Agregar un tema nuevo

1. Creá una carpeta dentro de `teoria/` con un `README.md` (resumen) y un `fichas.md`.
2. Usá como modelo el [tema 1](/teoria/color-y-tipografia/README.md): mapa, secciones con una idea fuerza, preguntas de repaso.
3. Sumalo a [`_sidebar.md`](https://github.com/micaeladesign/estudio-diseno-ui/blob/main/_sidebar.md), al [checklist](/checklist.md) y a la tabla de avance del [inicio](/).

Las fichas usan este formato:

```html
<details>
<summary>¿Pregunta?</summary>

Respuesta.

</details>
```

## Diagramas

Están escritos en [Mermaid](https://mermaid.js.org/) y el sitio los dibuja solos. Para probar uno antes de guardarlo: [mermaid.live](https://mermaid.live/). En el sitio, la lupa 🔍 los abre en grande.

## Ver el sitio en tu compu

Desde la carpeta del repo: `npx docsify-cli serve .` y abrí `http://localhost:3000`.
