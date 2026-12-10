# Tema 1 · Color y tipografía

> **Fuente:** clase 8 del apunte. **Cuándo leerlo:** lunes 28/12 (30 a 40 minutos).
> **Para qué te sirve:** son las primeras decisiones del [ejercicio final](/ejercicio.md): paleta, escala de texto y contraste.
> 👉 [Fichas de repaso](/teoria/color-y-tipografia/fichas.md)

## Mapa conceptual

```mermaid
mindmap
  root((Color y tipografía))
    Color
      Rol: emoción, jerarquía, accesibilidad
      Hue, saturación y value
      Regla 60-30-10
      Contraste 4,5 a 1
    Tipografía
      Fuente, tamaño, peso, espaciado, color
      Jerarquía
      Legibilidad
    Sistema
      Átomos
      Tokens de diseño
```

## 1. Los átomos de un sistema de diseño

La clase parte de una idea: los colores y estilos de texto que elegís al principio **no son una decisión solo estética**. Son los *átomos* del sistema (lo más simple), y más adelante se convierten en **tokens de diseño**. Con esos átomos se arman *moléculas* (un botón) y *organismos* (una tarjeta). Si los átomos están bien definidos, el resto sale más rápido y más coherente.

> **Idea fuerza:** elegí color y tipografía como si fueran reglas del sistema, no como gusto del momento.

## 2. Color en UI

El color cumple tres roles:

- **Emoción:** el azul transmite calma y confianza, el rojo urgencia o peligro. Cambia según la cultura y el contexto.
- **Jerarquía:** guía la atención hacia lo importante, como el botón principal.
- **Accesibilidad:** una buena paleta se puede leer y usar con baja visión o daltonismo.

Para armar una paleta, preguntate cuál es el objetivo de la interfaz, quién la usa, si hay suficiente contraste y si cumple las pautas de accesibilidad.

### Las tres propiedades del color

| Propiedad | Qué es | Ejemplo |
|---|---|---|
| **Hue** (tono) | El color en sí, sin variación de luz | Azul, amarillo, rojo |
| **Saturación** | La intensidad: más saturado es más vivo, menos saturado es más opaco | Desaturado del todo da gris |
| **Value** (valor) | Cuánta luz u oscuridad tiene | 100% es blanco, 0% es negro |

### Regla 60-30-10

Viene del diseño de interiores y reparte la paleta así:

| Parte | Rol | Ejemplo en una app de lectura |
|---|---|---|
| **60%** | Color dominante: neutro, define el tono general | Blanco de fondo |
| **30%** | Color secundario: complementa y da contraste | Gris claro en menús |
| **10%** | Acento: destaca lo importante | Azul oscuro en botones y títulos |

Es una guía y no una ley: la ajustás según el diseño.

### Color y Material Design

Material usa un color **primario** y uno **secundario** para la identidad, un **acento** para resaltar, colores de **superficie** para dar profundidad y un color de **texto** que contraste con el fondo.

## 3. Accesibilidad del color

- Tiene que haber **contraste suficiente** entre texto y fondo. Las pautas WCAG fijan los mínimos (ver [accesibilidad](/teoria/accesibilidad/README.md)).
- Usá una **paleta limitada** y evitá pares difíciles para el daltonismo, como rojo y verde o azul y amarillo.
- Probá el diseño en **distintos dispositivos y luces**, y con generadores y verificadores de contraste.

## 4. Tipografía

Una buena tipografía mejora la legibilidad, la jerarquía, la identidad de marca y la accesibilidad.

| Elemento | Qué controla |
|---|---|
| Fuente | El tipo de letra: serif, sans-serif, script, display |
| Tamaño | Legibilidad y jerarquía |
| Peso | El grosor: light, regular, bold |
| Espaciado | Entre letras (*tracking*) y entre líneas (*leading*) |
| Color | Contraste con el fondo |

**Cinco principios:** claridad antes que estética, coherencia (pocas fuentes), jerarquía (tamaños y pesos distintos), contraste y adaptabilidad a distintas pantallas.

**Buenas prácticas:** títulos más grandes, fuentes claras para el cuerpo de texto, botones de acción con mayor tamaño y color contrastante, y un texto más chico y discreto para el microcopy.

### Tipografía en Material Design

Prioriza fuentes sans-serif pensadas para pantalla, como **Roboto**; usa distintos pesos y tamaños para la jerarquía; recomienda **espaciado generoso entre líneas** y alto contraste; y permite personalizar sin salirse de las reglas del sistema.

## 5. Jerarquía y legibilidad

Son pilares que trabajan juntos: la jerarquía le dice al usuario por dónde ir y la legibilidad hace que pueda leer cómodo. Un equilibrio entre ambas guía a la persona a través de la interfaz de forma intuitiva.

## Aplicalo en el ejercicio

- Definí una paleta 60-30-10 con un solo color de acento.
- Chequeá el contraste de cada par texto-fondo: 4,5:1 como mínimo.
- Elegí una familia tipográfica y fijá una escala de 3 o 4 niveles.
- Guardalo todo como **estilos de Figma** (color y texto), no como valores sueltos.

## Preguntas para reflexionar

- ¿Qué color de acento le queda bien a Ele sin parecer un bot corporativo?
- ¿Qué par de colores de tu portfolio no pasaría un chequeo de contraste?
