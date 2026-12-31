# API & integrations (IT)

!!! info "Who this section is for"
    This section is **technical**: it is aimed at **IT departments, integrators and
    technical partners** who connect their own systems to AroundLink. For what each
    connection brings to the international relations office, see
    [Settings & team](../etablissement/parametres.md#connectors-email-calendar-api).

AroundLink opens up to your systems through several entry points. Each has its own use, its
own key and its own page. All of them answer at the same production address: `https://api.aroundlink.com`.

## The entry points

| Entry point | What it is for | How you authenticate | Page |
|---|---|---|---|
| **Read API** | reading your institution's mobility data from your information system, your ERP or your data warehouse | API key exchanged for a token | [Read API](lecture.md) |
| **Student synchronisation** | your student records system feeds AroundLink, for example every night | integration key exchanged for a token | [Student synchronisation](synchronisation.md) |
| **Offers feed** | a website displays the student service offers published by AroundLink | site key, issued by AroundLink | [Offers feed](offres.md) |
| **Calendar subscription** | your deadlines in Outlook, Google Calendar or Apple Calendar | personal link | [Calendar subscription](agenda.md) |
| **AI assistant (MCP)** | querying your data from Claude, ChatGPT or Mistral's Le Chat | personal MCP key | [AI assistant (MCP)](assistant-ia.md) |
| **EWP network** | exchanging agreements, learning agreements and nominations with partner universities | EWP network HTTP signature | [EWP API reference](../ewp/reference-api.md) |
| **Single sign-on** | signing your users in with your institution's account | your identity provider | [Single sign-on](../plateforme/sso.md) |

## Get started in 5 minutes

The goal: make a first call to the Read API and read the response. You need
administrator access to AroundLink, and a terminal with `curl`.

### 1. Create an API key

In AroundLink, open **Settings ▸ Connectors ▸ API** and create an **integration
key**. Give it a name that says what it is for ("Data warehouse") and a
role that opens only what your system needs. The key starts with `ak_` and is
displayed **only once**: copy it straight away into your secrets vault.

### 2. Exchange the key for a token

```bash
curl https://api.aroundlink.com/api/auth/token \
  -H "X-API-KEY: ak_…"
```

```json
{"token":"eyJ0eXAiOiJKV1Qi…","expireIn":3600}
```

The token is valid for **one hour** (`expireIn`, in seconds). When it expires, you request
a new one: the key itself stays valid until you replace it.

### 3. Make a first call

Every call to the Read API carries **both headers**: the token and the key.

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

*Real response from the demonstration institution, shortened to two campuses out of six.*

### 4. Read the response

- `totalItems` gives the total number of records, `member` those on the current page.
- `@id` is the record's address: a `GET` on this address returns that record alone.
- Lists come in pages of **30 records**; `?page=2` gives the next one.
- You see **only your institution**, whatever the key.

You have made your first call. What comes next depends on what you want to connect: see
[the entry points](#the-entry-points) above.

## The Swagger pages

Swagger is the interactive web page that lists an API's operations and lets you
try them from the browser. AroundLink publishes two of them, on the production address:

| Page | What it describes |
|---|---|
| [api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs) | the **Read API**: every operation, every field, every response, in English and in French |
| [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) | the **application API**: all the operations AroundLink itself uses, including [student synchronisation](synchronisation.md) — in English and in French |

Both open without an account. They describe production: on the first one, only
read operations can be tried out.

!!! note "A test environment for integrators"
    A dedicated test environment, with fictitious data, is being prepared. Its address
    will appear here as soon as it opens. Until then, [student
    synchronisation](synchronisation.md) has a `test` mode that replays everything without
    writing anything.

## What you can rely on

- **The Read API and student synchronisation are designed to be called from
  outside.** Every change that affects you is dated in [What has
  changed](changements.md).
- **The other operations of the application API serve the application itself** and
  evolve with it. For a lasting integration, rely on the first two. If you have a
  need they do not cover: write to support@aroundlink.com.

## The common rules

- **HTTPS only**, on `https://api.aroundlink.com`.
- **A key is a secret.** It is displayed only when it is created; AroundLink keeps only
  a fingerprint of it and cannot send it back to you. If it is lost or exposed, you replace it:
  the old one stops working immediately.
- **A key sees only its own institution.** A record from another institution
  answers `404`, exactly like a record that does not exist.
- **Dates use the ISO 8601 format.** Paths and field names are in English.
