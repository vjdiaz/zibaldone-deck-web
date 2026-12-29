# zibaldone-deck-web

Plantilla para preparar presentaciones en forma de página web, trabajando con agentes de IA como Claude Code, Codex u OpenCode.

Una presentación se decide poco a poco: a quién se dirige, qué se cuenta, en qué orden, qué se deja fuera. Por el camino se generan guiones, versiones y pruebas, y es fácil perder de vista qué se decidió y por qué. La plantilla separa ese proceso en tres carpetas:

- **`zibaldone/`**, para explorar: ideas, guiones, propuestas y pruebas, sin valor de decisión.
- **`registro/`**, para decidir: informes y memorandos fechados con cada decisión adoptada o rechazada y su motivo.
- **`src/`**, para presentar: la página web, que recoge lo decidido y se puede publicar sola.

La web está hecha con HTML, CSS y JavaScript, y se abre con doble clic, sin instalar dependencias ni generar nada. Incluye navegación con teclado, modo presentación, un muestrario de componentes y exportación a PDF.

El `AGENTS.md` de cada proyecto indica a los agentes cómo trabajar con las tres carpetas, y `docs/` contiene el manual de la web. Para verla sin instalarla, descarga este repositorio y abre `plantilla/src/index.html`.

## Instalación y uso

Necesitas [Node.js](https://nodejs.org/), solo para la descarga, y [git](https://git-scm.com/).

1. Descarga la plantilla en una carpeta nueva:

   ```bash
   npx giget@latest gh:vjdiaz/zibaldone-deck-web/plantilla mi-presentacion
   ```

2. Abre `mi-presentacion/src/index.html` para comprobar que funciona.
3. Crea el historial de git del proyecto:

   ```bash
   cd mi-presentacion
   git init -b main
   git add .
   git commit -m "chore: agrega la estructura base de la presentación"
   ```

4. Escribe el título y la descripción en el `README.md` del proyecto. Si no lo haces, `AGENTS.md` pide al agente que te los pregunte en la primera sesión.
5. Sigue el apartado «Empezar» de `docs/manual.md`.

La carpeta debe ser nueva o estar vacía: si ya tiene contenido, giget se detiene sin modificar nada. Para usar la carpeta actual, escribe `.` en lugar de `mi-presentacion` y omite `cd`. Si la presentación va dentro de un proyecto que ya usa git, omite el paso 3 y confirma la carpeta como cualquier otro cambio.

### Qué es giget

[giget](https://github.com/unjs/giget) es una herramienta de código abierto, mantenida por UnJS, que descarga los archivos de un repositorio sin su historial de git. No hay que instalarla: `npx` la ejecuta directamente. Por eso cada presentación es una copia independiente, que puedes modificar con libertad.

### Conectar un repositorio remoto

Si quieres subir el proyecto, crea un repositorio vacío y conéctalo:

```bash
git remote add origin <URL de tu repositorio>
git push -u origin main
```

### Llevar mejoras a una presentación ya creada

Los cambios posteriores de la plantilla no llegan a las presentaciones ya creadas. Si quieres incorporarlos, copia a mano los ficheros de `src/css/` y `src/js/` que hayan cambiado. Antes, compara las dos versiones para no perder lo que hayas adaptado, sobre todo en `src/css/tokens/` y en los componentes interactivos propios.

## Flujo de trabajo de los proyectos

1. **Explorar.** Las ideas y pruebas se guardan en `zibaldone/`, con formato libre. `zibaldone/notes.md` es un guion para empezar.
2. **Decidir.** Cuando una propuesta se adopta o se rechaza, se escribe un informe o un memorando en `registro/` y se anota en `registro/INDEX.md`, donde personas y agentes pueden consultar qué se ha decidido.
3. **Construir.** Lo adoptado se lleva a `src/`.

Las correcciones menores, como una errata o un ajuste visual, se hacen directamente en `src/`.

## Desarrollo

Lo que recibe cada proyecto está en [`plantilla/`](./plantilla/), tal como se descarga. Su `README.md` y su `AGENTS.md` están escritos para esos proyectos, no para este repositorio: tenlo en cuenta si editas la plantilla con un agente.

`LICENSE` está repetido en `plantilla/` para que acompañe a cada copia: si cambias uno, cambia el otro.

Los commits siguen [Conventional Commits](https://www.conventionalcommits.org/es/).



## Licencia

[MIT](./LICENSE). Se refiere a la plantilla, no al contenido de las presentaciones que hagas con ella.
