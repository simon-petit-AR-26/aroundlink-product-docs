---
questions:
  - ¿Cómo importo a mis estudiantes?
  - ¿Cómo añado a un colega y le asigno un rol?
  - ¿Dónde configuro los periodos de movilidad?
  - ¿Dónde configuro el plazo de recordatorio de las nominaciones?
---
# Ajustes y equipo

Los **Ajustes** reúnen la configuración administrativa de su institución: su
estructura (campus, componentes, niveles de estudios), la gestión del equipo y de
sus permisos, el directorio de usuarios, las vistas de trabajo personalizadas y la
conexión con los sistemas externos. Es el centro de control de la oficina de
relaciones internacionales.

**Cómo se navega por ahí.** Las grandes familias — Account, Institution, Documents,
Workflows, Integrations, Imports, Connectors, EWP, History — forman la barra de pestañas
superior. Dentro de una familia, las subsecciones se eligen en un **panel lateral
izquierdo**, que permanece visible mientras usted trabaja; la ruta de navegación recuerda
siempre dónde está, y la dirección de cada pantalla se comparte tal cual.

## Campus

**Para qué sirve.** Declarar los campus de su institución (nombre, ciudad, país,
un campus principal), para vincular a los estudiantes a un campus y reflejar su
estructura real.

**Para quién.** <span class="al-audience">responsable de RI / admin</span>

**Cómo funciona.** Una pantalla de gestión (**Settings ▸ Institution ▸ Campuses**) enumera
los campus con el número de estudiantes vinculados a cada uno. La eliminación se bloquea
si todavía hay estudiantes vinculados, para evitar toda pérdida de vínculo.

**Cada campus lleva su dirección postal y su correo electrónico.** El mismo formulario
sirve en todas partes — aquí, en Mi institución y en la ficha de un socio: nombre,
dirección, ciudad, país, correo electrónico, campus principal. Un campus sin dirección ni
correo propios muestra, en gris, los del campus principal. La dirección y el correo de una
institución se guardan, por tanto, en su campus principal.

Tres columnas cuentan los estudiantes de cada campus: **Total students**, **Incoming** y
**Outgoing**. Mientras algunos de sus estudiantes no tengan campus, un recuadro los
enumera: usted los marca y elige el campus al que vincularlos (**Attach to**). Nada se
vincula automáticamente; el recuadro desaparece cuando cada uno tiene su campus.

![Pantalla de los campus](../assets/screenshots/parametres-campus.png)

*Sus sedes físicas, con el número de estudiantes vinculados a cada una.*

**Caso de uso.**
> Una escuela con varias sedes declara los campus de París y de Lyon, y después
> asigna allí a sus estudiantes.


## Componentes (OUnits)

**Para qué sirve.** Mantener al día los componentes EWP de su institución
(facultades, departamentos), para que los intercambios de datos Erasmus (EWP) hagan
referencia a las subestructuras correctas.

**Para quién.** <span class="al-audience">responsable de RI / admin</span>

**Cómo funciona.** Una pantalla de gestión enumera los componentes, cada uno con un
nombre, una descripción opcional y un identificador. El funcionamiento es el mismo
que el de los campus.

**Caso de uso.**
> La oficina declara la «Facultad de Ingeniería» como componente con su
> identificador EWP.


## Niveles de estudios personalizados

**Para qué sirve.** Nombrar sus niveles de estudios con su propio vocabulario (por
ejemplo «Aero 4», «M1 Ing.») conservando en segundo plano una correspondencia
estándar (EQF) — para que las listas desplegables resulten familiares a su equipo
y los intercambios EWP sigan siendo conformes a los estándares.

**Para quién.** <span class="al-audience">responsable de RI / admin</span>

**Cómo funciona.** Una pantalla de gestión (**Settings ▸ Institution ▸ Academic Levels**)
permite crear, modificar y eliminar sus etiquetas de nivel, cada una asociada a un nivel
EQF. Cada fila indica cuántas plazas o acuerdos utilizan ese nivel. Las etiquetas
duplicadas se rechazan.

![Niveles de estudios personalizados](../assets/screenshots/parametres-niveaux.png)

*Sus propias etiquetas de nivel, cada una vinculada a un nivel europeo y con su dirección, con el número de estudiantes, de instituciones y de plazas que dependen de ella.*

**Caso de uso.**
> Una escuela de ingeniería define «Aero 4» asociado al EQF 7, para filtrar
> campañas y acuerdos por sus verdaderos nombres de nivel.


## Los itinerarios de movilidad

**Para qué sirve.** Componer, en **Settings ▸ Workflows**, la lista de lo que un
estudiante tiene que hacer durante su movilidad — tanto para los que envía como para
los que acoge.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Es el taller: ahí se fabrica un itinerario, se duplica, se archiva.
La conexión, en cambio, se hace en otro sitio — en una campaña o en una sesión de
acogida. Todo está detallado en la página [Itinerarios de movilidad](parcours.md), y hay
una **guía** junto al taller dentro de la herramienta.

El **seguimiento de los estudiantes** de un itinerario ya no se consulta aquí: vive allí
donde usted sigue las movilidades — la pestaña **Mobility** de una campaña para los
salientes, **Incoming ▸ Mobility** para los entrantes. En esas tablas, el nombre del
itinerario lleva a su editor; un antiguo enlace de seguimiento abre directamente el editor
del itinerario.

## Connectors: correo electrónico, calendario, API

**Para qué sirve.** Reunir en un mismo lugar las tres maneras de conectar AroundLink con
lo que usted ya utiliza.

**Para quién.** <span class="al-audience">todo el equipo de movilidad, y su departamento de informática para la API</span>

**Cómo funciona.** **Settings ▸ Connectors** tiene tres secciones:

| Conexión | Lo que hace |
|---|---|
| **Email** | el complemento de Outlook clasifica sus intercambios en la ficha del contacto — véase [Correos y conectores](emails.md) |
| **Calendar** | su [agenda](agenda.md) leída desde Outlook, Google Calendar o Apple Calendario, en solo lectura |
| **API** | sus propios sistemas leen y escriben datos de AroundLink |

La sección **API** ofrece dos tipos de clave:

| Clave | A quién pertenece | Sus permisos |
|---|---|---|
| **Clave de integración** | a la institución; lleva un nombre («Software de gestión académica») y sobrevive a la marcha de quien la creó | los del rol elegido al crearla, nada más |
| **Clave personal** | solo a usted; regenerarla deja funcionando la de un colega | todos los suyos |

Para un sistema que funciona solo, use una **clave de integración** y dé a su rol
justo lo que la integración necesita. Una clave se muestra una sola vez: cópiela de
inmediato. La fecha de último uso, en cada fila, indica si la integración sigue activa.

El detalle técnico para su departamento de TI — autenticación, ejemplos, errores, límites — está en [API e integraciones (TI)](../api/index.md).

!!! warning "Una clave es una credencial sensible"
    No la difunda nunca públicamente. Si ha podido quedar expuesta, sustitúyala: la
    antigua deja de funcionar de inmediato.

**Caso de uso.**
> El departamento de informática de la escuela crea una clave de integración «Software de
> gestión académica» con un rol limitado a los estudiantes salientes. Cuando el
> desarrollador que la creó deja la institución, su cuenta se elimina: la integración sigue
> funcionando.


## Importar un archivo

**Para qué sirve.** Cargar sus datos desde una hoja de cálculo, viendo lo que va a pasar
antes de que se escriba nada.

**Para quién.** <span class="al-audience">responsable de RI / admin</span>

**Cómo funciona.** **Settings ▸ Imports**, o el botón **Import / Export** de una
lista. Cuatro pasos:

1. **File** — lo que importa (estudiantes, clasificación, becarios, instituciones,
   contactos, las cuatro familias de acuerdos, contenidos de estudiantes, FAQ, enlaces,
   asignaturas, campus), y después su archivo: xlsx, xls o csv, 10 000 filas como máximo.
   **Download a template** da la plantilla. Una fila cuya clave ya existe actualiza la
   ficha; si no, la crea.
2. **Match your columns** — cada columna de su archivo frente al campo de AroundLink; los
   campos obligatorios están marcados.
3. **Review before importing** — cada fila: lista, con error o pendiente de decidir. Las
   celdas se corrigen ahí mismo. Un valor desconocido **nunca se crea sin su
   consentimiento**. Para un duplicado, usted elige rellenar solo los campos vacíos,
   sustituir, o crear una ficha nueva. Cuando el valor erróneo designa algo que le
   pertenece — un socio, un campus, un nivel, un periodo, un tag — la pantalla propone
   **elegir la ficha correcta en su propia lista**, con un buscador; si el mismo valor
   vuelve a aparecer en varias filas, una casilla corrige todas esas filas de una vez, y
   usted siempre puede escribir otro valor en su lugar.
4. **Import N rows**. A partir de 500 filas, la importación se ejecuta en segundo plano:
   una notificación y un correo le avisan al terminar.

![El primer paso de la importación](../assets/screenshots/parametres-import.png)

*Settings ▸ Imports: se elige lo que se importa, se sube el archivo, y los cuatro pasos se siguen arriba.*

La pestaña **History** enumera sus importaciones. **Undo import** retira lo que una
importación ha creado y restablece lo que ha modificado — salvo lo que alguien haya
cambiado desde entonces, y salvo si ha afectado a estudiantes ya comprometidos en una
movilidad.

Las antiguas páginas de importación de **Settings ▸ Integrations** siguen disponibles.

**Caso de uso.**
> La oficina carga 2 000 estudiantes. La vista previa señala 12 promociones desconocidas:
> las crea con un clic, corrige tres correos, lanza la importación y cierra la pestaña; el
> correo de finalización llega diez minutos después.


## Eliminaciones protegidas

**Para qué sirve.** Impedirle eliminar un ajuste que todavía se usa en algún sitio,
y decirle exactamente dónde sirve.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Sus campus, periodos, niveles de estudios, tipos de documentos
y tags muestran un contador de uso. Mientras no esté a cero, la eliminación se
rechaza y el detalle le indica qué está vinculado a él — un acuerdo, una campaña,
un expediente de estudiante.

Usted puede renombrar un elemento en cualquier momento: el cambio se propaga
allí donde aparece, sin romper nada.

**Caso de uso.**
> El coordinador quiere eliminar un periodo que ya no sirve; el contador le
> muestra que todavía se usa en tres acuerdos, que ajusta antes de volver a intentarlo.

## Tags

**Para qué sirve.** Crear sus propias etiquetas para organizar a sus estudiantes y
sus instituciones socias según sus propios criterios — una promoción, un
programa, un grupo de destinos, un punto de vigilancia.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Cada tag lleva un nombre y un color, y se aplica a
uno de los tres ámbitos siguientes:

- **General** — propuesto a la vez en los estudiantes y en los socios
- **Estudiante** — propuesto solo en los estudiantes
- **Institución** — propuesto solo en los socios, y utilizable como
  filtro de campaña

Una vez creados sus tags, los coloca desde las listas de estudiantes o de
socios. Seleccione varias filas para añadirlos o retirarlos del
conjunto de la selección de una sola vez.

![Pantalla de los tags](../assets/screenshots/parametres-tags.png)

*Sus tags, su ámbito y su color, con el número de instituciones y de estudiantes en los que está colocado cada uno.*

**Caso de uso.**
> El coordinador crea un tag «Intercambio doble titulación» en el ámbito
> Institución, lo aplica a sus doce socios implicados y después lo usa
> para restringir los destinos de una campaña.

!!! warning "Ámbito y filtros de campaña"
    Un tag que cambia de ámbito después de haberse usado en una campaña deja
    de tenerse en cuenta en ella. Compruebe sus campañas en curso antes de modificar el
    ámbito de un tag existente.

## Filtros de estudiante

**Para qué sirve.** Describir a sus estudiantes con sus propios criterios — y, cuando
usted lo decide, hacer esos criterios visibles para sus estudiantes en su búsqueda
de destino.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Un filtro de estudiante lleva un nombre y un color, y
se aplica a los estudiantes o a las instituciones. Usted lo coloca desde la ficha
de un estudiante, justo al lado de sus tags, y lo encuentra como columna en
sus listas: se ordena y se filtra como las vecinas.

La diferencia con un tag cabe en una frase: **un tag se queda en casa, un
filtro de estudiante se muestra**. Marque «Visible para los estudiantes» y el valor
aparece en «Find your exchange», donde sus estudiantes lo eligen como un
país o un idioma. «Match my profile» preselecciona entonces los valores que
el estudiante ya tiene.

![Filtros de estudiante](../assets/screenshots/parametres-filtres-etudiants.png)

*Sus filtros, su color, y el número de instituciones y de estudiantes en los que está colocado cada uno.*

**Caso de uso.**
> El coordinador crea el filtro «Doble titulación», lo coloca en los estudiantes
> implicados y lo hace visible. Un estudiante que lo tiene abre su búsqueda de
> destino: el filtro ya está marcado, y solo ve los destinos que
> le conciernen.

### ¿Tag o filtro de estudiante?

Los dos objetos se parecen — un nombre, un color, colocados en fichas — y eso es
precisamente lo que hace que se confundan. Sin embargo, responden a dos preguntas
opuestas.

| | Tag | Filtro de estudiante |
|---|---|---|
| **Quién ve el valor** | Su institución, y solo ella | También sus estudiantes, en cuanto marca «Visible para los estudiantes» |
| **Para qué sirve** | Organizar su trabajo | Ayudar al estudiante a reconocerse y a elegir |
| **Dónde aparece** | Sus listas, sus filtros de campaña | Sus listas **y** la pantalla de búsqueda de destino del estudiante |
| **«Match my profile»** | Sin efecto | Preselecciona los valores que el estudiante tiene |
| **Ámbitos posibles** | General, Estudiante, Institución | Estudiantes, Instituciones |

![Colocar filtros de estudiante en una selección](../assets/screenshots/partenaires-filtres-etudiants.png)

*Los filtros de estudiante colocados en una selección de instituciones — son los que sus estudiantes encontrarán en su búsqueda.*

![Colocar tags en la misma selección](../assets/screenshots/partenaires-tags.png)

*Los tags, en el mismo sitio y en la misma selección — pero estos no salen de su institución.*

La regla de decisión cabe en una pregunta: **¿quién debe ver este valor?**

Un punto de vigilancia interno, un recordatorio de equipo, un seguimiento administrativo,
una nota que solo le pertenece a usted: eso es un **tag**. Una característica que el
estudiante reconoce como suya y según la cual elegirá su destino: eso es un **filtro de
estudiante**.

!!! note "La palabra «tag» no aparece nunca en esta pantalla"
    Es deliberado. Mezclar los dos vocabularios es exactamente lo que lleva a colocar
    una información interna allí donde los estudiantes la leerán.

## Vistas guardadas

**Para qué sirve.** Recuperar con un clic una disposición de tabla — columnas, filtros,
orden — sin reconstruirla.

**Cómo funciona.** Véase [Sus listas](listes.md#guardar-una-vista): las vistas se
comparten con su equipo, y el marcador indica si la pantalla todavía corresponde a la vista.


## Equipo e invitaciones

**Para qué sirve.** Gestionar los miembros de su oficina: preparar sus cuentas con
antelación y abrirles el acceso en el momento adecuado. Ideal para un arranque conjunto el
día del lanzamiento.

**Para quién.** <span class="al-audience">admin</span>

**Cómo funciona.** Usted crea las cuentas del equipo en un estado «en
espera», sin envío de correo. Llegado el día, abre el acceso individualmente
o para todas las cuentas en espera a la vez: cada miembro recibe entonces su
invitación. Los envíos toleran los errores — un fallo aislado no interrumpe
el conjunto.

**Caso de uso.**
> Durante la puesta en marcha, el admin prepara 8 cuentas (en espera) y después hace clic
> en «Enviar todos los accesos» el día del lanzamiento.


## Lo que ven sus estudiantes

**Para qué sirve.** Ajustar dos informaciones sensibles que sus estudiantes ven — o no
ven — sin que eso cambie nada para su equipo.

**Para quién.** <span class="al-audience">admin</span>

**Cómo funciona.** Dos interruptores, independientes el uno del otro.

**La clasificación.** Por defecto, un estudiante ve su puesto en su promoción en su propio
perfil. Puede ocultárselo: usted y su equipo siguen viéndolo, él no.

**El número de plazas.** Por defecto, sus estudiantes ven cuántas plazas abre usted en
cada socio y cada periodo. Puede mostrar únicamente la existencia de una plaza
disponible, sin el número.

![Ajustes de la vista del estudiante](../assets/screenshots/parametres-vue-etudiante.png)

*Los dos interruptores, con debajo de cada uno la frase que dice lo que el estudiante verá.*

**Caso de uso.**
> La institución no desea que la clasificación circule entre estudiantes antes de la
> comisión. El admin la oculta durante la campaña y la restablece después — los
> coordinadores, por su parte, la han visto todo el tiempo.

## Roles y permisos

**Para qué sirve.** Definir quién puede hacer qué, y **sobre quién** — adaptando los
accesos a su organización en lugar de a un reparto impuesto.

**Para quién.** <span class="al-audience">admin</span>

**Cómo funciona.** Un rol se construye en dos tiempos.

**Primero su ámbito**, es decir, aquello sobre lo que recae. Cuatro preguntas, en este
orden: los **ámbitos de trabajo** afectados, la **dirección** (solo salientes, solo
entrantes, o ambos), los **campus**, las **promociones**. Las listas propuestas son las
de sus propios ajustes, nunca una lista genérica. No marcar nada en los campus o en
las promociones significa «todos».

El ámbito de trabajo se elige primero porque poda lo que viene después: ajustar permisos
y descubrir luego que la mitad desaparece sería trabajo tirado.

**Después sus permisos**, fila por fila, con cuatro niveles:

| Nivel | Lo que permite |
|---|---|
| **Ninguno** | Nada. Colocado en una categoría, cierra todo lo que contiene. |
| **Consultar** | Consultar y buscar. Ninguna modificación sale de la herramienta. |
| **Preparar** | Crear, modificar, subir — el expediente avanza, por dentro. |
| **Decidir** | Validar, rechazar, enviar, eliminar, exportar — eso sale de la herramienta. |

La frontera útil es esta: **«Preparar» hace avanzar un expediente en su casa,
«Decidir» lo hace salir**. Los cuatro niveles están colocados uno junto a otro en cada
fila, sin menú desplegable: ver el valor vecino forma parte de la información.

![El selector de niveles](../assets/screenshots/parametres-role-niveaux.png)

*Una fila de permisos: los cuatro niveles alineados, el que se aplica en color, y la flecha que devuelve la fila a aquello de lo que hereda.*

![El ámbito de un rol](../assets/screenshots/parametres-role-perimetre.png)

*El paso del ámbito: los ámbitos de trabajo, la dirección, los campus y las promociones. No marcar nada en los campus o en las promociones equivale a cubrirlos todos.*

![El árbol de permisos](../assets/screenshots/parametres-roles.png)

*El árbol completo: cada sección de la aplicación, y debajo de ella las acciones que un rol puede llevar.*

**Comparar dos roles.** Un botón muestra el mismo árbol con una columna por rol. Así es
como se responde a «¿quién puede validar una beca, exactamente?» sin abrir los roles uno
por uno — y como se descubre a tiempo que nadie puede hacerlo, porque cada uno creía que
era el otro.

![Comparación de roles](../assets/screenshots/parametres-roles-comparaison.png)

*El mismo árbol, una columna por rol: se lee de un vistazo quién decide, quién prepara y quién no ve nada.*

**Lo que cubre el ámbito.** Un rol limitado a ciertos campus, promociones, una dirección
o ciertos ámbitos de trabajo solo ve a sus estudiantes **en todas partes**: listas,
expedientes, acuerdos de aprendizaje, documentos, campañas y nominaciones, acogida de los
entrantes, recordatorios, comunicaciones, beca, exportaciones. Solo puede actuar sobre
ellos; un enlace directo a un estudiante fuera de ámbito se rechaza. Un estudiante sin
campus no es visible para un rol limitado a ciertos campus.

**Cada nivel cuenta.** **Consultar** no permite ninguna modificación, **Preparar** no
permite decidir ni eliminar: cada acción comprueba el nivel del rol.

**Una red de seguridad.** No puede retirar al último administrador de su institución, y
cada cuenta del equipo tiene un rol: una invitación sin rol se rechaza.

**Lo que ven los demás.** Cuando falta un permiso, la pantalla lo dice en lugar de
disimular: un banner anuncia la solo lectura, y una mención explica que un estudiante está
fuera de su ámbito.

**Caso de uso.**
> La responsable crea un rol «Encargado de los entrantes»: ámbito limitado a los entrantes
> y al campus de Lyon, «Decidir» en los documentos, «Consultar» en los acuerdos, «Ninguno»
> en la beca.

## Mis permisos

**Para qué sirve.** Ver uno mismo lo que tiene derecho a hacer, y sobre quién.

**Para quién.** <span class="al-audience">todo miembro del equipo</span>

**Cómo funciona.** La pantalla enuncia sus permisos con claridad y recuerda su ámbito.

No está protegida por ningún permiso, y es deliberado: cuanto más restringido es un rol,
más necesita la persona entender por qué una pantalla le está cerrada. Sin ella, cada
restricción parece una avería, y alguien tiene que ir a leer la configuración en su lugar.

![Mis permisos](../assets/screenshots/parametres-mes-permissions.png)

*Sus permisos enunciados en frases — de quién ve los expedientes, y lo que puede hacer en cada sección.*

## Ficha de un contacto

**Para qué sirve.** Reunir en una sola pantalla todo lo que sabe de un contacto, ya sea
una persona de su directorio, un miembro de su equipo, o ambas cosas.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Un contacto del directorio y una cuenta de conexión designaban
antes dos fichas distintas, sin vínculo entre ellas. Ahora son **un solo
contacto, una sola página**: sus tablas de contactos y la lista de su equipo llevan al
mismo sitio, y ahí ve tanto sus datos de contacto como el estado de su acceso.

## Directorio de usuarios

**Para qué sirve.** Una visión de conjunto, en solo lectura, de todos los
usuarios vinculados a su institución — estudiantes, miembros del equipo y
usuarios socios invitados — filtrable por tipo, estado y búsqueda libre.

**Para quién.** <span class="al-audience">responsable de RI / admin</span>

**Cómo funciona.** Una página reúne el conjunto de los usuarios de
la organización y permite filtrarlos por categoría, por estado o por
nombre/correo electrónico.

**Caso de uso.**
> El admin busca a un usuario por correo electrónico para comprobar su estado y su
> categoría.
