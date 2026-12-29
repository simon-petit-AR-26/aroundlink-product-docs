# Referencia de las API EWP (TI / integradores)

!!! info "A quién se dirige esta página"
    Esta página es **técnica**: se dirige a los **departamentos de TI, equipos de
    integración y socios** que conectan su sistema a AroundLink a través de la red
    EWP. Para entender el valor de negocio de cada bloque, consulte la página
    [Visión general](ewp.md).

AroundLink implementa las API de la red **EWP (Erasmus Without Paper)** para
intercambiar acuerdos, acuerdos de aprendizaje, expedientes de notas y nominaciones
con las universidades socias, sin intervención manual.

## Principios

- **Todas las API entrantes** (un socio nos llama) se exponen bajo
  `‌/ewp/{hei-id}/…`, donde `{hei-id}` es el identificador HEI de la institución
  cliente de AroundLink en cuestión.
- **Dos sentidos**:
    - *Entrante* — el sistema del socio (o el Registro EWP) llama a AroundLink.
    - *Saliente* — AroundLink llama al socio (recuperación / notificación).
- **Autenticación** — los intercambios van firmados (HTTP Signature, mecanismo
  estándar EWP tanto en cliente como en servidor). Quien llama se identifica por su
  clave pública declarada en el Registro EWP; es esa identidad la que
  **compartimenta** los datos (un socio solo ve los objetos que le conciernen).
- **Descubrimiento** — un socio encuentra la institución y sus servicios a través
  del **manifiesto**; puede comprobar la conectividad y la autenticación mediante
  **Echo** antes de cualquier intercambio real.
- **CNR** (*Change Notification Receiver*) — notificaciones ligeras del tipo «tal
  dato ha cambiado, ven a buscarlo de nuevo»; mantienen sincronizadas ambas copias.

## Cómo probar la conexión

Una llamada **firmada** a `‌/ewp/{hei-id}/echo` devuelve los parámetros
transmitidos y la identidad HEI **autenticada** de quien llama. Un `200` con el HEI
correcto confirma que el enlace y la firma funcionan: es el primer paso de toda
conexión.

## Endpoints entrantes (socio → AroundLink)

Rutas relativas a `‌/ewp/{hei-id}`.

### Descubrimiento y diagnóstico

| Endpoint | Método | API (versión) | Función |
| --- | --- | --- | --- |
| `/manifest.xml` | GET | Discovery v6 | Manifiesto: lista las API implementadas, sus URL y versiones, el contacto y las claves públicas de firma. Punto de entrada de toda conexión. |
| `/echo` | GET · POST | Echo v2 | Prueba de conectividad y de autenticación; devuelve a quien llama ya autenticado. |
| `/institutions` | GET · POST | Institutions v2 | Resuelve uno o varios identificadores HEI en nombre de institución (hasta 10). |
| `/factsheet` | GET · POST | Factsheet v1.2 | Sirve la ficha práctica de la institución (fechas límite, contactos de alojamiento/visado, plazos). |

### IIA — acuerdos interinstitucionales

| Endpoint | Método | API (versión) | Función |
| --- | --- | --- | --- |
| `/iias/index` | GET · POST | IIAs v7 | Lista los identificadores de acuerdos compartidos con quien llama (filtros: socio, año, modificados desde). |
| `/iias/get` | GET · POST | IIAs v7 | Contenido completo de uno o varios acuerdos (hasta 100), con el hash de versión. |
| `/iias/approval` | GET · POST | iias-approval v2 | Nuestra aprobación (id + hash de la versión aprobada) para los acuerdos de quien llama. |
| `/iias/stats` | GET | IIAs v7 | Estadísticas de aprobación (recuperables, aprobados por una parte / por ambas…). |
| `/iia-cnr` | POST | iia-cnr v3 | Notificación: un acuerdo ha cambiado en el socio → lo volvemos a recuperar para revisión. |
| `/iia-approval-cnr` | POST | iia-approval-cnr v2 | Notificación: el socio ha aprobado → volvemos a recuperar su aprobación. |

### OLA — acuerdos de aprendizaje (movilidades salientes)

| Endpoint | Método | API (versión) | Función |
| --- | --- | --- | --- |
| `/omobility-las/index` | GET · POST | omobility-las v1.2 | Lista los acuerdos de aprendizaje de nuestros estudiantes salientes para la institución de acogida que llama. |
| `/omobility-las/get` | GET · POST | omobility-las v1.2 | Contenido completo de un acuerdo (asignaturas, firmas, propuestas de cambio). Reservado a la institución de acogida. |
| `/omobility-las/update` | POST | omobility-las v1.2 | La institución de acogida aprueba o pide modificaciones (firma / comentario). |
| `/omobility-las/stats` | GET | omobility-las v1.2 | Contadores por año (aprobados / rechazados / pendientes). |
| `/omobility-la-cnr` | POST | omobility-la-cnr v1 | Notificación: un acuerdo ha cambiado en el socio → nueva recuperación. |

### ToR — expedientes de notas (movilidades entrantes)

| Endpoint | Método | API (versión) | Función |
| --- | --- | --- | --- |
| `/imobility-tors/index` | GET · POST | imobility-tors v1 | Lista los expedientes de los estudiantes entrantes para la institución de origen que llama. |
| `/imobility-tors/get` | GET · POST | imobility-tors v1 | Expediente oficial en formato **ELMO** (asignaturas, notas, ECTS). Reservado a la institución de origen. |
| `/imobility-tors/stats` | GET | imobility-tor-stats v1 | Contadores de expedientes por año. |
| `/imobility-tor-cnr` | POST | imobility-tor-cnr v1 | Notificación: un expediente ha cambiado → nueva recuperación. |

### Nominaciones (movilidades salientes)

| Endpoint | Método | API (versión) | Función |
| --- | --- | --- | --- |
| `/omobilities/index` | GET · POST | omobilities v3 | Lista las nominaciones de estudiantes que enviamos a la institución de acogida que llama. |
| `/omobilities/get` | GET · POST | omobilities v3 | Detalle de una nominación (identidad del estudiante, campo ISCED-F, nivel EQF, acuerdo vinculado, estado). Reservado a la acogida. |
| `/omobilities/update` | POST | omobilities v3 | La institución de acogida acepta o rechaza la nominación; la decisión vuelve a AroundLink. |
| `/omobility-cnr` | POST | omobility-cnr v1 | Notificación: una nominación ha cambiado → nueva recuperación. |

## Llamadas salientes (AroundLink → socio)

Las desencadena automáticamente AroundLink (al editar un objeto, o al recibir una
CNR). Utilizan la URL del servicio del socio, resuelta mediante el Registro EWP, y
van firmadas con nuestras credenciales.

| Acción | Desencadenante | Efecto |
| --- | --- | --- |
| Recuperar un acuerdo (IIA) | CNR recibida / sincronización | Recupera la versión del socio y prepara una revisión. |
| Recuperar una aprobación IIA | CNR de aprobación recibida | Actualiza el estado de aprobación del socio. |
| Notificar un cambio de IIA | Edición de un acuerdo en nuestra parte | Envía una `iia-cnr` al socio. |
| Recuperar / notificar un OLA | Edición / CNR | Sincroniza el acuerdo de aprendizaje. |
| Recuperar un expediente (ToR) | CNR recibida | Actualiza el expediente. |
| Recuperar una nominación | CNR recibida | Actualiza la nominación y su decisión. |
| Recuperar la factsheet de un socio | Acción manual de la oficina de RI | Importa las fechas y contactos del socio en AroundLink. |

## Cimientos

- **Firma HTTP (cliente + servidor)** — cada petición y cada respuesta se firma y se
  verifica (ventana temporal corta). La huella de la clave identifica a quien llama
  y sirve para la compartimentación de los datos.
- **Registro EWP (réplica local)** — catálogo de las instituciones, API, versiones y
  claves públicas de la red; sirve para resolver la URL de un socio antes de una
  llamada saliente y para identificar a quien llama en una llamada entrante.
- **Lista ECHE (réplica)** — la carta Erasmus, utilizada como fuente de
  instituciones.

!!! tip "Buenas prácticas de conexión"
    1. Añadir la institución (su HEI ID) en la parte del socio. 2. Leer el
    `manifest.xml` para descubrir los servicios y las claves. 3. Validar el enlace
    con `echo` **firmado**. 4. Pasar a los intercambios reales (IIA, OLA, ToR,
    nominaciones).

## Referencias externas

### API REST de AroundLink

Más allá de EWP, AroundLink se abre a sus sistemas por otras puertas: la API de
lectura de sus datos, la sincronización de estudiantes desde su sistema de gestión
académica, la difusión de ofertas, la suscripción de agenda y el asistente de IA. Cada
una se describe, con sus ejemplos, errores y límites, en la sección:

- :material-api: [API e integraciones (TI)](../api/index.md)

### Especificaciones oficiales EWP

La documentación general y las especificaciones de la red EWP son **públicas** y las
mantiene el consorcio — útil para un departamento de TI que quiera el
detalle de los esquemas:

- :octicons-book-24: [Guía para desarrolladores EWP](https://developers.erasmuswithoutpaper.eu/)
- :octicons-mark-github-16: [Organización GitHub — todas las especificaciones](https://github.com/erasmus-without-paper)
- :octicons-shield-24: [Arquitectura y seguridad](https://github.com/erasmus-without-paper/ewp-specs-architecture)
- :octicons-git-branch-24: [El proceso de movilidad explicado](https://github.com/erasmus-without-paper/ewp-specs-mobility-flowcharts)
- La especificación de cada API, en un repositorio `ewp-specs-api-<nombre>`, p. ej.
  [IIAs](https://github.com/erasmus-without-paper/ewp-specs-api-iias) ·
  [Institutions](https://github.com/erasmus-without-paper/ewp-specs-api-institutions) ·
  [Outgoing Mobilities](https://github.com/erasmus-without-paper/ewp-specs-api-omobilities)

!!! note
    Las versiones de API listadas más arriba corresponden a la implementación actual
    de AroundLink; en caso de duda sobre un esquema, **las especificaciones
    oficiales prevalecen**.
