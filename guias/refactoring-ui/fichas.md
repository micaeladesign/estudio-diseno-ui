# Fichas de repaso · Guía · Refactoring UI

Leé la pregunta, respondé en voz alta y después abrí la respuesta. Si algo no cerró, volvé al [resumen](/guias/refactoring-ui/README.md).

<details>
<summary>1. ¿Por dónde conviene empezar a diseñar una app nueva?</summary>

Por una función concreta (por ejemplo, buscar un vuelo) y no por el layout general. Cuando ya diseñaste algunas funciones, la navegación y la estructura se deducen solas.

</details>

<details>
<summary>2. ¿Por qué conviene diseñar primero en escala de grises?</summary>

Te obliga a resolver la jerarquía con espacio, contraste y tamaño. Con una base clara, agregar color después es fácil.

</details>

<details>
<summary>3. ¿Cómo se crea jerarquía además del tamaño?</summary>

Con el peso (más grueso para destacar) y el color (más suave para lo secundario). Alcanzan 2 o 3 tonos de texto y 2 pesos.

</details>

<details>
<summary>4. ¿Qué hacés cuando un elemento no se destaca lo suficiente?</summary>

En vez de sumarle énfasis, le bajás el volumen a lo que compite con él (por ejemplo, un color más suave para los ítems inactivos de un menú).

</details>

<details>
<summary>5. ¿Cómo se jerarquizan las acciones de una pantalla?</summary>

Una primaria (sólida y de alto contraste), algunas secundarias (contorno o fondo suave) y pocas terciarias (estilo link). Lo destructivo que no es principal se muestra discreto y se enfatiza en la confirmación.

</details>

<details>
<summary>6. ¿Cómo se agrega espacio en blanco de manera efectiva?</summary>

Empezando con de más y sacando hasta que quede bien, en vez de agregar solo hasta que deje de verse mal.

</details>

<details>
<summary>7. ¿Por qué una escala de espaciado no puede ser lineal?</summary>

Porque en valores chicos unos pocos píxeles cambian mucho y en valores grandes casi nada. Los valores de la escala no deberían estar a menos de ~25 % unos de otros.

</details>

<details>
<summary>8. ¿Cómo evitás el espaciado ambiguo?</summary>

Poniendo más espacio alrededor de un grupo que dentro de él, para que se vea qué elementos van juntos (por ejemplo, cada etiqueta cerca de su campo).

</details>

<details>
<summary>9. ¿Qué largo de línea es el recomendado para párrafos?</summary>

Entre 45 y 75 caracteres por renglón.

</details>

<details>
<summary>10. ¿Cómo se relacionan el interlineado y el tamaño del texto?</summary>

Son inversamente proporcionales: el texto chico y los renglones largos necesitan más interlineado; los títulos grandes, casi nada.

</details>

<details>
<summary>11. ¿Por qué usar HSL y cuántos tonos necesita una paleta?</summary>

HSL (matiz, saturación, luminosidad) se corresponde con cómo vemos el color y facilita crear variantes. Una paleta real necesita grises (8 a 10 tonos), uno o dos colores primarios (5 a 10 tonos) y acentos para estados, también con varios tonos.

</details>

<details>
<summary>12. ¿Qué contraste pide WCAG?</summary>

4,5:1 para texto normal y 3:1 para texto grande.

</details>

<details>
<summary>13. ¿Cómo se comunican las elevaciones con sombras?</summary>

Con una escala corta de unas cinco sombras: chicas para botones, medianas para menús y grandes para modales. Cuanto más cerca del usuario se siente el elemento, mayor la sombra.

</details>

<details>
<summary>14. ¿Cómo asegurás que un texto se lea sobre una foto?</summary>

Reduciendo la variación de la imagen: una capa semitransparente, bajar el contraste, colorizarla o usar una sombra de texto muy difusa.

</details>

<details>
<summary>15. ¿Por qué importan los estados vacíos?</summary>

Son el primer contacto con una función. Conviene sumar una ilustración o ejemplos, un llamado a la acción claro y esconder controles que todavía no sirven.

</details>
