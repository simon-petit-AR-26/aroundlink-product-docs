# Sincronización de estudiantes

**Para qué sirve.** Dejar que su software de gestión académica alimente AroundLink: los
estudiantes llegan, se actualizan y salen de la lista sin importación manual, por ejemplo
cada noche.

**Para quién.** <span class="al-audience">departamento de TI, integrador</span>

**Cómo funciona.** Tres llamadas: se abre una sincronización para un curso académico, se
envían los estudiantes por lotes y se cierra. El equipo de movilidad sigue el resultado en
**Ajustes ▸ Connectors ▸ Student Sync**. Cada operación se describe en
[api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs).

## Quién controla qué

**Lo que su sistema envía, lo controla él. Lo que no envía queda en manos de la
institución o del estudiante.** Usted elige lo que conecta al elegir lo que incluye en su
exportación.

| | Quién decide | Lo que ocurre |
|---|---|---|
| Un campo que su sistema envía | su sistema | su valor sustituye al de AroundLink en cada sincronización, y el campo aparece en gris en AroundLink, tanto para el equipo como para el estudiante. Un valor erróneo se corrige en el origen |
| Un campo que su sistema no envía | la institución o el estudiante | ninguna sincronización lo toca nunca. Si deja de enviar un campo, tras la sincronización siguiente vuelve a ser modificable |
| Un campo enviado vacío | — | **rechazado para ese estudiante**, con el nombre del campo. Una sincronización nunca borra nada |

Los tags, los destinos, las preferencias, los acuerdos de aprendizaje, los documentos, las
becas y las fechas de movilidad quedan fuera de su alcance: no existen en su sistema.

## Autenticarse

1. Un administrador crea una **clave de integración** en **Ajustes ▸ Connectors ▸ API**,
   con un rol que permita escribir las fichas de los estudiantes, y nada más.
2. Su sistema intercambia la clave por un token: `GET /api/auth/token` con la cabecera
   `X-API-KEY`. El token es válido una hora.
3. Llama a cada operación con `Authorization: Bearer <token>`. Aquí basta con el token:
   no hace falta reenviar la clave.

La cuenta de integración nunca se conecta con contraseña, no recibe correos electrónicos
ni notificaciones y no ocupa plaza en su equipo.

## Ejemplo completo

Reproducido en la institución de demostración, en modo `test`.

**1. Abrir la sincronización** — el curso académico y el modo, de una vez por todas:

```bash
curl https://api.aroundlink.com/api/integration/syncs/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" -H "Content-Type: application/json" \
  -d '{"schoolYear": "2026/2027", "mode": "test"}'
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"open","account":"Student information system (demo)","schoolYear":"2026/2027","received":0,"created":0,"updated":0,"skipped":0,"errors":0,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":null}
```

**2. Enviar los estudiantes** — 500 como máximo por llamada, tantas llamadas como haga falta:

```bash
curl https://api.aroundlink.com/api/integration/syncs/01a2c2b7-7a29-795a-8478-1739b3f36ace/students/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" -H "Content-Type: application/json" \
  -d '{"students": [
        {"email": "lea.martin@demo.aroundlink.fr", "firstName": "Léa", "lastName": "Martin",
         "studentNumber": "20230417", "academicLevel": "Master", "nationality": "FR"},
        {"email": "tom.durand@demo.aroundlink.fr", "firstName": "Tom", "lastName": ""}
      ]}'
```

```json
{"syncId":"01a2c2b7-7a29-795a-8478-1739b3f36ace","mode":"test","created":1,"updated":0,"skipped":0,"errors":1,"results":[{"email":"lea.martin@demo.aroundlink.fr","outcome":"created","message":null},{"email":"tom.durand@demo.aroundlink.fr","outcome":"error","message":"`lastName` sent empty. Nothing was written for this student: a field your system sends empty is refused, never erased — leave it out to keep the value AroundLink holds."}]}
```

Cada estudiante tiene su línea: `created`, `updated`, `skipped` o `error`, con el motivo.
Un rechazo nunca hace caer a los demás.

**3. Cerrar** — el balance completo, y el archivado de quienes ya no envía:

```bash
curl -X POST https://api.aroundlink.com/api/integration/syncs/01a2c2b7-7a29-795a-8478-1739b3f36ace/finish/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…"
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"completed","account":"Student information system (demo)","schoolYear":"2026/2027","received":2,"created":1,"updated":0,"skipped":0,"errors":1,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":"2026-12-29T16:52:14+00:00"}
```

**En modo `test`, no se escribe nada**: las respuestas dicen lo que ocurriría. Lea el
balance, corrija y vuelva a empezar con `"mode": "apply"`.

## Una sincronización diaria

1. **Cada noche, envíe todo el curso**: abrir, enviar todos los estudiantes del curso
   académico por lotes de 500, cerrar. Un estudiante ausente de la lista 2026/2027 solo
   está ausente de ese curso.
2. **Un expediente abierto nunca se archiva**, aunque no figure en su exportación: una
   movilidad en curso, una beca Erasmus+ con saldo pendiente, un acuerdo de aprendizaje a
   la espera de la institución de acogida. El estudiante sigue activo, y el balance lo
   cuenta en `kept`.
3. **Tras una avería, simplemente vuelva a empezar.** Una sincronización no cerrada no
   archiva a nadie. Enviar dos veces el mismo estudiante solo lo actualiza.
4. **Dos disyuntores.** Si más del 20 % de los estudiantes del curso fueran a salir de
   golpe, no se archiva nada y la sincronización se rechaza (`409`, `archive_threshold`).
   Si creara más del 20 % de estudiantes nuevos para un curso que ya tiene estudiantes,
   el lote que cruza el umbral se rechaza (`409`, `create_threshold`). En ambos casos, se
   avisa al equipo de movilidad. La primerísima sincronización de un curso no tiene con
   qué compararse: no se aplica ninguno de los dos.
5. **Si no llega nada durante 3 días**, se avisa al equipo de movilidad de que la
   integración ha dejado de dar señales.

## La dirección de correo electrónico es la clave

**La dirección de correo electrónico de la escuela identifica a un estudiante de una
sincronización a otra**, no su número. Si cambia por su parte, AroundLink ve un estudiante
nuevo. Avísenos antes de cambiar el formato de sus direcciones: trasladar las fichas es
sencillo antes, costoso después.

## Tres trampas

- **`academicLevel`** acepta un nivel genérico (BTS, Bachelor, Master, PhD) o el nombre
  de una de sus titulaciones. **Sin titulación vinculada, el estudiante no entra en el
  matchmaking**, aunque la llamada responda `created`. Envíe la titulación, no el nivel.
- **`ranking`** solo se registra si también se envía `headcount` y el estudiante tiene
  una titulación. Por sí solo, no hace nada.
- **La clave de identificación es `email`**, no `studentNumber`.

## Las demás operaciones útiles

| Operación | Lo que hace |
|---|---|
| `GET /api/integration/syncs/` | las últimas sincronizaciones |
| `GET /api/integration/syncs/{id}/rows/` | lo que le ha ocurrido a cada estudiante de una sincronización |
| `GET /api/integration/students/` | los estudiantes que ve su clave, 100 por página por defecto, 500 como máximo |
| `GET /api/integration/managed-fields/` | los campos que controla su sistema |
| `GET /api/integration/archived-students/` | los estudiantes que han salido de su exportación |
| `POST /api/integration/archived-students/{id}/restore/` | recuperar a un estudiante archivado |

## Los errores

Cada rechazo tiene la misma envoltura, y su mensaje está hecho para leerse:
`{"error": {"status": 400, "message": "…"}}`.

| Código | Lo que significa | Qué hacer |
|---|---|---|
| `400` | la petición está mal formada: un campo ausente, desconocido o de tipo incorrecto. No se ha escrito nada | leer el mensaje: nombra el campo |
| `401` | no hay token válido: ausente, caducado o revocado | solicitar un nuevo token |
| `403` | el rol de la clave no permite esta operación; `error.reason` dice por qué | pedir a un administrador que amplíe el rol |
| `404` | el registro no existe, o pertenece a otra institución | comprobar el identificador |
| `409` | la acción contradice el estado: sincronización ya cerrada, o disyuntor activado | leer el mensaje |
| `422` | un valor se rechaza; `error.violations` enumera los campos | corregir y reenviar |

## Los límites

- **500 estudiantes por llamada.** Una escuela de 3 000 estudiantes hace 8 llamadas por noche.
- **El token es válido una hora**: una sincronización larga solicita otro.
- **60 intercambios de token por minuto** y por dirección IP.

## El resto de la API de la aplicación

La página [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) describe
también las operaciones que utiliza la propia AroundLink: agenda, panel de control,
mensajes, validaciones, importaciones… Se llaman con el mismo token, pero evolucionan con
la aplicación. Consulte [Con lo que puede contar](index.md#con-lo-que-puede-contar).
