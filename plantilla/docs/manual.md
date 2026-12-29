# Manual de la presentación web

Cómo escribir, presentar, exportar y publicar la presentación de `src/`: pestañas, índice lateral, navegación con teclado, modo presentación y exportación a PDF. Son ficheros HTML, CSS y JavaScript que se abren con doble clic: no hay nada que instalar ni que generar.

## Empezar

Las rutas de este manual parten de la carpeta de la presentación, la que contiene `zibaldone/`, `registro/`, `docs/` y `src/`. Qué hay en cada una se explica en su [README.md](../README.md).

1. Abre `src/index.html`. Verás dos presentaciones de ejemplo: un **esqueleto** para rellenar y un **muestrario** con todos los componentes.
2. Escribe tus ideas en `zibaldone/notes.md` y registra lo que decidas (véase [De las ideas a las diapositivas](#de-las-ideas-a-las-diapositivas)).
3. Pon tus datos en `src/index.html`: título, institución, descripción y logotipo. Escribe también el título y la descripción en `README.md`.
4. Escribe las diapositivas en `src/pages/presentacion.html`, copiando del muestrario los componentes que necesites. Recarga el navegador para ver los cambios.
5. Cuando ya no necesites el muestrario, [quítalo](#añadir-o-quitar-una-presentación).

## De las ideas a las diapositivas

1. **Explora en `zibaldone/`.** `notes.md` es un texto seguido, organizado por temas, que sirve de embrión de la presentación. No es un guion de diapositivas: una sección puede acabar en tres, en una o en ninguna.
2. **Decide en `registro/`.** Cuando tengas claro qué se cuenta y en qué orden, déjalo por escrito como explica [registro/README.md](../registro/README.md). Bastan unas líneas en un memorando.
3. **Construye en `src/`.** Escribe las diapositivas según lo decidido. Desde ese momento no hay que sincronizar nada: las notas pueden guardar ideas que no caben en pantalla.

Nada pasa de una carpeta a otra de forma automática: se hace a mano o con ayuda de un agente de IA. Estas son peticiones razonables para cada paso:

- «Lee `zibaldone/notes.md` y propón en el zibaldone dos estructuras distintas para una charla de 20 minutos».
- «Adoptamos la segunda estructura. Regístralo en un memorando, con el motivo por el que descartamos la primera».
- «Escribe en `src/pages/presentacion.html` las diapositivas de la estructura registrada en `DEC-01`, a partir de `zibaldone/notes.md`».

`AGENTS.md` ya indica a los agentes que usen los componentes del muestrario, elijan según [componentes.md](./componentes.md) y sigan este manual.

## Cómo es una diapositiva

Cada diapositiva es un `<section>` dentro de `<main>`:

```html
<section class="diapositiva" id="/tema-un-aspecto" data-seccion="Tema">
  <header class="banda"><h2><span class="seccion">Tema</span> <span class="subtitulo">Un aspecto</span></h2></header>
  <div class="cuerpo">
    <p>Contenido…</p>
  </div>
</section>
```

- `id` es su dirección (`presentacion.html#/tema-un-aspecto`). Empieza por `/`, no lleva espacios ni tildes y no se repite en la página.
- `data-seccion` la agrupa en el índice lateral. Las de una misma sección deben ir seguidas.
- Si la sección solo tiene una diapositiva, o es la primera y general, quita el `<span class="seccion">` y deja el nombre de la sección en `subtitulo`.
- La portada es distinta: lleva la clase `portada` y no tiene `banda` ni `cuerpo`.

**Se crean solos**: el índice lateral, la numeración, los botones, la barra de progreso y el visor de imágenes.

**Se escriben a mano**: la lista de la diapositiva «Contenidos» (`<ol class="indice">`) y los enlaces entre diapositivas (`<a href="#/tema">`). Revísalos al cambiar un `id`: un enlace roto lleva a la portada, sin avisar.

## Componentes

Todos están en `src/pages/componentes.html`. Busca el que quieras, copia su HTML y cambia el texto. Cuándo conviene cada uno se explica en [componentes.md](./componentes.md).

| Componente | HTML | Detalles |
|---|---|---|
| Aviso | `<aside class="aviso nota">` | También `consejo`, `atencion` y `peligro` |
| Tarjetas | `<ul class="tarjetas c3">` | `c2` para dos columnas; con `<ol>` se numeran |
| Cifras | `<ul class="cifras">` | Cada elemento empieza por `<strong>` |
| Pasos | `<ol class="pasos">` | Cada elemento empieza por `<strong>` |
| Línea temporal | `<ol class="linea-tiempo">` | Cada elemento empieza por la fecha en `<strong>` |
| Llave | `<div class="llave">` | Un `<h3>` y un `<ul>` |
| Columnas | `<div class="columnas">` | Un `<div>` por columna. `separadas` añade una línea; `style="--cols: 2fr 1fr"` fija la proporción y hace falta si hay más de dos |
| Comparativa | `<div class="comparativa">` | Dos `<div>`, con `<h3>` y `<ul>`. `mal-bien` los pinta de rojo y verde |
| Lateral | `<div class="lateral">` | Dos elementos en paralelo |
| Con figura | `<div class="con-figura">` | Un `<div>` con el texto y una figura |
| Figura ampliable | `<figure class="diagrama">` | Incluye un botón con `data-ampliar`. Describe la imagen en `alt` |
| Icono en línea | `<img class="icono" alt="">` | Es decorativo: `alt` vacío |
| Resaltado, centrado | `class="resaltado"`, `class="centrado"` | En un `<p>` y en un `<div>` |
| Etiqueta | `<span class="etiqueta info">` | También `exito`, `atencion`, `peligro` o ninguno |
| Tecla, texto suave | `<kbd>`, `<span class="suave">` | |
| Tabla | `<table>` | Repite en `data-col` el nombre de la columna: se usa en pantallas estrechas |
| Código | `<figure class="codigo editor">` | También `terminal` y `simple`. Incluye el botón de copiar |
| Árbol de carpetas | `<ul class="arbol">` | Carpetas con `<details open>`; descripción en `<span class="desc">` |
| Pestañas entre diapositivas | `<nav class="ficheros">` | Se repite en cada una; la actual lleva `aria-current="page"` |
| Fichas | `<ul class="fichas" data-fichas>` | Concepto en `<strong>`, y después `equivale` y `detalle` |
| Solución | `<div class="solucion" data-solucion>` | Texto oculto tras un botón |

En los bloques de código:

- Escribe `&lt;`, `&gt;` y `&amp;` en lugar de `<`, `>` y `&`.
- El contenido de `<pre>` va pegado al margen izquierdo, porque los espacios se ven.
- El color se pone a mano con `<span class="com">` (comentarios), `clave` (claves) y `tit` (títulos).

## Añadir o quitar una presentación

Para **añadirla**:

1. Copia `src/pages/presentacion.html` con otro nombre y cambia su `<title>`, la `description` y el `<h1>`.
2. Añade su pestaña en `<nav class="pestanas">` de **todas** las páginas. En cada página, solo su propia pestaña lleva `aria-current="page"`.
3. Añade su acceso en `<nav class="accesos">`, en `src/index.html`.
4. Si quieres, crea sus notas en `zibaldone/`.

Para **quitarla**, borra su página, su pestaña en las demás páginas y su acceso en `src/index.html`. Sus notas del zibaldone pueden quedarse.

## Cambiar el diseño

| Fichero de `src/css/tokens/` | Parámetro | Efecto |
|---|---|---|
| `color.css` | `--gama` | Tono (0-360) de todos los colores, salvo los de avisos, etiquetas y parte del código: 210 azul, 145 verde, 351 granate |
| `tipografia.css` | `--fuente-principal`, `--fuente-mono` | Familias tipográficas |
| `tipografia.css` | `--letra-min`, `--letra-max` | Límites del tamaño de letra según la ventana |
| `espacio.css` | `--densidad` | Multiplica todos los espacios (1 = normal) |

- **Logotipo**: sustituye `src/img/logo.svg`. Si usas otro nombre o formato, cambia la ruta en `src/index.html` y en cada página: sale en la portada y en `<link rel="icon">`. Cambia también su `alt`.
- **Los SVG no heredan `--gama`**: si la cambias, sustituye también `hsl(351` en los ficheros de `src/img/`.
- **Las fuentes no van incluidas**: Montserrat y JetBrains Mono solo se ven si están instaladas en el equipo; si no, se usa la del sistema.

## Añadir un componente interactivo

`solucion` sirve de modelo. Para crear otro, por ejemplo `votacion`:

1. **HTML**: escríbelo en la diapositiva, con un atributo `data-votacion` en el elemento exterior.
2. **Comportamiento**: añade en `src/js/interactivos.js` un `todos('[data-votacion]', (caja) => { … })`. Llama a `avisar()` si cambia el tamaño del componente, para que la letra se reajuste en modo presentación.
3. **Estilo**: añádelo en `src/css/interactivos.css`, usando las variables de `css/tokens/`.

El contenido debe poder leerse sin JavaScript. Pon la clase `solo-js` a los botones y demás controles: así no aparecen sin JavaScript ni en el PDF. Si el componente oculta texto, muéstralo al imprimir en `src/css/impresion.css`.

## Presentar, exportar y publicar

- **Teclado**: `←` `→` o `RePág` `AvPág` para moverse, `Inicio` y `Fin`, `F` para pantalla completa y `Esc` para salir.
- **Tamaño**: en modo presentación y en el PDF, la letra se reduce hasta que la diapositiva cabe. Si queda pequeña, reparte el contenido en dos.
- **PDF**: abre la presentación en Google Chrome y elige Imprimir → Guardar como PDF. Sale una diapositiva por hoja.
- **Publicar**: sube la carpeta `src/` a cualquier alojamiento de páginas estáticas. El zibaldone y el registro quedan fuera.

## Si algo falla

| Síntoma | Causa probable |
|---|---|
| Un enlace lleva a la portada | El `id` de destino no existe o ha cambiado |
| Una sección sale repartida o mal agrupada en el índice | `data-seccion` no está escrito igual en todas sus diapositivas |
| Varias diapositivas aparecen juntas o desaparecen | Falta un `</section>` o un `</div>` |
| No se ve una imagen | Desde `src/pages/`, la ruta empieza por `../img/` |
| El código sale desplazado o incompleto | Hay sangría dentro de `<pre>` o un `<` sin escapar |
