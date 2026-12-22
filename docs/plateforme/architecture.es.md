# Arquitectura y tecnología

!!! info "A quién se dirige esta página"
    Página **técnica**, destinada a los **equipos de TI** (integración, *due
    diligence*, explotación). Describe las tecnologías que componen AroundLink, a
    nivel de producto — sin configuración ni secretos.

## Visión general

AroundLink es una aplicación **web multiinstitución (SaaS)** en dos partes
**separadas**:

- una **interfaz** web — lo que ven sus usuarios en `app.aroundlink.com`;
- una **API JSON** — el núcleo de la aplicación, que soporta todas las reglas de
  negocio y que la interfaz consulta para cada pantalla.

La interfaz solo habla con la base de datos a través de la API. Los intercambios de
la red europea *Erasmus Without Paper* pasan por esa misma API, y sus propios
sistemas pueden utilizarla — véase [Correos y conectores](../etablissement/emails.md).

## La interfaz (front)

| Tecnología | Función |
| --- | --- |
| **Next.js 16** / **React 19** | Aplicación web, en **TypeScript**. |
| **Tailwind CSS** | Maquetación, sistema de diseño propio. |
| **TanStack Query** | Intercambios con la API, caché de los datos mostrados. |
| **Recharts** | Gráficos de los cuadros de mando y de las estadísticas. |
| **Leaflet** | Mapas de los socios y del [Atlas](../atlas/atlas.md). |

Las tablas, los filtros y las vistas guardadas se desarrollan internamente, sin
biblioteca de tablas de terceros.

## El núcleo de la aplicación (back)

| Tecnología | Función |
| --- | --- |
| **PHP 8.3+** / **Symfony 7** | Núcleo de la aplicación: seguridad, reglas de negocio, validación. |
| **API Platform** | Exposición y documentación de la API. |
| **Doctrine ORM** | Acceso a los datos y migraciones de esquema. |
| **Symfony Messenger** | Procesos **asíncronos** (correos, notificaciones, sincronizaciones EWP). |
| **JWT** | Autenticación de la interfaz ante la API: sin estado, sin sesión en el servidor. |

## Base de datos

- **PostgreSQL 16**. El esquema se versiona mediante **migraciones**, reproducibles
  de un entorno a otro.
- Los identificadores públicos de los objetos sensibles son **UUID** — no
  adivinables, no enumerables — en lugar de enteros secuenciales.

## Documentos y correos

Los **correos** y los **documentos PDF** (certificados, acuerdos de aprendizaje,
expedientes, plantillas) se producen en el servidor, a partir de plantillas. Es ahí,
y solo ahí, donde el motor de plantillas **Twig** sigue sirviendo: la antigua
interfaz que renderizaba está apagada en producción.

## Integraciones y servicios

| Servicio | Uso |
| --- | --- |
| **Mailjet** | Envío de los correos. |
| **Gotenberg** / **mPDF** | Generación de los documentos PDF. |
| **Sentry** | Supervisión de los errores, tanto en la interfaz como en la API. |
| **Registro EWP** | Réplica del catálogo de la red EWP (instituciones, claves, versiones de API). |
| **Registro ROR** | Identidad de referencia de las instituciones del [Atlas](../atlas/atlas.md). |

## Ejecución y despliegue

- **FrankenPHP** (servidor de aplicaciones basado en Caddy) en **modo worker**: el
  núcleo permanece cargado en memoria entre peticiones.
- Imágenes **Docker**; al arrancar, la aplicación espera a la base de datos y
  aplica después las migraciones.
- La **producción está alojada en Francia, en OVHcloud**.
- Funciona **detrás de un proxy HTTPS**.

## Procesos asíncronos

Lo que no debe hacer esperar al usuario — envío de correos, notificaciones,
sincronizaciones EWP, recordatorios programados, cierre de las campañas a la hora
fijada — pasa por **Symfony Messenger** y por tareas programadas, tratadas en
segundo plano.

## API

- **La API de AroundLink** está documentada en formato **OpenAPI**, consultable en
  línea: [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs).
- **La API EWP** (red *Erasmus Without Paper*) — puntos de acceso, sentidos y
  versiones en la [Referencia de las API](../ewp/reference-api.md).
