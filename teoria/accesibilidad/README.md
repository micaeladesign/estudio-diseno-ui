# Tema 3 · Accesibilidad

> **Fuente:** clase 12 del apunte. **Cuándo leerlo:** lunes 28/12 (30 minutos).
> **Para qué te sirve:** es la revisión final del [ejercicio final](/ejercicio.md) y un diferencial para un perfil de diseño. Además pesa en los sectores regulados, que aparecen en 13 de los 50 avisos relevados.
> 👉 [Fichas de repaso](/teoria/accesibilidad/fichas.md)

## Mapa conceptual

```mermaid
mindmap
  root((Accesibilidad))
    Qué es
      Perceptible, operable, comprensible
      Discapacidades y situaciones temporales
    Normas
      WCAG niveles A, AA, AAA
      AA es el estándar
    Principios de Material
      Claro
      Robusto
      Específico
    Prácticas
      Contraste 4,5 a 1
      Señales además del color
      Objetivos táctiles de 48
      Orden de foco
      Agrupamiento
```

## 1. Qué es la accesibilidad

Es lograr que las interfaces sean **perceptibles, operables y comprensibles** para personas con distintas capacidades. Abarca discapacidades visuales, auditivas, físicas, cognitivas, neurológicas y del habla, y también **situaciones temporales** (un brazo roto, haber perdido los lentes) o del entorno (mucha luz, ruido).

También mejora el acceso para personas mayores, para quienes no dominan el idioma, para quienes tienen mala conexión y para usuarios nuevos o poco frecuentes.

### Accesibilidad y usabilidad

La norma ISO 9241-11 define la usabilidad como la medida en que un producto puede ser usado por ciertos usuarios para lograr objetivos concretos con efectividad, eficiencia y satisfacción, en un contexto de uso específico.

| Tipo de problema | A quién afecta |
|---|---|
| **Usabilidad** | A todos los usuarios por igual |
| **Accesibilidad** | A personas con discapacidad, que quedan en desventaja |

## 2. A11y y WCAG

**A11y** (*accessibility*, con 11 letras entre la a y la y) es el movimiento de la comunidad que promueve diseñar páginas y apps accesibles. **WCAG** son las pautas que debe cumplir un producto digital para considerarse accesible. Cada pauta tiene tres niveles:

| Nivel | Exigencia |
|---|---|
| **A** | Mínimo |
| **AA** | Medio: es el estándar que se toma como referencia |
| **AAA** | Alto |

## 3. Qué dice Material Design

Tres principios:

- **Claro:** elementos visibles, contraste y tamaño suficientes, jerarquía clara e información clave que se pueda captar de un vistazo.
- **Robusto:** pensado para distintos usuarios (poca atención, novatos, lectores de pantalla). Cada persona debe poder navegar y entender las tareas importantes, reforzadas con varias señales (color, forma, texto, movimiento).
- **Específico:** compatible con las tecnologías de asistencia de cada plataforma, como TalkBack en Android.

## 4. Prácticas concretas

### Jerarquía y orden de foco

Poné las acciones importantes arriba, donde ganan jerarquía. El **orden de foco** (el que siguen el teclado o un lector de pantalla) tiene que respetar el orden visual, de arriba hacia abajo y del elemento más al menos importante.

### Agrupamiento

Agrupá los elementos relacionados bajo títulos que comuniquen el grupo. Ordena el contenido en el espacio y ayuda al foco a moverse con sentido.

### Contraste

El contraste se mide como una relación entre 1:1 (blanco sobre blanco) y 21:1 (negro sobre blanco).

| Caso | Mínimo recomendado |
|---|---|
| Texto normal | **4,5:1** |
| Texto grande, como un título | **3:1** |
| Logotipos | Sin exigencia |

Los iconos y otros elementos críticos también tienen que respetar esas relaciones. Existen herramientas para chequearlo.

### Más señales además del color

No dependas solo del color: el daltonismo toma varias formas (rojo-verde, azul-amarillo, monocromático). Sumá trazos, iconos, patrones, texturas o texto. Ejemplo: en el estado de un campo de formulario, un ícono de error junto al rojo.

### Objetivos táctiles

- Tamaño mínimo de **48 × 48 dp** (unos 9 mm), sin importar la pantalla.
- Separación de **8 dp** o más entre objetivos para balancear densidad y facilidad de uso.
- Ejemplo del apunte: un ícono de 24 dp con un área táctil de 48 dp.

### Texto en imágenes

Evitá poner texto importante dentro de imágenes: un lector de pantalla no lo lee a menos que tenga texto alternativo.

## Aplicalo en el ejercicio

- Chequeá el contraste de cada par texto-fondo y de los botones.
- Los botones de respuesta rápida de Ele tienen que medir al menos 48 px de alto y estar separados.
- El mensaje de error de la pantalla 3 no puede depender solo del color rojo.
- Escribí el orden de lectura de cada pantalla (de qué elemento a cuál) y chequeá que tenga sentido.
- Los plugins de Figma para accesibilidad (por ejemplo, los de verificación de contraste) ayudan a revisar.

## Preguntas para reflexionar

- ¿Qué parte de una conversación de chat es difícil para un lector de pantalla?
- ¿Tus botones de respuesta rápida tienen una alternativa si la persona no puede tocar con precisión?
