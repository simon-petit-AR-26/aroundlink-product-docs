---
questions:
  - ¿Cómo añado un socio?
  - ¿Cómo oculto un socio a mis estudiantes?
  - ¿Cómo fusiono dos fichas duplicadas?
  - ¿Dónde veo si los intercambios están equilibrados con un socio?
---
# Institutions

**International ▸ Institutions** reúne las instituciones con las que trabaja su oficina.
La pantalla tiene tres pestañas, y esta documentación las sigue:

| Pestaña | Lo que se encuentra ahí |
|---|---|
| **Institutions** | sus socios, y la ficha de cada uno — esta página |
| **Agreements** | todos sus acuerdos, todos los socios juntos — [Acuerdos y plazas](accords.md) |
| **Contacts** | sus interlocutores en casa de sus socios — [Contactos](contacts.md) |

Cada socio tiene una ficha completa, que su equipo y sus estudiantes consultan durante todo
el año.

## Directorio de socios

**Para qué sirve.** Una tabla única de todos sus socios, que sirve de entrada hacia cada
ficha.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Una fila por socio: código interno, país, región, ciudad, fecha del
último contacto, acreditaciones, y muchas otras columnas que mostrar u ocultar — tags,
idiomas, niveles, plazas… Cada columna se ordena y se filtra; la búsqueda cubre toda la
fila. La parte baja de la tabla cuenta lo que usted ve: filas, países, ciudades.

La barra de herramientas, a la derecha de la búsqueda:

- **+** crea un socio;
- la exportación recoge lo que usted ve — sus filtros, sus columnas, su selección;
- la elección de las **columnas**, y las **vistas** guardadas, compartidas con su equipo;
- el menú «…» abre la papelera (**Trash**).

Tres columnas indican en qué punto está cada socio: **Agreement** (al menos un acuerdo
vigente, o no), **Status** (**Active** / **Inactive**, con su interruptor) y **Student
visibility**, que lleva también **su interruptor**: un clic en la fila basta para mostrar u
ocultar un socio a sus estudiantes. El interruptor se atenúa cuando el socio está inactivo
— *Inactive — your students never see this partner, whatever this setting says* — sin perder
su ajuste para el día en que vuelva a estar activo. La parte baja de la tabla los cuenta:
cuántos socios hay en su base, cuántos activos, cuántos visibles para sus estudiantes.

Marcar filas hace aparecer una barra de acciones en lote: **Tags**, **Student filters**,
**Activate**, **Deactivate**, **Show to your students**, **Hide for your students**,
**Delete**.

![Los socios en tarjetas](../assets/screenshots/partenaires-cartes.png)

*La misma lista en tarjetas: código interno, acreditaciones, tags, y el interruptor Active / Inactive en cada tarjeta.*

![Lista de las instituciones socias](../assets/screenshots/partenaires-liste.png)

*Sus socios, dos de ellos marcados: la barra de abajo reúne lo que se aplica a toda la selección.*

**Caso de uso.**
> Un coordinador filtra la región por «Asia & Oceania», marca los ocho socios implicados y
> les pone el tag «Asie 2027» de una sola vez.


## Crear una institución socia

**Para qué sirve.** Registrar un socio nuevo que aún no está en la plataforma,
introduciendo su identidad, su localización, sus identificadores oficiales y al
menos un contacto principal. El socio queda enseguida visible en el directorio y
disponible para los acuerdos.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** **El formulario empieza por el dominio** de la institución — el
de sus direcciones de correo profesionales. Es él quien identifica una institución
de forma segura, allí donde dos nombres parecidos designan a menudo la misma
escuela.

Antes de crear nada, la plataforma verifica ese dominio y le muestra las fichas que
ya conoce. Tres salidas:

- **Es él** — vincula la ficha existente a su directorio. No se crea ningún
  duplicado, y hereda lo que ya está cumplimentado.
- **Ninguno de estos es mi socio** — su solicitud llega a nuestro equipo, que
  completa el repositorio común.
- **Es desconocido** — lo crea usted, con al menos un contacto principal.

Al guardar, el socio queda vinculado a su institución y sus contactos se enlazan con
las cuentas existentes que corresponden. Después se le redirige a la ficha completa
para continuar con la introducción de datos.

Solo el **nombre** es obligatorio más allá del dominio: el resto se completa a
medida que usted lo va conociendo.

**Caso de uso.**
> La oficina firma un nuevo socio en Portugal; el coordinador lo añade con su código
> Erasmus y el coordinador de acogida como contacto principal.


## Ficha de institución (Información)

**Para qué sirve.** La tarjeta de identidad editable de un socio: descripción,
acreditaciones, enlaces, etiquetas privadas, código interno, logotipo y foto. Todo
lo que la oficina desea retener sobre un socio está centralizado aquí.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Una página reúne el formulario de información, el envío del
logotipo y de la foto, así como el bloque de los niveles de idioma esperados. Los
campos descriptivos son modificables; los identificadores técnicos oficiales quedan
en solo lectura. Al guardar solo se tocan sus propias etiquetas y su código interno
para ese socio; los datos de las demás instituciones sobre un socio compartido nunca
se modifican.

![Ficha de un socio, pestaña Información](../assets/screenshots/partenaire-informations.png)

*La ficha de un socio: a la izquierda su tarjeta de identidad, que permanece en pantalla — sus tags y sus filtros de estudiante incluidos; en el centro el índice de los apartados con lo que queda por rellenar; a la derecha lo que guarda para usted. Abajo, su agenda y el botón que le pide sus fechas.*

**Caso de uso.**
> El coordinador etiqueta Bolonia como «Prioritario» y anota la referencia interna de
> la oficina para esa institución.


### Etiquetas de socio

**Para qué sirve.** Definir sus propias etiquetas de color (por ejemplo
«Prioritario», «Doble titulación», «A vigilar») y aplicarlas a los socios para
agruparlos y filtrarlos. Las etiquetas son privadas de la institución que las crea.

**Para quién.** <span class="al-audience">responsable de RI / admin</span>

**Cómo funciona.** Una pantalla de gestión (Settings ▸ Institution) permite crear,
modificar y eliminar etiquetas, cada una con un nombre y un color. Las etiquetas se
aplican desde la ficha del socio y aparecen como distintivos y como filtros en el
directorio.

**Caso de uso.**
> La oficina crea una etiqueta roja «Suspendido» y la aplica a dos socios cuyos
> acuerdos han caducado.


### Código interno del socio

**Para qué sirve.** Registrar su propio identificador interno para cada socio,
distinto del código oficial, con el fin de hacer corresponder los socios con sus
hojas de cálculo o herramientas de gestión existentes.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** No es una pantalla aparte: un simple campo en la ficha del socio.
Dejado vacío, borra el código; cumplimentado, crea o actualiza una referencia propia
de su institución. Aparece como columna en el directorio.

**Caso de uso.**
> El coordinador registra la referencia interna «IT-BOL-01» para Bolonia.


### Niveles de idioma esperados

**Para qué sirve.** Consignar los umbrales de pruebas de idioma que un socio espera
de los estudiantes entrantes (por ejemplo IELTS 6.5, TOEFL 90, B2), en la misma
escala que la que declaran los estudiantes — para comparar directamente ambas en el
momento de la selección.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Un bloque de gestión (añadir, modificar, eliminar mediante una
ventana) en la ficha del socio. Cada entrada recoge la estructura de los niveles de
los estudiantes: tipo de prueba, nota global, las cuatro subnotas y un nivel MCER
opcional. El repositorio de pruebas indica ahora **qué idioma mide cada prueba**, lo
que permite emparejar un requisito y un certificado sin interpretación.

**Exigir dos idiomas.** Un requisito ya no es una lista plana de alternativas. La
pantalla apila **requisitos numerados**, cada uno con su idioma, y **usted enlaza dos
requisitos con un clic** sobre la palabra que los separa:

| Lo que dice el separador | Lo que el estudiante debe hacer |
|---|---|
| **and** | cumplir los dos — «inglés **y** alemán» |
| **or** | cumplir uno de los dos |

Dentro de un requisito, las pruebas enumeradas son siempre **alternativas**: el
encabezado lo anuncia — *any one of these is enough* cuando hay varias, *this proof is
required* cuando solo hay una.

Es lo que permite por fin expresar lo que una universidad pide de verdad cuando exige
una segunda lengua además del inglés: antes, el estudiante seguía considerándose elegible
en cuanto cumplía el inglés.

La **nota media general** mantiene su requisito aparte — la pantalla la marca *Not a
language*: es un prerrequisito, no un idioma.

**De dónde viene un requisito.** Una misma ficha puede llevar dos orígenes, y la
diferencia cuenta — uno se aplica a todo el mundo, el otro solo a usted. Una
mención al inicio del bloque lo indica:

| Mención | Lo que significa |
|---|---|
| **Published by this partner** | el socio publica él mismo su requisito desde su propia ficha; se aplica a todos sus clientes |
| **Provided by this partner** | la ficha la mantiene el socio: usted consulta, no modifica |
| **Only your institution sees this** | es **su** registro para ese socio — compartimentado, nadie más lo ve |

**Usted decide lo que cuenta para sus estudiantes.** Cada fila — la suya igual que la
que el socio ha publicado — lleva un **interruptor**. Apagada, sigue mostrándose,
atenuada, dentro de su requisito, pero ya no se aplica a sus estudiantes. El socio y
sus demás clientes no ven nada de ello: su elección solo vale en su casa.

La palabra **and** / **or** entre dos requisitos siempre se puede clicar, incluso entre
dos requisitos publicados por el socio: «inglés **o** portugués» se convierte en «inglés
**y** portugués» para sus estudiantes, sin tocar lo que él publica.

Una columna de **procedencia** da la misma información fila por fila, y la ficha
indica quién la ha rellenado.

!!! info "Lo que publica su institución"
    La contrapartida, vista desde su casa: los niveles que **usted** exige a sus
    entrantes se introducen en [Mi institución](mon-etablissement.md), y sus socios los
    leen en su ficha.

**Caso de uso.**
> El coordinador anota «Lund: IELTS 6.5 / B2»; un estudiante con IELTS 6.0 queda
> entonces señalado por debajo del umbral. Seis meses después, Lund publica su propio
> requisito en 7.0: este se impone, la fila del coordinador sigue visible pero marcada
> como ya no aplicable.


### Las ciudades de un socio

**Para qué sirve.** Muchos socios tienen varias sedes — Berlín, Düsseldorf, Fráncfort.
Esas ciudades solo vivían en un campo de texto libre: imposible enviar ahí a un
estudiante, ni colocar plazas.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Usted **declara por su cuenta las ciudades de un socio** desde su
ficha: un nombre, un país. Se muestran debajo de su nombre, plegables, y la **propia
institución cuenta entre sus lugares** — en cabeza, etiquetada **Main**.

Un interruptor por ciudad la **enciende como destino**: pasa entonces a ser un destino
de campaña de pleno derecho, sobre el que un estudiante puede presentar una
preferencia, y el estudiante la ve como cualquier otro destino.

!!! warning "Esas ciudades están compartimentadas"
    Las ciudades que usted declara para un socio **solo le pertenecen a usted**. Otra
    institución que trabaje con el mismo socio no las ve. El candado sobre la lista lo
    indica.

!!! note "Un socio que mantiene su propia ficha conserva el mando"
    Si el socio gestiona él mismo sus campus, los suyos dan fe: usted los consulta, no
    coloca otros por encima. Dos series de ciudades para una sola institución no
    tendrían ningún sentido. Y una ciudad no contiene ciudades — la pantalla no lo
    propone.

**Las plazas siguen al lugar.** Una plaza pertenece a su acuerdo y lleva **el lugar al
que está destinada**: las matrices de las ciudades se apilan en la página de las plazas,
anunciando cada una lo que ya lleva. Tres campus no añaden, pues, tres acuerdos.

!!! warning "Apagar antes de eliminar"
    Una ciudad encendida como destino no se elimina: algunos estudiantes han podido
    elegirla, y sus plazas se irían con ella. Apáguela primero — la pantalla lo indica y
    se niega con claridad. La eliminación se confirma después, y es definitiva.

## El balance de los intercambios con un socio

**Para qué sirve.** Responder, con cifras en la mano, a la pregunta que abre cada
revisión de acuerdo: *¿estamos en equilibrio con este socio?*

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** En la ficha de un socio, la pestaña **Agreements** lleva un panel
lateral: la lista de sus acuerdos, luego **Balance** y **Students**.

**Balance** dibuja una columna por año académico: una barra para sus salientes, otra
para sus entrantes, separando cada una lo que el socio ha **aceptado** de lo que
**espera su decisión**, con el número de plazas previstas como referencia y el saldo del
año en una pastilla — «+2» cuando usted envía más de lo que recibe. Un menú restringe
la lectura a un solo acuerdo.

Tres botones — **All**, **Studies**, **Internships** — separan los intercambios de
estudios de las prácticas: cada vista conserva solo a los estudiantes de esa forma de
movilidad y oculta los años vacíos; la referencia de las plazas previstas solo se
muestra en **All**.

![El balance de los intercambios de un socio](../assets/screenshots/partenaire-balance.png)

*Una columna por año: salientes y entrantes cara a cara, la línea de las plazas previstas, y el saldo de cada año en una pastilla.*

**Students** enumera las movilidades realizadas con ese socio, en ambos sentidos: el
estudiante, la dirección, el año, el periodo, el acuerdo, el estado. La lista se
filtra, se ordena y se exporta, y cada nombre abre el expediente del estudiante.

**Caso de uso.**
> Antes de renovar un acuerdo, la coordinadora abre Balance: tres años seguidos en
> «+3». Llega a la mesa de negociación pidiendo más plazas entrantes, con la lista
> Students impresa en la mano.

## Búsqueda de institución (autocompletado)

**Para qué sirve.** Acelerar la introducción de datos sugiriendo instituciones
conocidas a medida que se teclea, para vincular socios y acuerdos a la institución
correcta, correctamente nombrada.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Un campo propone las instituciones que corresponden a lo que
usted escribe; el autocompletado está integrado en los formularios afectados.

**Caso de uso.**
> Al teclear «sorbon», la lista sugiere «Sorbonne Université» con sus
> identificadores.


## Contenidos para estudiantes del socio

**Para qué sirve.** Componer la información práctica que los estudiantes ven acerca
de un socio (descripción y bloques de contenido clasificados por categoría), para
ofrecer un acompañamiento coherente y validado por la oficina.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Un editor con un campo de descripción y la adición, la
modificación o la eliminación de bloques de contenido clasificados por
subcategoría. Una importación agrupada permite también cargar esos contenidos desde
un archivo.

**Caso de uso.**
> La oficina rellena los bloques «Alojamiento» y «Visado» de un socio para que
> aparezcan en su página de estudiante.


## Biblioteca de documentos del socio

**Para qué sirve.** Encontrar, en la ficha de un socio, los documentos que le conciernen.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Dos casos:

- **El socio mantiene él mismo su biblioteca en AroundLink**: usted la consulta,
  ordenada en sus carpetas, sin modificarla. Solo ve ahí lo que él dirige a sus socios y
  a sus estudiantes; el ojo muestra un documento sin descargarlo.
- **Si no**, es usted quien deposita ahí documentos con nombre — un nombre solo sirve una
  vez por socio — a la atención de sus estudiantes.

**Caso de uso.**
> Antes de nominar a sus estudiantes, un coordinador abre la biblioteca de un socio y
> encuentra ahí su guía de acogida, ordenada en la carpeta «Incoming».


## Catálogo de asignaturas del socio

**Para qué sirve.** Mantener la lista de las asignaturas disponibles en un socio para
el intercambio, para que los estudiantes y la oficina sepan qué se puede estudiar allí.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Usted añade asignaturas mediante un formulario y las elimina por
socio; están enumeradas por código.

Cada asignatura declara ahora **dónde y cuándo se imparte**, y **a quién**:

- los **campus** en los que se enseña — la ficha de un campus solo muestra los suyos;
- los **periodos de acogida** en los que está abierta;
- las **promociones de acogida** que pueden cursarla.

Dos columnas la resumen en la lista: **Open to** — las promociones — y
**Available in** — los periodos. El catálogo se filtra después por periodo.

!!! warning "Una etiqueta es entrante O saliente, nunca las dos"
    Sus periodos de movilidad y sus niveles de estudios personalizados llevan ahora una
    **dirección**. Lo existente se ha pasado a **saliente**. Consecuencia que conviene
    conocer: **los niveles y los periodos solo aparecen en sus fichas una vez declaradas
    sus etiquetas de acogida**. Si una ficha le parece vacía por ese lado, es ahí donde
    hay que mirar.

![Catálogo de asignaturas de un socio](../assets/screenshots/partenaire-cours.png)

*El catálogo de asignaturas — aquí el de su propia institución. Cada asignatura indica en qué campus se imparte y en qué periodo. Las columnas «Open to» y «Available in» aparecen además en cuanto usted ha declarado sus etiquetas de acogida.*

### Importar un catálogo en lugar de introducirlo

**Para qué sirve.** Un catálogo se introduce asignatura por asignatura cuando es nuevo.
Pero cuando se parte de acuerdos de aprendizaje firmados hace años, la introducción
manual no es sostenible — y es ahí, sin embargo, donde está la materia más útil para sus
estudiantes.

**Cómo funciona.** **Settings ▸ Imports** (véase [Importar un archivo](parametres.md#importar-un-archivo)), o la antigua página **Settings ▸ Integrations ▸ Import Courses**, en tres tiempos:
usted descarga la plantilla, sube su archivo para **previsualizar cada fila** y corregir
los errores sobre la marcha, y después confirma — solo se escriben las filas válidas.
Excel o CSV.

Cada fila necesita el **nombre de la asignatura** y **una forma de designar al socio**:
su código interno, su dominio, o su identificador ROR — verificados en ese orden.

![La pantalla de importación de las asignaturas](../assets/screenshots/import-cours.png)

*La pantalla anuncia lo que exige antes de que usted abra el archivo: las columnas obligatorias, las ocho columnas aceptadas, y los formatos.*

!!! info "La plantilla es deliberadamente tolerante"
    Los **créditos** y el **código ISCED** son **facultativos**: un acuerdo firmado hace
    cinco años casi nunca los lleva. Rechazar esas filas equivaldría a tirar lo esencial
    del archivo por un dato que nadie va a recuperar.

    En cambio, **una fila debe llevar al menos uno de los tres identificadores** — sin él
    se rechaza: no se sabría de qué socio habla.

    Una columna que la plantilla no enumera simplemente se ignora: puede dejar sus
    propias notas en el archivo. Pero una columna **renombrada** se lee como ausente.

!!! tip "Reimportar actualiza, no duplica"
    El mismo archivo pasado una segunda vez **actualiza** las asignaturas en lugar de
    crear duplicados. Puede, pues, corregir su archivo y volver a pasarlo sin hacer
    limpieza.

!!! warning "Una asignatura sin créditos no es una asignatura de cero créditos"
    La pantalla muestra un **guion**, no un cero, y el dato queda vacío en lugar de
    falso. Una asignatura así atraviesa igualmente el acuerdo de aprendizaje, el
    expediente de notas y los totales — no bloquea nada, simplemente no cuenta créditos.

**Caso de uso.**
> La oficina registra las 12 asignaturas de máster impartidas en inglés que un socio
> ofrece a los entrantes. Para los 270 acuerdos de los años anteriores, importa el
> archivo: las asignaturas sin ISCED pasan, las filas sin ningún identificador se
> señalan.


## FAQ del socio

**Para qué sirve.** Reunir las preguntas que sus estudiantes hacen siempre sobre un
destino, y sus respuestas.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Lo que usted ve depende de la naturaleza del socio, y es el mismo
principio que para su factsheet, su catálogo de asignaturas y su biblioteca:

- **El socio es a su vez cliente de AroundLink** — publica su propia FAQ, que usted lee
  tal como él la ha escrito, señalada «Proporcionada por este socio». Se actualiza cuando
  él la modifica, usted no tiene nada que mantener.
- **El socio no es cliente** — no difunde nada, así que la FAQ es la suya. Usted la
  escribe sobre él, para sus estudiantes, y **su institución es la única que la ve**.

Cada pregunta lleva su categoría y el público al que se dirige.

**Caso de uso.**
> Las mismas tres preguntas volvían cada año sobre el alojamiento en Lisboa. La
> coordinadora las escribe una vez en la FAQ de la ficha; sus estudiantes las encuentran
> ahora antes de escribirle.

## Enlaces web y redes sociales del socio

**Para qué sirve.** Registrar el sitio web y las redes sociales de un socio, para
que estudiantes y personal accedan a sus canales oficiales.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Un formulario edita el sitio web, Instagram, LinkedIn, Twitter y
Facebook, con confirmación de guardado y aviso claro en caso de error.

**Caso de uso.**
> El coordinador añade el Instagram de un socio para que aparezca en la página de
> estudiante.


## Moderación de las opiniones de estudiantes

**Para qué sirve.** Examinar, aceptar (y publicar) o rechazar las opiniones que sus
estudiantes dejan sobre su institución de acogida, controlando lo que ven los
futuros estudiantes y conservando al mismo tiempo el rastro de cada decisión.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Una vista por estado (pendiente / aceptada / rechazada) con
contadores. La aceptación puede publicar la opinión (visible para los estudiantes) o
mantenerla oculta; el rechazo la oculta y consigna un motivo. Cada decisión registra
una entrada de historial con su autor. Las opiniones se consultan en dos sitios: en
la ficha del socio en cuestión, y en una pestaña dedicada de la ficha del estudiante
que las ha redactado.

**Lo que usted ve.** Únicamente las opiniones redactadas por **sus** estudiantes. Una
opinión escrita por el estudiante de otra institución, incluso sobre un socio que
usted también sigue, nunca se le presenta — sea cual sea su estado.

**Caso de uso.**
> Un coordinador lee una opinión pendiente, publica las opiniones positivas y rechaza
> una opinión inapropiada indicando un motivo.

## Vista previa del lado del estudiante

**Para qué sirve.** Ver exactamente lo que un estudiante saliente ve de un socio — plazas,
requisitos, enlaces, documentos, galería, mapa, opiniones — para comprobar la ficha antes
de que se fíe de ella.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** En la ficha del socio, el menú **Partner actions** («…») propone
**Preview as student**. Se abre un panel, en solo lectura, con la página tal como el
estudiante la lee — sin el corazón de los favoritos. Los números de plazas solo figuran
ahí si usted ha elegido mostrarlos a sus estudiantes.

Su propia página pública se previsualiza de la misma forma desde **My Institution**.

**Caso de uso.**
> Antes de la apertura de una campaña, el coordinador previsualiza un socio para
> confirmar la visualización de las plazas y de los requisitos.


## Activar, desactivar, ocultar o fusionar un socio

**Para qué sirve.** Apartar un socio con el que ya no trabaja, ocultarlo a sus
estudiantes, o reunir dos fichas que designan la misma institución — sin perder el
historial de las movilidades pasadas.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Activo o inactivo.** Cada socio tiene un estado:

- **Active** — un socio con el que usted trabaja;
- **Inactive** — permanece en su lista, usted lo abre, lo modifica y le escribe como
  antes, pero **sus estudiantes ya no lo ven**: sale de **Find your exchange**, de las
  campañas y de las preferencias. Sus acuerdos siguen registrados y se leen *Inactive
  (partner inactive)*; no se elimina nada.

El estado se ajusta en parte solo:

- una institución añadida **sin acuerdo** llega **Inactive** — por la creación, la
  importación o el Atlas;
- **crear un acuerdo** con ella la vuelve **Active**, y una notificación se lo indica.

Un acuerdo que termina no desactiva al socio: es usted quien decide. Desactivar un socio
que todavía tiene acuerdos vigentes o estudiantes en movilidad muestra un aviso
(**Deactivate anyway**), sin bloquear.

**Los gestos**, desde el menú **Partner actions** de la ficha o en lote sobre la lista:

| Gesto | Lo que hace |
|---|---|
| **Hide from students** | el socio desaparece de **Find your exchange** y de las preferencias, pero sigue activo. **Make visible** lo anula. Sin efecto sobre un socio inactivo, que sus estudiantes no ven de todas formas |
| **Deactivate** | pasa a **Inactive**: véase más arriba. Un socio inactivo lleva un botón **Activate** junto al menú |
| **Merge duplicate** | sus contactos, su código interno y sus tags pasan a la ficha que usted conserva. **Los acuerdos y las movilidades no se trasladan**: el duplicado se elimina si no tiene ninguno, se desactiva en caso contrario, y el mensaje lo indica |
| **Delete** | reservado al socio añadido por error: solo se elimina un socio **sin acuerdo ni movilidad**. Va a la **Trash** de la página Institutions, de donde se restaura. Si no, la pantalla propone **Deactivate instead** |

Los favoritos de sus estudiantes siguen la misma regla: un socio inactivo u oculto
desaparece de su lista, y vuelve a ella si usted lo hace de nuevo visible.

Su propio campus no puede ocultarse, ni desactivarse, ni fusionarse, ni eliminarse.

**Caso de uso.**
> Un socio se ha creado dos veces. El coordinador abre la ficha correcta, elige **Merge
> duplicate** y designa el duplicado: sus dos contactos pasan a la ficha correcta, y el
> duplicado, sin acuerdo, se elimina.


## Importar instituciones socias

**Para qué sirve.** Cargar o actualizar en masa sus socios desde un archivo, sin volver a
introducir lo que AroundLink ya sabe de ellos.

**Para quién.** <span class="al-audience">responsable de RI / admin</span>

**Cómo funciona.** **Settings ▸ Imports** (véase [Importar un archivo](parametres.md#importar-un-archivo)), o la antigua página **Settings ▸ Integrations ▸ Import Institution**, en tres tiempos:

1. **Download template**, y después rellénela. Solo la columna **SCHAC** (el dominio de
   la institución) es obligatoria: es ella la que la identifica. Nombre, país, ciudad e
   identificadores vienen del registro mundial ROR. Columnas facultativas: dirección
   postal, correo, sitio web, acreditaciones, código interno, tags, filtros de estudiante.
2. **Upload a file** — .xlsx, .xls o .csv, 5 MB y 20 000 filas como máximo en esta página (10 000 filas por Settings ▸ Imports). Una vista previa
   muestra cada fila — nueva o actualización de un socio existente — con sus errores, que
   usted corrige en la propia vista previa.
3. **Import N valid rows**. Una fila con error no impide las demás.

Una celda vacía nunca borra un dato existente. Los dominios de correo personal (gmail…)
se rechazan, igual que un tag o una acreditación desconocidos. Volver a lanzar la
importación no entraña riesgo.

**Caso de uso.**
> La oficina carga 300 socios solo con su dominio y su código interno: la vista previa
> anuncia 280 nuevos y 20 actualizaciones, dos filas que corregir, y después arranca la
> importación.


