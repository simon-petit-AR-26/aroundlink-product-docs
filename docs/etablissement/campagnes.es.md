---
questions:
  - ¿Cómo creo una campaña?
  - ¿Cómo abro mi campaña a los estudiantes?
  - ¿Cómo lanzo la asignación?
  - ¿Por qué un estudiante no ve ningún destino?
  - ¿Cómo nomino a mis estudiantes en un socio?
---
# Campañas de movilidad

El módulo Campañas estructura las sesiones de candidatura: los estudiantes elegibles
ordenan sus preferencias entre las ofertas del catálogo, y la oficina de RI dirige el
conjunto — de la apertura a la colocación final — sin rehacer la lista a mano.

## Campañas de movilidad

**Para qué sirve.** Permite a una oficina de relaciones internacionales organizar una
sesión de candidatura delimitada, donde los estudiantes ordenan sus preferencias de intercambio, dentro del límite que usted fija,
en un periodo determinado. La campaña determina automáticamente qué estudiantes y qué
ofertas de socios forman parte de ella, lo que evita seleccionar a cada participante
manualmente.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** El coordinador crea una campaña eligiendo el año académico, el número
de preferencias autorizadas, los niveles de estudios previstos, los periodos de movilidad,
los tipos de acuerdo elegibles y un filtro opcional por tag de socio. Al guardar, el
sistema constituye automáticamente el conjunto de estudiantes participantes y el de
ofertas elegibles según esos criterios. La campaña pasa de Borrador a Lista (apertura a
los estudiantes), luego Abierta y Finalizada. Sus ajustes siguen siendo modificables
después — la pantalla le indica entonces a qué afecta el cambio —, salvo la fecha de
inicio, libre solo en borrador, y la renuncia a la movilidad, que ya no se retira una vez
que un estudiante la ha utilizado.

**La hora de cierre finaliza la campaña por sí sola.** En el minuto fijado, la campaña
pasa a Finalizada sin que nadie tenga que hacer clic: las preferencias aún en estado de
borrador se convierten en preferencias, sus estudiantes son avisados y usted recibe el
balance — exactamente lo que hace el botón «Terminar».

Si el cierre le parece prematuro, el botón «Reabrir» devuelve a sus estudiantes el derecho
de modificar sus preferencias. Reabierta después de su hora de cierre, permanece abierta
hasta que usted la cierre: el cierre automático no la vuelve a cerrar.

![Lista de las campañas, con el número de campañas en borrador, abiertas y finalizadas](../assets/screenshots/campagnes-liste.png)

*Sus campañas, todos los estados juntos. Los cuatro contadores de arriba dan el estado del conjunto de un vistazo. Haga clic en la imagen para ampliarla.*

**Caso de uso.**
> La oficina de RI abre una campaña «2026/2027 – Semestre 1 – Máster», 5 preferencias
> autorizadas, limitada a los socios Erasmus+ con el tag «Ingeniería»; todos los
> estudiantes de Máster con un periodo Semestre 1 quedan inscritos automáticamente.


## Configurar una campaña, ajuste por ajuste

**Para qué sirve.** Comprender qué cambia cada ajuste antes de activarlo — varios de ellos
no tienen vuelta atrás una vez que sus estudiantes han empezado a responder.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

### La identidad

**Nombre**, **año académico**, **apertura** y **cierre**. El final no puede preceder al
inicio, y no es decorativo.

**Usted elige la hora, no solo el día.** Una campaña se abre y se cierra **al minuto**:
cierre a las 18:00 y una preferencia presentada a las 18:01 queda rechazada. Es lo que
permite alinear un cierre con una reunión de comisión en lugar de con una medianoche
arbitraria.

Las pantallas muestran la hora **de su institución** y nombran su huso horario — el suyo y
el de sus estudiantes, no el de un servidor.

!!! tip "Su gesto prevalece sobre la hora"
    Si reabre una campaña después de su hora de cierre, **permanece abierta**: la
    herramienta no la cerrará en el minuto siguiente. Aplace el cierre y se cerrará a la
    nueva hora. Dicho de otro modo, el cierre automático solo se activa en el momento en
    que se cruza la hora — nunca a posteriori contra su decisión.

### El conjunto de estudiantes

Quién participa. Usted combina tantos criterios como sea necesario:

- **Nivel de estudios** y **etiqueta de nivel** — el nombre que usted ha dado a sus
  promociones («Aero 4», «PGE 26-27»);
- **Campus** — o todos;
- **Tags generales** y **filtros de estudiante**;
- **añadidos manuales**, estudiante por estudiante, para los casos particulares.

### El conjunto de destinos

Adónde pueden ir:

- **Tipos de acuerdo** — intercambio, doble titulación, movilidad de pago, prácticas;
- **Tipo de movilidad** — incluidas las movilidades de personal, docencia y formación;
- **Periodos**;
- **Socios** — todos, o restringidos por sus tags y filtros de institución.

También aquí puede añadir o retirar un acuerdo a mano.

### Las preferencias

**Mínimo** y **máximo**, ambos opcionales. El mínimo bloquea tanto como el máximo: un
estudiante que no ha alcanzado el número exigido no puede validar su lista.

### El expediente del estudiante

Usted designa los **documentos requeridos** y luego elige qué ocurre cuando falta alguno:

- **Mostrarlo y asignar de todos modos** *(recomendado)* — la falta se señala, la decisión
  sigue siendo suya;
- **Bloquear la asignación** mientras no esté todo.

### ¿Puede el estudiante decir que no se va?

- **No** — una lista de preferencias vacía significa simplemente «aún sin responder»;
- **Sí** — puede declarar que no desea irse. Responde una vez, **no se le pide ningún
  motivo**, y deja de aparecer de inmediato en sus recordatorios y en el matchmaking. Su
  respuesta sigue siendo reversible mientras la campaña esté abierta.

!!! warning "Este ajuste no se recupera sobre la marcha"
    Una campaña que nunca ha planteado la pregunta no empieza a plantearla sola. Y una vez
    que han llegado respuestas, ya no es posible dar marcha atrás — de lo contrario,
    decisiones ya tomadas por sus estudiantes resultarían ilegibles.

### Quién confirma el destino

- **El estudiante acepta o rechaza** la propuesta;
- **El coordinador asigna directamente** — la etapa de aceptación desaparece, su decisión
  crea la asignación.

### El itinerario de la movilidad

El campo **Mobility workflow** conecta a la campaña el [itinerario](parcours.md) que
seguirán los estudiantes, desde el sí del socio hasta su regreso. Solo se proponen los
itinerarios **salientes**.

Es **opcional**: puede conectarlo más tarde desde la pestaña **Mobility** de la campaña.
Sin itinerario, la campaña funciona — simplemente no da ninguna tarea a sus estudiantes
después de la asignación.

### La nota a los estudiantes

Un texto libre, opcional, mostrado a quienes participan.

### La vista previa antes de guardar

Antes de validar sus cambios, un resumen le indica lo que el guardado va a **añadir,
conservar y retirar** — tanto destinos como estudiantes. Retirar un socio se lleva todos
sus acuerdos de la campaña, y las preferencias ya presentadas sobre ellos: la vista previa
se lo dice antes, no después.

!!! note "El estudiante solo ve lo que realmente está abierto para él"
    Un destino solo aparece en su lista, y solo puede solicitarse, si **su fila de la
    matriz** — su año, su nivel, su etiqueta de nivel, su semestre — declara plazas.
    Un destino declarado pero **lleno** sigue siendo solicitable; un destino nunca
    abierto a su promoción no lo es.

    Usted, como coordinador, conserva toda su libertad: añadir una preferencia,
    preasignar, nominar — nada cambia de su lado.

## Lo que el matchmaking exige

**Para qué sirve.** Saber qué hay que tener preparado para que una ronda de asignación
pueda ejecutarse — y por qué a veces se niega a arrancar.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** El motor coloca a cada estudiante en la casilla de **su propia
etiqueta de nivel** — «Aero 4» no es «Aero 5» — y nunca adivina. Por eso se exigen tres
condiciones a cada participante:

| Condición | Por qué |
|---|---|
| **Un perfil** | Sin expediente, no hay nada que colocar. |
| **Una etiqueta de nivel** | Es ella la que designa la casilla. Sin etiqueta, ninguna casilla le corresponde. |
| **Una clasificación importada** | La ronda es un **orden**: sirve al primer clasificado, y lo que queda pasa al siguiente. Sin puesto, el estudiante no tiene lugar en ese orden. |

Si a un participante le falta una de las tres, **la ronda se niega a arrancar** y nombra a
los estudiantes afectados, con el motivo. Nunca arranca en silencio.

!!! warning "La etiqueta de nivel se exige aunque usted no use ninguna"
    Si su institución no distingue promociones, asígnese una etiqueta por nivel
    utilizado — «Grado», «Máster». Un único mecanismo soporta entonces todos los casos, y
    nunca se deduce nada en su lugar.

!!! info "La clasificación se importa antes, nunca durante"
    La ronda no fabrica clasificaciones. Impórtela primero; de lo contrario, los
    estudiantes sin puesto serían servidos en último lugar, lo que sería una decisión que
    nadie ha tomado.

**Estas tres condiciones solo valen para la ronda automática.** A mano, usted sigue siendo
libre de asignar a quien quiera, donde quiera, clasificado o no. Solo dos límites: un
estudiante ya nominado no se reasigna, y si la campaña está configurada en **Block the
assignment until everything is in hand**, el expediente completo se exige también a mano.

Una ronda puede relanzarse tantas veces como sea necesario — no es un gesto único.

## Preferencias, propuestas y asignaciones

**Para qué sirve.** Transforma la lista de preferencias ordenadas de cada estudiante en una
asignación confirmada, respetando las plazas realmente disponibles y el puesto del
estudiante. Automatiza la atribución de «quién va adónde» que las oficinas gestionan si no
en una hoja de cálculo, dejando al coordinador ajustar y al estudiante aceptar o rechazar.

**Para quién.** <span class="al-audience">coordinador / estudiante</span>

**Cómo funciona.** Los estudiantes presentan una lista de preferencias ordenada. El
coordinador lanza la atribución automática, que trata a los estudiantes por puesto (GPA) y
propone a cada uno la primera preferencia que todavía dispone de una plaza en su periodo;
aquellos que no pueden ser colocados se señalan. El coordinador puede luego preasignar
(forzar), rechazar o anular una propuesta — cada acción recalcula el resto — y después
enviar las propuestas a los estudiantes, que aceptan (creando una nominación ante el
socio) o rechazan (lo que anula sus demás preferencias y libera la plaza). Cuando se envía
una propuesta o un estudiante es asignado, puede avisársele — por correo electrónico o en
la aplicación; estas notificaciones son configurables y la institución puede
desactivarlas.

![Pantalla de asignación: los estudiantes y sus preferencias a la izquierda, los destinos y sus plazas a la derecha](../assets/screenshots/campagne-suivi-affectation.png)

*El seguimiento de una campaña: arriba, lo que contiene, lo que está colocado y la satisfacción de las preferencias; debajo, sus estudiantes en el orden de la clasificación, con sus preferencias tal como las han ordenado.*

**Caso de uso.**
> Dos estudiantes colocan Berlín como preferencia n.º 1: el mejor clasificado (GPA) recibe
> la propuesta, el otro pasa automáticamente a su preferencia n.º 2. El coordinador
> preasigna después un caso particular, y el sistema redistribuye la plaza liberada.


## Lo que ha hecho la ronda de asignación

**Para qué sirve.** Saber con precisión lo que una ronda de asignación ha colocado, lo que
no ha podido colocar y **a quién** ha dejado de lado.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Al final de la ronda, un informe le dice cuántos estudiantes han sido
servidos y cuáles han quedado apartados. Los estudiantes apartados se **nombran**, con el
motivo — un simple total le obligaría a recorrer toda la promoción para encontrarlos.

La falta de un perfil, de una etiqueta de nivel o de una clasificación impide que la ronda
arranque (véase más arriba). Durante la ronda, un estudiante queda apartado cuando **su
expediente está incompleto** y la campaña está configurada en **Block the assignment until
everything is in hand**: el motor pasa entonces a su preferencia siguiente, o lo deja sin
plaza.

Una ronda que no coloca a nadie ahora lo dice claramente, en lugar de anunciarse como
terminada.

**Caso de uso.**
> El coordinador lanza la ronda y lee el informe: cuarenta y dos estudiantes colocados,
> tres apartados por falta de clasificación. Los nombra, importa su puesto y relanza la
> ronda.

## Seguimiento, resultados y exportaciones

**Para qué sirve.** Ofrece al coordinador un panel operativo de la campaña en curso (quién
ha presentado, quién está colocado, completitud de los expedientes), vistas de resultados
y de aceptados, así como exportaciones CSV para el tratamiento posterior. Una campaña se
convierte en un proceso trazable y explotable.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** La página de seguimiento agrega los participantes, sus preferencias por
puesto, las propuestas y las asignaciones, con gráficos y un contador de expedientes
completos. Las preferencias también se agrupan por **zona geográfica** — Europa, América
del Norte, América Latina, Asia-Oceanía, África, Oriente Medio — para leer de un vistazo
hacia dónde va la demanda. Páginas específicas presentan los resultados y los aceptados, y
dos exportaciones producen la lista de todas las preferencias y la de las asignaciones
finales.

**Fiabilidad de los contadores.** Los recuentos de destinos y de instituciones solo
retienen lo que está realmente abierto a los estudiantes: los socios ocultos o inactivos
quedan excluidos, igual que los destinos sin plaza disponible. Las cifras mostradas
corresponden por tanto a lo que el estudiante verá.

**Caso de uso.**
> A mitad de recorrido, el coordinador constata que el 60 % de los estudiantes han
> presentado sus preferencias y que 12 están colocados; tras el cierre, exporta las
> asignaciones finales para el equipo de movilidad.

## La pestaña Mobility: después de la asignación

**Para qué sirve.** El seguimiento se detenía en la asignación. La pestaña **Mobility**
toma el relevo: muestra lo que hacen los estudiantes colocados, desde la respuesta del
socio hasta su regreso.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** La pestaña se abre como las otras tres y lleva el
[seguimiento de las movilidades](suivi-mobilites.md): tabla o kanban, las tres fases, la
búsqueda que propone filtros, la exportación de lo que está en pantalla.

Si no hay ningún itinerario conectado, la pestaña **dice lo que falta y dónde
configurarlo** — y le permite conectarlo sin salir de la pantalla. Cambiar el itinerario
de una campaña en servicio exige una confirmación: los estudiantes en curso pasan al
nuevo.

!!! tip "Retirar una preferencia, incluso presentada por el estudiante"
    El coordinador puede retirar cualquier preferencia, incluidas las que el propio
    estudiante ha añadido. La retirada de una preferencia añadida por el estudiante exige
    una confirmación explícita.

## Nominaciones en sus socios

**Para qué sirve.** Avisar oficialmente a la institución de acogida de que le envía un
estudiante, y luego consignar su respuesta.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Cada fila es un estudiante asignado a un destino. Usted lo nomina y el
socio recibe la información. Cuando responde, usted registra su decisión precisando por
qué canal le ha llegado: la plataforma, la red EWP, un correo electrónico o una llamada.
Un rechazo va acompañado de su motivo.

La pestaña aparece en cuanto hay una plaza ocupada en la campaña. Puede nominar toda una
selección de una sola vez: el lote se trata por tramos, su avance permanece visible, y un
lote interrumpido se reanuda donde se detuvo en lugar de empezar de cero.

En una campaña grande, la pestaña se filtra como sus demás listas: **destino, periodo, nivel,
etiquetas, estado y quién ha confirmado**. Lo suficiente para tratar un socio a la vez, o
para mirar solo lo que todavía no ha respondido.

![El filtro de la columna Destino, abierto sobre la lista de universidades de acogida de la
campaña.](../assets/screenshots/campagne-nominations-filtres.png)

Si el socio le ha pedido sus nominaciones mediante una [convocatoria](etudiants.md#responder-a-las-convocatorias-de-sus-socios),
la ventana propone responderla — o nominar fuera de convocatoria: su envío llega ordenado
en el expediente correcto en su espacio.

**Lo que recibe el socio.** Un mensaje **con sus colores** — su logotipo, su nombre, la
firma de la persona que lleva el expediente — que enumera los estudiantes nominados con su
nivel, y nada más. Una nominación de ocho estudiantes sale en **un solo mensaje**, no en
ocho. El destinatario recibe en él un **acceso a su propio espacio**, creado sin
invitación aparte: allí encuentra los expedientes que usted le envía y su ficha, nunca el
resto de su espacio.

![El menú de acciones de la campaña](../assets/screenshots/campagne-actions-ewp.png)

*El menú de la campaña: *EWP Dashboard file* para las nominaciones, *EWP Dashboard OLA file* para los acuerdos de estudios de las nominaciones aceptadas.*

!!! warning "Sin un contacto localizable, la nominación no sale"
    El mensaje va al **contacto principal** del socio; en su defecto, al firmante del
    acuerdo, luego al contacto del acuerdo, y después a un coordinador del socio que ya
    esté en AroundLink — que se convierte entonces en su contacto. Si nadie tiene
    dirección de correo electrónico, no sale nada, el estudiante sigue asignado y la
    pantalla le propone añadir un contacto.

Mientras el socio no haya respondido, dos acciones le evitan salir de la herramienta:

- **Reclamar** — un recordatorio sale hacia el socio sin pasar por su buzón de correo. Un
  recordatorio cada veinticuatro horas: el botón se desactiva después.
- **Retirar** — usted anula la nominación explicando por qué. Se avisa al socio de que ya
  no se espera ninguna decisión, y el estudiante vuelve a estar disponible para otro
  destino.

!!! tip "El recordatorio automático"
    Una nominación que sigue sin respuesta más allá del plazo que usted fija — **seis días
    por defecto**, ajustable de 1 a 60 — se reclama **una vez, automáticamente**. Tiene su
    propio contador: no consume su recordatorio manual, así que siempre puede reclamar a
    mano el mismo día. Una nominación aceptada, rechazada o retirada nunca se reclama. El
    plazo se ajusta en **Settings ▸ Institution ▸ Nominations**.

![El ajuste del plazo de recordatorio automático](../assets/screenshots/parametres-nominations.png)

*Settings ▸ Institution ▸ Nominations: el número de días a partir del cual una nominación sin respuesta se reclama, una vez, con un nuevo enlace de acceso.*

![Pantalla de las nominaciones de una campaña, con el estado de cada nominación y el canal de confirmación](../assets/screenshots/campagne-nominations.png)

*El estado de cada nominación y, para las confirmadas, cómo ha llegado la respuesta.*

**Caso de uso.**
> El coordinador nomina a doce estudiantes; ocho confirmaciones vuelven por la plataforma
> o por EWP, dos por teléfono que él introduce a mano, y un destino rechaza por falta de
> plaza en la especialidad solicitada.


!!! note "Recordatorios documentales"
    Los avisos automáticos a los estudiantes cuyo expediente está incompleto se tratan en
    los [recordatorios documentales](communications.md).

### Exportar las nominaciones para el Dashboard EWP

**Para qué sirve.** Evitar la doble introducción de datos. Cincuenta estudiantes nominados
en AroundLink y cincuenta entradas a mano en el Dashboard: la exportación produce el
archivo en el formato esperado.

**Cómo funciona.** El botón **Export** de la página de seguimiento reúne todas las
exportaciones y le pregunta después cuál. La de las nominaciones abre una **vista previa
antes de la descarga**, que indica:

- cuántas filas saldrán;
- **quién se queda en tierra, y por qué** — un estudiante apartado se nombra, nunca se
  pierde en silencio;
- cuántas han salido ya en un archivo anterior — no vuelven a salir dos veces;
- y si la exportación está vacía, el motivo: hay estudiantes con plaza pero aún sin
  nominar.

!!! info "Lo que sale y lo que no sale"
    La exportación solo retiene las nominaciones **a la espera de respuesta**: una
    nominación ya confirmada no tiene nada que hacer en el Dashboard. Las prácticas quedan
    fuera, y las disciplinas se verifican antes de escribir el archivo.

#### Lo que esta exportación no hace

Cuatro límites, que conviene conocer antes del primer envío. El botón **?** de la ventana
de exportación los recuerda y remite aquí.

1. **El archivo crea nominaciones, no anula ninguna.** Una nominación enviada por error se
   retira en el Dashboard, a mano.
2. **No actualiza una nominación ya enviada.** Una fecha o un nivel corregidos en
   AroundLink no se propagan: la corrección se hace en los dos lados.
3. **Las respuestas del socio no vuelven a AroundLink.** Lo que acepta o rechaza en el
   Dashboard lo registra usted mismo aquí, indicando el canal.
4. **El mismo estudiante enviado dos veces queda nominado dos veces.** El Dashboard no
   reconoce un duplicado. Por eso la vista previa aparta las filas que ya han salido.

**El orden que hay que respetar**: nomine primero en AroundLink y envíe después, **una sola
vez**.

### Exportar los contratos de estudios para el Dashboard EWP

**Para qué sirve.** Crear en el Dashboard EWP los contratos de estudios de sus estudiantes
nominados, sin volver a introducirlos uno a uno.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** En la pestaña de gestión de las preferencias, **Campaign actions ▸ EWP
Dashboard OLA file**. Como para las nominaciones, se abre una **vista previa** antes de la
descarga: el número de contratos que saldrán, los ya enviados que quedan fuera, y **la
lista nominal de los que se quedan en tierra, con el motivo** — fechas de movilidad
desconocidas, correo electrónico del estudiante ausente, código Erasmus de la institución
de acogida ausente, o uno de los cuatro interlocutores del acuerdo sin rellenar. **Download
the file** produce el archivo.

En el Dashboard se deposita en **Mobilities (OLA 3.0) ▸ Upload**.

!!! info "Lo que lleva este archivo, y lo que no lleva"
    El archivo **crea el contrato** y nombra a sus interlocutores: el estudiante, sus
    fechas, su institución, la de acogida, y las cuatro personas inscritas en el acuerdo —
    contacto y firmante de cada lado. **No lleva ningún curso**: la tabla A se rellena
    después, en el Dashboard o en AroundLink.

    Solo salen los contratos de las nominaciones **aceptadas por el socio**, sobre
    **acuerdos interinstitucionales** — las prácticas quedan fuera. Como para las
    nominaciones, **nada vuelve**: lo que el socio decide en el Dashboard no sube hasta
    aquí.

!!! warning "Un contrato ya enviado no vuelve a salir"
    La vista previa aparta los contratos que salieron en un archivo anterior, y la descarga
    los marca como enviados. Una casilla permite **volver a incluirlos** — solo aparece
    después de un primer envío, y sirve únicamente para **recuperar un envío fallido**: el
    Dashboard solo sabe crear, y un estudiante enviado dos veces tiene dos contratos.

## Las estadísticas de una campaña

**Para qué sirve.** Saber en qué punto está una campaña, por qué hay estudiantes sin
colocar y sacar un informe presentable en comisión.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Las estadísticas tienen su **propia dirección**: una pestaña con
entidad propia, al mismo nivel que la gestión de las preferencias y las nominaciones.
Puede por tanto enviar el enlace a un colega, y llegará a las mismas cifras.

Todo lo que se muestra procede de **la misma fuente que la pantalla de asignación**. Las
tablas y los gráficos no pueden contradecirse.

**Las cifras de cabecera.** La tasa de asignación, la preferencia media obtenida y el
reparto de los que quedan: a la espera de una decisión, todas las preferencias rechazadas,
movilidad declinada, anulado. Cada fila es algo distinto que hacer — no es el mismo gesto
reclamar a un estudiante que espera que a un estudiante cuyas preferencias han sido todas
rechazadas.

**Los repartos.** Por tipo de acuerdo, por país, por zona, por periodo.

**La demanda y la tensión por destino**: dónde hay aglomeración y dónde queda plaza.

!!! note "Dos reglas que evitan engañarse"
    La **preferencia media obtenida** se calcula únicamente sobre los estudiantes
    **asignados**. Decir «el 80 % ha obtenido su primera preferencia» contando a todo el
    mundo halagaría a una campaña que no ha colocado a nadie.

    Un **reparto de menos de cinco estudiantes no se muestra**. En una promoción pequeña,
    un porcentaje es una persona: se lee como una tendencia cuando es una anécdota.

![Las estadísticas de una campaña](../assets/screenshots/campagne-statistiques.png)

*Las cuatro cifras de cabecera, la preferencia obtenida por puesto, «por qué no están colocados», y luego los repartos por país, zona, tipo de acuerdo y periodo — y la tensión destino por destino.*

**El informe se imprime.** El encabezado recuerda los ajustes de la campaña — año
académico, fechas de apertura, tipo de movilidad, número de preferencias autorizadas,
quién confirma el destino, expediente bloqueante o no — y se repite en la parte superior
de cada página, con su logotipo y la fecha. Los gráficos sobreviven a la impresión, y un
bloque que no cabe baja a la página siguiente en lugar de quedar cortado.

![El informe de estadísticas impreso](../assets/screenshots/campagne-statistiques-rapport.png)

*Las dos páginas del informe tal como sale: los ajustes de la campaña en cabecera, las cuatro cifras, el puesto de preferencia obtenido y los motivos de no colocación; luego la tensión destino por destino.*

[:material-file-pdf-box: **Descargar un ejemplo de informe**](../assets/exemples/aroundlink-statistiques-campagne.pdf){ .md-button } — PDF, 2 páginas, datos de demostración.

**La exportación de datos.** Junto al informe, un libro de tres hojas:

| Hoja | Lo que contiene |
|---|---|
| **Students** | Una fila por estudiante: puesto de clasificación, identidad, nivel, itinerario, año, puntuaciones de idioma, y luego **cada preferencia** con su código, su universidad, su ciudad, su país, su tipo de plaza y su periodo |
| **By university** | La misma campaña vista por destino |
| **Final assignments** | Las asignaciones retenidas |

[:material-microsoft-excel: **Descargar un ejemplo de libro**](../assets/exemples/aroundlink-statistiques-campagne.xlsx){ .md-button } — Excel, 3 hojas, identidades sustituidas por valores de ejemplo.

El informe sirve para mostrar, el libro para retrabajar: uno va a la comisión, el otro a
una hoja de cálculo.

**Caso de uso.**
> Antes de la comisión, la coordinadora abre las estadísticas, imprime el informe en PDF y
> lo adjunta a su convocatoria. Los miembros llegan habiendo visto las mismas cifras que
> ella, y la discusión trata sobre los doce estudiantes sin colocar en lugar de sobre la
> lectura de las tablas.
