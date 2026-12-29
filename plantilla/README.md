# Título de la presentación

Descripción de la presentación en una frase.

Para verla, abre `src/index.html` en el navegador: no hay que instalar nada.

## Flujo de trabajo

El proyecto separa lo que se explora, lo que se decide y lo que se presenta:

1. **Explorar**, en `zibaldone/`: ideas, guiones, propuestas y pruebas, sin valor de decisión. Se puede empezar por `zibaldone/notes.md`.
2. **Decidir**, en `registro/`: cuando una propuesta se adopta o se rechaza, se deja constancia en un informe o un memorando fechado. La relación está en `registro/INDEX.md` y el procedimiento, en `registro/README.md`.
3. **Construir**, en `src/`: lo adoptado se lleva a las diapositivas, copiando los componentes del muestrario.

Las correcciones menores, como una errata o un ajuste visual, se hacen directamente en `src/`, sin pasar por el registro.

Cómo escribir las diapositivas, presentarlas, exportarlas a PDF y publicarlas se explica en [docs/manual.md](./docs/manual.md); conviene empezar por su apartado «Empezar».

## Estructura

```text
├── README.md                 # este fichero
├── AGENTS.md                 # instrucciones para agentes de IA
├── LICENSE                   # licencia de la plantilla
├── zibaldone/                # exploración, sin valor de decisión
│   ├── README.md             # propósito de la carpeta
│   └── notes.md              # guion para organizar las ideas
├── registro/                 # decisiones adoptadas y rechazadas
│   ├── README.md             # procedimiento
│   ├── INDEX.md              # relación de documentos
│   ├── informes/
│   └── memorandos/
├── docs/
│   ├── manual.md             # cómo escribir, presentar, exportar y publicar
│   └── componentes.md        # criterios para elegir componente
└── src/                      # la web; se puede publicar sola
    ├── index.html            # entrada
    ├── pages/
    │   ├── presentacion.html # esqueleto para empezar
    │   └── componentes.html  # muestrario de componentes
    ├── css/                  # estilos; parámetros de diseño en css/tokens/
    ├── js/                   # marco, navegación e interactivos
    └── img/                  # logotipo, iconos y diagramas
```

## Commits

Siguen [Conventional Commits](https://www.conventionalcommits.org/es/): `tipo: descripción`, por ejemplo `feat: agrega la sección de conceptos`.
