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

## Conectar su asistente

En **Ajustes ▸ Connectors ▸ MCP**, cada persona:

1. **crea su clave** — empieza por `alk_mcp_`, es válida **6 meses** y solo se muestra
   completa al crearla;
2. **elige su asistente** (Claude, ChatGPT, Mistral): la pantalla da los pasos exactos,
   con el enlace a la página de conectores del asistente;
3. **hace su primera pregunta**, por ejemplo «Give me an overview of my partners and
   agreements.»

| Asistente | Dirección que indicar | Dónde va la clave |
|---|---|---|
| Claude, Mistral | `https://api.aroundlink.com/mcp` | cabecera `Authorization: Bearer alk_mcp_…` |
| ChatGPT | `https://api.aroundlink.com/mcp/k/alk_mcp_…` | en la propia dirección |
| Claude Code | `claude mcp add --transport http aroundlink https://api.aroundlink.com/mcp --header "Authorization: Bearer alk_mcp_…"` | en el comando |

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
| Recuentos de estudiantes, nunca una persona: movilidades aceptadas, salidas y recibidas por año, periodo, nivel, socio. 1 o 2 se muestran como «menos de 3», con un enlace a la lista en AroundLink | Los importes de las movilidades de pago |
| Sus ajustes: periodos, niveles de estudios, campus | Firmantes, notas internas, condiciones, cláusulas y PDF |

Esta tabla es la que muestra la pantalla **Ajustes ▸ Connectors ▸ MCP**.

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
consultado al asistente, con qué herramienta, cuándo y con qué resultado. **Lo que ha
recibido la IA nunca se conserva.**

## Los errores

| Código | Respuesta | Qué hacer |
|---|---|---|
| `401` | `{"error":"MCP key missing."}` | el asistente no envía la clave: revisar el paso «Add your key» |
| `401` | `{"error":"Invalid or expired MCP key."}` | clave errónea, regenerada o de más de 6 meses: crear una nueva |
| `401` | `{"error":"This account no longer has the MCP permission."}` | el rol de la cuenta ya no permite el asistente: consultar con un administrador |
| `429` | cabecera `Retry-After: 60` | demasiadas llamadas: esperar un minuto |

Un argumento mal formado no corta la conversación: la herramienta responde con un mensaje
legible que el asistente corrige por sí solo, por ejemplo «Argument inconnu « recherche ».
Arguments acceptés : nom, zone, pays, page, filtre.»

## Los límites

- **Solo lectura**, y solo sobre su institución.
- **60 llamadas por minuto** y por clave.
- **20 claves rechazadas por minuto** desde una misma dirección IP: por encima, la
  dirección queda frenada durante un minuto.
- **Una clave por persona**: crear una nueva sustituye a la anterior.
- **La cuenta y sus permisos se vuelven a comprobar en cada llamada**: una cuenta
  desactivada o un rol restringido corta el acceso desde la llamada siguiente.
