# Seguimiento de las movilidades

Una vez conectado el [itinerario](parcours.md), el seguimiento responde a la única pregunta que uno se
hace al abrir un expediente: **¿en qué punto está este estudiante, y tengo algo que hacer?**

El mismo seguimiento sirve en los dos sentidos — los estudiantes que usted envía y los que
acoge — con las mismas palabras, las mismas vistas y los mismos filtros.

## Las tres fases de una movilidad

**Para qué sirve.** Ordenar los expedientes por orden del tiempo más que por orden de las
etapas. No se gestiona igual a alguien que no se ha ido que a alguien que ya ha
vuelto.

**Para quién.** <span class="al-audience">todo el equipo de movilidad</span>

**Cómo funciona.** Cada etapa de un itinerario declara su fase, y la fase de un expediente
es **la primera que no está cerrada**. No es, por tanto, declarativa: se deduce
del trabajo realmente hecho.

| Fase | Leído en un expediente | Lo que abarca |
|---|---|---|
| **Before the mobility** | *Not departed* | todo lo que precede a la salida: documentos, contrato de estudios, seguro |
| **During the mobility** | *On site* | la estancia: llegada confirmada, asignaturas, seguimiento in situ |
| **After the mobility** | *Returned* | el regreso: certificado de salida, expediente de notas, opinión |
| **Closed** | *Closed* | el expediente está cerrado |

!!! info "Una fase se deduce, no se introduce"
    Usted no desplaza a un estudiante de una fase a otra a mano. Haga avanzar las
    etapas — o deje que los reflejos se marquen — y la fase sigue. Un expediente terminado lo dice
    incluso sin fecha de cierre.

## Dos vistas del mismo seguimiento

**Para qué sirve.** La tabla para tramitar, el kanban para anticiparse.

**Cómo funciona.** Las dos vistas comparten la misma barra de herramientas: búsqueda, ordenación,
filtros, elección de las columnas, vistas guardadas y exportación.

La **tabla** alinea los expedientes en filas, con el avance en cifras, la etapa en curso y
a quién se espera. Nueve columnas opcionales se añaden y se ordenan: **Destination**,
**City**, **Country**, **Region**, **Period**, **Level**, **Field of study**,
**Agreement**, **Workflow**.

El **kanban** da una columna por fase y una tarjeta por estudiante. Cada columna se desplaza
dentro de sí misma, su título sigue visible, y el indicador de la cabecera dice cuántos expedientes han
**superado** la etapa — reflejos incluidos. Usted elige hasta trece datos para hacer
aparecer en las tarjetas, y toda la tarjeta lleva al expediente.

La búsqueda del kanban **propone filtros mientras usted escribe**: Destination, City,
Country, Region, Period, Level, Field of study, Agreement, Phase.

![El seguimiento en vista de tabla](../assets/screenshots/suivi-mobilite-tableau.png)

*La vista de tabla: el avance, la fase, qué se espera y de quién, y la columna Reminder.*

![El seguimiento en kanban](../assets/screenshots/suivi-mobilite-kanban.png)

*El kanban: una columna por fase, una tarjeta por estudiante, y debajo de cada tarjeta los documentos todavía pendientes.*

!!! tip "La exportación recoge lo que usted tiene ante los ojos"
    El botón **Export what is on screen** recoge sus filtros, sus columnas mostradas y
    su ordenación. Está disponible en las dos vistas y en los dos sentidos.

## Dónde encontrarlo

**Cómo funciona.** El seguimiento aparece en cuatro sitios, y siempre es la misma pantalla:

- **Outgoing ▸ Mobility**, que enumera sus campañas, y después **la pestaña Mobility de una
  campaña** — todos los salientes de esa campaña. Si no hay ningún
  itinerario conectado, la pestaña dice qué falta y propone conectarlo allí mismo;
- **Incoming ▸ Mobility**, que enumera sus sesiones de acogida, y después **una sesión** — todos
  los entrantes de esa sesión;
- **la pestaña Mobility de una ficha de estudiante** — un bloque por movilidad: un estudiante que se ha ido dos
  veces tiene dos expedientes, cada uno con sus fechas y su avance;
- **el panel de control**, que da el resumen por fase.

![La lista Outgoing ▸ Mobility](../assets/screenshots/mobilites-sortantes.png)

*Outgoing ▸ Mobility: una línea por campaña, con su itinerario, su año y sus estudiantes en seguimiento.*

La cabecera de una movilidad se lee siempre de la misma manera: **dónde**, **qué**, **cuándo** — el
socio con su logotipo, la familia de acuerdo, el periodo. Y la ruta de navegación baja hasta
la sesión abierta.

## Lo que falta, y cómo reclamarlo

**Para qué sirve.** Ver de un vistazo quién debe todavía qué, y reclamárselo sin cambiar
de pantalla.

**Cómo funciona.** En el kanban, cada tarjeta enumera los **documentos todavía pendientes** en su
fase — no entregados o rechazados —, con una etiqueta **Overdue** cuando el vencimiento de la etapa
ha pasado. Una etapa validada ya no debe nada, se haya entregado lo que se haya entregado. En la vista
de tabla, la columna **Reminder** indica el número de documentos pendientes.

Se reclama de tres maneras: la campana de una tarjeta (al pasar el ratón), la campana de una columna para
todos sus estudiantes, o la de la columna **Reminder**. La ventana solo propone los
documentos todavía pendientes, con los de la fase ya marcados: desmarque lo que no quiera
pedir, y después **Send the reminder**.

![La ventana de recordatorio de una columna](../assets/screenshots/suivi-mobilite-relance.png)

*Reclamar a toda una columna: los documentos de la fase están marcados, los de las demás fases se proponen debajo.*

!!! warning "Un recordatorio reciente no bloquea nada"
    Si algunos estudiantes ya han recibido un recordatorio en los dos últimos días, la ventana lo
    señala antes del envío — pero recibirán este de todos modos.

Los recordatorios salen también hacia sus **entrantes** — los de sus sesiones de acogida, nunca
los de otra institución.

**Caso de uso.**
> A finales de septiembre, la columna «During the mobility» muestra seis estudiantes sin certificado
> de llegada. Un clic en la campana de la columna, el documento ya está marcado: los seis reciben
> el recordatorio.


## La línea de tiempo de la movilidad

**Para qué sirve.** Leer una movilidad en el tiempo, no en lista: desde el primer deseo hasta el
cierre.

**Cómo funciona.** La línea de tiempo lleva fechas reales y distingue sus dos fuentes — lo que
viene de la campaña y lo que viene del itinerario. No retrocede en el tiempo, y el día
en curso no se cuenta como pasado. Las fechas de campaña figuran allí aunque el estudiante no haya
presentado ningún deseo.

Es también lo que muestra la [agenda](agenda.md) de un estudiante: la línea de tiempo fechada de su
movilidad, ordenada en **con retraso**, **por venir** y **pasado**.

## A quién se espera

**Cómo funciona.** En cada línea y cada tarjeta, **Waiting on** dice quién tiene la
pelota: el estudiante, usted, o nadie cuando la etapa es un reflejo. Una etapa que no bloquea
nada está **pendiente**, no en espera — el matiz evita buscar un bloqueo que no existe.

Los atajos llevan directamente al objeto nombrado: el nombre de un estudiante abre su ficha, el
nombre de un itinerario abre su taller, la pastilla de un expediente abre la pantalla de introducción.

**Caso de uso.**
> A finales de septiembre, la coordinadora abre la pestaña Mobility de la campaña. El kanban muestra
> cuatro expedientes todavía en *Not departed* cuando las clases ya han empezado. Filtra por
> **Waiting on: usted**, ve tres contratos de estudios que esperan su firma, los tramita,
> y las tres tarjetas pasan solas a *On site*.
