---
questions:
  - ¿Cómo abro el acceso de un estudiante?
  - ¿Cómo respondo a la convocatoria de un socio?
  - ¿Cómo envío un mensaje a una selección de estudiantes?
---
# Estudiantes salientes

Los estudiantes que usted envía de movilidad. Aquellos que acoge tienen
[su propia lista](etudiants-entrants.md), y cada uno tiene [su expediente](fiche-etudiant.md).

## Estudiantes salientes

**Para qué sirve.** Encontrar la totalidad de los estudiantes de su institución que se van
de movilidad, seguir en qué punto está cada uno y actuar sobre varios de ellos a la
vez.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Cada fila es un estudiante. La lista se ordena y se filtra por todas
sus columnas — nivel, campus, año, campañas, tags, estado de acceso. Casi todos los
filtros aceptan **varios valores a la vez** — dos nacionalidades, tres promociones, dos
estados de nominación — y proponen un valor «vacío» para encontrar lo que no está
cumplimentado. Dos columnas indican en qué punto está su cuenta: **Access** — si la
invitación ha salido — y **Connected** — si la ha usado.

Al seleccionar varios estudiantes, usted les abre los accesos, pone o retira tags, envía
un correo electrónico, un mensaje interno o un recordatorio — en una sola operación.
**Select all N** extiende la selección a todo lo que los filtros retienen, más allá de la
página mostrada. La lista se importa y se exporta desde una hoja de cálculo.

**Mobility status** muestra **una pastilla por campaña**, la más reciente primero: campaña,
estado, periodo, destino, tipo de acuerdo — cada elemento en cuanto se conoce. Una
movilidad fuera de campaña tiene su pastilla «No campaign»; una pastilla en gris es una
movilidad que no se hará (preferencia rechazada, renuncia, nominación rechazada). Un clic
abre la movilidad en el expediente del estudiante.

El filtro de la columna cruza **Status**, **Campaign**, **Period**, **Destination** y
**Agreement type**, y todos los criterios deben darse **en la misma pastilla**: «campaña
A + Accepted» no encuentra a un estudiante aceptado en otra campaña.

![Lista de los estudiantes salientes con la barra de acciones agrupadas](../assets/screenshots/etudiants-sortants.png)

*Sus estudiantes salientes. La barra de arriba aparece en cuanto se hace una selección y reúne las acciones aplicables a todo el lote. Haga clic en la imagen para ampliarla.*

**Caso de uso.**
> El coordinador filtra por la promoción de Máster, selecciona a los 40 estudiantes
> afectados y les abre el acceso a la plataforma de una vez.

!!! note "Nominar a un estudiante"
    La nominación en un socio no parte de esta lista: se realiza desde la
    [campaña](campagnes.md), una vez que el estudiante está asignado a un
    destino.

## Sacar el informe de movilidad Erasmus+

**Para qué sirve.** Producir, en un solo gesto, la tabla que la Agencia espera sobre sus
movilidades: una fila por movilidad, con los códigos y las duraciones, en lugar de
reconstruirla a mano.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** En **Import / Export**, la entrada **Erasmus+ mobility report** da un
libro de **una fila por movilidad aceptada** — un estudiante que ha salido dos veces cuenta
dos filas. Las columnas son fijas, en el orden esperado: sentido, apellido, nombre,
institución socia y su país, **código Erasmus** del socio, tipo de acuerdo, tipo de
movilidad (estudios o prácticas), **nivel EQF**, **código ISCED**, fechas de inicio y de
fin, y la **duración en meses** calculada sobre meses de treinta días.

La exportación sigue a su pantalla: **las filas marcadas** si ha marcado alguna, y si no
**todos los estudiantes que sus filtros dejan ver**. El filtro **Año** vale por tanto como
selección de año; sin él, salen todos los años.

La misma entrada existe en la lista de [estudiantes entrantes](etudiants-entrants.md): la
columna de sentido distingue los dos.

![El menú Import / Export abierto en *Erasmus+ mobility report*](../assets/screenshots/etudiants-export-erasmus.png)

*El menú **Import / Export** abierto en *Erasmus+ mobility report*: la descripción bajo la entrada recuerda lo que contiene el libro.*

!!! note "Una fecha ausente sigue siendo una casilla vacía"
    Las fechas vienen primero de las llegadas y salidas **certificadas**, luego de las
    fechas del contrato de estudios, y después de la ventana de referencia del periodo. Si
    nada de eso existe, la casilla queda **vacía**: nunca una fecha inventada, que
    falsearía la duración y el informe.

**Caso de uso.**
> Para el informe de fin de año, la gestora filtra por el curso académico, saca el libro, y
> solo le queda comprobar las pocas filas a las que les faltan fechas.

## Responder a las convocatorias de sus socios

**Para qué sirve.** Cuando un socio le pide sus nominaciones mediante una convocatoria,
todo ocurre en una sola página — se acabaron las listas de estudiantes enviadas por correo.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** **Outgoing ▸ Calls** enumera las convocatorias recibidas; una pastilla
cuenta las que aún esperan su respuesta. La página de una convocatoria recuerda sus
periodos, su fecha límite y el acuerdo en cuestión, y después usted compone su lista en
**Students you nominate**: arrastre a sus estudiantes, añádalos uno a uno con **Add a
student**, o suba un archivo con **Import a list**. **Send N nominations** lo envía todo al
socio.

¿Su lista cambia después del envío? Corríjala y haga clic en **Update your nominations**:
el socio ve exactamente lo mismo que usted. Y si este año no envía a nadie, **No
nomination this year** se lo dice con claridad — sus recordatorios se detienen.

Cuando usted nomina desde una [campaña](campagnes.md), la ventana le propone responder a
una convocatoria en curso o nominar **fuera de convocatoria**: la nominación llega
entonces ordenada en el expediente correcto en el espacio del socio.

![La página de respuesta a una convocatoria de nominación](../assets/screenshots/appels-repondre.png)

*La convocatoria de un socio: sus expectativas a la izquierda, su lista de estudiantes a nominar, y el envío en un clic.*

**Caso de uso.**
> Un socio español pide sus nominaciones para el otoño. La coordinadora arrastra a sus
> cuatro estudiantes asignados, añade un quinto a mano y envía — el socio recibe el aviso
> en el minuto.
