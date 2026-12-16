# Fichas de repaso · Guía · Material Design 3

Leé la pregunta, respondé en voz alta y después abrí la respuesta. Si algo no cerró, volvé al [resumen](/guias/material-design-3/README.md).

<details>
<summary>1. ¿Qué es un design token y cuáles son sus tres niveles en Material?</summary>

Una decisión de diseño con nombre (un color, un tamaño, un radio). Niveles: reference (valores crudos), system (roles con significado, como primary o surface) y component (cómo los usa cada componente).

</details>

<details>
<summary>2. ¿Cuáles son las window size classes?</summary>

Compact (menos de 600 dp), medium (600 a 839), expanded (840 a 1199), large (1200 a 1599) y extra-large (1600 o más). Se decide por el ancho disponible, no por el dispositivo.

</details>

<details>
<summary>3. ¿Qué son los roles de color y para qué sirven los on-roles?</summary>

Nombres por función (primary, secondary, tertiary, error, surface, outline). Cada rol tiene su par on- (on-primary) para el texto o ícono de encima, que asegura el contraste.

</details>

<details>
<summary>4. ¿Qué es el dynamic color?</summary>

Generar paletas tonales completas a partir de un color semilla o del fondo de pantalla del usuario. De ahí salen el modo claro y el oscuro.

</details>

<details>
<summary>5. ¿Cómo está armada la escala tipográfica de Material 3?</summary>

15 estilos: cinco roles (display, headline, title, body, label) en tres tamaños (large, medium, small).

</details>

<details>
<summary>6. ¿Cómo muestra Material los estados de interacción?</summary>

Con una state layer: una capa con opacidad sobre el componente para hover, focus, pressed o dragged, sin cambiar el color base.

</details>

<details>
<summary>7. ¿Cuál es el área táctil mínima en Material?</summary>

48 × 48 dp, aunque el ícono visible sea más chico.

</details>

<details>
<summary>8. ¿Cómo indica Material la elevación?</summary>

Sobre todo con el tono de la superficie (surface-container de lowest a highest); la sombra se usa con moderación.

</details>
