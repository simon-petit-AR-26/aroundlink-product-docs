# API e integraciones (TI)

!!! info "A quién se dirige esta sección"
    Esta sección es **técnica**: se dirige a los **departamentos de TI, integradores y
    socios técnicos** que conectan sus propios sistemas a AroundLink. Para saber lo que
    cada conexión aporta a la oficina de relaciones internacionales, consulte
    [Ajustes y equipo](../etablissement/parametres.md#connectors-correo-electronico-calendario-api).

AroundLink se abre a sus sistemas por varias puertas. Cada una tiene su uso, su clave y su
página. Todas responden en la misma dirección de producción: `https://api.aroundlink.com`.

## Las puertas de entrada

| Puerta | Para qué sirve | Cómo se autentica | Página |
|---|---|---|---|
| **API de lectura** | leer los datos de movilidad de su institución desde su sistema de información, su ERP o su almacén de datos | clave de API intercambiada por un token | [API de lectura](lecture.md) |
| **Sincronización de estudiantes** | su software de gestión académica alimenta AroundLink, por ejemplo cada noche | clave de integración intercambiada por un token | [Sincronización de estudiantes](synchronisation.md) |
| **Difusión de ofertas** | un sitio web muestra las ofertas de servicios a los estudiantes publicadas por AroundLink | clave de sitio, emitida por AroundLink | [Difusión de ofertas](offres.md) |
| **Suscripción de agenda** | sus vencimientos en Outlook, Google Calendar o Apple Calendario | enlace personal | [Suscripción de agenda](agenda.md) |
| **Asistente de IA (MCP)** | consultar sus datos desde Claude, ChatGPT o Le Chat de Mistral | clave MCP personal | [Asistente de IA (MCP)](assistant-ia.md) |
| **Red EWP** | intercambiar acuerdos, acuerdos de aprendizaje y nominaciones con las universidades socias | firma HTTP de la red EWP | [Referencia de las API EWP (TI / integradores)](../ewp/reference-api.md) |
| **Inicio de sesión único** | conectar a sus usuarios con la cuenta de su institución | su proveedor de identidad | [Inicio de sesión único (TI)](../plateforme/sso.md) |

## Empezar en 5 minutos

El objetivo: hacer una primera llamada a la API de lectura y leer la respuesta. Necesita
un acceso de administrador a AroundLink y un terminal con `curl`.

### 1. Crear una clave de API

En AroundLink, abra **Ajustes ▸ Connectors ▸ API** y cree una **clave de
integración**. Dele un nombre que diga para qué sirve («Almacén de datos») y un rol que
solo abra lo que su sistema necesita. La clave empieza por `ak_` y se muestra **una sola
vez**: cópiela de inmediato en su gestor de secretos.

### 2. Intercambiar la clave por un token

```bash
curl https://api.aroundlink.com/api/auth/token \
  -H "X-API-KEY: ak_…"
```

```json
{"token":"eyJ0eXAiOiJKV1Qi…","expireIn":3600}
```

El token es válido **una hora** (`expireIn`, en segundos). Cuando caduca, solicita otro:
la clave, en cambio, sigue siendo válida hasta que usted la sustituya.

### 3. Hacer una primera llamada

Cada llamada a la API de lectura lleva **las dos cabeceras**: el token y la clave.

```bash
curl https://api.aroundlink.com/api/campuses \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" \
  -H "X-API-KEY: ak_…"
```

```json
{
  "@context": "/api/contexts/Campus",
  "@id": "/api/campuses",
  "@type": "Collection",
  "totalItems": 6,
  "member": [
    {
      "@id": "/api/campuses/01a1cf82-9a8b-7016-8855-6e8a083b21a3",
      "@type": "Campus",
      "name": "Botafogo Campus",
      "city": "Rio de Janeiro",
      "country": "BR"
    },
    {
      "@id": "/api/campuses/1f18e8af-c2be-6c7a-a15a-65f217625292",
      "@type": "Campus",
      "name": "Satellite campus",
      "city": "Lyon",
      "country": "FR"
    }
  ]
}
```

*Respuesta real de la institución de demostración, abreviada a dos campus de seis.*

### 4. Leer la respuesta

- `totalItems` da el número total de registros; `member`, los de la página.
- `@id` es la dirección del registro: un `GET` sobre esa dirección devuelve solo esa ficha.
- Las listas se sirven por páginas de **30 registros**; `?page=2` da la siguiente.
- Usted **solo ve su institución**, sea cual sea la clave.

Ya ha hecho su primera llamada. Lo que sigue depende de lo que quiera conectar: consulte
[las puertas de entrada](#las-puertas-de-entrada) más arriba.

## Las páginas Swagger

Swagger es la página web interactiva que enumera las operaciones de una API y permite
probarlas desde el navegador. AroundLink publica dos, en la dirección de producción:

| Página | Lo que describe |
|---|---|
| [api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs) | la **API de lectura**: cada operación, cada campo, cada respuesta, en inglés y en francés |
| [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) | la **API de la aplicación**: todas las operaciones que utiliza la propia AroundLink, entre ellas la [sincronización de estudiantes](synchronisation.md) — en inglés y en francés |

Ambas se abren sin cuenta. Describen la producción: en la primera, solo pueden probarse
las lecturas.

!!! note "Un espacio de pruebas para los integradores"
    Se está preparando un espacio de pruebas dedicado, con datos ficticios. Su dirección
    figurará aquí en cuanto se abra. Mientras tanto, la [sincronización de
    estudiantes](synchronisation.md) dispone de un modo `test` que lo reproduce todo sin
    escribir nada.

## Con lo que puede contar

- **La API de lectura y la sincronización de estudiantes están hechas para ser llamadas
  desde fuera.** Todo cambio que le afecte se registra con su fecha en [Qué ha
  cambiado](changements.md).
- **Las demás operaciones de la API de la aplicación sirven a la propia aplicación** y
  evolucionan con ella. Para una integración duradera, apóyese en las dos primeras. Si
  tiene una necesidad que no cubren, escriba a support@aroundlink.com.

## Las reglas comunes

- **Solo HTTPS**, en `https://api.aroundlink.com`.
- **Una clave es un secreto.** Solo se muestra al crearla; AroundLink solo conserva una
  huella y no puede volver a enviársela. Si se pierde o queda expuesta, se sustituye:
  la antigua deja de funcionar de inmediato.
- **Una clave solo ve su institución.** Un registro de otra institución responde `404`,
  exactamente igual que un registro que no existe.
- **Las fechas están en formato ISO 8601.** Las rutas y los nombres de los campos están en
  inglés.
