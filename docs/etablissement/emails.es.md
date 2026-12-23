# Emails &amp; conectores

Los intercambios con sus socios viven en su correo electrónico, y el expediente del estudiante
vive en AroundLink. Los **emails clasificados** acercan ambos mundos: un mensaje intercambiado con un
contacto aparece en su ficha, sin que nadie tenga que copiarlo.

!!! info "Dónde ocurre"
    **Ajustes ▸ Connectors** reúne las tres conexiones: **Email**, **Calendar** y
    **API**. Los mensajes clasificados se leen después en las fichas — de socio, de contacto,
    de estudiante.

## Clasificar sus emails sin salir de Outlook

**Para qué sirve.** Encontrar, seis meses después, lo que se le dijo a un socio — sin
buscar en el buzón de un colega que está de vacaciones.

**Para quién.** <span class="al-audience">todo el equipo de movilidad</span>

**Cómo funciona.** Un **add-in de Outlook** clasifica los emails que usted intercambia con sus
contactos en la ficha correcta, desde su correo electrónico. Un mensaje solo se clasifica si
está **autenticado** y si concierne a un **contacto presente en AroundLink**. El panel le indica
ahora **en qué fichas** se ha clasificado el mensaje, nominalmente — la persona y su
institución — en lugar de un simple «clasificado».

Un mensaje intercambiado con una persona que todavía no figura en sus contactos **ya no le
obliga a salir de su correo**: el panel propone **crear el contacto allí mismo**. Usted indica
el nombre y los apellidos; el add-in reconoce la institución por el dominio de la dirección y
se la propone, y usted puede buscar otra. El contacto se crea en ese socio, y los mensajes ya
intercambiados con esa dirección pasan a su ficha.

Dos salvaguardas. Si la dirección ya figura entre sus contactos, el add-in **le muestra la
ficha existente** en lugar de crear una segunda. Y una dirección que pertenece a un **compañero
de su propia institución** se rechaza: convertirlo en contacto de un socio no reflejaría nada
real y enturbiaría el historial de la relación.

Si prefiere tratar a estas personas de una sola vez, la página
[Contactos](contacts.md#las-personas-que-le-han-escrito) sigue listándolas — un mensaje en
espera permanece allí doce meses como máximo.

La instalación se hace en seis pasos, indicados directamente en la página — Microsoft solo permite
añadir un add-in desde una página escondida de su propio sitio, y la segunda mitad
de la guía (dónde hacer clic en Outlook una vez instalado el add-in) no figura en ninguna documentación
de Microsoft. Cada paso delicado lleva su captura de pantalla.

1. descargar el archivo del add-in — un único archivo, que hay que conservar hasta el paso 3;
2. abrir sus add-ins de Outlook, columna de la izquierda, **My add-ins**;
3. en **Custom add-ins**, **Add a custom add-in**, y después **Add from file**;
4. abrir un email, y después el botón **Apps** de la barra del mensaje;
5. elegir **AroundLink for Outlook** en la lista;
6. anclar el panel, para que siga abierto de un mensaje al siguiente.

!!! tip "Sin el add-in: la dirección en copia"
    Si el add-in no es una opción, ponga la **dirección de su institución** en copia
    cuando escriba a un contacto: el mensaje aterriza en su ficha. Se copia con un
    botón desde la página Connectors. Es un recurso de reserva, no la solución: hay que acordarse en
    cada mensaje, y esa es exactamente la razón de ser del add-in.

## Leer los intercambios en una ficha

**Para qué sirve.** Ver el historial de una relación en el lugar donde se trabaja.

**Cómo funciona.** Los mensajes clasificados aparecen **de forma idéntica en tres pantallas**:
la ficha de un socio, pestaña **Relationship ▸ All emails** (el agregado de los emails de sus
contactos), la ficha de un contacto y la ficha de un estudiante, pestaña **Emails**.

- una **tarjeta por mensaje**, con una sola abierta a la vez;
- el sentido del intercambio está marcado — recibido o enviado;
- los **nombres son enlaces** cuando la persona figura en su institución; una dirección
  desconocida sigue siendo texto, que es la verdad;
- los archivos adjuntos se descargan desde la tarjeta;
- **Reply** y **Forward** abren su correo electrónico con el mensaje citado.

En la ficha de un estudiante, los emails se cotejan con sus direcciones — la de la escuela y
la personal. Allí la lista es de **solo lectura**: un mensaje se gestiona desde la ficha del
contacto que lo sostiene.

En las cuadrículas de contactos, una columna **Last contact** indica la fecha del último intercambio.

!!! warning "Allí no se elimina nada"
    Las pantallas de emails no admiten ningún gesto destructivo. Un mensaje clasificado por error se
    trata del lado de la administración, no desde una ficha — un historial de relación que un clic
    pudiera vaciar no sería un historial.

## El calendario y la API

**Cómo funciona.** Las otras dos conexiones viven en el mismo lugar.

- **Calendar** — leer su [agenda](agenda.md) de AroundLink desde Outlook, Google Calendar o
  Apple Calendario. El enlace copiado aquí lleva toda su agenda (el de la página Agenda puede recoger sus filtros) y va **en un solo sentido**: su
  calendario viene a leer, no modifica nada.
- **API** — dejar que sus propios sistemas lean y escriban datos de AroundLink. Esta
  conexión está destinada al departamento de informática de su institución: una **clave de integración**
  pertenece a la institución y solo tiene los permisos de su rol, mientras que una **clave personal**
  actúa con todos los suyos — véase [Ajustes](parametres.md#connectors-correo-electronico-calendario-api).

**Caso de uso.**
> La responsable escribe a su homóloga de Bolonia para ajustar las fechas del semestre. El panel
> de AroundLink está anclado en su Outlook: el mensaje se clasifica en la ficha del contacto. Tres
> meses después, su colega abre la ficha del socio, lee el intercambio y responde desde la
> tarjeta sin buscar en su propio buzón.
