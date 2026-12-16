# Guía · Refactoring UI

> **Fuente:** *Refactoring UI*, de Adam Wathan y Steve Schoger ([refactoringui.com](https://www.refactoringui.com/)). Es un libro de pago: este es un **resumen propio con mis palabras y con dibujos hechos para estos apuntes**, no una reproducción. Para ver los ejemplos originales, comprá o consultá el libro. **Cuándo leerlo:** entre el [tema 1](/teoria/color-y-tipografia/README.md) y el [ejercicio final](/ejercicio.md).
> **Para qué te sirve:** es el manual más práctico para que una interfaz "se vea diseñada" sin ser ilustradora: jerarquía, espacio, texto, color y profundidad.
> 👉 [Fichas de repaso](/guias/refactoring-ui/fichas.md)

## Mapa conceptual

```mermaid
mindmap
  root((Refactoring UI))
    Empezar
      Una función, no un layout
      Detalle después
      Personalidad
      Sistemas
    Jerarquía
      Peso y color antes que tamaño
      Etiquetas al final
      Acciones primaria, secundaria, terciaria
    Espacio
      Empezar con de más
      Escala de espaciado
      Sin grilla ciega
    Texto
      Escala tipográfica
      45 a 75 caracteres
      Interlineado proporcional
    Color
      HSL
      Escala de tonos
      Contraste
    Profundidad
      Luz
      Sombras
    Detalles
      Imágenes
      Estados vacíos
```

El libro tiene una idea de fondo que se repite en cada capítulo: **no se diseña eligiendo valores "a ojo", se diseña con sistemas chicos definidos de antemano y con una jerarquía clara**. Casi todos los consejos son formas concretas de aplicar eso.

---

## 1. Cómo empezar

- **Empezá por una función, no por el layout.** Una app es un conjunto de funciones. Antes de decidir si el menú va arriba o al costado, diseñá una pieza real (por ejemplo, "buscar un vuelo": campos y un botón). El resto de la estructura se deduce después.
- **El detalle viene después.** En las primeras etapas no pienses en tipografías, sombras ni íconos. Hacerlo en blanco y negro te obliga a resolver con espacio, contraste y tamaño. Los bocetos y wireframes son descartables.
- **No diseñes de más.** Trabajá en ciclos cortos: diseñá una versión simple, construila, y corregí con la versión real. Y no muestres funciones que todavía no podés construir: diseñá primero la versión mínima útil.
- **Elegí una personalidad.** Se decide con pocos factores concretos: la tipografía (serif elegante, redondeada juguetona, sans neutra), el color (azul seguro, dorado caro, rosa más lúdico), el radio de las esquinas (sin radio es serio, mucho radio es amistoso) y el lenguaje de los textos. Lo importante es la coherencia.
- **Limitá tus opciones.** Definí sistemas antes de diseñar (tamaños de texto, pesos, colores, márgenes, sombras, radios) y elegí siempre de esa lista. Si dudás entre dos valores, probá el de al lado: casi siempre uno de los tres se descarta solo.

## 2. La jerarquía es todo

La jerarquía visual (qué se ve más importante que qué) es la herramienta que más hace que algo se sienta "diseñado".

![Antes y después de aplicar jerarquía](/guias/refactoring-ui/img/jerarquia.svg)

- **El tamaño no es lo único.** Si todo se resuelve con tamaño, lo principal queda gigante y lo secundario, diminuto. Combiná con **peso** (más grueso para destacar) y **color** (más suave para lo secundario). Alcanza con 2 o 3 tonos de texto (oscuro, gris, gris claro) y 2 pesos (normal y fuerte). Evitá pesos más finos que el normal en textos chicos.
- **No uses gris sobre fondos de color.** Bajar el contraste funciona en blanco, pero sobre color queda apagado. Mejor elegir a mano un tono del mismo matiz del fondo.
- **Destacá restando.** Si un elemento no se destaca, en vez de agregarle énfasis, bajale el volumen a lo que compite con él (por ejemplo, volver más suaves los ítems inactivos de un menú).
- **Las etiquetas son el último recurso.** Muchas veces el formato ya dice qué es un dato (un mail, un precio). Combiná etiqueta y valor ("12 en stock" en vez de "Stock: 12"). Si hace falta etiqueta, hacela secundaria, salvo que la gente venga a buscar justamente la etiqueta.
- **Separá jerarquía visual de jerarquía del documento.** Que algo sea un `h1` para accesibilidad no significa que tenga que verse enorme: muchos títulos de sección funcionan como etiquetas y pueden ser chicos.
- **Equilibrá peso y contraste.** Los íconos sólidos "pesan" y llaman la atención: compensalos con un color más suave. Al revés, un borde muy fino y claro se puede reforzar con más grosor en vez de oscurecerlo.
- **Las acciones también tienen jerarquía.** Una principal por pantalla, algunas secundarias y pocas terciarias. Lo destructivo no tiene por qué ser rojo y enorme: reservá ese estilo para el paso de confirmación.

![Jerarquía de botones](/guias/refactoring-ui/img/botones.svg)

## 3. Layout y espaciado

- **Empezá con demasiado espacio y sacá.** Si solo agregás hasta que "no se ve mal", queda apretado. Las interfaces densas (como un dashboard) están bien, pero tienen que ser una decisión consciente.
- **Armá una escala de espaciado y tamaños.** Una escala lineal no sirve: entre valores chicos un par de píxeles se nota mucho, entre grandes casi nada. Elegí valores que nunca estén a menos de ~25 % entre sí, con una base como 16 px y pasos que se van abriendo.
- **No tenés que llenar toda la pantalla.** Si una pantalla necesita 600 px de ancho, usá 600. Para diseñar algo chico, achicá el lienzo (empezar por la versión mobile ayuda) o partí el contenido en columnas.
- **Las grillas están sobrevaloradas.** No todo tiene que ser fluido: una barra lateral suele quedar mejor con ancho fijo y que el contenido principal se estire. Y usá un `max-width` en vez de achicar un elemento antes de que haga falta.
- **El tamaño relativo no escala.** Que el título sea 2,5 veces el texto en desktop no significa que deba serlo en mobile: los elementos grandes tienen que achicarse más rápido que los chicos. Lo mismo dentro de un componente: un botón grande no es solo un botón chico con zoom.
- **Evitá el espaciado ambiguo.** Para que un grupo se lea como grupo, tiene que haber más espacio alrededor del grupo que adentro. Es el principio de proximidad de las leyes de UX.

![Espaciado ambiguo y espaciado claro](/guias/refactoring-ui/img/espaciado.svg)

## 4. Diseñar el texto

- **Definí una escala tipográfica a mano.** Las escalas matemáticas (modulares) dan decimales y pocos tamaños útiles para una interfaz. Mejor una lista corta elegida por vos, con unidades `px` o `rem` y no `em`, que se compone con el contexto.
- **Elegí buenas fuentes.** Una sans neutra o la fuente del sistema es lo más seguro. Señales de calidad: muchos pesos (10 o más estilos contando itálicas), que sea popular y que esté pensada para tamaños chicos (letras más altas y más espaciadas, no condensadas).
- **Cuidá el largo de línea:** entre 45 y 75 caracteres por renglón. Aunque el contenedor sea más ancho, el párrafo se limita.
- **Alineá por la línea base, no por el centro,** cuando mezclás tamaños en un mismo renglón.
- **El interlineado es proporcional.** Texto chico y renglones largos necesitan más interlineado (hasta 2); los títulos grandes, casi nada (cerca de 1).
- **No todos los links necesitan color.** Si casi todo es link, usá un peso o un tono más oscuro en vez de un azul subrayado en todos lados.
- **Alineación con criterio:** izquierda para lo normal, centrado solo para titulares o textos cortos (máximo dos o tres líneas), números alineados a la derecha en tablas, y justificado solo con guiones automáticos.
- **Espaciado entre letras:** en general, no lo toques. Sí conviene achicarlo en títulos grandes con fuentes pensadas para texto, y agrandarlo en textos en **MAYÚSCULAS**.

## 5. Trabajar con color

- **Usá HSL en vez de hexadecimal.** Matiz, saturación y luminosidad se corresponden con cómo vemos el color, y es más fácil crear variantes.
- **Necesitás más colores de los que pensás.** Un sistema real tiene tres grupos: **grises** (8 a 10 tonos, de un gris muy oscuro al blanco), **colores primarios** (5 a 10 tonos) y **acentos** (para estados como error, éxito o advertencia, también con varios tonos).
- **Definí los tonos de antemano** (por ejemplo del 100 al 900) en vez de oscurecer o aclarar "al vuelo". Elegís el tono base (500), el más claro (100) y el más oscuro (900), y llenás el medio.

![Escala de tonos](/guias/refactoring-ui/img/tonos.svg)

- **Que la luminosidad no mate la saturación.** Hacia los extremos conviene subir la saturación; y para aclarar u oscurecer sin perder intensidad se puede rotar un poco el matiz (20 a 30 grados como máximo) hacia un tono más claro o más oscuro.
- **Los grises pueden tener temperatura.** Un toque de azul los vuelve fríos y uno de amarillo o naranja, cálidos.
- **Accesible no significa feo.** WCAG pide 4,5:1 de contraste para texto normal y 3:1 para texto grande. Si el blanco sobre color pide un fondo demasiado oscuro, invertí: texto oscuro sobre fondo claro del mismo color. Para texto secundario sobre fondo oscuro, rotá el matiz hacia un tono más brillante en vez de acercarte al blanco.
- **No dependas solo del color.** Sumá íconos, texto o diferencias de contraste, pensando en el daltonismo.

![El color no alcanza solo](/guias/refactoring-ui/img/color-no-alcanza.svg)

## 6. Crear profundidad

- **Imitá una fuente de luz** que viene de arriba: lo que sobresale tiene el borde superior más claro y una sombra chica y nítida abajo; lo hundido, al revés. No te obsesiones: la idea es sumar pistas, no copiar la realidad.
- **Las sombras comunican elevación.** Chicas para botones, medianas para menús desplegables, grandes para ventanas modales. Definí unas cinco y elegí según qué tan "cerca" querés que se sienta el elemento (también sirve para estados: sombra mayor al arrastrar, menor al presionar).

![Escala de sombras](/guias/refactoring-ui/img/sombras.svg)

- **Las sombras pueden tener dos partes:** una grande y suave (luz directa) y otra chica y oscura (zona sin luz ambiente), que desaparece cuanto más alto está el elemento.
- **Hasta el diseño plano tiene profundidad:** lo más claro se siente cerca y lo más oscuro, lejos; también se logra con bordes sólidos sin desenfoque.
- **Superponé elementos** para generar capas (una tarjeta que cruza dos fondos, una imagen con un "borde invisible" del color del fondo para que no choque).

## 7. Trabajar con imágenes

- **Usá buenas fotos** (de un profesional o de bancos como Unsplash) y no dejes para después reemplazar los placeholders.
- **El texto sobre imágenes necesita contraste constante:** una capa semitransparente, bajar el contraste de la foto, colorizarla o sumar una sombra de texto muy difusa.
- **Todo tiene un tamaño pensado.** Un ícono de 16 px agrandado a 64 px se ve "gordo" (mejor encerrarlo en una forma); una captura de pantalla completa reducida deja el texto ilegible (usá una captura parcial o una versión simplificada); un logo detallado no sirve de favicon sin redibujarlo.
- **Con contenido subido por usuarios:** centralo en contenedores de tamaño fijo recortando lo que sobre, y resolvé los bordes que se pierden con una sombra interna suave en vez de un borde.

## 8. Toques finales

- **Mejorá los valores por defecto:** reemplazá las viñetas por íconos, destacá las comillas de un testimonio, dale estilo propio a los links y a los checkboxes.
- **Sumá color con bordes de acento** (una barra arriba de una tarjeta, una línea corta bajo un título).
- **Decorá fondos:** cambiar el color de un panel, un degradado suave (matices a menos de 30 grados) o un patrón de bajo contraste.
- **No te olvides de los estados vacíos:** son el primer contacto con una función. Usá una ilustración, un llamado a la acción claro y escondé filtros o pestañas que todavía no sirven.
- **Usá menos bordes:** podés separar con sombras suaves, con colores de fondo distintos o con más espacio.
- **Pensá fuera de la caja:** un menú desplegable puede tener secciones, columnas y texto de apoyo; una tabla puede combinar columnas y mostrar imágenes; los radio buttons pueden ser tarjetas seleccionables.

## 9. Seguir aprendiendo

El libro cierra con dos hábitos: cada vez que veas un diseño que te gusta, preguntate **qué hizo el diseñador que a vos no se te habría ocurrido**; y practicá **recreando ese diseño desde cero sin mirar el CSS**, para descubrir los trucos (menos interlineado en títulos, más espaciado en mayúsculas, sombras combinadas).

---

## Aplicado a interfaces conversacionales

- **Jerarquía en el chat:** el mensaje del asistente es el contenido principal; la hora, el estado de lectura y las fuentes van en un gris más suave y más chicos.
- **Una acción principal por mensaje:** si el bot ofrece opciones, una es la sugerida (sólida) y las demás secundarias (contorno o texto).
- **Largo de línea:** limitá el ancho de las burbujas a unos 45 a 75 caracteres, aunque la pantalla sea ancha (los mensajes largos en una columna centrada se leen mejor).
- **Estados vacíos:** la pantalla de un chat nuevo es un estado vacío. Mostrá 3 o 4 ejemplos de qué se le puede preguntar al agente en vez de un campo en blanco.
- **No dependas del color:** diferenciá mensajes del usuario y del bot con alineación y forma, no solo con el color de la burbuja; indicá errores con ícono y texto.
- **Sistemas antes que valores:** armá una escala de espaciado, una de tipografía y una de tonos antes de dibujar las pantallas de Ele.

## Para aplicar en el ejercicio

1. Armar una **escala de 9 tonos** para el color de marca y una de grises con temperatura, como variables en Figma.
2. Definir **5 tamaños de texto, 2 pesos y una escala de espaciado** y usar solo esos valores en las 3 pantallas.
3. Revisar el chat actual de Ele con la lista de este resumen: ¿qué compite por la atención?, ¿dónde hay espaciado ambiguo?, ¿qué depende solo del color?
4. Siguiendo el consejo final del libro: **recrear desde cero una pantalla de un chat que te guste** y anotar qué trucos descubrís.
