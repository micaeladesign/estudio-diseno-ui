# Tema 4 · Patrones y leyes de UX

> **Fuente:** clases 4 y 5 del apunte. **Cuándo leerlo:** martes 29/12 (40 minutos).
> **Para qué te sirve:** elegir el patrón correcto para el chat de Ele y justificar tus decisiones con una ley o principio, que es justo lo que hace creíble un caso de portfolio.
> 👉 [Fichas de repaso](/teoria/patrones-y-leyes-de-ux/fichas.md)

## Mapa conceptual

```mermaid
mindmap
  root((Patrones y leyes))
    Patrones de lectura
      F
      Z
      Diagonal
    Patrones de navegación
      Barra, pestañas, menú
      FAB, búsqueda, breadcrumb
    Patrones de interacción
      Alcance del pulgar
      Carrusel, modal
    Leyes de UX
      Hick
      Fitts
      Miller
      Jakob
      Proximidad
      Von Restorff
```

## 1. Qué es un patrón

Un patrón de diseño es una **solución repetible y probada** a un problema común de interfaces. Usarlos ahorra tiempo, da consistencia, mejora la usabilidad y crea un lenguaje común entre diseño y desarrollo.

## 2. Patrones de lectura

Describen cómo las personas recorren una pantalla.

| Patrón | Cómo se recorre |
|---|---|
| **F** | De izquierda a derecha por arriba y después hacia abajo por el lado izquierdo, con movimientos horizontales más cortos |
| **Z** | Arriba de lado a lado, en diagonal y de nuevo de lado a lado por abajo |
| **Diagonal (zig zag)** | De la esquina superior izquierda a la inferior derecha |

**Qué implica para los textos:**

- Textos concisos, de unas 75 palabras como máximo, que vayan al punto.
- Alineados a la izquierda y sin justificar.
- Con jerarquía visual y negrita en las palabras clave.
- En bloques cortos, con subtítulos cada tres párrafos y viñetas o números.
- En el lenguaje de los usuarios, sin tono marketinero y **sin mayúsculas sostenidas**.
- Si hay un error, que explique cuál fue y cómo recuperarse.

> **Lo tuyo:** el ejemplo del apunte es "ups, tu nombre de usuario no coincide con la contraseña, intentá nuevamente" en lugar de "error #589". Es diseño conversacional aplicado a la UI. También sugiere botones con texto propio ("Sí, realizar la compra") en lugar de "continuar" u "ok". Aplicable a los botones de Ele.

## 3. Patrones de navegación

Son las señales de tráfico de una interfaz.

| Patrón | Para qué sirve |
|---|---|
| **Menú de hamburguesa** | Oculta opciones y ahorra espacio en pantallas chicas |
| **Barra de navegación** | Enlaces a las secciones principales |
| **Menú desplegable** | Organiza contenido jerárquico |
| **Pestañas** | Navegar entre secciones relacionadas |
| **Botón flotante (FAB)** | Destaca la acción principal |
| **Búsqueda** | Encontrar contenido específico |
| **Breadcrumb (migas de pan)** | Muestra dónde estás dentro del sitio |

**Cómo elegir:** según el contenido, el espacio disponible, el público y los objetivos de negocio.

## 4. Patrones de interacción en el celular

El pulgar manda: dónde apoyás el dedo define dónde ubicar los elementos.

- **Zona de fácil alcance:** lo importante o frecuente va abajo, donde llega el pulgar. Por eso la navegación suele ir en la parte inferior.
- **Evitar:** acciones críticas en las esquinas superiores, sobre todo en pantallas grandes.
- Adaptar a **orientación vertical y horizontal** y a **distintos tamaños de manos**.
- Patrones comunes: barra de búsqueda, carrusel (elementos que se desplazan) y modal (ventana emergente con información adicional).

## 5. Leyes de UX

Son principios y heurísticas de psicología aplicados al diseño.

| Ley | En una frase | Para Ele |
|---|---|---|
| **Hick** | Más opciones y complejidad, más cuesta decidir | Pocos botones por pantalla, procesos largos en etapas |
| **Fitts** | El tiempo para llegar a un objetivo depende de su distancia y tamaño | Botones grandes y cerca del pulgar |
| **Miller** | Recordamos unos 7 elementos a la vez, con margen de 2 | Agrupar la información en bloques chicos |
| **Jakob** | Los usuarios prefieren lo que ya conocen | Usar patrones de chat familiares (burbujas, botones de respuesta) |
| **Proximidad** | Lo cercano se percibe como relacionado | Agrupar la tarjeta con sus botones |
| **Von Restorff** | Lo diferente es lo que se recuerda | Destacar la acción principal con el color de acento |
| **Pregnancia** | Percibimos primero las formas simples | Íconos con formas simples |
| **Tesler** | La complejidad no desaparece, solo se traslada | Repartir pasos en vez de intentar eliminarlos |
| **Posición serial** | Se recuerda mejor lo primero y lo último | Poner lo clave al principio o al final de una lista |
| **Zeigarnik** | Lo interrumpido se recuerda más | Mostrar progreso para animar a terminar |
| **Parkinson** | El trabajo se expande hasta ocupar el tiempo disponible | Tareas rápidas y con poco margen de demora |
| **Pareto** | Pocas causas generan la mayoría de los efectos | Enfocarte en el 20% que más aporta |

## Aplicalo en el ejercicio

- Dejá **3 o 4 botones** de respuesta rápida por pantalla (Hick) y ponelos en la zona del pulgar (Fitts).
- Agrupá la tarjeta de contenido con sus acciones (proximidad).
- Usá el patrón de chat que ya conocen todas las personas (Jakob).
- Marcá el botón principal con el acento (Von Restorff).
- Escribí en el portfolio **una línea por decisión**, nombrando la ley que la respalda.

## Preguntas para reflexionar

- Al usar un sistema como Material Design, ¿cuánto romperías sus reglas para tener identidad propia?
- ¿Qué ley de UX explica por qué una persona abandona un chat con demasiadas opciones?
