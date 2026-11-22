# Chuleta HTML · LMSGI

**Cómo usarla:** la **Referencia** resume las etiquetas y los atributos según para qué sirven; la **Receta** es el esqueleto de una página tipo; si el validador protesta o algo no funciona, ve a **No valida: ¿qué miro?**. Cubre las UP01, UP02 y UP03.

---

## 1. Referencia

### Esqueleto y `<head>`

```html
<!DOCTYPE html>
<html lang="es">                                   <!-- idioma: lectores de pantalla y buscadores -->
<head>
  <meta charset="UTF-8">                           <!-- sin él, las tildes pueden salir mal -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">   <!-- ancho real en el móvil -->
  <title>Club de robótica · IES Severo Ochoa</title>   <!-- pestaña y buscador -->
  <meta name="description" content="Horario, proyectos y cómo apuntarse.">
  <meta name="author" content="Departamento de Informática">
  <link rel="icon" href="favicon.ico">             <!-- favicon, ruta relativa al HTML -->
  <link rel="stylesheet" href="css/estilos.css">
</head>
<body> … </body>
</html>
```

Emmet: `!` y <kbd>Tab</kbd>. Un documento está **bien formado** si cumple la sintaxis (etiquetas cerradas y bien anidadas, atributos entre comillas) y es **válido** si además respeta las reglas de HTML: compruébalo en [validator.w3.org](https://validator.w3.org/#validate_by_input). Comentarios: `<!-- … -->`.

### Estructura semántica

| Etiqueta | Para… |
|---|---|
| `header` | cabecera de la página o de un artículo: logo, título y, a menudo, el menú |
| `nav` | bloque de enlaces de navegación: menú, índice, migas de pan |
| `main` | contenido principal; **uno por página** |
| `article` | contenido con sentido por sí solo: una noticia, una entrada, una ficha de producto |
| `section` | apartado temático del documento, **con su encabezado** |
| `aside` | contenido relacionado pero secundario: lateral, índice, enlaces de interés |
| `footer` | pie de la página o de un artículo: contacto, autoría, derechos |
| `div` · `span` | **sin significado**: solo para agrupar y dar estilo (de bloque · de línea) |

**¿Cuál uso?** ¿Tendría sentido copiado tal cual en otra web? → `article`. ¿Es un apartado con su título? → `section`. ¿Solo lo necesito para el CSS? → `div` o `span`.

Los elementos de **bloque** (`p`, `h1`–`h6`, `ul`, `table`, `div`, `section`…) empiezan línea y ocupan todo el ancho; los de **línea** (`a`, `strong`, `em`, `span`, `img`…) van dentro del texto. Uno de línea no debe contener uno de bloque, salvo `a`, que puede envolver un bloque entero (una tarjeta, por ejemplo).

### Encabezados y texto

- `h1`–`h6`: **un solo `h1`** por página y **sin saltar niveles** (`h2` → `h3`, nunca `h2` → `h4`). Si quieres otro tamaño, cámbialo con CSS, no con otro nivel.
- `p` párrafo · `br` salto de línea **dentro** de un texto (una dirección, un poema), no para separar párrafos · `hr` cambio de tema.

| | |
|---|---|
| `strong` · `em` | importante · énfasis: **tienen significado** (los lectores de pantalla los marcan). `b`, `i` y `u` solo cambian el aspecto |
| `mark` · `small` | resaltado, como un subrayador · letra pequeña: avisos legales, derechos |
| `abbr title="…"` | abreviatura; el `title` aparece al pasar el ratón: `<abbr title="Unidad de Programación">UP</abbr>` |
| `time datetime="2026-11-20"` | fecha u hora que entienden las máquinas, aunque el texto sea «20/11/2026» |
| `code` · `kbd` · `pre` | código · tecla (`<kbd>Ctrl</kbd> + <kbd>S</kbd>`) · texto preformateado: respeta espacios y saltos |
| `sub` · `sup` | subíndice: CO<sub>2</sub> · superíndice: 2<sup>10</sup> |
| `q` · `blockquote cite="url"` · `cite` | cita corta (el navegador pone las comillas) · cita larga en bloque, con su fuente · título de una obra |

**Entidades:** `&lt;` < · `&gt;` > · `&amp;` & · `&quot;` " · `&nbsp;` espacio que no parte la línea · `&copy;` © · `&euro;` €. También por número: `&#169;` (decimal) o `&#xA9;` (hexadecimal).

### Listas

| | |
|---|---|
| `ul > li` | sin orden (viñetas). Las viñetas se cambian con CSS (`list-style-type`): el atributo `type` de `ul` está **obsoleto** |
| `ol > li` | con orden. `type="1"`, `"A"`, `"a"`, `"I"` o `"i"` · `start="4"` empieza en 4 · `reversed` cuenta hacia atrás |
| `dl > dt + dd` | término y su definición: glosarios, fichas técnicas |

Una lista anidada va **dentro** del `li` del que depende, nunca suelta entre dos `li`. Los números y las viñetas los pone el navegador: no los escribas tú.

### Enlaces

```html
<a href="https://developer.mozilla.org/es/" target="_blank">MDN</a>  <!-- otra web, pestaña nueva -->
<a href="../apuntes/up03.html">UP03</a>              <!-- ruta relativa: ../ sube una carpeta -->
<a href="#horario">Horario</a> … <section id="horario">  <!-- marcador: salta a ese id -->
<a href="mailto:tutoria@example.com">Escribir a la tutora</a>     <!-- abre el correo -->
<a href="tel:+34600000000">Llamar a secretaría</a>                <!-- sin espacios -->
<a href="horario.pdf" download>Descargar el horario</a>            <!-- descarga, no abre -->
```

El texto del enlace dice **adónde lleva** («Información sobre la matrícula»), nunca «pincha aquí». Un `id` es **único** en la página y no lleva espacios.

### Imágenes y contenido incrustado

```html
<img src="img/montgo.jpg" alt="Grupo de clase en la cima del Montgó" width="600" height="350">
<figure>
  <img src="img/grafico.png" alt="Gráfico de barras: DAM tiene el doble de matrícula que ASIR">
  <figcaption>Fig. 1. Matrícula por ciclo</figcaption>
</figure>
<video width="320" controls poster="img/portada.jpg">
  <source src="media/clase.webm" type="video/webm">
  <source src="media/clase.mp4" type="video/mp4">
  Tu navegador no puede reproducir el vídeo.
</video>
<audio controls src="media/podcast.mp3"></audio>
<iframe src="https://www.youtube.com/embed/…" width="560" height="315" title="Vídeo: Flexbox" allowfullscreen></iframe>
```

- `alt` describe la imagen a quien no la ve (y al buscador). Si es decorativa, `alt=""`: vacío, pero presente. `width` y `height` reservan su hueco mientras carga.
- `video` y `audio`: `controls` muestra los botones; con varias `source` el navegador usa el primer formato que entienda, y el texto de dentro sale si no puede con ninguno. Otros atributos: `autoplay`, `muted`, `loop`.
- `iframe` (YouTube o Google Maps: Compartir → Insertar): **quita `frameborder` y `style`** del código que te dan y **añade `title`**.

### Tablas

```html
<table>
  <caption>Viaje a Valencia</caption>
  <thead><tr><th scope="col">Concepto</th><th scope="col">Unidades</th><th scope="col">Importe</th></tr></thead>
  <tbody>
    <tr><th scope="row">Autobús</th><td>1</td><td>180 €</td></tr>
    <tr><th scope="row">Entradas</th><td>5</td><td>125 €</td></tr>
  </tbody>
  <tfoot><tr><th scope="row" colspan="2">Total</th><td>305 €</td></tr></tfoot>
</table>
```

`tr` fila · `th` celda de cabecera (`scope="col"` o `"row"`) · `td` celda de datos · `caption` título, justo después de `<table>`. `colspan="2"` ocupa dos columnas y `rowspan="2"`, dos filas: en la fila de abajo esa celda **ya no se escribe**. Las tablas son para **datos**, no para maquetar. Emmet: `table>thead>tr>th*3^^tbody>tr*2>td*3`.

### Formularios

```html
<form action="https://example.com/api/consulta" method="post">
  <label for="email">Correo</label>
  <input type="email" id="email" name="email" placeholder="ana@ejemplo.com" required>
  <button type="submit">Enviar</button>
</form>
```

- `action`: adónde se envían los datos. `method`: `get` (van en la URL; para búsquedas) o `post` (van aparte; para datos personales y contraseñas).
- `label`: su `for` es el `id` del campo (o el campo va **dentro** del `label`). Al pulsar el texto se activa el campo.
- `name`: sin él, el campo **no se envía**. El `id` es para el `label` y el CSS; el `name`, para el servidor.

| `type` de `<input>` | Para… |
|---|---|
| `text` · `password` · `search` | texto · texto oculto · búsqueda |
| `email` · `url` · `tel` | correo y dirección web (se **validan solos**) · teléfono (**no** se valida: usa `pattern`) |
| `number` · `range` | número · deslizador. Los dos con `min`, `max` y `step` |
| `date` · `time` · `month` · `week` | selectores de fecha y hora |
| `checkbox` · `radio` | casillas (se marcan varias) · opción única: los `radio` de un grupo **comparten `name`** |
| `color` · `file` | selector de color · subir archivos (`accept="image/*"`, `multiple`) |
| `hidden` · `submit` · `reset` | dato oculto que se envía · botones (mejor con `<button>`) |

| Atributo | Efecto |
|---|---|
| `required` · `autofocus` | obligatorio · el campo tiene el foco al cargar la página (uno por página) |
| `placeholder` | texto de ejemplo dentro del campo. **No sustituye al `label`** |
| `value` · `checked` · `selected` | valor inicial · casilla o radio marcado · opción elegida de un `select` |
| `minlength` · `maxlength` | número mínimo · máximo de **caracteres** |
| `min` · `max` · `step` | límites y saltos de `number`, `range`, `date`…: no cuentan caracteres |
| `pattern` | el valor **entero** tiene que encajar en la expresión; añade un `title` que explique el formato |
| `readonly` · `disabled` | no se puede editar, pero **se envía** · ni se edita **ni se envía** |

**Patrones:** `[0-9]` (o `\d`) una cifra · `[a-z]` `[A-Z]` una letra · `[A-Za-z0-9 ]` letra, cifra o espacio · `.` cualquier carácter · `{5}` exactamente 5 veces · `{3,12}` de 3 a 12 · `+` una o más · `*` cero o más · `?` opcional · `(es|en)` una cosa u otra. Ejemplos: código postal `[0-9]{5}` · DNI `[0-9]{8}[A-Z]` · usuario `[a-z0-9]{3,12}`.

```html
<textarea id="consulta" name="consulta" rows="4" placeholder="Escribe tu consulta"></textarea>
<select id="ciclo" name="ciclo">                   <!-- con multiple, se eligen varias -->
  <optgroup label="Informática">
    <option value="dam" selected>DAM</option> <option value="daw">DAW</option>
  </optgroup>
</select>
<input id="localidad" name="localidad" list="localidades">   <!-- sugiere, pero deja escribir otra cosa -->
<datalist id="localidades"><option value="Elche"><option value="Alicante"></datalist>
<fieldset>
  <legend>Turno</legend>                           <!-- una sola, y la primera -->
  <input type="radio" id="t-man" name="turno" value="manana" checked> <label for="t-man">Mañana</label>
  <input type="radio" id="t-tar" name="turno" value="tarde"> <label for="t-tar">Tarde</label>
</fieldset>
<button type="submit">Enviar</button> <button type="reset">Borrar</button> <button type="button">Nada</button>
```

`fieldset` agrupa campos relacionados y su `legend` es el título del grupo. Dentro de un formulario, un `<button>` sin `type` es de envío.

### Accesibilidad y SEO

- Todo campo con su `label`, toda imagen con `alt`, todo `iframe` con `title` y el idioma en `<html lang="es">`.
- Etiquetas semánticas en vez de `div`, un único `h1` y encabezados sin saltos: con eso se orientan los lectores de pantalla y los buscadores.
- `title` y `meta description` propios de cada página; textos de enlace que digan adónde llevan; nombres de archivo legibles (`horario-dam.pdf`).
- ARIA, solo cuando no hay una etiqueta que lo diga: `aria-label="Migas de pan"` da nombre a un `nav`; `aria-current="page"` marca la página actual en un menú.

---

## 2. Receta: página tipo

```html
<body>
  <header>
    <h1>Club de robótica</h1>
    <nav><ul><li><a href="#proyectos">Proyectos</a></li><li><a href="#horario">Horario</a></li></ul></nav>
  </header>
  <main>
    <article id="proyectos"><h2>Proyectos</h2><p>…</p></article>
    <section id="horario"><h2>Horario</h2><p>…</p></section>
  </main>
  <aside><h2>Enlaces de interés</h2><ul>…</ul></aside>
  <footer><p><a href="mailto:robotica@example.com">Escríbenos</a> · &copy; 2026</p></footer>
</body>
```

**Emmet:** `>` dentro · `+` al lado · `^` sube un nivel · `*3` repite · `.clase` · `#id` · `[href=#]` atributo · `{texto}` contenido. Por ejemplo, `nav>ul>li*3>a[href=#]` o `main>article*4>h2+p`.

---

## 3. No valida: ¿qué miro?

Pega el código en el [validador del W3C](https://validator.w3.org/#validate_by_input) y corrige de arriba abajo: un error suele provocar otros después.

| Mensaje o síntoma | Qué mirar |
|---|---|
| `The frameborder attribute on the iframe element is obsolete` | Quítalo, y también el `style`: los estilos van en el CSS |
| `The type attribute on the ul element is obsolete` | Las viñetas se cambian con CSS. En `ol`, `type` sí es válido |
| `An img element must have an alt attribute` | Añade `alt` (vacío si la imagen es decorativa) |
| `Duplicate ID …` | Cada `id` es único; para repetir un estilo, usa `class` |
| `Element … not allowed as child of element ul` | Dentro de `ul` y `ol` solo van `li`: mete lo demás dentro de un `li` |
| `Stray end tag …` · `Unclosed element …` | Una etiqueta cerrada de más o sin cerrar: revisa el anidamiento (la sangría ayuda) |
| `The for attribute of the label element must refer to a non-hidden form control` | El `for` no coincide con ningún `id` (cuidado con mayúsculas y guiones) |
| `Element legend not allowed as child of element fieldset` | Un `fieldset` lleva un único `legend`, y es su primer hijo |
| `Bad value … for attribute href`: `space is not allowed` | Sin espacios en las URL: `tel:+34600000000`, `horario-dam.pdf` |
| `Consider adding a lang attribute to the html start tag` | `<html lang="es">` |
| `Section lacks heading` | Una `section` lleva su encabezado; si no lo necesita, quizá es un `div` |
| Las tildes salen como `Ã©` | Falta `<meta charset="UTF-8">` o el archivo no está guardado en UTF-8 |
| Un campo no llega al servidor | Le falta `name`, o está `disabled` |
| Se pueden marcar dos radios a la vez | No comparten `name` |
| `pattern` no se queja con el campo vacío | `pattern` solo comprueba si hay algo escrito: añade `required` |
| El enlace a un marcador no salta | `href="#x"` e `id="x"` no coinciden, o el `id` tiene espacios |
