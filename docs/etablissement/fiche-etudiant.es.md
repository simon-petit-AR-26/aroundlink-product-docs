---
questions:
  - ¿Dónde veo todo el expediente de un estudiante?
  - Un estudiante sale dos veces en el mismo año, ¿cómo lo gestiono?
  - ¿Cómo añado un nuevo año académico a un expediente?
---
# El expediente de un estudiante

Tanto si sale como si llega, cada estudiante tiene una ficha que reúne todo su expediente: su
identidad, sus documentos, su acuerdo de aprendizaje, su expediente de notas, su seguimiento de
movilidad. Se llega a ella desde la lista de [salientes](etudiants.md) o de
[entrantes](etudiants-entrants.md).

## La ficha de un estudiante

**Para qué sirve.** Reunir en un solo lugar todo lo que concierne a un estudiante:
su identidad, su expediente documental, su acuerdo de aprendizaje, su expediente de
notas, su beca y sus opiniones.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Haga clic en una fila para abrir la ficha. Unas pestañas separan
los grandes apartados del expediente. La pestaña *Overview* reúne su identidad, sus
datos de contacto, su información académica, su nota media y su clasificación de
promoción cuando se han importado.

![Ficha del estudiante, pestaña Overview](../assets/screenshots/etudiant-vue-ensemble.png)

*La vista general de un estudiante: identificación, identidad, contactos e información académica.*

**Caso de uso.**
> Antes de confirmar una nominación, el coordinador abre la ficha para comprobar el
> nivel de idioma y la nota media del estudiante.

### Un solo expediente, un año académico cada vez

**Para qué sirve.** Seguir a un estudiante durante varios años — un año sabático, una
repetición de curso, dos movilidades con dos años de diferencia — sin duplicar su
ficha ni mezclar los años.

**Cómo funciona.** Bajo las pestañas, el selector **School year** indica qué año está
leyendo; el más reciente lleva la marca *latest*. Toda la pantalla sigue el año
elegido: nivel, promoción, movilidades, documentos, acuerdo de aprendizaje, expediente
de notas. **Add school year** abre un nuevo año: parte del último nivel y de la última
promoción, que usted ajusta después — los años pasados permanecen tal cual.

A partir de dos años, la vista general muestra la tabla **School years**: cada fila
lleva el año, el nivel y las movilidades de ese año, con un enlace para cambiar. En la
lista de estudiantes, la columna **Year** se filtra por varios años; cuando ese filtro
está puesto, abrir una fila abre la ficha en el año de esa fila.

![El selector de año académico de una ficha del estudiante](../assets/screenshots/etudiant-annees.png)

*La tabla School years de una ficha con dos años: el año que se lee lleva la marca «Viewing», el otro lleva su movilidad y se alcanza con un clic.*

**Caso de uso.**
> Una estudiante que salió un semestre en el grado vuelve a salir en el máster. La
> oficina añade el año en curso con un clic: la movilidad del grado sigue siendo legible
> en su año, y la nueva candidatura arranca sobre un perfil limpio.

### Varias movilidades el mismo año

**Para qué sirve.** Un estudiante que sale en otoño a un socio y en primavera a otro
conserva **un solo expediente** — cada movilidad tiene sus fechas, su acuerdo de
aprendizaje, su expediente de notas y sus documentos.

**Cómo funciona.** En cuanto un estudiante tiene dos movilidades aceptadas el mismo
año, aparece una fila **Mobility** bajo las pestañas: cada botón lleva la institución
de acogida y el periodo. La elección se mantiene de página en página. Los documentos
propios de la estancia — certificados, expediente de notas, alojamiento, viaje, seguro,
visado — pertenecen a la movilidad elegida; todo el resto del expediente es compartido.
Del lado del estudiante, el mismo selector le acompaña en su espacio: su acuerdo, su
expediente de notas y los vencimientos de la universidad de acogida siguen la movilidad
mostrada.

Para crear la segunda movilidad, la ventana **Nominate** ofrece un campo **Period**:
deje «Student's usual period» o elija el otro semestre.

![El selector de movilidad de una ficha del estudiante](../assets/screenshots/etudiant-multi-mobilite.png)

*Dos movilidades el mismo año: la fila Mobility cambia la ficha de una a otra, documentos incluidos.*

**Caso de uso.**
> Un estudiante hace su otoño en Riga y su primavera en Sevilla. Dos acuerdos de
> aprendizaje, dos expedientes de notas, dos juegos de documentos — y siempre una sola
> ficha, una sola identidad, un solo historial.

### La pestaña Mobility

**Para qué sirve.** Responder, al abrir un expediente, a la pregunta que de verdad se
plantea: **¿en qué punto está, y tengo algo que hacer?**

**Cómo funciona.** La pestaña Mobility lleva **un bloque por movilidad** — un estudiante
que ha salido dos veces tiene dos expedientes, cada uno con sus fechas y su avance. Ahí se
lee la fase, las tareas ordenadas por fase y la cronología fechada de la estancia. Es la
misma pantalla que el [seguimiento de movilidades](suivi-mobilites.md), vista a escala de
un estudiante.

### Los intercambios por correo

**Para qué sirve.** Leer en la ficha lo que se ha escrito al estudiante, sin salir de su
expediente.

**Cómo funciona.** Una pestaña **Emails** acerca los mensajes clasificados de las
direcciones del estudiante — la de la escuela y la personal. La lista es **de solo
lectura**: un mensaje se gestiona desde la ficha del contacto que lo lleva. Véase
[Correos y conectores](emails.md).

En las tablas, una columna **Last contact** da la fecha del último intercambio, y el
nombre de un estudiante lleva siempre a su ficha.

### Retirar una prueba de idioma

**Cómo funciona.** Una **cruz** permite al coordinador retirar una prueba de idioma de
una ficha del estudiante — un documento subido por error, un certificado caducado. Es una
de las acciones que el coordinador puede hacer **en lugar del estudiante** cuando este no
se desenvuelve.

## Completitud del perfil del estudiante

**Para qué sirve.** Saber de un vistazo qué estudiantes no han terminado de rellenar su
perfil, y recordárselo sin llevar una lista.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** La completitud se mide sobre las **nueve informaciones que solo el
estudiante puede dar sobre sí mismo**: fecha, lugar y país de nacimiento, nacionalidad,
género, correo personal, teléfono, número de urgencia y foto de perfil.

Lo que usted mismo rellena — apellidos, nombre, número de estudiante, correo
institucional, nivel — no entra en el cálculo: al estudiante no se le debe medir por el
trabajo de otra persona.

Encuentra esta medida en la columna **Profile** de su lista de estudiantes, que se ordena
y se filtra como las demás. El estudiante, por su parte, ve un indicador en su perfil y
una ventana que le propone completar lo que falta, campo por campo.

Una vez filtrada la lista por los perfiles incompletos, el recordatorio sale desde la
barra de selección, como cualquier otro aviso.

**Caso de uso.**
> Tres semanas antes de las salidas, la coordinadora ordena su lista por la columna
> Profile, selecciona a los veintidós estudiantes por debajo del 100 % y lanza un
> recordatorio. Cada uno recibe la lista de sus propios campos que faltan.

!!! note "El género sin rellenar"
    «Sin rellenar» es el valor por defecto de la ficha, no una respuesta: el indicador no
    lo cuenta. Un estudiante que prefiere no responder elige «Prefiero no responder», que
    sí cuenta como una respuesta — de lo contrario se quedaría indefinidamente por debajo
    del 100 %.

## Los documentos de un estudiante

**Para qué sirve.** Ver de un vistazo lo que el estudiante ha aportado, lo que le queda
por subir, y actuar sobre cada documento.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** La pestaña *Documents* enumera todos los documentos que su
institución pide, agrupados por familia — identidad y administrativo, académico,
financiero. Cada tarjeta indica si el documento está aportado, validado o todavía
pendiente, y si es obligatorio u opcional.

El estudiante sube él mismo sus documentos; usted los consulta, los descarga y luego los
valida o los rechaza. También puede subir un documento en su lugar — una puntuación
recibida directamente del centro de examen, por ejemplo —, en cuyo caso queda registrado
como validado, y la ficha conserva el rastro de quién lo subió.

![Ficha del estudiante, pestaña Documents](../assets/screenshots/etudiant-documents.png)

*Los documentos de un estudiante, por familia, con su estado y las puntuaciones de idioma registradas.*

**Caso de uso.**
> El coordinador recibe por correo postal el certificado de idioma de una estudiante, lo
> sube él mismo a su ficha, y el documento aparece de inmediato como validado.

!!! note "Validar en serie"
    Para tratar de una vez todo lo que sus estudiantes han presentado, pase por las
    [validaciones](validations.md) en lugar de ir ficha por ficha.

## Acuerdo de aprendizaje (Learning Agreement / OLA)

**Para qué sirve.** El acuerdo de aprendizaje describe el programa de asignaturas que un
estudiante cursará en el extranjero. Es un documento **a tres**: lo firman el estudiante,
la institución que lo envía y la que lo acoge — y los tres lo leen.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** El acuerdo avanza de una firma a la siguiente, y su estado dice en qué
punto está:

| Estado | Lo que ha ocurrido |
|---|---|
| **Draft** | el estudiante compone su programa |
| **Selected by student** | el estudiante ha elegido sus asignaturas y ha firmado |
| **Pending sending school validation** | espera la firma de la institución de envío |
| **Pending receiving school validation** | espera la de la institución de acogida |
| **Validated** | los tres han firmado: el acuerdo es el válido |

La institución de acogida también puede **rechazarlo**. Usted puede pedir una modificación
— el acuerdo vuelve al estudiante con su comentario — o hacerla usted mismo: véase más
abajo. En un acuerdo EWP, la validación sigue el circuito de la red europea.

**Caso de uso.**
> El coordinador revisa el acuerdo de aprendizaje de Marie (3 asignaturas, 18 ECTS), le
> pide que sustituya una asignatura y luego firma en nombre de la institución de envío; en
> cuanto el socio firma a su vez, el acuerdo pasa a «Validated».

### El coordinador corrige, ya no se limita a juzgar

**Para qué sirve.** Un acuerdo rechazado por una coma suponía una ida y vuelta completa:
comentario, espera, nueva presentación, nueva revisión. Cuando la corrección es evidente,
más vale hacerla.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Un **lápiz** en la pestaña OLA abre la corrección. El coordinador
puede:

- corregir el **periodo** y el **idioma** del acuerdo;
- **corregir la lista de asignaturas**, tomándolas del catálogo del socio;
- **añadir una asignatura libre**, cuando la asignatura no está en el catálogo.

La pestaña OLA abre ahora el acuerdo directamente, en lugar de pedir un clic de más.

!!! warning "El estudiante que había firmado queda avisado"
    Si el acuerdo llevaba ya su firma, se le informa de que debe **volver a presentarlo**:
    una firma solo vale para el texto firmado. El acuerdo no pasa a validado a sus espaldas.

!!! info "En un acuerdo EWP, la modificación queda cerrada"
    En un acuerdo que circula por la red europea, la corrección por el coordinador no está
    abierta: la red impone su propio circuito de modificaciones, y dos caminos para un mismo
    cambio darían dos versiones del acuerdo.

### Los documentos de un entrante acogido en un campus

**Cómo funciona.** Cuando acoge a un estudiante en uno de sus campus, sus documentos —
acuerdo de aprendizaje y expediente de notas — llevan **«Escuela — Campus»** y no solo el
nombre de la institución. El estudiante y su escuela de origen saben así dónde tuvo lugar
realmente la estancia.

## Generación de PDF: OLA y expediente de notas

**Para qué sirve.** Produce el PDF oficial del acuerdo de aprendizaje o del expediente de
notas a partir de la plantilla de documento de la institución (membrete, maquetación), con
la tabla de asignaturas del estudiante insertada automáticamente. La oficina obtiene un
documento listo para archivar, con los colores de la institución.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Desde la lista de los OLA, el coordinador descarga el PDF del acuerdo
de aprendizaje o del expediente de notas. El acuerdo se descarga en cualquier momento — en
borrador mientras las tres firmas no están reunidas — en cuanto hay una plantilla
configurada; el expediente de notas, una vez validado el propio expediente. El sistema
rellena la plantilla con las asignaturas (y las notas, en el caso del expediente).

**Caso de uso.**
> Una vez reunidas las tres firmas, el coordinador descarga el Learning Agreement en PDF,
> con el membrete de la institución, para el expediente del estudiante.

## Expediente de notas (Transcript of Records)

**Para qué sirve.** El expediente de notas de su estudiante **saliente**, a la vuelta de
su movilidad: él introduce sus notas y sube el expediente oficial de la institución de
acogida; usted lo revisa y luego lo valida o le pide correcciones. La institución de
acogida no valida nada en AroundLink.

**Para quién.** <span class="al-audience">responsable de RI / coordinador (validación); estudiante (introducción)</span>

**Cómo funciona.** El estudiante introduce cada nota según el sistema de calificación
elegido y sube el expediente oficial. El coordinador abre el expediente en una ventana que
muestra el historial y el documento subido, y luego valida — el expediente pasa a ser
descargable — o devuelve el expediente al estudiante para corrección.

**Caso de uso.**
> Un estudiante entrante sube su expediente oficial e introduce sus notas; el coordinador
> comprueba, valida, y el expediente de notas está listo para transmitirse a la universidad
> de origen.
