# Conexión con Microsoft

Sus usuarios — tanto el personal como los estudiantes — pueden conectarse a
AroundLink con su **cuenta de Microsoft**, profesional o personal, sin contraseña
adicional que recordar.

**En el caso habitual no hay nada que configurar.** Cada cual vincula su cuenta él
mismo, en dos clics, desde su perfil.

## El caso habitual: cada cual vincula su cuenta

**Para qué sirve.** Conectarse con un clic, sin contraseña, sin trámite ante su
departamento de TI ni ante nosotros.

**Para quién.** <span class="al-audience">todo usuario de AroundLink</span>

**Cómo funciona.** En tres tiempos.

1. El usuario se conecta a AroundLink **con su contraseña**, como de costumbre.
2. Desde su perfil, **Link my Microsoft account** vincula su cuenta — profesional o
   personal. Microsoft muestra siempre su selector de cuentas.
3. A partir de ahí, el botón **Sign in with Microsoft** de la página de conexión le
   hace entrar directamente.

**Unlink Microsoft account** desvincula la cuenta, siempre que conserve otra forma de
entrar: una contraseña utilizable, o una cuenta de Google vinculada. Si su
institución impone Microsoft, el botón aparece atenuado: «You need your Microsoft
account to sign in.»

!!! warning "Una dirección de correo idéntica nunca basta"
    La conexión reconoce **la cuenta de Microsoft vinculada**, no la dirección que
    lleva. Alguien que llegara con una cuenta de Microsoft con la misma dirección de
    correo que uno de sus usuarios no entraría: vería «This Microsoft account is not
    linked to any AroundLink account. Sign in with your password, then link it from
    your profile.»

    Es lo que permite abrir la conexión con Microsoft a todo el mundo sin comprobar
    nada de antemano.

**Los mensajes que sus usuarios pueden ver:**

| Mensaje | Qué significa |
|---|---|
| *This Microsoft account is not linked to any AroundLink account…* | Hay que conectarse primero con contraseña y vincular su cuenta |
| *This Microsoft account is already linked to another AroundLink account.* | La cuenta de Microsoft solo puede servir para una única identidad de AroundLink |
| *This email domain is not allowed to sign in with Microsoft.* | La dirección no pertenece a ninguno de los dominios autorizados de la institución |
| *Your Microsoft account could not be matched to your AroundLink account…* | La vinculación automática no ha encontrado la cuenta: su administrador debe comprobar que existe |
| *This account signs in with Microsoft — there is no password to set.* | Su institución ha suprimido la conexión por contraseña (modo estricto) |

**Caso de uso.**
> Una coordinadora está harta de recordar una contraseña más. Se conecta, abre su
> perfil, vincula la cuenta de su escuela, y desde ese día entra con un clic — sin
> haber tenido que pedir nada a nadie.

## El caso del SSO impuesto

**Para qué sirve.** Vincular automáticamente a todos sus usuarios con su cuenta de
Microsoft y, si usted lo desea, hacer de Microsoft **la única forma de entrar**: se
acabó gestionar contraseñas, y las bajas se tratan en su directorio, no en el
nuestro.

**Para quién.** <span class="al-audience">TI</span>

**Cómo funciona.** Es el único caso que requiere un intercambio con nuestro equipo.
Dos ajustes distintos, que activamos nosotros por usted:

| Ajuste | Efecto |
|---|---|
| **Activación** | Sus usuarios no tienen nada que vincular: la vinculación se hace **en su primera conexión**, según el identificador de conexión de su cuenta de Microsoft. |
| **Modo estricto** | Suprime la conexión por contraseña: su directorio pasa a ser la única vía de entrada. |

Véase también [Los ajustes, por institución](sso.md#los-ajustes-por-institucion).

### Lo que esperamos de usted

| | Qué | Dónde encontrarlo |
|---|---|---|
| **1** | Su **identificador de inquilino** de Microsoft — o su nombre de dominio principal | Portal de Microsoft Entra ▸ Visión general ▸ ID de inquilino |
| **2** | La lista de sus **dominios de correo** autorizados | Solo usted la conoce |
| **3** | Si su inquilino lo exige, el **consentimiento del administrador** | Le enviamos un enlace: un administrador de su inquilino lo concede una vez, en la página de Microsoft |

### Lo que hacemos después

Registramos su configuración y la activamos. A partir de ahí, toda persona de su
institución que llegue con una dirección de un dominio autorizado queda vinculada a
su cuenta de AroundLink en su primera conexión.

!!! danger "Los dominios autorizados no son opcionales"
    Una configuración activada **debe** declarar al menos un dominio. Sin dominio,
    nadie queda vinculado en su primera conexión — y, combinado con el modo estricto
    que retira la contraseña, sus usuarios se quedarían encerrados fuera. Por eso la
    plataforma rechaza una configuración activada sin dominio.

!!! warning "Las cuentas deben existir previamente"
    El inicio de sesión único comprueba **quién es usted**. No decide que usted tenga
    derecho a entrar. Un usuario que todavía no existe en AroundLink será rechazado,
    incluso con una cuenta de Microsoft perfectamente válida. Cree o importe sus
    cuentas antes de activar.

**Caso de uso.**
> La universidad impone su directorio para todas sus herramientas. Su departamento de
> TI nos transmite su identificador de inquilino y sus dos dominios. Nosotros
> activamos. Las doscientas cuentas ya creadas en AroundLink se vinculan solas a
> medida que se producen las primeras conexiones; una vez comprobadas las primeras
> conexiones, se activa el modo estricto.

## Lo que leemos de su directorio

| | |
| --- | --- |
| **Datos leídos** | nombre, dirección de correo, identificador de cuenta de Microsoft |
| **Datos no solicitados** | correo, archivos, calendario, directorio, grupos, pertenencias |
| **Contraseñas** | nunca pasan por AroundLink |
| **Aplicación que declarar en su parte** | ninguna |
| **Alcance** | personal de la institución **y** estudiantes |
