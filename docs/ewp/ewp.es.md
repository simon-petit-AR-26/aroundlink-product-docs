# Red EWP (Erasmus Without Paper)

EWP (Erasmus Without Paper) es el estándar europeo de interoperabilidad que permite
a los servicios de relaciones internacionales intercambiar sus datos de movilidad de
forma íntegramente digital, sin papel ni correos manuales. AroundLink conecta su
institución a esta red: sus acuerdos interinstitucionales, acuerdos de aprendizaje,
expedientes de notas y nominaciones circulan directamente de un programa a otro con
sus universidades socias. En la práctica, un acuerdo firmado en su institución
aparece en la del socio, una nota introducida aquí viaja a la universidad de origen
del estudiante, y cada cambio avisa automáticamente a la otra parte.

!!! info "¿Es usted responsable de TI o integrador?"
    Esta página describe el **valor** de cada bloque. Para la lista de endpoints,
    métodos, versiones de API y los enlaces a las especificaciones oficiales EWP,
    consulte la [Referencia de las API EWP](reference-api.md).

## Descubrimiento / Manifest

**Para qué sirve.** El manifest es la tarjeta de visita digital de su institución
en la red EWP. Indica a todas las universidades socias qué servicios ofrece usted y
cómo contactarle de forma fiable. Sin él, ningún socio puede descubrirle ni
intercambiar nada con usted.

**Para quién.** <span class="al-audience">institución socia / admin</span>

**Cómo funciona.** AroundLink publica y mantiene al día este manifest para su
institución. Un socio (o el directorio central de la red) lo consulta para saber que
usted sabe intercambiar acuerdos, acuerdos de aprendizaje, expedientes de notas y
nominaciones, y establece después una relación de confianza. Todo es automático:
usted no tiene nada que publicar manualmente.

**Caso de uso.**
> Una universidad española le añade como socio; su programa lee su manifest y
> descubre al instante que puede enviarle un acuerdo digital.


## Echo

**Para qué sirve.** Echo es una prueba de conectividad: confirma que su institución
y un socio consiguen contactarse y autenticarse mutuamente. Es la herramienta de
diagnóstico que se utiliza al conectar un nuevo socio, antes de que circulen los
datos reales.

**Para quién.** <span class="al-audience">institución socia / admin</span>

**Cómo funciona.** Una llamada de prueba devuelve exactamente la información
enviada, acompañada de la identidad verificada de quien llama. Una respuesta
correcta demuestra que el enlace y la confianza entre ambas instituciones funcionan.

**Caso de uso.**
> Al incorporar un socio, el equipo envía una llamada Echo; una respuesta correcta
> confirma que el apretón de manos de confianza está operativo.


## Institutions

**Para qué sirve.** Este bloque publica la identidad básica de su institución (su
nombre oficial) a partir de su identificador. Permite a los socios mostrar un nombre
legible en lugar de un código técnico en sus pantallas.

**Para quién.** <span class="al-audience">institución socia</span>

**Cómo funciona.** Un socio facilita uno o varios identificadores de institución y
recibe a cambio los nombres correspondientes. Sus interfaces pueden entonces
presentar sus acuerdos y movilidades con un rótulo legible.

**Caso de uso.**
> Un socio muestra «Institut Polytechnique des Sciences Avancées» junto a un acuerdo
> entrante, en lugar del identificador técnico de la institución.


## Factsheet (ficha de la institución)

La factsheet es la ficha práctica de su institución: fechas de nominación y de
candidatura, contactos de alojamiento / visado / seguro, accesibilidad, plazos de
decisión y de expediente de notas. AroundLink cubre tres usos complementarios.

### Publicar su factsheet

**Para qué sirve.** Usted difunde a toda la red su información práctica, para que
los socios informen a sus estudiantes salientes sin tener que escribirle.

**Para quién.** <span class="al-audience">institución socia</span>

**Cómo funciona.** En cuanto un socio solicita su ficha, AroundLink la genera a
partir de la información introducida por su servicio y la devuelve en un formato
conforme a la red.

**Caso de uso.**
> Un socio consulta su factsheet y ve sus fechas límite de candidatura sin tener que
> enviar un correo a la oficina de relaciones internacionales.

### Editar su factsheet

**Para qué sirve.** Usted mantiene, desde un simple formulario, el contenido de la
ficha que se difundirá al conjunto de sus socios.

**Para quién.** <span class="al-audience">responsable de RI</span>

**Cómo funciona.** Desde la pantalla dedicada de su espacio, usted rellena y
actualiza los apartados de la ficha. Los campos mal cumplimentados (por ejemplo un
número de teléfono sin prefijo) se señalan antes de guardar.

**Caso de uso.**
> El responsable de RI actualiza las fechas de nominación del semestre de primavera;
> la nueva ficha queda disponible de inmediato para los socios.

### Recuperar la factsheet de un socio

**Para qué sirve.** Usted importa cuando lo necesita la ficha práctica de un socio,
para tener sus fechas y contactos directamente en AroundLink en vez de buscarlos en
otra parte.

**Para quién.** <span class="al-audience">responsable de RI</span>

**Cómo funciona.** Desde la ficha de una institución socia, una acción de
sincronización busca su factsheet en la red y la guarda en su espacio. Los campos
que usted ha bloqueado manualmente no se sobrescriben nunca; si el socio no publica
ficha, los datos que usted ha introducido a mano se conservan.

**Caso de uso.**
> Antes de una campaña, el responsable sincroniza la factsheet de un socio para
> mostrar sus plazos de decisión directamente en el expediente del acuerdo.


## IIA — acuerdos interinstitucionales

El intercambio de acuerdos interinstitucionales (IIA) es la función estrella:
negociar, comparar y firmar acuerdos bilaterales Erasmus+ sin papel, con una copia
compartida entre ambas instituciones. Se corresponde con los **acuerdos** en
AroundLink.

**Para qué sirve.** Usted gestiona todo el ciclo de vida de un acuerdo — contenido,
condiciones de movilidad, contactos, fechas de firma — de forma digital y compartida
con el socio. Se acabaron las versiones PDF divergentes intercambiadas por correo:
ambas partes trabajan sobre una misma referencia.

**Para quién.** <span class="al-audience">responsable de RI / institución socia</span>

**Cómo funciona.** El socio puede listar y consultar los acuerdos que comparte con
usted. Cada institución aprueba la versión exacta que tiene delante; cuando ambas
han aprobado, el acuerdo está en vigor. Cualquier modificación de una parte avisa
automáticamente a la otra, que recupera la versión más reciente.

**Caso de uso.**
> Usted ajusta el número de plazas de un acuerdo; el socio recibe el aviso, recupera
> la nueva versión, la aprueba, y el acuerdo pasa a «en vigor» en ambas partes.

### Notificación de cambio (CNR) y revisión

**Para qué sirve.** Cuando un socio modifica un acuerdo, usted recibe el aviso y
decide campo por campo qué acepta, en lugar de sufrir una sobrescritura automática.
Es la salvaguarda que protege la integridad de sus datos.

**Para quién.** <span class="al-audience">responsable de RI</span>

**Cómo funciona.** Una notificación de cambio desencadena la recuperación de la
versión del socio. AroundLink prepara una comparación lado a lado y deja la
propuesta pendiente de revisión (nunca se aplica automáticamente); el coordinador
recibe un aviso por correo. Él acepta los campos que desea, con lo que el acuerdo
vuelve a borrador para una nueva aprobación, o lo rechaza sin tocar sus datos.

**Caso de uso.**
> Un socio cambia una lengua de impartición; el coordinador ve la diferencia, acepta
> solo esa modificación y deja el resto sin cambios.


## OLA — acuerdos de aprendizaje (Learning Agreements)

Intercambio y cofirma digitales de los acuerdos de aprendizaje (OLA) de los
estudiantes que usted envía de movilidad. Véase también la página
[Learning Agreement](../etablissement/fiche-etudiant.md#acuerdo-de-aprendizaje-learning-agreement-ola).

**Para qué sirve.** Usted publica los acuerdos de aprendizaje de sus estudiantes
salientes — asignaturas cursadas, asignaturas reconocidas a la vuelta, firmas — para
que la universidad de acogida los revise y los firme en línea. La ida y vuelta de
validación se hace sin papel.

**Para quién.** <span class="al-audience">responsable de RI / coordinador / institución socia</span>

**Cómo funciona.** La universidad de acogida puede listar y recuperar los acuerdos
de sus estudiantes, y después aprobarlos o pedir modificaciones. Al aprobarlos, se
registra su firma; cuando ambas partes han firmado, el acuerdo queda validado. Si el
socio señala un cambio por su lado, AroundLink recupera automáticamente la versión
actualizada.

**Caso de uso.**
> La universidad de acogida aprueba en línea el acuerdo de aprendizaje de un
> estudiante; el estado pasa a «validado» en AroundLink y se pone en marcha el
> reconocimiento.


## Transcript (ToR — expediente de notas)

Envío digital de los expedientes de notas de los estudiantes que usted **acoge**, a
su universidad de origen. Véase también
[Transcript of Records](../etablissement/fiche-etudiant.md#expediente-de-notas-transcript-of-records).

**Para qué sirve.** Usted transmite el expediente oficial (asignaturas, notas,
créditos ECTS, apto / no apto) de sus estudiantes entrantes, para que su institución
de origen importe los resultados y conceda el reconocimiento sin expediente en
papel.

**Para quién.** <span class="al-audience">coordinador / institución socia</span>

**Cómo funciona.** La institución de origen puede listar y recuperar los
expedientes de sus estudiantes que han estudiado con usted. El expediente se
transmite en un formato europeo normalizado, listo para ser importado y reconocido
automáticamente.

**Caso de uso.**
> Terminados los exámenes, el programa del socio recupera el expediente de su
> estudiante y reconoce automáticamente los créditos obtenidos.


## Nominaciones (movilidades salientes)

Nominación digital de los estudiantes que usted envía a un socio, y recepción de su
decisión. Véase también [asignación](../etablissement/campagnes.md).

**Para qué sirve.** Usted transmite cada nominación de estudiante saliente
(identidad, ámbito de estudios, nivel, acuerdo de vinculación) para que la
universidad de acogida la acepte o la rechace digitalmente, con un historial
trazado de la decisión.

**Para quién.** <span class="al-audience">responsable de RI / institución socia</span>

**Cómo funciona.** La universidad de acogida puede listar y consultar las
nominaciones que usted le dirige, y después aprobarlas o rechazarlas. La decisión
vuelve a AroundLink y actualiza el estado del estudiante, con el rastro del firmante
o del motivo del rechazo.

**Caso de uso.**
> Usted nomina a una estudiante en Milán; la oficina milanesa aprueba a través de la
> red y el estado de la estudiante pasa a «aprobado» en AroundLink, con el firmante.


## Cimientos técnicos

**Para qué sirve.** Bajo cada intercambio están los mecanismos que garantizan que
los datos llegan al socio correcto, intactos y de fuente certificada. Son
invisibles para el usuario pero imprescindibles para la confianza de la red.

**Para quién.** <span class="al-audience">admin</span>

**Cómo funciona.** Cada mensaje intercambiado se firma y se verifica, de modo que
cada institución sabe con certeza quién le habla. Un directorio central de la red
permite localizar la dirección y la identidad de cada socio antes de transmitirle
nada.

**Caso de uso.**
> Antes de enviar un acuerdo, AroundLink consulta el directorio para localizar al
> socio y firma el mensaje para que sea aceptado como auténtico.
