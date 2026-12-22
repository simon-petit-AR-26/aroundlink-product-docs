# Inicio de sesión único (TI)

!!! info "A quién se dirige esta página"
    Esta página es **técnica**: se dirige a los **departamentos de TI y a los
    equipos de infraestructura** que quieren saber cómo se conectan sus usuarios a
    AroundLink. Para el valor de negocio, consulte la página
    [Visión general](plateforme.md).

Los usuarios de AroundLink — tanto el personal de relaciones internacionales como
los estudiantes — pueden conectarse con la **cuenta de su institución**, sin
contraseña adicional que crear ni gestionar.

La conexión se configura **por institución**. Cada una elige su modo: inicio de
sesión único a secas, o inicio de sesión único y contraseña en paralelo durante la
transición.

## Proveedores de identidad

| Proveedor | Estado | Guía |
| --- | --- | --- |
| **Microsoft Entra ID** (Azure AD) | ✅ Disponible | [Guía de conexión](sso-microsoft.md) |
| **Shibboleth / SAML 2.0** (RENATER, eduGAIN, SWITCHaai…) | 🗺️ Hoja de ruta | — |
| **Google** (Workspace o cuenta personal) | ✅ Disponible | véase más abajo |

### Conectarse con Google

**Lo que hay que hacer en TI: nada.** Cada usuario **vincula él mismo** su cuenta de
Google — Workspace o personal — desde su perfil, y después se conecta con ella. No
hay identificador de inquilino que facilitar ni consentimiento de administrador que
conceder.

**La conexión se basa en la identidad vinculada**, nunca en la dirección sola: una
dirección que se parezca a la de una de sus cuentas no abre nada mientras la propia
persona no haya hecho la vinculación.

!!! warning "Con el inicio de sesión único impuesto"
    Si su institución impone el inicio de sesión único, la vinculación se hace
    automáticamente en la primera conexión — **pero solo si el dominio Workspace de
    la cuenta figura entre sus dominios autorizados**. Una cuenta de Google
    **personal** creada con una dirección de su institución se rechaza.

!!! note "Hoja de ruta"
    La federación de identidad universitaria (Shibboleth / SAML, RENATER, eduGAIN)
    figura en nuestra hoja de ruta, sin fecha anunciada por ahora.

    Si su institución se autentica por una de esas vías, díganoslo: las peticiones
    de las instituciones deciden el orden en que las abrimos. Mientras tanto, la
    conexión por contraseña sigue disponible, con restablecimiento mediante enlace
    de un solo uso — véase [Seguridad y datos](securite.md).

![Pantalla de conexión con el inicio de sesión único](../assets/screenshots/connexion.png)

*La pantalla de conexión: la contraseña, y la conexión mediante cuenta de Microsoft o de Google, ofrecida a todo el mundo de forma permanente. No hay creación de cuenta — los accesos los abre la oficina de relaciones internacionales.*

## Lo que vale para todos los proveedores

Los puntos siguientes no dependen del protocolo. Valen tanto para Microsoft como
para Google, y valdrán para los proveedores que añadamos.

### Las cuentas deben existir previamente

!!! danger "El requisito que más veces se descubre demasiado tarde"
    El inicio de sesión único **conecta** cuentas, no las **crea**. A un usuario que
    no está en AroundLink se le deniega la entrada, incluso con una cuenta
    institucional perfectamente válida.

Las cuentas las crea de antemano la institución: importación de la lista de
estudiantes, o creación por la oficina de relaciones internacionales. Véase
[Ajustes y equipo](../etablissement/parametres.md).

**No hay ninguna sincronización de directorio** (nada de SCIM), ni **ninguna
sincronización de los grupos ni de los roles**: los permisos de AroundLink se
asignan en AroundLink.

### El recorrido de conexión

Los botones **«Sign in with Microsoft»** y **«Sign in with Google»** están presentes en la página de inicio, para todo el
mundo y de forma permanente. No hay nada que buscar ni que declarar de antemano.

Lo que ocurre a continuación depende de una sola cosa: **¿está la cuenta de
Microsoft vinculada a una cuenta de AroundLink?**

1. **Sí** — el usuario entra. Las reglas de su directorio se aplican por el camino
   (contraseña, doble factor, acceso condicional): son suyas, no nuestras.
2. **No** — se deniega la entrada, con la explicación: conectarse primero con
   contraseña y después vincular su cuenta desde su perfil.

El reconocimiento se basa en **la cuenta vinculada**, nunca en la dirección de
correo sola. Es lo que permite abrir la conexión con Microsoft a todo el mundo sin
comprobación previa.

### Los ajustes, por institución

En el caso habitual, **no hay ningún ajuste**: cada cual vincula su cuenta él mismo.
Los ajustes siguientes solo conciernen a las instituciones que quieren **imponer**
el inicio de sesión único.

| Ajuste | Efecto |
| --- | --- |
| **Activación** | Sus usuarios quedan vinculados automáticamente en su primera conexión, según su dirección. |
| **Modo estricto** | Suprime la conexión por contraseña: su directorio pasa a ser la única vía de entrada. |
| **Dominios de correo autorizados** | Los dominios cuyas direcciones activan esa vinculación automática. Obligatorio desde la activación. |

!!! danger "Por qué los dominios son obligatorios"
    Sin dominio declarado, nadie queda vinculado en su primera conexión. Combinado
    con el modo estricto, que retira la contraseña, sus usuarios se quedarían
    encerrados fuera. Por eso la plataforma rechaza una activación sin dominio.

!!! warning "No activar el modo estricto en primer lugar"
    El modo estricto retira el recurso a la contraseña. Actívelo solo después de
    comprobar que al menos una cuenta entra realmente por el inicio de sesión único.

### Bajas y altas

| Suceso en su institución | Efecto en AroundLink |
| --- | --- |
| Cuenta institucional desactivada (baja) | La persona ya no puede conectarse, de inmediato. |
| Reglas de autenticación modificadas (MFA, contraseña) | Nada que hacer en AroundLink: esas reglas son suyas. |
| Nueva incorporación | Su cuenta de AroundLink debe crearse previamente. |

### Cuentas de administración de AroundLink

Las cuentas internas del editor **nunca** pasan por el inicio de sesión único de un
cliente, por construcción.

---

Véase también: [Microsoft Entra ID — guía de conexión](sso-microsoft.md) ·
[Seguridad y datos](securite.md) ·
[Visión general de la plataforma](plateforme.md)
