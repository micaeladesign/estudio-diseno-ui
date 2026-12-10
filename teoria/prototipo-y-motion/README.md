# Tema 5 · Prototipo y motion

> **Fuente:** clases 6 y 13 del apunte. **Cuándo leerlo:** lectura rápida, entre el 30/12 y el 5/1 (20 a 30 minutos).
> **Para qué te sirve:** el último paso del [ejercicio final](/ejercicio.md): un prototipo clickeable en Figma.
> 👉 [Fichas de repaso](/teoria/prototipo-y-motion/fichas.md)

## Mapa conceptual

```mermaid
mindmap
  root((Prototipo y motion))
    Prototipo funcional
      Wireframe de fidelidad media
      Modelo interactivo
      Disparador, acción, destino
    Gestos
      Tap, swipe, drag, pinch
      Reglas de Material
    Motion
      Orienta y da feedback
      12 principios
      Microinteracciones
```

## 1. De wireframe a prototipo funcional

- **Wireframe de fidelidad media:** está entre el boceto y el diseño final. Tiene elementos de diseño, espaciado, alineación y tipografía básica, pero todavía sin imágenes ni iconos definitivos, y con colores en escala de grises.
- **Modelo interactivo:** un wireframe que permite simular la interacción. Es como la maqueta de una casa, pero digital: podés tocar botones, llenar formularios y navegar entre pantallas.
- **Prototipo funcional:** una representación interactiva que simula la experiencia final. A diferencia de un wireframe o un mockup (estáticos), la persona puede interactuar con él.

**Por qué importan:** permiten validar temprano antes de invertir en desarrollo, comunican mejor con desarrolladores y clientes, y ayudan a decidir comparando alternativas.

## 2. Cómo se arma una interacción en Figma

Cada interacción tiene tres piezas:

```mermaid
flowchart LR
  T[Disparador<br/>qué hace la persona] --> A[Acción<br/>qué pasa] --> D[Destino<br/>a dónde va]
```

Ejemplo para Ele: **al tocar** (disparador) un botón de respuesta, **navegar a** (acción) la pantalla de la respuesta (destino).

## 3. Gestos

Los gestos son acciones físicas sobre la pantalla táctil. Los básicos: **tap**, **double tap** (zoom), **long press** (opciones extra), **scroll y pan**, **swipe** (deslizar), **drag** (arrastrar para mover), **pinch** (pellizcar para zoom) y **rotate**.

**Reglas de Material para gestos:**

1. Usá los gestos estándar por defecto.
2. No los uses para acciones que no son las esperadas.
3. No interfieras con los comandos del sistema.
4. Ajustá la animación al movimiento del dedo.
5. Hacé visibles los gestos, por ejemplo con una flecha para tirar.
6. Mostrá el resultado antes de que termine la acción.
7. Que la dirección de la animación coincida con la del gesto.

## 4. Motion en la interfaz

El movimiento sirve para **orientar, dar feedback sobre el estado de una acción y poner el foco** en lo importante. Evita que la persona se pregunte qué pasó o en qué pantalla está.

- **Doce principios de motion** (Issara Willenskomer): easing, offset y delay, parenting, transformación, cambio de valor, máscara, overlay, clonación, obscuración, parallax, dimensionalidad y dolly y zoom. Se inspiran en los doce principios de animación de Disney.
- **Anatomía de una transición:** los elementos pueden ser persistentes (cambian de forma), salientes (se difuminan), entrantes (aparecen desde una difuminación) o estáticos.
- **Microinteracciones:** detalles sutiles que comunican el estado de un producto, con un disparador, unas condiciones y un feedback. Mostrar un estado, prevenir errores y dar una respuesta visual inmediata son sus ventajas.

**Reglas para microinteracciones:** tené un objetivo claro, no abuses, usá movimientos naturales y que no distraigan de la tarea.

## Aplicalo en el ejercicio

- Conectá las 3 pantallas con un recorrido clickeable: bienvenida, respuesta, error y vuelta.
- Sumá una sola microinteracción útil, por ejemplo una animación sutil cuando Ele "escribe" o cuando se presiona un botón.
- No animes de más: con el prototipo básico alcanza para el portfolio.

## Preguntas para reflexionar

- ¿Qué momento de la conversación con Ele necesita feedback visual para no dejar a la persona en duda?
