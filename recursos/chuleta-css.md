# Chuleta CSS · LMSGI

**Cómo usarla:** la **Referencia** resume las propiedades y sus reglas; las **Recetas** son técnicas cortas que aparecen en casi cualquier landing; si algo no sale, ve a **No funciona: ¿qué miro?**. Cubre las UP04, UP05 y UP06.

---

## 1. Referencia

### Enlazar, organizar y variables

```html
<link rel="stylesheet" href="css/estilos.css">   <!-- en el <head>; ruta relativa al HTML -->
```

```css
@import url("...");                                           /* fuentes u otras hojas: siempre lo primero */
:root { --principal: #2a6f97; --principal-oscuro: #1d4f6c; }   /* variables: se definen en :root... */
h2 { color: var(--principal); }                               /* ...y se usan con var() */
/* --- CABECERA --- */                                        /* comentarios para separar secciones */
```

Las rutas de `url()` dentro del CSS son **relativas al archivo `.css`**, no al HTML (`../` sube una carpeta). Un reset habitual es `* { margin: 0; padding: 0; box-sizing: border-box; }`: después de ponerlo, el espaciado de títulos, párrafos y listas lo das tú.

### Selectores y prioridad

- `p` etiqueta · `.clase` · `#id` · `*` todo · `a, b` los dos · `[type="email"]` por atributo · `.x.y` con las dos clases a la vez.
- `a b` `b` dentro de `a` a cualquier nivel · `a > b` hijo directo · `a + b` el hermano justo después · `a ~ b` todos los hermanos posteriores.

**Prioridad:** `!important` (evítalo) > `style=""` > `#id` > `.clase`, `:pseudoclase`, `[atributo]` > etiqueta, `::pseudoelemento`. Con el mismo peso, **gana la última** regla. Algunas propiedades se **heredan** (`color`, `font-*`, `line-height`, `text-align`) y otras no (`margin`, `padding`, `border`, `width`); `inherit` fuerza la herencia.

### Pseudoclases y pseudoelementos

| | |
|---|---|
| `:hover` · `:active` · `:focus` | ratón encima · mientras se pulsa · tiene el foco (clic o tabulador) |
| `:link` · `:visited` | enlace no visitado · visitado. Orden recomendado: **LoVe HAte** (`:link`, `:visited`, `:hover`, `:active`) |
| `:first-child` · `:last-child` · `:only-child` | primer · último · único **hijo**, sea de la etiqueta que sea |
| `:first-of-type` · `:last-of-type` · `:only-of-type` | primero · último · único **de su etiqueta** entre sus hermanos (`:empty`: sin contenido) |
| `:nth-child(n)` · `:nth-of-type(n)` | por posición: un número, `odd` (impares), `even` (pares) o una fórmula `an+b` con `n` = 0, 1, 2... |
| `::before` · `::after` | contenido generado delante · detrás. **Necesitan `content`** (aunque sea `""`) |
| `::first-letter` · `::first-line` · `::selection` | primera letra · primera línea · texto seleccionado |

`p:first-child` solo selecciona un `<p>` si es el primer hijo de su padre; si delante hay otra etiqueta, no selecciona nada.

### Modelo de cajas

De dentro afuera: **contenido → `padding` → `border` → `margin`**. Valores abreviados, en el sentido de las agujas del reloj:

| `margin: a` | `margin: a b` | `margin: a b c` | `margin: a b c d` |
|---|---|---|---|
| los 4 lados | arriba y abajo · lados | arriba · lados · abajo | arriba · derecha · abajo · izquierda |

Ancho total con `box-sizing: content-box` (por defecto) = `width` + `padding` + `border`; con `border-box`, solo el `width`. `max-width` pone un tope y deja que la caja encoja; `min-height` pone un mínimo y deja que crezca.

### Unidades y colores

- **Unidades:** `px` · `rem` (respecto al `font-size` de `<html>`, 16 px por defecto) · `em` (respecto al `font-size` del propio elemento; dentro de `font-size`, al del padre) · `%` (respecto al padre) · `vw`/`vh` (1 % del ancho/alto de la ventana).
- **Colores:** nombre (`white`) · hexadecimal `#rrggbb`, abreviado `#rgb` (cada cifra se duplica) y con transparencia `#rrggbbaa` · `rgb(r, g, b)` y `rgba(r, g, b, a)` con `a` de 0 (transparente) a 1 (opaco) · `hsl(tono, saturación, luminosidad)`.

### Texto, fuentes y listas

- `font-family`: lista de fuentes, de la preferida a una genérica final (`serif`, `sans-serif`, `monospace`) · `font-size` en `rem`, `em` o `px` · `font-weight`: `400` normal, `700` negrita · `font-style: italic`.
- `line-height` mejor sin unidad (`1.5`): multiplica el tamaño de letra · `letter-spacing`: espacio entre letras.
- `text-align`: `left`, `center`, `right`, `justify` · `text-transform`: `uppercase`, `lowercase`, `capitalize` · `text-decoration: none` quita el subrayado.
- `list-style-type`: `disc`, `circle`, `square`, `decimal`, `lower-alpha`, `upper-roman`, `none` · `list-style-position`: `outside` (defecto) o `inside`.

### Fondos, bordes y sombras

- `background-image: url("ruta")` · `background-size`: `cover` (cubre todo, recortando) o `contain` (se ve entera, puede dejar huecos) · `background-repeat: no-repeat` · `background-position: center`.
- `border: 1px solid gray` (grosor, estilo y color; estilos `solid`, `dashed`, `dotted`) · `border-radius` redondea esquinas (`50%` en una caja cuadrada = círculo).
- `box-shadow: x y desenfoque color`, por ejemplo `0 2px 6px rgba(0, 0, 0, 0.2)` · `outline`: como un borde, pero **no ocupa espacio**.
- `opacity` de 0 a 1 · `cursor: pointer` (manita) · `transition: propiedad duración`, por ejemplo `background-color 0.3s`.

### `display`, visibilidad y desbordamiento

| | |
|---|---|
| `block` | ocupa todo el ancho y empieza línea; admite `width`/`height` (`div`, `p`, `h1`, `ul`, `section`) |
| `inline` | fluye con el texto; **ignora `width`, `height` y el margen vertical** (`a`, `span`, `strong`). `img` también va en línea, pero **sí admite `width` y `height`** |
| `inline-block` | va en línea, pero admite `width`, `height`, `padding` y `margin` |
| `display: none` · `visibility: hidden` | desaparece **sin dejar hueco** · se oculta pero **deja su hueco** |
| `overflow: visible` (defecto) · `hidden` · `scroll` · `auto` | se sale · se recorta · barras siempre · barras si hacen falta. Solo actúa si la caja tiene el tamaño limitado |
| `overflow-x` · `overflow-y` | lo mismo, en un solo eje |

### Posicionamiento y flotantes

| `position` | ¿Sale del flujo? | Se coloca respecto a | Ojo |
|---|---|---|---|
| `static` (defecto) | No | — | `top`, `left`... no hacen nada |
| `relative` | No: deja su hueco | su posición normal | cada valor empuja desde ese lado (`top` aleja del borde de arriba) |
| `absolute` | Sí | el ancestro más cercano no `static` (si no hay, la página) | al padre se le suele poner `relative` |
| `fixed` | Sí | la ventana | no se mueve con el scroll |
| `sticky` | No | su sitio, hasta llegar al umbral | **necesita** `top` (u otro umbral) |

`z-index`: el número mayor queda delante; **solo en elementos posicionados**. `float: left/right` saca del flujo y el texto rodea al elemento; `clear: left/right/both` hace que un elemento baje por debajo de los flotantes de ese lado. Un padre con solo hijos flotantes no crece: `overflow: hidden` en el padre, o *clearfix* (`.padre::after { content: ""; display: block; clear: both; }`).

### Flexbox

`display: flex` en el **padre** convierte a sus hijos directos en elementos flexibles, que se colocan sobre dos ejes: el **principal** (el que marca `flex-direction`) y el **secundario** (el perpendicular).

| En el contenedor (padre) | Valores |
|---|---|
| `flex-direction` | `row` (defecto: eje principal horizontal) · `column` (vertical) · `row-reverse` · `column-reverse` |
| `flex-wrap` | `nowrap` (defecto: todos en una línea, aunque se aplasten o se salgan) · `wrap` (pasan a la línea siguiente) |
| `justify-content` | reparte en el **eje principal**: `flex-start` (defecto) · `center` · `flex-end` · `space-between` · `space-around` · `space-evenly` |
| `align-items` | alinea en el **eje secundario**: `stretch` (defecto: todos igual de altos) · `flex-start` · `center` · `flex-end` · `baseline` |
| `gap` | hueco entre los hijos, pero no en los bordes: `gap: 1rem` o `gap: fila columna` |

| En los hijos | Valores |
|---|---|
| `flex-grow` · `flex-shrink` | cuánto crece si sobra espacio (defecto `0`) · cuánto encoge si falta (defecto `1`) |
| `flex-basis` | tamaño de partida (defecto `auto`) |
| `flex` | abreviatura de `grow shrink basis`: `flex: 1` (se reparten el sitio a partes iguales) · `flex: 0 0 200px` (fijo de 200 px) · `flex: 1 1 250px` (parten de 250 px y crecen) |
| `align-self` · `order` | `align-items` solo para ese hijo · orden visual (defecto `0`; el menor va antes) |

Con `flex-direction: column` los ejes se intercambian: `justify-content` actúa en vertical y `align-items` en horizontal.

### *Media queries*

```css
@media (min-width: 768px) { ... }                       /* ventanas de 768 px de ancho o más */
@media (max-width: 767px) { ... }                       /* ventanas de hasta 767 px */
@media (min-width: 600px) and (max-width: 1023px) { ... }   /* un rango */
```

- **Mobile first:** los estilos base son para el móvil y se amplían con `min-width`. **Desktop first:** la base es el escritorio y se adapta con `max-width`.
- Dentro van reglas normales, con la misma especificidad que las de fuera: pon las *media queries* **al final** de la hoja para que ganen.
- Sin `<meta name="viewport" content="width=device-width, initial-scale=1.0">` en el `<head>`, el móvil no usa su ancho real.

### Tablas y formularios

- **Tablas:** `border-collapse: separate` (defecto, bordes dobles) o `collapse` (un solo borde) · `border-spacing: H V` (separación entre celdas; **solo con `separate`**) · `caption-side: top` (defecto) o `bottom` · `empty-cells: hide` · `table-layout: fixed` (las columnas no se adaptan al contenido).
- **Formularios:** `<input>`, `<select>`, `<textarea>` y `<button>` **no heredan la fuente** (`font: inherit`) · `resize: none`, `vertical`, `horizontal` o `both` en `<textarea>` · `outline` marca el foco: si lo quitas, pon otro indicador · `::placeholder` da estilo al texto de ejemplo.

### Nombres de clases

Por **función**, no por aspecto (`.aviso` mejor que `.texto-rojo`): si cambia el diseño, el nombre sigue valiendo. Cortos pero claros, con una sola forma de separar palabras (`.menu-principal`), y **sin empezar por un número**. **BEM:** bloque `.producto`, elemento `.producto__precio`, modificador `.producto_oferta` (estilo clásico) o `.producto--oferta` (doble guion).

---

## 2. Recetas para una landing

Son técnicas sueltas: combínalas y adapta valores y nombres a tu diseño.

**Estructura de la página**

```css
.contenedor { max-width: 1100px; margin: 0 auto; padding: 0 1rem; }   /* centrado con ancho máximo */
.portada { min-height: 100vh;                                          /* al menos toda la pantalla */
           background-image: url("../img/portada.jpg");
           background-size: cover; background-position: center; }             /* foto que lo cubre todo */
header { position: sticky; top: 0; z-index: 10; background-color: white; }   /* se queda arriba */
```

**Navegación y botones**

```css
nav a  { display: inline-block; padding: 0.5rem 1rem; text-decoration: none; }  /* fácil de pulsar */

.boton { display: inline-block; padding: 0.6rem 1.2rem; border: none; border-radius: 4px;
         background-color: var(--principal); color: white; text-decoration: none;
         font: inherit; cursor: pointer; transition: background-color 0.3s; }
.boton:hover { background-color: var(--principal-oscuro); }            /* cambio suave al pasar */
```

**Imágenes y cajas**

```css
img      { max-width: 100%; display: block; }                          /* nunca se sale */
.recorte { width: 100%; height: 220px; object-fit: cover; }            /* tamaño fijo sin deformar */
.redonda { width: 100px; height: 100px; object-fit: cover; border-radius: 50%; }
.a-la-izquierda { float: left; margin: 0 1rem 1rem 0; }                /* el texto la rodea */

.caja    { padding: 1rem; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
           overflow: hidden;                                           /* la imagen respeta las esquinas */
           position: relative; }                                       /* referencia para .esquina */
.esquina { position: absolute; top: 0.5rem; right: 0.5rem; }           /* etiqueta en la esquina */
```

**Tablas, formularios y texto**

```css
table  { width: 100%; border-collapse: collapse; }
th, td { padding: 0.5rem; border: 1px solid #ccc; text-align: left; }
tbody tr:nth-child(even) { background-color: #f5f5f5; }                /* filas alternas */

label { display: block; }                                              /* label encima del campo */
input, textarea { width: 100%; padding: 0.5rem; font: inherit; }       /* no se sale con border-box */
textarea { resize: vertical; }
input:focus, textarea:focus { outline: none; box-shadow: 0 0 0 3px var(--principal); }  /* foco visible */

.una-linea { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }  /* corta con «…» */
```

**Colocar con Flexbox y adaptar al móvil**

```css
.extremos { display: flex; justify-content: space-between; align-items: center; }  /* a cada lado */
.centrado { display: flex; justify-content: center; align-items: center; }   /* centro de los dos ejes */
nav ul    { display: flex; flex-wrap: wrap; gap: 1rem; list-style: none; }   /* menú en fila */

.rejilla     { display: flex; flex-wrap: wrap; gap: 1.5rem; }      /* cajas que pasan de línea... */
.rejilla > * { flex: 1 1 250px; }                                   /* ...desde 250px y se estiran */

.con-lateral { display: flex; gap: 2rem; }
.lateral     { flex: 0 0 250px; }                                   /* ancho fijo */
.principal   { flex: 1; }                                           /* el resto del sitio */

.campos     { display: flex; gap: 1rem; }                            /* campos de formulario */
.campos > * { flex: 1; }                                            /* que se reparten la fila */

@media (max-width: 767px) {                                         /* en pantallas estrechas, */
  .extremos, .con-lateral, .campos { flex-direction: column; }      /* en columna */
}
```

---

## 3. No funciona: ¿qué miro?

Abre las herramientas de desarrollo (**F12** o clic derecho → Inspeccionar), selecciona el elemento y mira el panel **Estilos**: ahí están todas las reglas que le afectan.

| Síntoma | Qué mirar |
|---|---|
| No se aplica ningún estilo | El `href` del `<link>`. En F12 → Consola, un error 404 indica una ruta mal escrita |
| No sale una imagen de fondo | La ruta de `url()` es relativa al `.css`, no al HTML |
| Una declaración sale **tachada** | Otra regla pesa más o va después con el mismo peso. Con un icono de aviso: valor mal escrito |
| `width` o `height` no hacen nada · el `padding` vertical no aparta lo de arriba y abajo | El elemento es `inline`: prueba `inline-block` o `block` |
| Una caja con `width: 100%` y `padding` se sale | Falta `box-sizing: border-box` |
| Una imagen se sale, se deforma o deja un hueco debajo | `max-width: 100%` · `object-fit` · `display: block` |
| Las viñetas no se ven o se salen · huecos entre `inline-block` | El reset quitó el `padding` de la lista · los espacios del HTML cuentan como texto |
| El padre no crece con sus hijos flotantes | Los flotantes salen del flujo: `overflow: hidden` o *clearfix* |
| El texto se sale de la caja | Un `height` fijo: usa `min-height` o `overflow` |
| Un `absolute` no se coloca donde esperabas | ¿Qué ancestro tiene `position` distinta de `static`? |
| `sticky` no se pega · `z-index` no hace nada | Falta el umbral (`top`) · el elemento no está posicionado |
| Bordes dobles en una tabla | `border-collapse` |
| No se ve en qué campo estás | Se quitó el `outline` sin poner otro indicador de foco |
| Un `:hover` no funciona en enlaces visitados | El orden de las reglas (LoVe HAte) |
| `justify-content` o `align-items` no hacen nada | ¿Están en el **padre**? ¿Sobra espacio? (para centrar en vertical, el padre tiene que ser más alto que los hijos) |
| Con `column` todo se alinea «al revés» · los hijos se aplastan en vez de bajar | Los ejes se intercambian · falta `flex-wrap: wrap` |
| Las cajas de una fila se estiran a la misma altura | `align-items: stretch` es el valor por defecto |
| Una *media query* no se aplica | ¿Está después de la regla que quiere cambiar? ¿Se cumple el ancho? ¿Está la meta `viewport`? |

**Trucos de F12:** la casilla junto a cada declaración la activa o desactiva; el botón **`:hov`** fuerza estados como `:hover` o `:focus` en el elemento seleccionado; al pasar el ratón por un nodo se ven su contenido, `padding` y `margin` en colores, con sus medidas; la pestaña **Calculado** muestra los valores finales. La etiqueta `flex` junto a un contenedor dibuja sus ejes y huecos, y la vista de dispositivo (Ctrl + Shift + M) simula el ancho de un móvil. Lo que cambias en F12 **no se guarda** en tu archivo.
