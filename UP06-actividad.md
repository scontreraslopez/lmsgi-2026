# Actividad calificable UP06: Proyecto intermodular HTML + CSS (consultora)

## 1. El concepto (la misión)

El objetivo es diseñar y maquetar (HTML semántico + CSS) el sitio web corporativo de una **consultora tecnológica ficticia creada por vosotros mismos**. Este sitio servirá como su carta de presentación profesional. Puedes ponerle el nombre que quieras a la empresa; lo de "Nexus Tech" es solo un ejemplo.

Deberás crear un proyecto con múltiples páginas HTML que compartirán **una única hoja de estilos CSS**. El reto consiste en usar selectores CSS de forma inteligente para aplicar estilos diferentes a páginas con estructuras distintas (un formulario, una tabla, un layout con `aside`, etc.) sin "pisarse" unos a otros y manteniendo la coherencia visual.

## 2. Elige tu camino: sin IA o con IA

Hoy cualquier IA os genera en un minuto una web que cumple la mitad de esta lista. Por eso esta práctica tiene **dos caminos** y tenéis que elegir **uno**. Lo que no vale es quedarse en medio: una web genérica hecha con IA que cumple la lista sin que hayáis aprendido nada no aprueba por ninguno de los dos.

- **Camino A: aprender las bases (sin IA).** Escribes tú el código, de principio a fin. El objetivo es dominar HTML y CSS, que es lo que os vais a encontrar en el examen. Es la práctica de las secciones 3 a 7 y se evalúa con la [rúbrica del camino A](#anexo-iii-rúbrica-del-camino-a).
- **Camino B: nivel portfolio (con IA).** Puedes usar la IA para todo, pero el listón sube **mucho**: una web a la altura de las que se publican en las galerías profesionales, coherente en todas sus páginas, ligera, accesible y publicada. Lo que se evalúa no es el código que escribe la IA, sino **lo que aportas tú** frente a alguien que no sabe y le pide la web a un chat: criterio para decidir, método para trabajar con la IA y coherencia en todo el sitio. Además de todo lo del camino A, tiene los requisitos de la [sección 8](#8-camino-b-el-listón-portfolio) y se evalúa con la [rúbrica del camino B](#anexo-iv-rúbrica-del-camino-b).

| | Camino A: sin IA | Camino B: con IA |
|---|---|---|
| Uso de IA para generar código | No, solo como tutor | Sí, declarado y documentado |
| Requisitos de las secciones 3 a 7 | Obligatorios | Obligatorios (son el mínimo, no el objetivo) |
| Diseño | Coherente y limpio | Nivel portfolio, inspirado en referencias profesionales |
| Peso y rendimiento | No se evalúa | Medir peso y Lighthouse y justificar el resultado |
| Historial de *commits* | Incremental, a lo largo de las sesiones | Incremental, a lo largo de las sesiones |
| Documentación | `README.md` breve | `README.md` breve y `REFLEXION.md` (bitácora) |
| Web publicada en GitHub Pages | Muy recomendable | Obligatoria |
| Presentación | No, ya valoro el contenido | Vídeo de 5–7 minutos (diapositivas con tu voz): ¿por qué tú? |
| Se valora | Dominar las bases | Curiosidad, atención al detalle, aprendizaje y resultado. Hacerlo *zero-shot* se castiga |
| Si no se cumplen los mínimos | Se puntúa con la rúbrica | Nota máxima: 4 |

**Cómo se elige:**

- Declara tu camino en la **primera línea de `src/landing_page/README.md`** (`Camino: A` o `Camino: B`) desde el primer *commit*.
- En el **camino A** puedes usar la IA como usarías a un compañero: para que te explique un concepto o un mensaje de error. El código lo escribes tú. Un trabajo del camino A con código generado por IA se trata como **falta de autoría** (ver la [validación de autoría](#7-validación-de-autoría)).
- Elegir el camino B **no penaliza**: es la forma honesta de usar la IA en esta práctica.

## 3. Entregables: tu monorepo

### Dónde se entrega

El código se sube al **repositorio del proyecto intermodular** que creasteis en la UP05 de Entornos de Desarrollo, en la carpeta `src/landing_page/`.

La entrega en Aules se hace en la **tarea del espacio de Proyecto Intermodular**, no en el de LMSGI: el enlace al repositorio y, en el camino B, el del vídeo. Ponedlos aunque ya los tenga, que sois muchos alumnos y el nombre de usuario a veces es críptico.

> [!CAUTION]
> **SOLO SI NO CURSAS PROYECTO INTERMODULAR, ENTRÉGALA EN LA TAREA DE LMSGI.**
>
> En ese caso, crea un repositorio **privado** en GitHub con la misma estructura (como mínimo, `src/landing_page/` y un `README.md` en la raíz) e invítame como colaborador: *Settings* → *Collaborators* → *Add people* → `scontreraslopez`.

> [!TIP]
> Si cursas Proyecto Intermodular, la tarea de LMSGI te saldrá como pendiente. Si quieres quitar el aviso, no la entregues vacía: escribe solo el texto «Entregado en PI».

> [!NOTE]
> **¿Qué es un monorepo?**
>
> Es un **único repositorio que contiene varias partes de un mismo proyecto**, cada una en su carpeta. El repositorio del intermodular lo es, aunque no lo llamáramos así: la base de datos (`database/`), la documentación (`docs/`), la página de presentación (`src/landing_page/`) y la aplicación (`src/app/`) viven juntas.
>
> - **Ventajas:** todo el proyecto está en un sitio, con un único historial y un único tablero de *issues*. Un cambio que toca varias partes (por ejemplo, una tabla nueva en la base de datos y la pantalla de la app que la usa) va en un mismo *commit*.
> - **Lo que exige:** saber siempre a qué parte afecta cada cambio. Por eso conviene indicar la parte en los mensajes de *commit* con un ámbito (*scope*): `feat(landing): menú con flexbox`, `fix(landing): contraste del botón`, `docs(landing): bitácora`. Y cada parte se publica por separado: aquí publicaremos solo `src/landing_page/` en GitHub Pages.
>
> Muchas empresas grandes (Google o Meta, por ejemplo) y proyectos como Babel trabajan así. La alternativa es tener un repositorio por cada parte (*polyrepo*).

### Ve haciendo *commits*

En los **dos caminos**, el historial tiene que reflejar un trabajo incremental a lo largo de las sesiones: *commits* frecuentes (como mínimo, más de 5) con mensajes que digan qué cambia y con el ámbito de la parte del monorepo (`feat(landing): ...`), no un único *commit* con todo hecho. El historial es también una prueba de autoría.

### Estructura

```text
tu-repositorio/                    (el del proyecto intermodular)
├── database/
├── docs/
├── src/
│   ├── landing_page/              ← AQUÍ va esta práctica
│   │   ├── index.html             (Página de Inicio)
│   │   ├── proyecto-reservas.html (Detalle del producto/proyecto)
│   │   ├── cronologia.html        (Cronología del proyecto)
│   │   ├── contacto.html          (Formulario con validación HTML5)
│   │   ├── README.md              (Camino elegido, decisiones de diseño, dificultades)
│   │   ├── css/
│   │   │   └── style.css          (La ÚNICA hoja de estilos)
│   │   └── img/
│   │       ├── favicon.png        (Icono del sitio)
│   │       ├── logo.png           (Logo inventado)
│   │       ├── mockup-proyecto.jpg
│   │       └── ...                (Otras imágenes)
│   └── app/
├── .github/
│   └── workflows/
│       └── landing-page.yml       (Publicación en GitHub Pages)
├── .gitignore
└── README.md                      (El del proyecto intermodular)
```

En el **camino B**, además, dentro de `src/landing_page/`:

```text
├── REFLEXION.md           (Bitácora: trabajo con la IA, decisiones y medidas)
└── proceso/
    ├── referencias/       (Capturas de las páginas de referencia)
    └── lighthouse/        (Informes de Lighthouse de las 4 páginas)
```

### Publicar la web en GitHub Pages

Obligatorio en el **camino B** y muy recomendable en el A: tener la web en una dirección pública es la mejor forma de probarla en un móvil de verdad.

GitHub Pages, desde una rama, solo sabe publicar la raíz del repositorio o una carpeta `/docs`. Como nuestra web está en `src/landing_page/`, la publicamos con un pequeño *workflow* de **GitHub Actions**:

1. En el repositorio: *Settings* → *Pages* → *Build and deployment* → *Source*: **GitHub Actions**.
2. Crea el archivo `.github/workflows/landing-page.yml` con este contenido (es el *workflow* oficial de GitHub para webs estáticas, apuntando a nuestra carpeta):

    ```yaml
    name: Publicar landing page en GitHub Pages

    on:
      push:
        branches: [main]
        paths:
          - "src/landing_page/**"
          - ".github/workflows/landing-page.yml"
      workflow_dispatch:

    permissions:
      contents: read
      pages: write
      id-token: write

    concurrency:
      group: "pages"
      cancel-in-progress: false

    jobs:
      deploy:
        environment:
          name: github-pages
          url: ${{ steps.deployment.outputs.page_url }}
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - uses: actions/configure-pages@v5
          - uses: actions/upload-pages-artifact@v3
            with:
              path: src/landing_page
          - id: deployment
            uses: actions/deploy-pages@v5
    ```

3. Haz *commit* y *push*. En la pestaña *Actions* verás el *workflow* ejecutándose. Cuando termine, la web estará en `https://<tu-usuario>.github.io/<tu-repositorio>/`. Pon ese enlace en tu `README.md`.

> [!WARNING]
> - **Rutas relativas:** la web no se sirve desde la raíz del dominio, sino desde `/<tu-repositorio>/`. Una ruta como `/css/style.css` (con la barra delante) apunta a la raíz del dominio y se rompe. Usa rutas relativas: `css/style.css`, `img/logo.png`.
> - **Repositorio privado, web pública:** GitHub Pages puede publicar desde vuestro repositorio privado, pero **la web publicada es pública**: cualquiera con el enlace puede verla, aunque el código siga siendo privado. No pongas datos personales reales.
> - **Si la publicación te falla** con el repositorio privado (en *Settings* → *Pages* no te deja elegir *GitHub Actions*, o el *workflow* da error al desplegar), cambia la visibilidad del repositorio del intermodular a **público**: *Settings* → *General* → *Danger Zone* → *Change repository visibility*. Antes, revisa que no hayas subido nada que no deba verse (contraseñas, archivos `.env`, datos reales).
> - **Si usas un framework con compilación** (camino B), añade al *workflow* los pasos de instalación y compilación antes de `upload-pages-artifact`, y cambia `path` por la carpeta que genera la compilación.

## 4. Requisitos del sitio (página por página)

Vosotros definís el diseño, pero debéis cumplir estrictamente con el **contenido semántico (HTML)**.

> [!NOTE]
> **Requisito transversal (calidad y SEO)**
>
> En **todas** las páginas es obligatorio cuidar el SEO y la accesibilidad:
>
> - Uso de `<meta name="description" content="...">` y un `<title>` único y descriptivo en cada archivo.
> - Todas las imágenes deben tener su atributo `alt` relleno.
> - Estructura semántica obligatoria: `<header>`, `<nav>`, `<main>`, `<footer>`.

### Detalle por página

- **En TODAS las páginas:**
  - Un `<header>` común con el logo y un `<nav>`.
  - El `<nav>` debe contener una lista `<ul>` con enlaces a las 4 páginas.
  - Un `<footer>` común con datos ficticios (copyright, redes sociales y enlace a "Aviso Legal").
- **`index.html` (Inicio):**
  - **Sección "Hero":** impacto visual inmediato. Debe usar **Flexbox** para el centrado del contenido (ver [Anexo I](#anexo-i-section-hero-ejemplo-estructural)).
  - **Servicios:** varias `<section>` o "tarjetas" resumiendo servicios (Desarrollo Web, Cloud, etc.). Será una galería flexible usando **Flexbox** que se adapte al tamaño de pantalla.
  - **Call to Action (CTA):** un botón grande y llamativo que enlace a `contacto.html`.

> [!TIP]
> La sección "Hero" es el primer gran bloque de contenido visual que un usuario ve al cargar la página. Su objetivo es captar la atención de inmediato, comunicar el propósito del sitio y guiar al usuario hacia una acción clave. Normalmente combina una imagen de fondo impactante, un titular claro y un botón de llamada a la acción (CTA).

![Ejemplo de portada de una consultora ficticia ("Nexus Tech"): sección Hero con imagen de fondo, titular, subtítulo y botón CTA, seguida de la galería "Nuestros Servicios" con tres tarjetas](img/UP06/ejemplo-hero-servicios.jpg)

- **`proyecto-reservas.html` (el "Producto"):**
  - Aquí vendes tu "Sistema de Gestión de Reservas".
  - **Requisito de maquetación estructural:** esta página *debe* tener un layout de dos columnas (`<main>` + `<aside>`).
  - **Técnica:** debéis maquetar estas columnas utilizando **Flexbox**. El contenido principal debe ocupar el espacio restante disponible (`flex-grow`) y la barra lateral un ancho fijo o relativo.
- **`cronologia.html` (la "Tabla"):**
  - Debe contener una `<table>` compleja detallando las fases del proyecto.
  - Columnas obligatorias: `Fase`, `Descripción`, `Fecha de Inicio`, `Fecha Fin`, `Estado`.
- **`contacto.html` (el "Formulario"):**
  - Debe contener un `<form>` completo.
  - **Validación HTML5:** es **obligatorio** usar atributos nativos de validación (`required`, `type="email"`, `minlength`, `pattern`) para que el navegador impida enviar datos vacíos o erróneos.
  - Elementos: inputs con `<label>`, `<select>`, `<textarea>` y `<input type="checkbox">` para privacidad.
  - Conectar con el backend (ver [Anexo II](#anexo-ii-el-formulario-conectado-a-su-backend-ejemplo)).

## 5. Checklist de técnicas CSS

Vuestro CSS (`style.css`) deberá cumplir estos requisitos técnicos.

### Hito 1: Fundamentos (sintaxis y tipografía)

- **Unidades:**
  - **OBLIGATORIO:** `font-size` definido en `rem`.
  - **OBLIGATORIO:** márgenes y paddings en `em` o `rem`. `px` solo permitido en bordes o sombras.
- **Colores y fuentes:**
  - Uso de variables CSS (`:root { --color-primary: ... }`) para la paleta de colores.
  - Importación de al menos una fuente de **Google Fonts**.
- **Modelo de caja:** uso global de `box-sizing: border-box`.

### Hito 2: Dominio de Flexbox (alineación y estructura)

- **Flexbox para alineación:**
  - **Menú de navegación:** el `<nav> ul` debe ser un contenedor flex. Uso de `justify-content` y `align-items`.
  - **Centrado Hero:** el texto del Hero debe estar centrado vertical y horizontalmente con Flexbox.
- **Flexbox para estructura (layout):**
  - **Página de producto:** el contenedor que envuelve a `<main>` y `<aside>` debe ser `display: flex`.
  - **Gestión de espacio:** uso correcto de propiedades como `flex-basis`, `flex-grow` (para que el main ocupe el resto) o `width` dentro del contexto flex.
  - **Galería:** las tarjetas del índice deben distribuirse usando `flex-wrap: wrap` y `gap`.

### Hito 3: Responsive design (media queries)

- **El sitio debe ser "Mobile Friendly".**
- **OBLIGATORIO:** incluir un punto de ruptura (*breakpoint*) principal (ej. `768px`) usando `@media`.
- **Comportamiento móvil:**
  - El menú cambia de disposición (pasa a vertical `flex-direction: column` o se ajusta para dedos táctiles).
  - **Colapso de columnas:** el layout del proyecto (`main` + `aside`) cambia su dirección a columna (`flex-direction: column` o `flex-wrap`) para que los elementos se apilen uno debajo del otro y ocupen el 100% del ancho.
  - La galería de servicios pasa a 1 sola columna.

### Hito 4: Componentes y estados

- **Tablas:** estilado profesional. Uso de `:nth-child(even/odd)` para filas alternas (efecto zebra).
- **Formularios:**
  - Estilado de inputs.
  - Feedback visual usando pseudo-clases `:focus` (cuando escribes) y `:valid` / `:invalid` (según la validación HTML5).
- **Interactividad:** transiciones suaves (`transition`) en botones y enlaces al hacer `:hover`.

### Opcional

- **Efecto parallax:** implementar `background-attachment: fixed` en la imagen del Hero para un efecto de profundidad sutil. Solo para la parte de la portada. Probadlo en un móvil de verdad: muchos navegadores móviles no lo respetan.
- **CSS Grid:** si quieres, puedes intentar usar CSS Grid para la tabla o la galería (aunque no es obligatorio).

## 6. Fases y entrega

Esto es un plan de trabajo que os sugiero. Sois libres de hacerlo de otra manera, pero así tenéis una propuesta sobre cómo enfocar la tarea.

1. **Step 1:**
   - Definición de la empresa, elección del camino y estructura de archivos.
   - **Camino B:** antes de escribir HTML, elige tus referencias y define tu sistema de diseño (paleta, tipografías, espaciados). Empieza la bitácora en `REFLEXION.md`. Investiga brevemente acerca del concepto de sistema de diseño.
   - **HTML semántico completo:** creación de los 4 archivos HTML con todo el contenido, metaetiquetas SEO y validación de formularios.
2. **Step 2:**
   - **CSS base:** tipografía, colores (variables), normalización y estilos generales.
   - **Maquetación desktop:** aplicación intensiva de **Flexbox** (menú, hero, columnas y galería). Estilado de tablas y formularios.
3. **Step 3:**
   - **Responsive design:** implementación de las media queries para móviles (ajuste de Flexbox).
   - Pulido de detalles (hover, focus, transiciones).
   - **Camino B:** mide el peso y pasa Lighthouse, optimiza y vuelve a medir. Revisa que las 4 páginas parecen la misma web.
4. **Entrega final:**
   - La práctica va en `src/landing_page/` del repositorio del proyecto intermodular y los enlaces, en la tarea de Aules del espacio de Proyecto Intermodular (ver [dónde se entrega](#dónde-se-entrega)).
   - En `src/landing_page/` incluye un `README.md` que empiece con el camino elegido y explique las decisiones de diseño que has tomado (colores, fuentes, estructura), dificultades encontradas y cómo las has resuelto. En el camino B todo eso ya está en la bitácora: basta con enlazarla.
   - Publica la web en [GitHub Pages](#publicar-la-web-en-github-pages) (obligatorio en el camino B) y pon el enlace en ese `README.md`.
   - **Camino B:** añade también el enlace al vídeo de la [presentación](#presentación-por-qué-tú), en ese `README.md` y en la tarea de Aules.
   - **Aviso:** espérate algo similar, salvando las diferencias de tiempo, en el examen, así que toma buena nota de todo lo aprendido. El examen es sin IA, sea cual sea el camino que elijas.

## 7. Validación de autoría

> [!CAUTION]
> **VALIDACIÓN DE AUTORÍA (importante):** el profesor se reserva el derecho a convocar una reunión para realizar preguntas orales sobre el código entregado durante la corrección ("¿Por qué usaste aquí `align-items`?", "Cámbiame el color X ahora mismo"). La incapacidad de explicar o modificar el propio código supondría un suspenso automático de la práctica (Nota: 0), independientemente de que el resultado visual sea correcto.
>
> En el **camino A**, usar IA para generar el código sin declararlo es falta de autoría y supone también un 0. Si quieres usar IA, elige el camino B. Lo importante es el aprendizaje.

## 8. Camino B: el listón portfolio

Todo lo de las secciones 3 a 7 sigue siendo obligatorio. Esto es lo que se añade.

Hoy cualquiera con un chat consigue una web. La pregunta de fondo de este camino es: **¿por qué tú y no alguien sin ni idea pidiéndole la web a la IA?** La respuesta tiene que verse en tres cosas:

- **Criterio:** conoces los conceptos (Flexbox, unidades, contraste, peso...), así que decides tú y te das cuenta de cuándo la IA se equivoca.
- **Método:** sabes trabajar con la IA mejor que copiando y pegando del navegador: le das contexto, iteras y revisas.
- **Coherencia:** mantienes el contexto y el estilo de principio a fin, y las 4 páginas parecen la misma web.

Y en el resultado: una web que dé gusto ver.

### La web

Inspiraos en las galerías de webs profesionales que usan los diseñadores: [Landingfolio](https://www.landingfolio.com/), [Lapa Ninja](https://www.lapa.ninja/) y [SaaSpo](https://saaspo.com/).

- **Referencias**: al menos **3 páginas** de esas galerías, con su enlace y una captura en `proceso/referencias/`. Se toman ideas de varias para construir un diseño propio: **no se puede clonar una página**.
- **Sistema de diseño en variables CSS**: paleta con roles (`--color-fondo`, `--color-acento`... no `--color-1`), escala tipográfica y escala de espaciados. Todo el CSS usa esas variables.
- **Coherencia en las 4 páginas**: la misma cabecera y el mismo pie, las mismas variables y los mismos componentes (botones, tarjetas, títulos de sección) reutilizados con las mismas clases. La tabla de la cronología y el formulario de contacto siguen el estilo de la portada. Ojo: es el fallo típico de la IA, que genera cada página por separado y a cada una le da un estilo distinto.
- **Portada de nivel profesional**: además del hero y los servicios, al menos 3 de estas secciones: prueba social (logos de clientes o cifras), testimonios, planes y precios, preguntas frecuentes, comparativa, CTA final.
- **Contenido real**: sin *lorem ipsum*. Textos escritos para tu empresa e imágenes propias o con licencia (cita la fuente en el `README.md`).
- **Responsive cuidado**: sin *scroll* horizontal y con un diseño pensado (no solo apilado) a 360, 768 y 1280 px de ancho.
- **Al menos 2 extras**: modo oscuro con `prefers-color-scheme`, alguna parte maquetada con CSS Grid, fuentes de Google Fonts servidas desde tu sitio con `@font-face`, iconos SVG propios, tipografía fluida con `clamp()` o animaciones que respeten `prefers-reduced-motion`.
- **Frameworks** (Tailwind, Bootstrap, Astro...): puedes usar uno si es una **decisión tuya** y la justificas en la bitácora. Si la IA lo eligió por ti y lo dejaste, no es una decisión. El resultado publicado sigue cumpliendo las secciones 3 a 5 (si el framework genera el CSS, explica cómo y hasta dónde se cubren esos requisitos) y el contenido no puede depender de JavaScript, que llega en la UP10.

### Medir: rendimiento y accesibilidad

Aquí no hay una nota mínima que alcanzar. Lo obligatorio es **medir, entender lo que mides y decidir**. Hay webs de primer nivel con un rendimiento flojo a propósito: la del GTA VI saca alrededor de un 40 en el apartado de rendimiento de Lighthouse (medido en mi pc, así que probablemente afectado también por mis extensiones), porque prioriza vídeo e imágenes a pantalla completa, y es una decisión de su equipo. Tú puedes tomar una decisión así, pero tienes que saber explicarla.

- **Lighthouse** (herramientas de desarrollo → *Lighthouse*, modo móvil) en las 4 páginas de la web publicada, con los informes en `proceso/lighthouse/`. Como referencia, 90 o más se considera bueno. Si alguna página no llega, explica qué penaliza y si lo aceptas.
- **Peso** de la portada en la primera carga (pestaña *Red*). Como referencia, unos **500 KB** y ninguna imagen de más de **200 KB**. Si te pasas, justifica qué lo pesa y por qué merece la pena.
- **Optimiza lo que no tenga justificación**: imágenes en **WebP o AVIF** (el favicon puede ir en PNG o SVG) con `width` y `height`, `loading="lazy"` en las que no se ven al entrar y tipografías con los pesos justos y `font-display: swap`.
- **Antes/después** de la portada en la bitácora: peso, número de peticiones y Lighthouse en la primera versión y en la final, y qué cambio mejoró más. Si ya salía bien a la primera, dilo y explica a qué se debe.
- **Accesibilidad y validación**: HTML y CSS sin errores en los validadores del W3C, contraste **AA** (4,5:1 en texto normal) en todos los textos, la web se puede usar **solo con el teclado** con el foco siempre visible, y transiciones y parallax se desactivan con `prefers-reduced-motion: reduce`.

### Tu proceso

- **Bitácora (`REFLEXION.md`)**: tu cuaderno de trabajo. Se escribe a lo largo del proyecto, no el último día, y se sube con tus *commits*. Empieza con las herramientas de IA que usas y desde dónde (chat, editor, agente...). Después, al menos **10 entradas**, cada una con:
  - qué querías conseguir y qué le pediste a la IA, con qué contexto (referencias, capturas, tu sistema de diseño, el enunciado...);
  - qué propuso, qué aceptaste, qué cambiaste o rechazaste y **por qué**;
  - el enlace al *commit*.

  Apunta también tus decisiones de diseño (qué, en qué referencia te inspiraste y qué descartaste), las veces que la IA se equivocó y cómo te diste cuenta, y los conceptos que tuviste que investigar (contraste, `clamp()`, qué mide Lighthouse...) y lo que aprendiste. Cuenta lo que pasó de verdad: si algo salió bien a la primera, dilo; si hubo un problema, cómo lo arreglaste.
- **Pieza propia**: una parte escrita por ti **sin IA**, marcada con un comentario en el código. Tiene que ser de lo que entra en el examen: el layout `main` + `aside` con Flexbox, la tabla, el formulario con sus estados (`:focus`, `:valid`, `:invalid`) o la *media query* del menú y la galería.
- **Historial de *commits*** (ver [Ve haciendo *commits*](#ve-haciendo-commits)): es donde más se nota un *zero-shot*.

### Presentación: ¿por qué tú?

Un vídeo de **5 a 7 minutos**, estilo *casting*: preparas un **deck de diapositivas** y lo cuentas con tu voz encima. No hace falta que salga tu cara. Súbelo a **YouTube**, como hicimos en Entornos de Desarrollo, y pon el enlace en el `README.md`. Se entrega a la vez que el resto de la práctica: el enlace al vídeo va también en la tarea de Aules, junto al del repositorio (ver [dónde se entrega](#dónde-se-entrega)).

No es una lectura del código ni un resumen de la bitácora: es tu respuesta a la pregunta de este camino, **¿por qué tú y no alguien sin ni idea pidiéndole la web a un chat?** Cuéntalo así:

1. **La empresa y la idea**: qué consultora has creado, qué querías transmitir y de dónde partiste (referencias, boceto en papel, Figma, Excalidraw...).
2. **Criterio**: 2 o 3 momentos en los que saber HTML y CSS cambió el resultado: una propuesta de la IA que corregiste, una decisión entre dos opciones, un problema que la IA no veía. Enseña el antes y el después (código o captura). Alguien sin ni idea lo habría dejado pasar.
3. **Método**: qué herramientas usaste y desde dónde (chat en el navegador, asistente en el editor, agente en la terminal...) y por qué esas. Cómo le diste contexto, cómo fuiste iterando, y un *prompt* que funcionó y otro que no.
4. **Coherencia**: cómo conseguiste que las 4 páginas fueran la misma web (variables, componentes, cómo mantuviste el contexto de la IA de una página a otra). Enséñalas juntas.
5. **Medidas**: Lighthouse y peso, y qué cambiaste a raíz de medir (o por qué ya estaba bien).
6. **Lo que te llevas**: tu pieza propia, qué has aprendido y qué todavía no sabrías hacer sin IA.
7. **El resultado**: termina con un recorrido por la web publicada en escritorio y en móvil. Para el móvil vale el emulador de las herramientas de desarrollo (*Toggle device toolbar*) grabando la pantalla.

> [!IMPORTANT]
> **Qué se valora:** el **criterio** (decisiones que se apoyan en conceptos que dominas), el **método** (cómo trabajas con la IA), la **coherencia**, la **curiosidad** (investigar, probar herramientas y enfoques, ir más allá de lo que se pide) y un **resultado** que dé gusto ver.
>
> **Qué se castiga: el *zero-shot*.** Es pedirle la web a la IA en uno o pocos *prompts* y entregar lo que salga, sin boceto, sin referencias, sin iterar y sin revisar: justo lo que haría alguien sin ni idea. Se nota en el historial de *commits*, en la bitácora y en la presentación, y la nota máxima es **4**.

## Anexo I: Section Hero (ejemplo estructural)

La sección "Hero" es tu portada. Para lograr el impacto visual y cumplir con los requisitos de centrado Flexbox, la estructura HTML recomendada es:

```html
<section id="hero-index">
  <div class="hero-content">
    <h1>Soluciones Tecnológicas para el Futuro</h1>
    <p>Transformamos ideas en software robusto.</p>
    <a href="contacto.html" class="btn-cta">Empezar Proyecto</a>
  </div>
</section>
```

*Nota: en el CSS, `#hero-index` tendrá la imagen de fondo y `display: flex`, mientras que `.hero-content` será el contenedor centrado.*

## Anexo II: El formulario conectado a su backend (ejemplo)

Vuestro formulario no debe ser solo estético; debe funcionar. Para esta práctica, hemos habilitado un servidor de pruebas real que recibirá vuestros datos.

1. **Configuración del `<form>`:**
   - **action:** `https://morning-paper-a0fc.contry-1990.workers.dev` (copiadla entera, con el `https://`; sin él el navegador la trata como una ruta relativa de vuestro sitio).
   - **method:** `POST` (método seguro para envío de datos).
2. **Campos obligatorios (inputs):** para que el servidor entienda vuestros datos, cada `<input>`, `<select>` o `<textarea>` debe tener el atributo `name` configurado exactamente así:
   - Campo Nombre: `name="nombre"`
   - Campo Email: `name="email"`
   - Desplegable Motivo: `name="motivo"`
   - Área de texto Mensaje: `name="mensaje"`
   - Checkbox Privacidad: `name="privacidad"`
3. **Validación HTML5:** el navegador no debe dejaros pulsar "Enviar" si los datos están mal. Usad atributos:
   - `required` en todos los campos obligatorios.
   - `type="email"` para el correo.
   - `minlength="10"` para el mensaje.

## Anexo III: Rúbrica del camino A

Sobre un total de **100 puntos**.

### 1. Estructura y HTML semántico (20 puntos)

*Base del proyecto, SEO y buenas prácticas.*

| Criterio | Requisito detallado | Puntos |
| --- | --- | :---: |
| **Organización** | Estructura de carpetas correcta en `src/landing_page/` (`css/`, `img/`, 4 archivos `.html`). Única hoja de estilos enlazada. | 5 |
| **Semántica global** | Uso correcto de `<header>`, `<nav>`, `<main>`, `<footer>` en todas las páginas. | 5 |
| **SEO y A11y** | `<title>` único por página, `<meta name="description">` presente, atributos `alt` en imágenes. | 5 |
| **Funcionalidad** | Tabla compleja correcta. Formulario conectado al backend (atributos `name`, `action` y `method` correctos) + validación HTML5. | 5 |

### 2. Hito 1: Fundamentos CSS (15 puntos)

*Sintaxis, tipografía y modelo de caja.*

| Criterio | Requisito detallado | Puntos |
| --- | --- | :---: |
| **Unidades relativas** | `font-size` en **rem**. Márgenes y paddings en **em/rem**. (Penalización si se usa `px` en espaciados). | 5 |
| **Variables CSS** | Definición y uso de variables en `:root` para colores y fuentes. | 4 |
| **Fuentes y reset** | Importación de Google Fonts y aplicación global de `box-sizing: border-box`. | 4 |
| **Calidad código** | Código ordenado, comentado y sin repeticiones innecesarias. | 2 |

### 3. Hito 2: Dominio de Flexbox (30 puntos)

*Layout, alineación y distribución de espacios (core del proyecto).*

| Criterio | Requisito detallado | Puntos |
| --- | --- | :---: |
| **Menú navegación** | `<nav> ul` como contenedor flex. Uso correcto de `justify-content` y `align-items`. | 5 |
| **Sección Hero** | Centrado **perfecto** (vertical y horizontal) del contenido sobre la imagen de fondo usando Flexbox. | 8 |
| **Layout producto** | Estructura de dos columnas (`main` + `aside`) en `proyecto-reservas.html`. Uso de `flex-grow` para ocupar espacio restante. | 10 |
| **Galería servicios** | Uso de `flex-wrap: wrap` y `gap` para distribuir las tarjetas en el `index.html`. | 7 |

### 4. Hito 3: Responsive design (20 puntos)

*Adaptabilidad a dispositivos móviles (Mobile Friendly).*

| Criterio | Requisito detallado | Puntos |
| --- | --- | :---: |
| **Media query** | Implementación correcta de `@media` (mín. un breakpoint, ej: 768px). | 5 |
| **Menú móvil** | El menú cambia su disposición (ej. a vertical) o se adapta para uso táctil. | 5 |
| **Colapso layout** | Las columnas (`main` + `aside`) y la galería de servicios pasan a 1 sola columna (apilados verticalmente). | 10 |

### 5. Hito 4: Componentes y acabados (15 puntos)

*Interactividad y estilado profesional.*

| Criterio | Requisito detallado | Puntos |
| --- | --- | :---: |
| **Tablas** | Diseño profesional. Uso de `:nth-child(even/odd)` (efecto zebra). | 5 |
| **Formularios** | Estilado de inputs. Feedback visual usando `:focus` y validación `:valid`/`:invalid`. | 5 |
| **Transiciones** | Suavizado de cambios de estado (`hover`) en botones y enlaces con `transition`. | 5 |

### Bonus (puntos extra)

*Opcional para subir nota (máx. +10 pts).*

| Criterio | Requisito detallado | Puntos extra |
| --- | --- | :---: |
| **Efecto parallax** | `background-attachment: fixed` en la imagen del Hero. | +5 |
| **CSS Grid** | Implementación de Grid en la tabla o galería (además de cumplir los requisitos de Flexbox en otras áreas). | +5 |

### Penalizaciones comunes

Se aplican en los dos caminos.

- **Uso de `px` en layout/fuentes:** -5 a -10 puntos.
- **Falta de validación HTML5 en formulario:** -5 puntos.
- **El sitio "se rompe" (scroll horizontal) en móvil:** -10 puntos.
- **Entrega incompleta (faltan archivos):** proporcional al contenido faltante.
- **Código desordenado o sin comentarios:** -5 puntos.
- **No seguir la estructura de carpetas:** -5 puntos.

## Anexo IV: Rúbrica del camino B

Sobre un total de **100 puntos**.

| Bloque | Qué se evalúa | Puntos |
| --- | --- | :---: |
| **Requisitos del camino A** | Las secciones 3 a 5 cumplidas, comprobadas con la rúbrica del camino A como lista de control. | 15 |
| **La web** | Referencias, sistema de diseño en variables, **coherencia entre las 4 páginas**, portada profesional, contenido real, responsive a 3 anchos, extras. Que dé gusto verla. | 25 |
| **Medidas y accesibilidad** | Lighthouse y peso medidos y valorados, optimización de lo que no tenga justificación, antes/después, validadores del W3C, contraste AA, teclado, `prefers-reduced-motion`. No se puntúa la cifra, sino la calidad de la decisión. | 15 |
| **Proceso** | Bitácora escrita a lo largo del proyecto y con el porqué de cada decisión, pieza propia e historial de *commits*. | 20 |
| **Presentación** | Criterio, método y coherencia demostrados con ejemplos concretos, medidas, lo aprendido y claridad. | 25 |

Sin el bonus del camino A: el parallax y Grid ya forman parte de los extras.

> [!IMPORTANT]
> **Mínimos del camino B.** Si falta cualquiera de estos, la nota máxima es **4**:
>
> - Camino declarado en el `README.md` desde el principio.
> - Requisitos de las secciones 3 a 5 cumplidos.
> - Web publicada en GitHub Pages.
> - Bitácora (`REFLEXION.md`) y pieza propia entregadas.
> - Vídeo de la presentación entregado.
> - No es un *zero-shot*: hay referencias, iteraciones y revisión propia, visibles en el historial, la bitácora y la presentación.

## TL;DR: entregables

Todo se entrega como enlaces en la tarea de Aules del espacio de **Proyecto Intermodular** (solo si no lo cursas, en la de LMSGI: ver [dónde se entrega](#dónde-se-entrega)).

- **Camino A (sin IA, o con la IA solo como tutor):**
  - El enlace al monorepo. Lo demás ya lo miro yo allí.
  - Si la has publicado en GitHub Pages, el enlace a la web publicada.
- **Camino B (con IA):**
  - El enlace al monorepo.
  - El enlace a la web publicada en GitHub Pages.
  - El enlace al vídeo de YouTube.
