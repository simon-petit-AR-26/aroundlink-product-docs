# Read API

**What it's for.** Reading your institution's mobility data from your own
systems — information system, ERP, data warehouse, reporting tool — without
manual exports.

**Who it's for.** <span class="al-audience">IT department, integrator</span>

**How it works.** A **read-only** API, described operation by operation on
[api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs), in English and in
French.

## Authenticating

Authentication happens in two steps.

1. **Exchange the key for a token**: `GET /api/auth/token`, with the
   `X-API-KEY` header. The token is valid for one hour.
2. **Call the API with both headers**: `Authorization: Bearer <token>` and
   `X-API-KEY: <key>`. The key must belong to the same account as the token.

The key is created in **Settings ▸ Connectors ▸ API**. There are two kinds of key:

| Key | Who it belongs to | What it sees |
|---|---|---|
| **Integration key** | the institution; it survives the departure of whoever created it | what the role chosen at creation allows |
| **Personal key** | a team member | everything that member sees |

For a system that runs on its own, use an **integration key**.

## What you can read

| Path | What it returns |
|---|---|
| `/api/campuses` | your institution's campuses |
| `/api/mobility_periods` | the mobility periods you have defined (autumn, spring, full year…) |
| `/api/student_users` | student accounts: identifiers and personal data |
| `/api/student_profiles/{id}` | a student's mobility profile: level, requested period, average grade |
| `/api/student_ratings` | language test results and average grades |
| `/api/student_files` | the supporting documents uploaded by students and their verification status; `/download` gives the file |
| `/api/campaign_wishes` | students' wishes in your campaigns, with their rank and progress |
| `/api/exchanges/{id}` | an agreement with a partner, with the IIA for an Erasmus+ agreement |
| `/api/exchange_affectations` | placements: the mobility a student will carry out at a partner |
| `/api/learning_agreements` | learning agreements |
| `/api/learning_agreement_courses` | the courses in learning agreements, with the grade once entered |
| `/api/transcript_of_records` | mobility transcripts of records and their validation status |
| `/api/mobility_grants` | Erasmus+ mobility grants, from award to payment of the balance |
| `/api/feedback` | students' reviews of partners, accepted and published ones only |
| `/api/feedback_photos` | information about the photos attached to these reviews (not the image itself) |

Each list has its `/{id}` counterpart for reading a single record. The detail of each
field is on the Swagger page.

## Complete example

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

*Real response from the demonstration institution.*

## Lists and pagination

- **30 records per page**, without exception: pagination cannot be turned off.
- `?page=2`, `?page=3`… to move forward. `totalItems` gives the total.
- When there are several pages, the response carries a `view` block with links to the
  first, previous, next and last pages.

## Response format

Responses are in **JSON-LD** (`application/ld+json`), the default format: send no
`Accept` header, or send that one. An `Accept: application/json` is refused with
a `406`.

## Errors

| Code | Response | What it means | What to do |
|---|---|---|---|
| `401` | `{"error":"API Key missing"}` | the token exchange did not receive an `X-API-KEY` header | add the header |
| `401` | `{"error":"Invalid API Key"}` | the key is unknown or has been replaced | check the key, or create a new one |
| `401` | `{"error":"API Key is required"}` | a read call without the `X-API-KEY` header | send both headers |
| `401` | `{"error":{"status":401,"message":"Token expired.","reason":"token_expired"}}` | the token has passed its hour | request a new token |
| `401` | `{"error":{"status":401,"message":"Invalid token.","reason":"token_invalid"}}` | the token was copied incorrectly or tampered with | request a new token |
| `403` | `{"error":"API Key does not belong to the authenticated user"}` | the key and the token come from two different accounts | send the key that was used to obtain the token |
| `404` | `{"error":{"status":404,"message":"This item could not be found."}}` | the record does not exist, or belongs to another institution | check the identifier |
| `406` | `Requested format "application/json" is not supported.` | the `Accept` header asks for a format that is not served | remove the `Accept` header |

## Limits

- **Read-only**: no operation writes.
- **60 token exchanges per minute** per IP address. Beyond that, the exchange answers `401`,
  asking you to wait a minute. One token per hour is enough: keep it until it
  expires.
- **Your institution only**: its students, its agreements, its periods.
