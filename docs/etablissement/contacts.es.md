# Contactos

Las personas con las que usted trabaja en sus instituciones socias: **International ▸ Institutions ▸
Contacts**. Son ellas quienes reciben sus nominaciones, sus solicitudes de fechas y sus correos electrónicos.

## La lista de sus contactos

**Para qué sirve.** Una agenda de direcciones única, con todos los socios juntos.

**Para quién.** <span class="al-audience">gestor de RI / coordinador</span>

**Cómo funciona.** Una línea por persona: nombre, cargo, institución, correo electrónico,
teléfono. Otras columnas se muestran a petición, entre ellas la fecha del **último contacto** —
que lleva directamente a los correos que usted le ha enviado —, la procedencia del contacto, su
visibilidad para sus estudiantes y su **acceso** a AroundLink. Cada columna se ordena y se
filtra; la búsqueda encuentra también un número de teléfono.

El mismo contacto se lee también en la ficha de su socio, con las mismas columnas.

![Lista de los contactos socios](../assets/screenshots/partenaires-contacts.png)

*Sus interlocutores en sus instituciones socias. La etiqueta «Main» marca el contacto principal de cada institución.*

**Caso de uso.**
> Una coordinadora busca a quién pertenece un número que la ha llamado: lo escribe en la
> búsqueda y aparece la línea del contacto.


## El contacto principal

**Para qué sirve.** Designar, en cada socio, la persona a la que se dirigen los envíos.

**Cómo funciona.** La etiqueta **Main** marca ese contacto.

- Sus **solicitudes de fechas** solo se envían a él: un socio sin contacto principal no las
  recibe, y la pantalla de envío lo indica.
- Sus **nominaciones** van primero a él; en su defecto, al firmante del acuerdo, y después al
  contacto del acuerdo. Véase [Campañas](campagnes.md#nominaciones-en-sus-socios).

**Caso de uso.**
> Antes de enviar sus nominaciones, el coordinador comprueba que cada socio tenga un contacto
> «Main».


## Las personas que le han escrito

**Para qué sirve.** No perder los correos intercambiados con alguien que todavía no está
en sus contactos.

**Cómo funciona.** Un correo [clasificado](emails.md) con una persona ausente de sus contactos
no se desecha: espera, doce meses como máximo. En la parte superior de la página **Contacts**, una línea por
persona lo señala — *You archived 3 emails from …* —, con su dirección y el número de correos,
nunca su contenido.

- **Create the contact** pide el socio y después abre la ventana habitual, con la dirección
  ya rellenada. Al crearlo, sus correos pasan solos a su ficha.
- La cruz (**Don't add**) descarta a la persona.

**Caso de uso.**
> Una nueva coordinadora de un socio ha escrito tres veces a la oficina. Su línea aparece
> en Contacts; un clic crea su ficha, y los tres correos ya están allí.


## Abrir un acceso a un contacto

**Para qué sirve.** Dar a un interlocutor su propio acceso a AroundLink.

**Cómo funciona.** En la línea de un contacto, **Open access** pide confirmación y después
le crea un acceso y le envía un correo para elegir su contraseña. El envío es real y no
se puede deshacer. Si ya tiene una cuenta, la pantalla lo indica. **Re-send** reenvía la invitación. La
columna **Access** indica en qué punto está.

**Caso de uso.**
> La coordinadora abre un acceso a la responsable Erasmus de un socio; la columna
> **Access** indica después si se ha conectado.


## Actuar sobre varios contactos

**Cómo funciona.** Marque varias líneas: una barra propone **Send email** y **Delete**.

- **Send email** abre la ventana de [difusión](communications.md), con sus contactos ya como
  destinatarios. Nada sale de la lista en sí: usted escribe y después envía. Un
  contacto no es un usuario de la plataforma, así que el correo es el único canal.
- **Delete** es **definitivo**: no hay papelera para los contactos, y el acceso
  que tuvieran se cierra con ellos. Si algunos no se pueden eliminar, la pantalla los
  nombra. Un contacto que no está vinculado a ningún socio no se elimina desde aquí.

El **+** de la barra de herramientas añade un contacto.

**Caso de uso.**
> La oficina marca los contactos de sus socios españoles y les escribe, de una sola vez, para
> anunciar la fecha de la jornada de acogida.


## Importar contactos

**Para qué sirve.** Cargar en masa los contactos de sus socios desde un archivo,
con una vista previa antes de escribir nada.

**Para quién.** <span class="al-audience">gestor de RI / admin</span>

**Cómo funciona.** **Ajustes ▸ Imports** (véase [Importar un archivo](parametres.md#importar-un-archivo)), o la antigua página **Ajustes ▸ Integrations ▸ Import Contacts**. Dos columnas son
obligatorias: **institution_domain** — el dominio SCHAC o el identificador EWP de
la institución del contacto — y **email**. Opcionales: nombre, apellidos, teléfono, cargo,
contacto principal.

La vista previa señala cada línea cuya institución no se encuentra, sin escribir nada; usted
confirma después. Volver a importar el mismo correo para el mismo socio actualiza el contacto,
y designar un nuevo contacto principal retira ese papel al anterior. Una notificación
confirma el final de la importación.

**Caso de uso.**
> La oficina carga 60 contactos: la vista previa señala dos dominios mal escritos, corregidos antes de
> la importación; cada contacto pasa a su socio.
