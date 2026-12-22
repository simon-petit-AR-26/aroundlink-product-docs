# Seguridad y datos

!!! info "A quién se dirige esta página"
    Página **técnica**, para los **responsables de TI y de seguridad** que evalúan
    AroundLink. Describe las medidas de seguridad **a nivel de producto**. No
    contiene deliberadamente ningún detalle de configuración, secreto ni elemento
    explotable. Puede facilitarse documentación de seguridad más detallada, previa
    solicitud y en un marco adecuado.

## Autenticación

- **Inicio de sesión único con Microsoft y Google (OpenID Connect)** — los usuarios
  se conectan con su cuenta institucional existente; el inicio de sesión único puede
  ser **impuesto** por institución, con **dominios de correo autorizados**.
  Procedimiento de conexión, permisos solicitados y controles efectuados:
  [Inicio de sesión único (TI)](sso.md).
- **Conexión por contraseña** (cuando el SSO no es obligatorio) — contraseñas
  **cifradas con hash** (nunca almacenadas en claro), **mínimo de 12 caracteres**,
  **control de robustez** en la creación y **restablecimiento** mediante enlace de un
  solo uso y duración limitada. Un cambio de contraseña **avisa al titular de la
  cuenta** y **cierra sus sesiones en todos sus dispositivos**.
- **Duración de la sesión** — una sesión dura como máximo seis horas y nunca pasa de
  un día al siguiente; no se interrumpe por inactividad, para no perder lo que se
  está introduciendo. Una cuenta desactivada queda bloqueada en la siguiente
  petición.
- **Limitación de frecuencia** (*rate limiting*) en los intentos de conexión y de
  restablecimiento, para frenar los ataques por fuerza bruta.

## Autorización y compartimentación

- **Aislamiento multiinstitución** — cada petición se restringe automáticamente a
  los datos de la institución del usuario conectado; una institución nunca ve los
  datos de otra.
- **Roles y permisos (RBAC)** — cuatro niveles (ninguno / consultar / preparar /
  decidir) en cada apartado y cada función, y un perímetro por rol, **aplicados en
  el servidor** (ocultar el menú no basta: el acceso directo también se bloquea).
  Véase la [Visión general](plateforme.md).
- **Controles de pertenencia** en los objetos accesibles por identificador, como
  complemento de la compartimentación, para impedir el acceso a un recurso ajeno.

## API y red

- **API de la aplicación** — **claves de API** canjeadas por un **token JWT**
  firmado y de corta duración. Una **clave de integración** pertenece a la
  institución y solo tiene los permisos de su rol; una clave revocada ya no obtiene
  token, y el que tenía expira en una hora.
- **Red EWP** — cada intercambio entrante y saliente se **firma y se verifica**
  (firmas HTTP RSA, estándar EWP); quien llama se identifica por su clave pública
  declarada en el Registro EWP, lo que condiciona el acceso a los datos.

## Protección de los datos

- **Cifrado en tránsito** — la aplicación funciona detrás de **HTTPS** (proxies de
  confianza configurados).
- **Identificadores no enumerables** — los objetos sensibles (asignaciones,
  acuerdos, archivos de estudiantes…) se referencian por **UUID**.
- **Protección CSRF** en los formularios y las acciones sensibles.
- **Bloqueo de los documentos validados** — un documento validado ya no puede
  alterarse ni suprimirse por parte del estudiante.
- **Minimización** — solo se recogen los datos necesarios para el proceso de
  movilidad; los datos personales de los estudiantes (identidad, datos de contacto,
  notas) se manejan únicamente en ese marco.

## Supervisión y continuidad

- **Supervisión de los errores** de la aplicación (Sentry) para detectar y
  diagnosticar las incidencias.
- **Copias de seguridad de la base de datos** a petición, con **retención** y
  descarga, desde la consola de administración.
- **Registro e historial** — las decisiones clave (validaciones de documentos,
  cambios de acuerdos, decisiones de nominación) conservan un historial con fecha y
  hora y con su autor, guardado cinco años y consultable por la institución en
  **Settings ▸ History**.

## Cumplimiento y alojamiento

- AroundLink se inscribe en el marco **Erasmus+ / EWP**, el estándar europeo de
  interoperabilidad de la movilidad.
- La **producción está alojada en Francia, en OVHcloud** — proveedor francés, sujeto
  al derecho francés y europeo. Los datos personales de los estudiantes no salen de
  la Unión Europea, conforme al **RGPD**.

!!! note
    Esta página es una visión de conjunto. Para un cuestionario de seguridad, una
    auditoría o precisiones contractuales, contacte con el equipo de AroundLink.
