# Ejercicio final: rediseñar la interfaz de chat de Ele

**Consigna:** aplicar lo que aprendés en Figma y lo que leés en estos apuntes para rediseñar la interfaz de chat de [Ele](https://micaeladesign.github.io/#ele), el chatbot de divulgación de lingüística, y publicarlo como parte del caso en tu portfolio.

Ele ya tiene voz, personalidad y recorrido conversacional definidos. Lo que falta mostrar es **el oficio visual**: cómo se ve y cómo se comporta la interfaz que sostiene esa conversación.

```mermaid
flowchart LR
  A[Wireframe<br/>3 pantallas] --> B[Paleta y<br/>tipografía] --> C[Mini UI kit<br/>componentes y estilos] --> D[Alta fidelidad]
  D --> E[Revisión de<br/>accesibilidad] --> F[Prototipo<br/>clickeable] --> G[Caso en el<br/>portfolio]
```

## Las 3 pantallas

1. **Bienvenida:** Ele se presenta y ofrece 3 a 4 botones para empezar.
2. **Conversación:** una pregunta del usuario, la respuesta de Ele con una tarjeta de contenido y botones para seguir.
3. **Cuando algo falla:** Ele no entendió o el usuario se salió del recorrido. Mensaje de error amable, cómo recuperarse y una salida clara.

## Qué tiene que aplicar

| Decisión | Qué hacer | Tema |
|---|---|---|
| Color | Paleta con regla 60-30-10, un color de acento para las acciones y contraste de texto de al menos 4,5:1 | [1](/teoria/color-y-tipografia/README.md) |
| Tipografía | Una familia, 3 a 4 niveles de jerarquía, buena interlínea en las burbujas | [1](/teoria/color-y-tipografia/README.md) |
| Componentes | Burbuja de Ele, burbuja de usuario, botón de respuesta, tarjeta y campo de texto, con estilos y estados | [2](/teoria/ui-kit-y-sistema-de-diseno/README.md) |
| Patrones | Botones de respuesta rápida como patrón principal; no más de 5 por pantalla | [4](/teoria/patrones-y-leyes-de-ux/README.md) |
| Accesibilidad | Objetivos táctiles de 48 px o más, estados que no dependan solo del color, orden de lectura lógico | [3](/teoria/accesibilidad/README.md) |
| Prototipo | Recorrido clickeable entre las 3 pantallas con disparador, acción y destino | [5](/teoria/prototipo-y-motion/README.md) |
| Voz | Los textos de la interfaz suenan a Ele: curiosa, conocedora y juguetona, sin jerga | [6](/teoria/voz-y-tono/README.md) |

## Entregable en el portfolio

Una sección nueva dentro del caso Ele, "Rediseño de la interfaz", con:

- **Antes y después** de las pantallas.
- **Entre 4 y 6 decisiones justificadas**, de una línea cada una. Ejemplo: "Limité los botones a 4 por pantalla para no saturar la elección (ley de Hick)".
- **Mini UI kit:** los componentes y estilos en una sola lámina.
- **Link al prototipo** de Figma.
- **Una frase sobre el proceso**, por ejemplo cuánto te llevó y qué herramienta usaste.

> Sin números inventados ni resultados que no existan: es un ejercicio de diseño, y así se presenta.

## Criterio de "listo"

- [ ] Las 3 pantallas están en alta fidelidad y se recorren en el prototipo.
- [ ] Cada decisión de la sección se puede explicar con un tema de estos apuntes.
- [ ] Pasó la revisión de contraste y de tamaño táctil.
- [ ] El caso Ele del portfolio lo muestra en español y en inglés.
- [ ] Recién entonces, sumás "Diseño de interfaces (UI)" y "Figma" al CV.
