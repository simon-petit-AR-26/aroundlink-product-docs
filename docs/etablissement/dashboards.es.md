# Panel de control

El panel de control es la página de inicio de su equipo: **lo que espera una acción
hoy**, y en qué punto está su movilidad en conjunto. Desde diciembre de 2026, **es usted
quien lo compone**: elige las tarjetas que se muestran y las ordena como trabaja.

![El panel de control compuesto de tarjetas: el avance por etapa, los contadores del día, los
destinos bajo tensión y los cestos de validación.](../assets/screenshots/tableau-de-bord.png)

*Un panel de control compuesto: el avance por etapa ocupa el ancho, los contadores y los destinos bajo tensión ocupan la columna de la derecha, los cestos de validación cierran la página.*

## Personalizar su panel de control: añadir, mover o quitar una tarjeta

**Para qué sirve.** Poner en lo alto de la pantalla lo que mira todas las mañanas, y hacer
desaparecer el resto.

**Para quién.** <span class="al-audience">gestor de RI / coordinador / dirección</span>

**Cómo funciona.** El botón **Customize**, arriba a la derecha, abre el modo
personalización. Sustituye la barra por tres botones:

| Botón | Lo que hace |
|---|---|
| **Add widget** | abre el **catálogo**, con un campo de búsqueda. Una tarjeta ya colocada aparece allí en gris, marcada *added* |
| **Reset** | vuelve a la disposición de origen |
| **Done** | sale del modo personalización |

En ese modo, usted **mueve una tarjeta arrastrándola**: las demás se apartan en directo y
vienen a tapar el hueco. Una **cruz** en la parte superior de cada tarjeta la quita. Una
tarjeta añadida se coloca abajo.

![El catálogo de las tarjetas abierto, ordenado por familia, las tarjetas ya colocadas en gris
y marcadas «added».](../assets/screenshots/tableau-de-bord-personnaliser.png)

*El catálogo, abierto con **Add widget**: cada familia, las tarjetas ya colocadas en gris, y un campo de búsqueda. Al fondo, las cruces de retirada aparecidas en cada tarjeta.*

!!! note "Sin botón Guardar, y sin vuelta atrás"
    Cada gesto se guarda al instante — **Done** no hace más que cerrar el modo. No hay
    anulación: una tarjeta quitada por error se vuelve a poner desde el catálogo, y
    **Reset** devuelve la disposición de origen.

**El tamaño de las tarjetas no se ajusta.** Cada una tiene su forma, y algunas **se adaptan
a lo que tienen que mostrar**: un anillo de tres partes ocupa un rectángulo, una lista larga
conserva un cuadrado grande.

!!! warning "Su disposición vive en este navegador"
    Se guarda **en el navegador que usted utiliza**, igual que la visualización de sus
    listas — todavía no en su cuenta. En otro ordenador, o después de vaciar los datos del
    navegador, recupera la disposición de origen. En navegación privada, solo dura la
    visita.

### Dos formatos: pantalla grande y ordenador portátil

El panel de control se ordena de otra forma según el espacio disponible, y **las dos
disposiciones se recuerdan por separado**:

- **pantalla grande** (a partir de 1 000 píxeles de ancho): seis columnas;
- **ordenador portátil** (de 600 a 1 000 píxeles): cuatro columnas. Mientras no lo haya
  ordenado, retoma el orden de la pantalla grande; en cuanto mueve en él una tarjeta,
  conserva su propia disposición;
- **teléfono** (menos de 600 píxeles): dos columnas, en el orden de la pantalla grande. La
  personalización no está disponible ahí.

**Reset** devuelve la pantalla grande a su origen y borra la disposición del portátil.

**Caso de uso.**
> La gestora de los salientes conserva cinco tarjetas: el avance por etapa, los documentos
> por validar, los vencimientos, los destinos bajo tensión y sus contratos de estudios. Su
> director, en la misma herramienta, muestra el crecimiento de un año a otro, los países y
> las dotaciones de beca.

## Las tarjetas disponibles

Una treintena de tarjetas, ordenadas en seis familias en el catálogo — más **una por
dotación de beca** (véase más abajo).

| Familia | Lo que se encuentra en ella |
|---|---|
| **Daily work** | el avance por etapa, los vencimientos que llegan, la actividad reciente, los acuerdos por renovar, y por qué hay estudiantes sin destino |
| **Key figures** | salientes, entrantes, socios activos, plazas ofrecidas, contactos, duración media, estudiantes sin destino |
| **To validate** | un contador por cesto de la cola de validación: nominaciones, documentos de beca, contratos de estudios, puntuaciones de idioma, otros documentos, expedientes de notas, opiniones |
| **Partners & places** | destinos bajo tensión, destinos más elegidos, instituciones de origen más representadas, reparto por país, origen de los acuerdos, plazas por periodo y por programa |
| **Mobility profile** | tipos de movilidad (estudios, prácticas, programa mixto), niveles de estudios, inclusión |
| **Trends** | el crecimiento de un año a otro |

Una tarjeta de la cola de validación abre la cola **ya filtrada por su cesto**; los
contadores abren la lista correspondiente.

Algunas tarjetas aparecen **solo si usted tiene derecho a ellas**: las de las campañas
exigen poder decidir sobre las campañas, las de beca presuponen la
[beca de movilidad](bourse.md) activada y el derecho a consultarla. Una tarjeta que
desaparece porque se ha desactivado un módulo **guarda su sitio** para el día en que vuelva.

## El seguimiento etapa por etapa de sus estudiantes

**Para qué sirve.** Ver dónde se encuentran sus estudiantes dentro de su itinerario, y
detectar el punto donde se atasca.

**Cómo funciona.** La tarjeta **Progress by step** ocupa todo el ancho. Usted alterna entre
sus **salientes** y sus **entrantes**, y después elige qué mira: una campaña que tiene un
[itinerario](parcours.md) conectado, la acogida en un socio (**Onboarding at…**), o, del
lado de los entrantes, una sesión de acogida.

Tres tarjetas de fase — **Before mobility**, **During mobility**, **After mobility** — cada
una con su indicador, y después una barra por etapa del itinerario, que da el número de
estudiantes que la han superado sobre el total. Bajo **Not started yet**, unos pequeños
contadores indican cuántos no han empezado todavía, y por qué. Sin un itinerario conectado,
el bloque lo indica: **No workflow attached here**.

**Open this list in a new tab** abre los estudiantes afectados en su lista.

**Caso de uso.**
> La coordinadora elige su campaña de primavera: la barra «Learning Agreement» está en
> 12 de 48. Un clic abre la lista de quienes aún no lo tienen.

## Salientes, entrantes, o ambos

La tarjeta de los **niveles de estudios** lleva un selector **All / Out / In**, y **recuerda
su elección para esa tarjeta**: la encuentra tal como la dejó. Las cifras son las del filtro
de nivel de sus listas Salientes y Entrantes — todos sus estudiantes, no solo los becarios.

## Seguir una dotación de beca

**Para qué sirve.** Vigilar el dinero de una dotación concreta, sin abrir el módulo de beca.

**Cómo funciona.** El catálogo ofrece **una tarjeta por dotación** a la que se le ha fijado
un importe — cada una nombrada por su programa, su año y su categoría, por ejemplo
*Erasmus+ 2026-2027 · Studies*. La tarjeta muestra un indicador de lo que está
**comprometido** sobre lo **previsto**, verde, luego naranja por encima del 85 %, rojo por
encima del 100 %, con lo que queda y el número de becas.

Un coordinador sigue así únicamente las dotaciones de las que se ocupa. Si una dotación
desaparece, su tarjeta lo dice en lugar de mostrar cero.

## Imprimir o enviar el panel de control

**Export PDF** imprime la página tal como está compuesta — los botones desaparecen al
imprimir. Es la copia que se adjunta al acta de una comisión.

!!! note "Solo lectura"
    El panel de control no modifica nada y se refiere únicamente a **su institución**. Cada
    tarjeta es un atajo hacia la pantalla donde se actúa.
