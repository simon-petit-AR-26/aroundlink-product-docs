# Asistente de IA (MCP)

**Para qué sirve.** Hacer preguntas sobre sus socios, sus acuerdos y sus flujos de
movilidad desde el asistente de IA que ya utiliza — Claude, ChatGPT o Le Chat de
Mistral — sin exportar ninguna tabla: «¿Qué acuerdos vencen este año?», «¿Cuántas plazas
previstas hay en Japón?».

**Para quién.** <span class="al-audience">cada miembro del equipo de movilidad cuyo rol lo permita, y el departamento de TI que quiere saber qué sale</span>

**Cómo funciona.** AroundLink expone un **servidor MCP** (Model Context Protocol), el
estándar abierto que conecta un asistente de IA con una fuente de datos. Su asistente lee
allí sus datos **en solo lectura**, con la clave personal de quien hace la pregunta. Nunca
se escribe nada por esta puerta.

## Crear su clave y conectar su asistente

En **Ajustes ▸ Connectors ▸ MCP**:

1. **un administrador de su institución crea la clave** — empieza por `alk_mcp_`, es válida
   **6 meses** y solo se muestra completa al crearla. Las demás cuentas ven la pantalla,
   pero no el botón: piden su clave a un administrador;
2. **elige su asistente** (Claude, ChatGPT, Mistral): la pantalla da los pasos exactos,
   con el enlace a la página de conectores del asistente;
3. **hace su primera pregunta**, por ejemplo «Give me an overview of my partners and
   agreements.»

| Asistente | Dirección que indicar | Dónde va la clave |
|---|---|---|
| Claude, Mistral | `https://api.aroundlink.com/mcp` | cabecera `Authorization: Bearer alk_mcp_…` |
| ChatGPT | `https://api.aroundlink.com/mcp/k/alk_mcp_…` | en la propia dirección |
| Claude Code | `claude mcp add --transport http aroundlink https://api.aroundlink.com/mcp --header "Authorization: Bearer alk_mcp_…"` | en el comando |

!!! info "Si su cliente añade una barra o repite la palabra «Bearer»"
    La dirección acepta la **barra final** que algunos clientes añaden por su cuenta:
    `https://api.aroundlink.com/mcp/` lleva al mismo sitio que `…/mcp`. Y la clave se lee
    aunque la pantalla del conector ya haya escrito `Bearer` delante, aunque esté entre
    comillas o aunque se pegue sola sin prefijo. No hay nada que corregir.

    Su asistente también puede leer la ficha pública del servidor,
    `https://api.aroundlink.com/.well-known/oauth-protected-resource`, antes de conectarse:
    indica que la clave viaja en la cabecera `Authorization` y que **no hay ningún OAuth que
    configurar**: la clave se crea en Ajustes ▸ Connectors ▸ MCP, y nada más.

!!! warning "Una clave por persona, que cada uno guarda para sí"
    La clave actúa en nombre de quien la creó. Un conector añadido para toda una
    organización de Claude o para todo un espacio de Mistral enviaría **su** clave para
    todos sus miembros. La dirección de ChatGPT contiene la clave: trátela como una
    contraseña. Si ha podido filtrarse, regenere la clave: la antigua deja de funcionar de
    inmediato.

Del lado del asistente, los conectores personalizados dependen del plan: se necesita un
plan de pago de ChatGPT, y en un plan Claude Team o Enterprise solo un propietario puede
añadirlos.

## Lo que recibe el asistente, y lo que nunca recibe

| Recibe | Nunca recibe |
|---|---|
| Socios: nombre, país, zona, ciudad, estado activo, oculto a los estudiantes | Ningún nombre, apellido, correo electrónico, dirección ni identificador de estudiante |
| Acuerdos: tipo, estado, año de inicio, año de fin, duración | El Atlas mundial, bajo ninguna forma |
| Plazas previstas: año, periodo, nivel de estudios, sentido, número | Los contactos de los socios |
| Recuentos de estudiantes, nunca una persona: movilidades aceptadas, salidas y recibidas por año, periodo, nivel, socio. **De 1 a 4, la cifra se convierte en «menos de 5»**, y se oculta todo número que permitiría deducirla por resta. Un enlace lleva a la lista en AroundLink | Los importes de las movilidades de pago |
| Sus ajustes: periodos, niveles de estudios, campus | Firmantes, notas internas, condiciones, cláusulas y PDF |

Esta tabla es la que muestra la pantalla **Ajustes ▸ Connectors ▸ MCP**.

!!! info "El proveedor del asistente, y su contrato con él"
    La pantalla de creación de la clave muestra esta frase, que su departamento de TI debe
    leer antes de abrir la puerta:

    > Answers are sent to the AI assistant you connect, and so to its provider, under your
    > organisation's agreement with it. That provider is not a sub-processor of AroundLink:
    > check that your agreement covers this use, including where the data is processed and
    > whether it may be used to train models.

    En claro: las respuestas salen hacia el asistente que **usted** conecta, y por tanto
    hacia su proveedor, bajo **su** contrato con él. Ese proveedor no es un subencargado de
    AroundLink. Compruebe que su contrato cubre este uso — dónde se tratan los datos y si
    pueden servir para entrenar modelos.

## Las herramientas

| Herramienta | Lo que responde |
|---|---|
| `mes_parametres` | el curso académico actual y el siguiente, los estados, periodos, promociones, campus y zonas utilizados: el asistente la llama en primer lugar |
| `resume_etablissement` | la vista de conjunto: socios activos, inactivos, ocultos, y la red zona por zona |
| `chercher_partenaire` | socios por nombre, ciudad o país, con filtros |
| `vue_partenaire` | la ficha de un socio: estado, plazas previstas por año, acuerdos |
| `lister_accords` | los acuerdos validados, filtrados por familia, estado, año, zona, país |
| `accords_a_echeance` | los acuerdos que deben renovarse un año determinado, o ya vencidos pero todavía activos |
| `prevu_vs_realise` | por socio: plazas previstas, estudiantes aceptados y salidos, estudiantes recibidos |
| `flux` | las movilidades por país, zona, periodo o promoción, sobre cinco años como máximo |
| `qualite_donnees` | 11 controles que hacer antes de una campaña, del más bloqueante al menos bloqueante |
| `guide_import` | cómo importar o actualizar datos |
| `aide_produit` | cómo hacer algo en AroundLink, según esta documentación |

Las listas van por páginas: el asistente ve cuándo una respuesta está truncada y pide la
continuación.

Una herramienta puede estar **desactivada**: desaparece entonces de la lista que ve el
asistente, y una llamada directa responde que no está disponible. El corte rige desde la
llamada siguiente, sin tocar su clave.

## Ejemplo completo

Lo que hace un asistente, reproducido a mano en la institución de demostración.

```bash
curl https://api.aroundlink.com/mcp \
  -H "Authorization: Bearer alk_mcp_…" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call",
       "params":{"name":"chercher_partenaire","arguments":{"nom":"Japan"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "structuredContent": {
      "partenaires": [
        {"partenaire_id": "1f18e8af-63be-6cca-a2f9-65f217625292", "nom": "Kyoto International University", "pays": "JP", "zone": "Asia & Oceania", "ville": "Kyoto", "actif": true, "masque_aux_etudiants": false, "accord_en_cours": true, "campus_interne": false},
        {"partenaire_id": "1f18e8af-61dd-669a-abe6-65f217625292", "nom": "Osaka International University", "pays": "JP", "zone": "Asia & Oceania", "ville": "Osaka", "actif": true, "masque_aux_etudiants": false, "accord_en_cours": false, "campus_interne": false},
        {"partenaire_id": "1f18e8af-668d-605a-b6eb-65f217625292", "nom": "Tokyo International University", "pays": "JP", "zone": "Asia & Oceania", "ville": "Tokyo", "actif": true, "masque_aux_etudiants": false, "accord_en_cours": false, "campus_interne": false}
      ],
      "total": 3,
      "tronque": false,
      "page": 1,
      "pages": 1
    }
  }
}
```

*Respuesta real, abreviada: el servidor devuelve también el mismo contenido en forma de
texto, en `content`, para los asistentes que solo leen ese.*

## El registro de llamadas

**Ajustes ▸ Connectors ▸ MCP ▸ Usage journal** muestra quién, en su institución, ha
consultado al asistente: la herramienta llamada, **los parámetros enviados** (columna
*Parameters*: el país, el año, el socio consultados), el momento y el resultado.

**La respuesta, en cambio, nunca se conserva** — ni lo que ha recibido la IA, ni lo que ha
hecho con ello. El registro se guarda **un año** y después se borra por sí solo.

## Los errores

| Código | Respuesta | Qué hacer |
|---|---|---|
| `401` | `{"error":"MCP key missing."}` | el asistente no envía la clave: revisar el paso «Add your key» |
| `401` | `{"error":"Invalid or expired MCP key."}` | clave errónea, regenerada o de más de 6 meses: crear una nueva |
| `401` | `{"error":"This account no longer has the MCP permission."}` | el rol de la cuenta ya no permite el asistente: consultar con un administrador |
| `429` | `Too many MCP calls. Please wait a minute and try again.` — cabecera `Retry-After: 60` | más de 60 llamadas en el minuto: esperar un minuto |
| `429` | `Daily limit of MCP calls reached for this key. It resets at midnight; the AroundLink team can raise it on request.` | se ha alcanzado el tope del día: vuelve a cero a medianoche, o el equipo de AroundLink lo eleva |

Un argumento mal formado no corta la conversación: la herramienta responde con un mensaje
legible que el asistente corrige por sí solo, por ejemplo «Argument inconnu « recherche ».
Arguments acceptés : nom, zone, pays, page, filtre.»

## Los límites: llamadas por minuto, por día, duración de la clave

- **Solo lectura**, y solo sobre su institución.
- **60 llamadas por minuto** y por clave.
- **1 000 llamadas por día** y por clave, puestas a cero a medianoche. El contador del día
  se muestra en la pantalla de la clave (*Requests today*). El equipo de AroundLink eleva
  este tope a petición; sobrevive a la regeneración de la clave.
- **20 claves rechazadas por minuto** desde una misma dirección IP: por encima, la
  dirección queda frenada durante un minuto.
- **Una clave por persona**: crear una nueva sustituye a la anterior.
- **La cuenta y sus permisos se vuelven a comprobar en cada llamada**: una cuenta
  desactivada o un rol restringido corta el acceso desde la llamada siguiente.
