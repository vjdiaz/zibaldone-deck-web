# Registro

Histórico de las decisiones sobre la presentación, adoptadas o rechazadas, en forma de informes y memorandos. La relación de documentos está en [INDEX.md](./INDEX.md).

Las ideas y pruebas que aún no son una decisión van en [`zibaldone/`](../zibaldone/README.md).

## Qué se registra

Lo que condiciona la presentación y convendrá recordar más adelante:

- el público, el objetivo y el mensaje central;
- las secciones, su orden y lo que se deja fuera;
- los ejemplos o casos que la recorren;
- el diseño general y los componentes nuevos.

Las erratas, los retoques de redacción y los ajustes visuales se hacen directamente en `src/`, sin registrarlos.

## Cómo añadir un documento

1. Elige el tipo, que determina la subcarpeta:
   - **Informe**, en `informes/`: expone un asunto con detalle, con su contexto, las alternativas y la conclusión.
   - **Memorando**, en `memorandos/`: deja constancia breve de una decisión concreta y su motivo.
2. Crea en ella `AAAA-MM-DD-HHMM-tipo-tema.md`, por ejemplo `memorandos/2026-01-31-1030-memorando-orden-de-las-secciones.md`, con esta cabecera:

   ```yaml
   ---
   tipo: memorando
   titulo: Título del documento
   fecha: AAAA-MM-DD HH:MM
   arnes: Nombre del arnés
   modelo: Nombre del modelo (identificador)
   ---
   ```

   `fecha` es la de creación, con la hora local en formato de 24 horas, que ordena las decisiones de un mismo día. En el nombre del fichero la hora va sin dos puntos, porque algunos sistemas no los admiten. Por su parte, `arnes` es la herramienta con la que se escribió y `modelo`, el LLM utilizado. Si lo escribe una persona sin asistencia, pon `ninguno` en los dos últimos. Si no conoces un dato, escribe `desconocido`.
3. Añade su fila al final de la tabla de [INDEX.md](./INDEX.md), con la misma fecha y hora, el enlace al documento en su subcarpeta y una descripción breve.

Cada decisión lleva un identificador: `DEC-nn` si se adopta y `REJ-nn` si se rechaza. La numeración empieza en `01` y continúa a partir del último usado. Indica los identificadores en la descripción del índice, para poder localizarlos desde ahí.

## Del registro a la presentación

Si la decisión afecta a `src/`, indica en el documento qué páginas o secciones cambian y aplícala después de registrarla. El documento explica qué se decidió y por qué; el contenido final está solo en `src/`.

## Cómo corregir o sustituir una decisión

Los documentos registrados no se reescriben, porque reflejan lo que se decidió en su fecha. Si una decisión cambia, crea un documento nuevo que cite el identificador de la anterior y explique el cambio. Solo se corrigen erratas y enlaces rotos.
