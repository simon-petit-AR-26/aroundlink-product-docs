# Plataforma y seguridad

AroundLink es una plataforma **SaaS multiinstitución**. Esta página describe el
modelo transversal: el aislamiento de los datos, los tipos de cuentas, la gestión de
los permisos, la conexión y las ofertas comerciales. El funcionamiento detallado de
cada pantalla se describe en los módulos correspondientes — aquí se fija el marco.

## Aislamiento de los datos (multiinstitución)

**Para qué sirve.** Cada institución cliente solo ve sus propios datos —
estudiantes, socios, acuerdos, campañas, comunicaciones, vistas. Los datos de una
institución nunca son visibles para otra. Es la garantía de confianza fundamental de
la plataforma.

**Para quién.** <span class="al-audience">Todos los usuarios del espacio de la institución</span>

**Cómo funciona.** Cuando un coordinador está conectado, la plataforma restringe
automáticamente todo lo que consulta a su propia institución. Los datos realmente
compartidos (como el directorio mundial [Atlas](../atlas/atlas.md)) se tratan por
separado y se identifican claramente como tales.

**Caso de uso.**
> Dos universidades clientes utilizan AroundLink el mismo día; ninguna puede ver los
> estudiantes, acuerdos o becas de la otra.

## Lo que usted escribe sobre un socio le pertenece

**Para qué sirve.** Distinguir lo que describe a una institución socia de lo que
**usted**, como cliente, ha anotado sobre ella. Dos escuelas pueden trabajar con el
mismo socio sin ver nunca las notas de la otra.

**Para quién.** <span class="al-audience">responsable de RI / coordinador</span>

**Cómo funciona.** Los contenidos que usted introduce sobre un socio llevan la marca
de su institución y no salen de su espacio:

- la **información dirigida a sus estudiantes** sobre ese socio (recursos, enlaces,
  preguntas frecuentes);
- el **catálogo de asignaturas** que usted mantiene al día para él;
- las **puntuaciones de idioma** que usted declara como requisito;
- los **archivos** que usted sube a su ficha, que conservan el rastro de su autor.

Otro cliente que trabaje con el mismo socio mantiene su propia versión de esos
contenidos, sin interferencias.

**Caso de uso.**
> Dos escuelas francesas envían estudiantes a la misma universidad española. Cada una
> mantiene allí su catálogo de asignaturas y sus instrucciones, sin ver nunca los de
> la otra.

!!! info "La identidad pertenece a la institución"
    El nombre, el país, la ciudad y los identificadores oficiales de un socio solo
    los puede modificar **esa institución
    misma**, desde su propio espacio: esa identidad es única y sirve a todos —
    búsqueda, Atlas, correspondencia ROR, intercambios EWP. Lo que usted controla en
    su ficha es **su propia capa** — lo que usted sabe de él: su código interno, sus
    etiquetas, el sitio web y las acreditaciones que usted le conoce, sus campus y
    sus direcciones, sus contactos allí. Solo la ve su institución.

    Los identificadores oficiales — ROR, código Erasmus, identificador EWP, SCHAC —
    no los puede modificar nadie: dan fe.

## Tipos de cuentas

**Para qué sirve.** Conviven tres perfiles de usuarios, cada uno con su espacio y
sus permisos, para que cada actor solo vea lo que le concierne.

**Para quién.** <span class="al-audience">Coordinador de RI · estudiante · socio</span>

**Cómo funciona.** Se distinguen:

- el **coordinador de RI** (gestor de movilidad), que trabaja en el espacio de la
  institución;
- el **estudiante**, que accede a su [espacio personal](../etudiant/decouverte-candidature.md);
- el **socio** — un contacto de una institución socia. Recibe su acceso cuando usted
  le nomina un estudiante: llega a **su propio espacio**, donde solo encuentra a los
  estudiantes que usted le envía y su ficha, nunca el resto del suyo.

**Caso de uso.**
> Una escuela nomina a tres estudiantes en un socio. Su responsable Erasmus recibe el
> mensaje, abre su acceso y consulta los tres expedientes — sin ver nada más.


## Roles y permisos del equipo (RBAC)

**Para qué sirve.** Dentro de una institución se definen roles de equipo a medida y
se ajusta, apartado por apartado, lo que cada rol puede hacer. Un servicio de RI
grande delega así sin abrirlo todo a todo el mundo.

**Para quién.** <span class="al-audience">Coordinador de RI (administrador de la institución)</span>

**Cómo funciona.** Un rol dice **sobre quién** actúa — ámbitos de negocio, salientes
o entrantes, campus, promociones — y después **qué puede hacer**, apartado por
apartado del menú, con cuatro niveles: **Ninguno**, **Consultar**, **Preparar** (el
expediente avanza en su institución), **Decidir** (sale de la herramienta: validar,
enviar, exportar). Basta con ajustar una categoría y todo lo que contiene la sigue;
se afina sección por sección si hace falta. Un usuario sin permiso no ve la entrada
de menú y tampoco puede acceder a ella por una dirección directa. El detalle está en
[Ajustes y equipo](../etablissement/parametres.md#roles-y-permisos).

**Caso de uso.**
> La responsable crea un rol «Encargado de entrantes»: solo entrantes, campus de
> Lyon, «Decidir» sobre los documentos, «Consultar» sobre los acuerdos, «Ninguno»
> sobre las becas.


## Conexión e inicio de sesión único (SSO)

**Para qué sirve.** Su personal y sus estudiantes se conectan con la cuenta que ya
tienen — Microsoft o Google — en lugar de con una contraseña más. Su institución
también puede imponerlo.

**Para quién.** <span class="al-audience">Personal y estudiantes de la institución</span>

**Cómo funciona.** La pantalla de conexión ofrece a todo el mundo, de forma
permanente, la contraseña y los botones **Sign in with Microsoft** y **Sign in with
Google**. Cada usuario **vincula él mismo** su cuenta desde su perfil, una sola vez,
y después se conecta con ella. La conexión por contraseña ofrece un restablecimiento
por enlace.

**Caso de uso.**
> Una coordinadora vincula su cuenta Microsoft profesional desde su perfil. Al día
> siguiente hace clic en «Sign in with Microsoft» y entra sin contraseña.

!!! info "¿Es usted responsable de TI?"
    Protocolo, permisos solicitados, autenticación impuesta, controles de seguridad:
    **[Inicio de sesión único (TI)](sso.md)**.


## Acceso de aplicaciones (clave API y red EWP)

**Para qué sirve.** Accesos de máquina, separados de la conexión de un usuario, que
enlazan AroundLink con sus propios sistemas y autentican los intercambios con las
universidades de la red [EWP](../ewp/ewp.md).

**Para quién.** <span class="al-audience">TI / integraciones · sistemas de las universidades socias</span>

**Cómo funciona.** Dos clases de claves, en **Settings ▸ Connectors ▸ API**:

| Clave | A quién pertenece | Para qué |
|---|---|---|
| **Clave de integración** | a la **institución**, no a una persona — sobrevive a la marcha de quien la creó | un sistema que funciona solo, como su programa de gestión académica; solo tiene los permisos de su rol |
| **Clave personal** | a **una persona** | un uso puntual; actúa con todos los permisos de esa persona |

Una clave se muestra **una sola vez**, al crearla: cópiela de inmediato. Cada fila
muestra la fecha del último uso — una fecha antigua delata una integración detenida.
Sustituir o revocar una clave corta la anterior al instante. La red EWP tiene su
propia autenticación, distinta.

La API está documentada en formato OpenAPI:
[api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs); para la red
EWP, consulte la [referencia de las API](../ewp/reference-api.md).
La guía completa para su departamento de TI — obtener una clave de API, primera llamada, errores, límites — está en [API e integraciones (TI)](../api/index.md).


## Ayuda contextual

**Para qué sirve.** Dar a cada pantalla su modo de empleo, sin salir de la página ni
buscar en una documentación aparte.

**Para quién.** <span class="al-audience">todos los usuarios conectados</span>

**Cómo funciona.** Hay un botón «?» arriba a la derecha de cada página. Abre un
panel que explica lo que usted puede hacer aquí, en francés y en inglés, a veces
acompañado de un vídeo corto. El panel se cierra en cuanto usted cambia de página:
lo que lee corresponde siempre a la pantalla que tiene delante.

Cada texto termina con un enlace para concertar una cita: si la explicación no basta,
usted reserva una franja de quince minutos con el equipo de AroundLink.

**Caso de uso.**
> Un nuevo miembro del equipo abre la pantalla de distribución de plazas, hace clic
> en «?», entiende la lógica de la tabla e introduce los datos sin tener que
> preguntar.

## Marketplace de servicios

**Para qué sirve.** Un catálogo de servicios de terceros (seguro, alojamiento,
banco…) que se puede presentar a los estudiantes, activable institución por
institución. Un espacio de valor añadido, mostrado únicamente allí donde está
activado.

**Para quién.** <span class="al-audience">Estudiante (consulta) · AroundLink (curación)</span>

**Cómo funciona.** El catálogo de proveedores y de ofertas lo mantiene al día
AroundLink; un interruptor por institución decide si la marketplace aparece a los
estudiantes de esa institución. Cuando está activa, los estudiantes ven las ofertas
en su [espacio Services](../etudiant/pendant-apres-mobilite.md), clasificadas por
categoría y que pueden marcar como favoritas. Una institución puede descartar
individualmente una oferta que no desee que se proponga a sus estudiantes. Se trata
de presentación + afiliación (enlaces y códigos promocionales hacia el proveedor):
ningún pago pasa por AroundLink, el estudiante contrata en el sitio del socio.

**Caso de uso.**
> AroundLink añade una oferta «Seguro de salud para estudiantes — desde 9 €/mes»;
> aparece a los estudiantes de las instituciones que han activado la marketplace.
