# API de lectura

**Para qué sirve.** Leer los datos de movilidad de su institución desde sus propios
sistemas — sistema de información, ERP, almacén de datos, herramienta de gestión — sin
exportación manual.

**Para quién.** <span class="al-audience">departamento de TI, integrador</span>

**Cómo funciona.** Una API de **solo lectura**, descrita operación por operación en
[api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs), en inglés y en
francés.

## Autenticarse

La autenticación se hace en dos tiempos.

1. **Intercambiar la clave por un token**: `GET /api/auth/token`, con la cabecera
   `X-API-KEY`. El token es válido una hora.
2. **Llamar a la API con las dos cabeceras**: `Authorization: Bearer <token>` y
   `X-API-KEY: <key>`. La clave debe pertenecer a la misma cuenta que el token.

La clave se crea en **Ajustes ▸ Connectors ▸ API**. Existen dos tipos de clave:

| Clave | A quién pertenece | Lo que ve |
|---|---|---|
| **Clave de integración** | a la institución; sobrevive a la marcha de quien la creó | lo que permite el rol elegido al crearla |
| **Clave personal** | a un miembro del equipo | todo lo que ve ese miembro |

Para un sistema que funciona solo, use una **clave de integración**.

## Lo que puede leer

| Ruta | Lo que devuelve |
|---|---|
| `/api/campuses` | los campus de su institución |
| `/api/mobility_periods` | los periodos de movilidad que usted ha definido (otoño, primavera, curso completo…) |
| `/api/student_users` | las cuentas de estudiante: identificadores y datos personales |
| `/api/student_profiles/{id}` | el perfil de movilidad de un estudiante: nivel, periodo solicitado, nota media |
| `/api/student_ratings` | los resultados de las pruebas de idioma y las notas medias |
| `/api/student_files` | los justificantes subidos por los estudiantes y el estado de su verificación; `/download` da el archivo |
| `/api/campaign_wishes` | las preferencias de los estudiantes en sus campañas, con su orden y su avance |
| `/api/exchanges/{id}` | un acuerdo con un socio, con el IIA en el caso de un acuerdo Erasmus+ |
| `/api/exchange_affectations` | las asignaciones: la movilidad que un estudiante realizará en un socio |
| `/api/learning_agreements` | los acuerdos de aprendizaje |
| `/api/learning_agreement_courses` | los cursos de los acuerdos de aprendizaje, con la nota una vez introducida |
| `/api/transcript_of_records` | los expedientes de notas de movilidad y el estado de su validación |
| `/api/mobility_grants` | las becas de movilidad Erasmus+, desde la concesión hasta el pago del saldo |
| `/api/feedback` | las opiniones de los estudiantes sobre los socios, solo las aceptadas y publicadas |
| `/api/feedback_photos` | la información de las fotos adjuntas a esas opiniones (no la imagen en sí) |

Cada lista tiene su equivalente `/{id}` para leer un registro aislado. El detalle de cada
campo está en la página Swagger.

## Ejemplo completo

```bash
# 1. The token
curl https://api.aroundlink.com/api/auth/token -H "X-API-KEY: ak_…"

# 2. One campus
curl https://api.aroundlink.com/api/campuses/1f18e8af-c2be-6c7a-a15a-65f217625292 \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" \
  -H "X-API-KEY: ak_…"
```

```json
{
  "@context": "/api/contexts/Campus",
  "@id": "/api/campuses/1f18e8af-c2be-6c7a-a15a-65f217625292",
  "@type": "Campus",
  "name": "Satellite campus",
  "city": "Lyon",
  "country": "FR"
}
```

*Respuesta real de la institución de demostración.*

## Las listas y la paginación

- **30 registros por página**, sin excepción: la paginación no puede desactivarse.
- `?page=2`, `?page=3`… para avanzar. `totalItems` da el total.
- Cuando hay varias páginas, la respuesta lleva un bloque `view` con los enlaces a la
  primera, la anterior, la siguiente y la última página.

## El formato de las respuestas

Las respuestas están en **JSON-LD** (`application/ld+json`), el formato por defecto: no
envíe cabecera `Accept`, o envíe esa. Un `Accept: application/json` se rechaza con un
`406`.

## Los errores

| Código | Respuesta | Lo que significa | Qué hacer |
|---|---|---|---|
| `401` | `{"error":"API Key missing"}` | el intercambio de token no ha recibido cabecera `X-API-KEY` | añadir la cabecera |
| `401` | `{"error":"Invalid API Key"}` | la clave es desconocida o ha sido sustituida | comprobar la clave, o crear una nueva |
| `401` | `{"error":"API Key is required"}` | una llamada de lectura sin la cabecera `X-API-KEY` | enviar las dos cabeceras |
| `401` | `{"error":{"status":401,"message":"Token expired.","reason":"token_expired"}}` | el token ha superado su hora | solicitar un nuevo token |
| `401` | `{"error":{"status":401,"message":"Invalid token.","reason":"token_invalid"}}` | el token está mal copiado o falsificado | solicitar un nuevo token |
| `403` | `{"error":"API Key does not belong to the authenticated user"}` | la clave y el token proceden de dos cuentas distintas | enviar la clave que sirvió para obtener el token |
| `404` | `{"error":{"status":404,"message":"This item could not be found."}}` | el registro no existe, o pertenece a otra institución | comprobar el identificador |
| `406` | `Requested format "application/json" is not supported.` | la cabecera `Accept` pide un formato que no se sirve | quitar la cabecera `Accept` |

## Los límites

- **Solo lectura**: ninguna operación escribe.
- **60 intercambios de token por minuto** y por dirección IP. Por encima, el intercambio
  responde `401` pidiendo esperar un minuto. Un token por hora basta: consérvelo hasta que
  caduque.
- **Solo su institución**: sus estudiantes, sus acuerdos, sus periodos.
