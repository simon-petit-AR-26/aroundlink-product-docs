---
questions:
  - ¿Cómo pido sus nominaciones a mis socios?
  - ¿Cómo importo una lista de estudiantes entrantes?
  - ¿Cómo sé quién ha respondido a mi convocatoria?
  - Un socio no nomina a nadie este año, ¿cómo me lo dice?
---
# Estudiantes entrantes

Los estudiantes que acoge, incluidos los que sus socios le nominan. Los que usted envía
tienen [su propia lista](etudiants.md), y cada uno tiene [su expediente](fiche-etudiant.md).

## Estudiantes entrantes

**Para qué sirve.** Seguir a los estudiantes que sus socios le envían, desde la nominación
hasta el final de su estancia.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Dos pestañas separan lo que se le propone de lo que usted ha
aceptado: *Nominations* para las propuestas a la espera de su decisión, *Mis
estudiantes* para los que acoge efectivamente. Un estudiante entrante aparece
desde la nominación, incluso antes de tener una cuenta.

Una vez aceptada la nominación, usted le abre su acceso: recibe sus
credenciales y puede completar su expediente. La lista se ordena, se filtra y se
etiqueta exactamente igual que la de los salientes.

![Lista de los estudiantes entrantes](../assets/screenshots/etudiants-entrants.png)

*Sus estudiantes entrantes, con su nivel, su año y el estado de su conexión a la plataforma.*

**Caso de uso.**
> Una universidad socia nomina a doce estudiantes; el coordinador acepta a once,
> rechaza a uno, y después abre los accesos a los once seleccionados.

## Las convocatorias de nominación (Calls)

**Para qué sirve.** Pedir oficialmente a sus socios que nominen a los estudiantes que le
envían, sin reclamar por correo — la herramienta se encarga, y usted ve quién ha
respondido.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** **Incoming ▸ Calls**, botón **Ask nomination**. La ventana *Ask for
their nominations* se rellena en dos etapas:

- **Settings** — el título, el año académico, los periodos solicitados, la información
  exigida para cada estudiante (periodo de movilidad, nivel, ámbito de estudios,
  nacionalidad, fecha de nacimiento, GPA, nivel de idioma), y un mensaje personal
  opcional. Dos interruptores: **Blocking deadline** (pasada la fecha, el socio ya no puede
  enviar estudiantes) y **Partner may exceed the planned places**. Puede vincular los
  estudiantes recibidos a un itinerario de acogida, o elegir **No workflow for now**.
- **Recipients** — las instituciones destinatarias, cada una con su dirección, su acuerdo y
  sus plazas previstas; **Plan places** se ajusta sin salir de la ventana.

**Ask N** lo envía todo. Cada socio recibe **un correo a su contacto principal** con un
botón que lo lleva directo a la página de respuesta — **Nominate my students** si ya tiene
una cuenta, si no se crea un acceso gratuito por el camino — más una notificación en su
campana si ya utiliza la herramienta.

!!! tip "Los recordatorios son automáticos"
    Un aviso sale **7 días** después del envío si el socio todavía no ha nominado a nadie,
    y después **48 horas antes de cada fecha límite**. No tiene nada que hacer, y a un socio
    que ha respondido «sin nominación este año» ya no se le reclama.

La tabla de las convocatorias sigue la misma lógica: el estado de cada convocatoria
(**Open**, **Closed**, **Always open**), cuántas instituciones han respondido, cuántos
estudiantes quedan por decidir, y el detalle por socio — *Answered*, *No nomination this
year* o *No answer yet*. Una fila aparte reúne las nominaciones enviadas **fuera de toda
convocatoria**. En cada respuesta, una notificación le avisa.

Una convocatoria ya enviada se modifica: **Edit call** reabre la ventana rellenada de
antemano, los nuevos destinatarios quedan invitados, y a una institución retirada se le
avisa de que ya no se espera nada de ella.

![La tabla de las convocatorias de nominación](../assets/screenshots/appels-suivi.png)

*Cada convocatoria con su vencimiento, las instituciones que han respondido y los estudiantes que quedan por decidir.*

**Caso de uso.**
> En febrero, la coordinadora envía una convocatoria «Fall 2027» a sus treinta socios
> europeos. Veinte responden en la semana; a los otros diez se les reclama automáticamente,
> sin que ella escriba un solo correo.

## Dar su acceso a un estudiante entrante

**Para qué sirve.** Abrir su espacio a un estudiante que usted acoge, para que deposite sus
documentos y siga su expediente.

**Para quién.** <span class="al-audience">gestor de entrantes</span>

**Cómo funciona.** En la ficha del estudiante, **Student actions ▸ Send access** — o **Send
access** desde la tabla de la sesión de acogida, donde también se hace **sobre una selección
entera**. El estudiante recibe un correo con un enlace para elegir su contraseña, **válido
siete días**. Una vez enviado el acceso, el botón pasa a ser **Resend access**.

El acceso se abre en cuanto **la nominación está aceptada en su institución**, tanto si el
estudiante ha llegado por una nominación como por una
[importación](#importar-entrantes-en-una-sesion-de-acogida). Una nominación que todavía
espera su respuesta no lo da: acéptela primero.

![La ficha de un estudiante entrante, menú abierto](../assets/screenshots/entrant-actions-acces.png)

*La ficha de un estudiante entrante, menú abierto: al haberse enviado ya el acceso, el botón ofrece **Resend access**.*

!!! note "Es usted quien lo abre, no su institución de origen"
    El estudiante pertenece al expediente de su institución de origen, pero **el acceso a su
    espacio viene de usted**. Se aplica su perímetro: un rol limitado a un campus abre el
    acceso de los estudiantes de su campus.

## La carta de aceptación sale sola

**Para qué sirve.** Que el estudiante reciba su carta sin que nadie tenga que pensar en ello
— y que no salga **nunca con huecos en blanco**, puesto que sirve para un visado o un
alojamiento.

**Para quién.** <span class="al-audience">gestor de entrantes</span>

**Cómo funciona.** Cuando usted acepta una nominación, la carta de aceptación se **emite
automáticamente** a partir de su [plantilla](documents.md), y se avisa al estudiante.

Si la plantilla espera un dato que nadie ha introducido todavía — a menudo la fecha de
nacimiento, el periodo o las fechas de movilidad, que el estudiante rellena más tarde — **la
carta espera**. La pestaña **Documents ▸ Issued** de su ficha muestra entonces:

> **Acceptance Letter not issued yet**
> It leaves on its own once these are filled in: *Date of birth, Mobility period…*

En cuanto esos campos están rellenos — por el estudiante en su perfil, o por usted en su
ficha — **la carta sale sola**. No hay nada que volver a pulsar.

!!! note "Este mensaje es solo para usted"
    Solo la institución que **emite** la carta ve lo que la retiene. La institución de
    origen y el estudiante no ven esa lista: el estudiante recibe su carta cuando está
    completa, eso es todo. Un logotipo o una firma ausentes, en cambio, nunca retienen un
    documento.

## Importar entrantes en una sesión de acogida

**Para qué sirve.** Dar entrada de una vez a una lista de estudiantes entrantes — recibida
por correo o extraída de otra herramienta — directamente en un itinerario de acogida.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** En la lista de los entrantes, **Import / Export ▸ Import** abre la
importación *Incoming students*. El archivo lleva el correo del estudiante, su nombre y sus
apellidos, su institución de origen (código, dominio o identificador del registro mundial),
su nivel, y la **sesión de acogida** que lo recibe.

Cada fila hace exactamente lo que haría **Accept**: la nominación se aprueba sobre el
acuerdo con la institución de origen, y el estudiante entra en el itinerario de la sesión.
**No se envía ningún acceso**: usted abre las cuentas cuando lo decide. El correo sirve de
clave: volver a importar el mismo archivo actualiza en lugar de duplicar, y la pantalla de
control anuncia esas filas como actualizaciones.

Una fila se rechaza — y dice por qué — cuando ningún acuerdo le vincula a la institución de
origen, cuando el correo pertenece a un estudiante de otra institución, o cuando el
itinerario de la sesión está vacío o archivado.

**Caso de uso.**
> Una universidad socia envía su lista de catorce estudiantes como adjunto. El coordinador
> la sube tal cual: catorce entrantes se incorporan a la sesión «Spring intake», ya
> vinculados al acuerdo correcto.
