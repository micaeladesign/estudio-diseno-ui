# Tema 2 · UI kit y sistema de diseño

> **Fuente:** clases 11 y 16 del apunte. **Cuándo leerlo:** martes 29/12 (30 a 40 minutos).
> **Para qué te sirve:** armar el mini UI kit del [ejercicio final](/ejercicio.md) y hablar de sistemas de diseño en entrevistas.
> 👉 [Fichas de repaso](/teoria/ui-kit-y-sistema-de-diseno/fichas.md)

## Mapa conceptual

```mermaid
mindmap
  root((UI y sistemas))
    UI kit
      Estilos
      Componentes
      Iconos
      Grillas
      Guía de estilo
    Sistema de diseño
      Principios
      Componentes
      Patrones
      Documentación
      Vive y evoluciona
    Alta fidelidad
      Coherencia visual
      Prototipo final
```

## 1. UI kit

Un **UI kit** es un conjunto de elementos gráficos y componentes ya diseñados para armar interfaces coherentes. Es la caja de herramientas del diseñador. Suele ser específico de una plataforma: uno para iOS sigue las guías de Apple y uno para Android sigue Material Design.

### Qué contiene

| Parte | Ejemplos |
|---|---|
| **Estilos** | Paletas de color, tipografías, espaciado, sombras |
| **Componentes** | Botones, inputs, tarjetas, menús |
| **Iconos** | Un set coherente para toda la interfaz |
| **Ilustraciones y formas** | Mapas, gráficos, figuras decorativas |
| **Grillas y columnas** | Cantidad de columnas, márgenes, calles |
| **Guía de estilo** | Documento que explica cómo usar todo lo anterior |

### Ventajas y desventajas

| Ventajas | Desventajas |
|---|---|
| Coherencia visual | Puede limitar la creatividad |
| Ahorra tiempo de diseño y de desarrollo | Puede traer más componentes de los necesarios |
| Facilita la colaboración con desarrollo | Si no se personaliza, todo se ve genérico |
| Escala y se mantiene: un cambio se aplica a todo | Puede tener problemas de compatibilidad o rendimiento |

### En Figma

- Los **estilos** (color, texto, grilla, efectos) se crean seleccionando el elemento y usando el ícono de estilo.
- Las **librerías** son archivos que comparten componentes y estilos entre proyectos y equipos. Se pueden usar de forma privada.

## 2. Alta fidelidad

Un wireframe o prototipo de **alta fidelidad** simula la experiencia final: ya tiene color, tipografía, imágenes e iconos definitivos. Sirve para validar el aspecto real, comunicarlo a desarrollo y mostrarlo a quien decide.

## 3. UI kit vs. sistema de diseño

```mermaid
flowchart LR
  A[Átomos<br/>color, texto] --> B[Moléculas<br/>botón, campo] --> C[Organismos<br/>tarjeta, chat]
  C --> D[UI kit]
  D --> E[Sistema de diseño<br/>principios + patrones +<br/>documentación]
```

| | UI kit | Sistema de diseño |
|---|---|---|
| **Alcance** | Una colección de elementos visuales | Filosofía, principios, guías, componentes y documentación |
| **Objetivo** | Rapidez y eficiencia al diseñar | Consistencia y escalabilidad a largo plazo |
| **Naturaleza** | Más estático, a veces para un solo proyecto | Vivo: evoluciona con la marca |
| **Inversión** | Menor al inicio | Alta, con beneficios a largo plazo |

> **Idea fuerza:** un UI kit es el punto de partida; un sistema de diseño es el libro de reglas completo del equipo.

### Qué incluye un sistema de diseño

Guía de estilo (color, tipografía, espaciado, logos), biblioteca de componentes, patrones de diseño (navegación, compra, presentación de información), principios que guían las decisiones (simplicidad, accesibilidad) y documentación con ejemplos de uso.

Un ejemplo local que cita el apunte es **Obelisco**, el sistema de diseño del Gobierno de la Ciudad de Buenos Aires: mirarlo sirve para ver cómo se documenta uno real.

## 4. Herramientas de IA para prototipar

El apunte menciona Galileo AI y Google Stitch, que generan un prototipo de interfaz a partir de una frase breve y permiten editar colores, tipografías y distribución. Sirven para explorar rápido, pero el ejercicio del portfolio tiene que mostrar **tus** decisiones.

## Aplicalo en el ejercicio

- Armá una lámina con tu mini UI kit: estilos de color y texto, burbuja de Ele, burbuja de usuario, botón de respuesta, tarjeta y campo de texto.
- Definí **estados** de cada componente (normal, presionado, deshabilitado, error).
- Convertí cada componente en componente de Figma, no en un dibujo suelto.
- Anotá en una línea cuál es la regla de uso de cada componente: eso es el germen de una guía de estilo.

## Preguntas para reflexionar

- ¿Qué parte de tu portfolio ya funciona como un mini sistema de diseño sin que lo hayas formalizado?
- ¿Cuándo conviene seguir un estándar como Material y cuándo romperlo para tener identidad propia?
