# AGENTS.md

Instrucciones para los agentes que trabajen en este proyecto: una presentación en forma de página web. El título, la descripción y la estructura completa están en `README.md`.

## Primera sesión

Si `README.md` conserva los textos «Título de la presentación» o «Descripción de la presentación en una frase.», pregunta a la persona los datos que falten y complétalos, también en `src/index.html` (`<title>`, `description` y `<h1>`). Después, elimina esta sección.

## Dónde está cada cosa

| Ruta | Contenido |
| :--- | :--- |
| `zibaldone/` | Exploración: ideas, guiones y pruebas, sin valor de decisión |
| `registro/` | Histórico de decisiones adoptadas y rechazadas |
| `src/` | La presentación web, que recoge lo decidido |
| `docs/` | Manual de la web y criterios para elegir componente |

Cuando aparezca una carpeta principal nueva, añádela a esta tabla.

## Explorar, decidir y construir

- **Las ideas, guiones, comparativas y pruebas** van en `zibaldone/`. No las trates como decisiones ni las lleves a `src/` por iniciativa propia.
- **Antes de proponer un cambio importante**, consulta `registro/INDEX.md`: puede que la alternativa ya se haya rechazado, con su motivo.
- **Las decisiones las toma la persona.** Cuando adopte o rechace una propuesta, escribe un informe en `registro/informes/` o un memorando en `registro/memorandos/`, con el formato y la cabecera que explica `registro/README.md`, y anótalo en `registro/INDEX.md`.
- **Después de registrar una decisión adoptada**, aplícala en `src/` si le afecta.
- **Qué se registra**: lo que condiciona la presentación, como el público, el mensaje central, las secciones y su orden, lo que se descarta, el diseño general o un componente nuevo. Las erratas, los retoques de redacción y los ajustes visuales se hacen directamente en `src/`.
- **Si te piden un cambio en `src/` que contradice una decisión registrada**, avisa antes de hacerlo. Si se confirma, regístralo como cambio de criterio.
- **En la cabecera, pon tu arnés y tu modelo reales.** Si no los conoces, escribe `desconocido`.
- **Toma la fecha y la hora del sistema**, por ejemplo con `date "+%Y-%m-%d %H:%M"`. No las estimes.
- **No reescribas documentos ya registrados.** Un cambio de criterio va en un documento nuevo que cite al anterior.

## Escribir en `src/`

- Sigue `docs/manual.md`, que explica cómo es una diapositiva y qué se escribe a mano.
- Usa los componentes de `src/pages/componentes.html` y elígelos según `docs/componentes.md`. Crea uno nuevo solo si ninguno sirve.
- Una idea por diapositiva.
- Al cambiar un `id`, revisa la lista de «Contenidos» y los enlaces que apuntan a él.
- `src/` se publica sola: no enlaces desde ella a ficheros de otras carpetas ni añadas dependencias que haya que instalar o generar.

## Commits

- Siguen Conventional Commits: `tipo: descripción`, con `feat`, `fix`, `docs`, `refactor`, `test` o `chore`.
- Cada commit recoge un cambio con sentido propio.
- Haz commit o push solo cuando se te pida.

## Idioma

La documentación y los commits se escriben en español.
