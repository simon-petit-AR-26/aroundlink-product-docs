---
questions:
  - ¿Cómo concedo una beca a un estudiante?
  - ¿Por qué no sale la transferencia?
  - ¿Quién valida el RIB de un estudiante?
  - ¿Cómo pago un anticipo?
  - ¿Cómo declaro a mis estudiantes en el Beneficiary Module?
  - ¿Por qué está bloqueado el saldo si todo está subido?
  - ¿Cómo corrijo una transferencia ya registrada?
---
# Beca de movilidad

La beca de movilidad gestiona la parte financiera de Erasmus+ — y la de sus demás
financiaciones: sus programas de beca, la concesión a los estudiantes, los documentos que
condicionan cada pago, el circuito de pago hasta el contable, y el archivo que espera el
Beneficiary Module de la Comisión.

## Los programas de beca

**Para qué sirve.** Mantener cada financiación por separado: el convenio Erasmus+ del año,
una beca regional, una ayuda de campus. Cada uno tiene su presupuesto, sus baremos y sus
expedientes.

**Para quién.** <span class="al-audience">servicio de becas / coordinador de RI</span>

**Cómo funciona.** **Beca** abre la lista de sus programas; **New program** crea uno:
nombre, año académico, tipo (**Erasmus+ KA131** u **Other (regional, campus…)**), número de
convenio de subvención, fechas de inicio y de fin, y estado:

| Estado | Lo que permite |
|---|---|
| **Draft** | el programa se prepara |
| **Open** | acepta becas |
| **Closed** | ninguna beca nueva |

Un estudiante tiene como máximo una beca por programa. El año lo lleva el programa: no se
elige en la pantalla.

**Caso de uso.**
> El servicio de becas crea «Erasmus+ KA131 2026-2027» con el número de su convenio, lo
> deja en Draft mientras introduce sus baremos, y luego lo abre.

## La pantalla de un programa

**Para qué sirve.** Ver en qué punto está el dinero y, sobre todo, **lo que queda por
hacer**, expediente por expediente.

**Para quién.** <span class="al-audience">servicio de becas / coordinador de RI</span>

**Cómo funciona.** En la cabecera, la dotación y en qué se ha convertido: **Allocation**,
luego **Awarded** (concedido), **Engaged (signed)** (comprometido mediante un convenio
firmado), **Paid** (pagado) y **Left to award** (lo que queda por conceder), cada uno con su
porcentaje.

Bajo la barra de herramientas, una tabla da una fila por expediente:

| Columna | Lo que indica |
|---|---|
| **Status** | en qué punto está el expediente: *To award*, *Contract to generate*, *Contract sent*, *Advance to pay*, *In mobility*, *Balance paid*, *Closed* |
| **Documents** | un punto por documento solicitado — verde cuando está validado, rojo cuando falta — y el recuento, «4/6» |
| **Student says** | lo que ha respondido el estudiante, y cuándo: *Applying*, o *No answer yet* |
| **Next action** | **el gesto que le corresponde**, y su retraso: «Waiting for the signed contract — 4 days late», «Advance to pay», «To award — or set aside» |

Es **Next action** quien sostiene la pantalla: ya no hay que adivinar qué expediente exige
un gesto, la columna lo dice, y el retraso aparece en rojo. El orden, los filtros y la
elección de columnas se ajustan como en sus otras listas, y marcar filas hace aparecer la
barra de acciones en lote.

![La pantalla de un programa de beca](../assets/screenshots/bourse-programme.png)

*La dotación en la cabecera, luego cada expediente con sus documentos, lo que ha respondido el estudiante, y el gesto que queda por hacer.*

**Caso de uso.**
> Al llegar por la mañana, la gestora ordena por **Next action**: dos contratos por enviar,
> un anticipo por pagar y un expediente de notas con siete días de retraso. Su jornada está
> hecha.

## Conceder las becas

**Para qué sirve.** Crear los expedientes a partir de las movilidades ya registradas, y
fijar los importes sin cálculo a mano.

**Para quién.** <span class="al-audience">servicio de becas</span>

**Cómo funciona.**

- **Add students** propone los estudiantes que tienen una asignación activa hacia un país
  con baremo — destino, periodo, tipo sugerido —; los que ya tienen una beca aparecen en
  gris. **Add N** crea los expedientes.
- **New grant** crea un expediente de uno en uno. Junto al importe, **Suggest** calcula una
  propuesta y la detalla: estancia, viaje, complementos de prácticas, inclusión y viaje
  sostenible, total, y después anticipo y saldo.
- En la vista **Table**, marcar expedientes abre una barra de decisión: un importe (o el
  baremo), y después **Award**, **Zero grant** o **Hold** para toda la selección.
- **Import CSV** carga becas en lote, con una vista previa que señala cada fila con error;
  una celda de importe vacía recibe el importe sugerido.

**Los límites del presupuesto.** Crear una beca, importar o conceder en lote rechaza lo que
superaría la dotación del año — «This grant would exceed the remaining allocation for
the year by X €» — o la bolsa en cuestión. Sin dotación introducida, la pantalla lo dice en
lugar de dejar pasar.

**Caso de uso.**
> La responsable añade de una vez los 48 estudiantes colocados para el año, marca los que
> se van a Alemania y hace clic en **Award** con el baremo: 14 expedientes pasan a
> «Contract to generate».

## El expediente de una beca

**Para qué sirve.** Todo lo relativo a la beca de un estudiante, de la concesión al saldo.

**Para quién.** <span class="al-audience">servicio de becas</span>

**Cómo funciona.** La ventana sigue el orden del itinerario: la **movilidad** (tipo, fechas
previstas, necesidades particulares, motivo de inclusión), después el **importe** —
**Suggest** lo calcula a partir del baremo —, y después **el anticipo y el saldo uno al
lado del otro**.

Cada uno de esos dos cuadros es una **lista de los documentos que lo desbloquean**: una
marca verde cuando el documento está validado, un reloj cuando espera su revisión, un
círculo vacío cuando falta. Un clic en una fila baja hasta el documento en cuestión. El
cuadro lleva el estado del pago: *Ready to pay*, *Waiting*, *In request*, *Paid*, y también
**RIB to check** o **After the stay** cuando es eso lo que retiene el dinero.

Una vez pagado, el cuadro dice **quién pagó y cuándo**, ofrece el justificante bancario
para revisar o descargar, y muestra **la respuesta del estudiante**: *Received, says the
student*, *NOT received, says the student*, o *Student hasn't confirmed*.

Puede saltarse un bloqueo — **Pay anyway (override)** — explicando por qué. La falta sigue
mostrándose después, con su nombre y la fecha: nada desaparece.

Más abajo, **una sola lista de documentos**, agrupada por etapa del itinerario, cada uno con
su estado y quien lo subió. Un documento pendiente se **valida o se rechaza desde su vista
previa**; un rechazo exige un motivo, que el estudiante lee antes de volver a subirlo. Un
documento que recibe por correo se sube desde el expediente, con sus fechas; una fila
validada por el acuerdo de aprendizaje en línea lo indica — *Validated via Online Learning
Agreement*.

![El expediente de una beca: la movilidad, el importe, y después el anticipo y el saldo uno
al lado del otro con los documentos que los desbloquean.](../assets/screenshots/bourse-dossier.png)

*El anticipo y el saldo frente a frente: cada cuadro enumera sus documentos, marca lo que está validado, y muestra lo que retiene el dinero.*

Un expediente se **elimina** mientras no se haya pagado nada; después se **anula** (motivo
obligatorio) y puede **reabrirse**: el dinero ya pagado sigue en las cuentas, el expediente
sale del circuito de pago. Su **historial** dice quién cambió qué, y cuándo.

!!! tip "El saldo espera al final de la estancia"
    Los documentos de fin de movilidad pueden llegar por adelantado, **el saldo no**: solo
    es pagadero una vez pasada la fecha de fin prevista. Hasta entonces, el cuadro muestra
    **After the stay**. Del lado del estudiante, la misma espera se lee con claridad: *Your
    mobility ends — 14 Dec 2026*.

**Caso de uso.**
> El anticipo de un estudiante sigue bloqueado: su cuadro indica que el acuerdo de
> aprendizaje no está firmado. Lo está al día siguiente, la marca pasa a verde, y el
> anticipo se vuelve pagadero.

## Validar un RIB, y lo que condiciona

**Para qué sirve.** Transferir solo a una cuenta verificada, sin volver a teclear un IBAN.

**Para quién.** <span class="al-audience">servicio de becas · estudiante</span>

**Cómo funciona.** El estudiante introduce él mismo su IBAN y sube su RIB. Usted compara el
uno con el otro, y después valida: la fila lleva entonces **Validated** con su fecha y la
mención «Entered by the student — checked against the RIB». Mientras espera, el expediente
muestra **RIB to check**.

Ya no es un ajuste más: **ninguna transferencia sale sin un RIB validado**. Allí donde un
pago se retiene por este motivo, la pantalla lo dice — «RIB not validated» — en lugar de
dejar que se busque.

Una vez validado el RIB, **el estudiante ya no puede cambiar su número** sin subir un RIB
nuevo: lo que usted ha verificado no se mueve a sus espaldas.

El IBAN nunca se muestra en claro: permanece oculto, y **Reveal** lo descubre a petición,
durante un minuto. Cada vez que alguien lo revela, **se registran su nombre y la hora**. El
estudiante, por su parte, relee sus propios datos ocultos.

![Los datos bancarios de un expediente de beca](../assets/screenshots/bourse-rib.png)

*El RIB validado: el IBAN oculto, el titular, y la mención de que toda revelación queda registrada.*

**Caso de uso.**
> Una estudiante sube su RIB el lunes; la gestora compara, valida, y el anticipo se vuelve
> pagadero ese mismo día — sin teclear una sola cifra.

## Los baremos y las reglas

**Para qué sirve.** Fijar de una vez por todas las reglas de cálculo y de pago del
programa.

**Para quién.** <span class="al-audience">servicio de becas</span>

**Cómo funciona.** **Rates** abre los ajustes del programa: presupuesto y bolsas, duración
financiada, tarifas de estancia, baremo de viaje, complementos, porcentaje de anticipo,
documentos solicitados, bloqueos de pago — con lo que se aparta del ajuste por defecto de la
Comisión —, recordatorios (primer aviso tras el fin de la movilidad, luego cada N días) y
cierre del programa. El RIB ya no figura ahí: su validación condiciona ahora cualquier
pago, sin ajuste que fijar.

Las reglas que valen para toda la escuela, en cambio, han salido del programa: viven en
**Settings ▸ Institution ▸ Grants**.

**Caso de uso.**
> Para su beca regional, la escuela fija el anticipo en el 70 % y decide que el expediente
> de notas no bloquee nada.

## Pagar: solicitudes, aprobación, contabilidad

**Para qué sirve.** Hacer pasar el dinero por tres manos distintas: quien prepara, quien
aprueba, quien transfiere.

**Para quién.** <span class="al-audience">servicio de becas · aprobador · contable</span>

**Cómo funciona.**

1. **Preparar.** **Payments ▸ New payment request**: anticipo o saldo, y después los
   expedientes por pagar. Los que no pueden serlo dicen por qué (bloqueado, ya en una
   solicitud, expediente anulado), y un **IBAN ausente o no válido** se señala desde esta
   etapa. **Submit for approval** envía la solicitud.
2. **Aprobar.** La persona que tiene la función **Payment approval** la ve en **Awaiting
   your approval**, y después **Approve** o **Send back** con un motivo. Ni la persona que
   preparó la solicitud ni la que la presentó pueden aprobarla: hace falta una segunda
   mirada.
3. **Transferir.** El contable abre **Payments**, una sección propia bajo **Institution**:
   **una sola lista plana**, una fila por pago, con el estudiante y su foto, el pago en
   cuestión (*Advance* o *Balance*), el importe, el IBAN oculto y el titular — ambos
   copiables con un clic — el RIB para descargar, y el programa. Una transferencia solo se
   marca como pagada **con su justificante bancario**; una vez registrada, su fecha o su
   justificante se corrigen. No ve ningún expediente de estudiante, y la lista de
   transferencias sigue cerrada a los aprobadores.

| Estado de una solicitud | |
|---|---|
| **In preparation** | en proceso de constitución |
| **Submitted** | a la espera de aprobación |
| **Returned for correction** | devuelta con un motivo |
| **Approved** | por transferir |
| **Paid** | transferida |

![La pantalla de las transferencias](../assets/screenshots/bourse-virements.png)

*La lista de transferencias del contable: el estudiante, el pago, el IBAN oculto, el titular y el RIB para descargar.*

En la cabecera de **Payments**, dos cajas: **To approve**, para quien tiene la función de
aprobación, y **Reported by students** — las transferencias que un estudiante dice no haber
recibido. Nueve de cada diez veces, son los datos bancarios.

El estudiante recibe aviso cuando se registra un pago; la persona que preparó la solicitud
y la que la aprobó lo reciben en cada transferencia, con un resumen cuando todo el lote
está pagado.

**Caso de uso.**
> La gestora prepara la solicitud de los anticipos de octubre, la directora la aprueba, el
> contable transfiere y marca como pagado: los 14 expedientes pasan a «Advance paid».

## Declarar sus estudiantes a la Agencia

**Para qué sirve.** Producir el archivo del Beneficiary Module sin salir a la caza de los
datos que faltan.

**Para quién.** <span class="al-audience">servicio de becas</span>

**Cómo funciona.** **Declare to the Agency**, desde la pantalla del programa, abre una
página construida en torno a un solo gesto: **Download the Excel file**. Junto al botón, el
recuento se dice sin rodeos — cuántos estudiantes salen en el archivo, cuántos están **por
completar antes**, y cuántos **esperan a AroundLink**.

Lo que falta ya no es una lista de errores que descifrar: **cada falta es una pequeña
tarea**, nombrada y cuantificada — «Add birth date · 1 student», «Add nationality»,
«Add previous Erasmus+ months at this level», «Add means of transport» — con, debajo de
cada una, los estudiantes afectados y **el campo para responder ahí mismo**. No sale de la
página.

Lo que usted no puede rellenar — los identificadores que solo el registro Erasmus atribuye
a las instituciones — se señala aparte: **«AroundLink completes this. Nothing to do on
your side.»** Y cuando todos sus estudiantes ya tienen su número, una sola línea verde lo
dice.

El archivo se descarga después de las salidas, y de nuevo después de los regresos: la
segunda vez actualiza a los mismos estudiantes. Dos expedientes no pueden llevar el mismo
número de Beneficiary Module dentro de un programa — la exportación lo rechaza. **Check for
changes made in the Beneficiary Module** compara lo que la Agencia ha registrado con sus
expedientes, y **Files already sent** conserva el historial.

![La página de declaración a la Agencia](../assets/screenshots/bourse-beneficiary-module.png)

*Cada dato que falta se convierte en una tarea, con el campo para responderla sin salir de la página.*

**Caso de uso.**
> Antes del informe intermedio, la responsable abre la página: tres fechas de nacimiento y
> dos medios de transporte por indicar, que rellena en dos minutos en los menús. El archivo
> sale completo a la primera.

## Del lado del estudiante

La pestaña **Beca** de su movilidad cabe en una pantalla: arriba, las preguntas que
condicionan el cálculo — meses Erasmus+ ya realizados en este nivel, medio de transporte,
otros idiomas —, después **el importe**, y debajo **sus dos pagos**, cada uno con la lista
de los documentos que lo desbloquean, marcados a medida.

Cuando se registra un pago, la herramienta se lo pregunta sin rodeos: *«Your balance of
€474.90 was paid on 18 December 2026 — did you receive it?»*, con **Yes, I received it** o
**No, something is wrong**. Su respuesta vuelve a su columna **Student says**.

![La pestaña Beca de un estudiante](../assets/screenshots/bourse-etudiant-versements.png)

*Sus dos pagos, los documentos que los desbloquean, y la pregunta que se hace tras cada transferencia.*

Véase el [espacio del estudiante](../etudiant/decouverte-candidature.md).
