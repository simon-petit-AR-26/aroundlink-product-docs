# Student synchronisation

**What it's for.** Letting your student records system feed AroundLink: students
arrive, are updated and leave the list without any manual import, for example
every night.

**Who it's for.** <span class="al-audience">IT department, integrator</span>

**How it works.** Three calls: you open a synchronisation for a school year,
you send the students in batches, you finish it. The mobility team follows the result in
**Settings ▸ Connectors ▸ Student Sync**. Each operation is described on
[api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs).

## Who controls what

**What your system sends, your system controls. What it does not send stays in the
hands of the institution or the student.** You choose what you connect by
choosing what you put in your export.

| | Who decides | What happens |
|---|---|---|
| A field your system sends | your system | its value replaces AroundLink's at every synchronisation, and the field is greyed out in AroundLink, for the team as well as for the student. A wrong value is corrected at the source |
| A field your system does not send | the institution or the student | never touched by a synchronisation. Stop sending a field: after the next synchronisation, it becomes editable again |
| A field sent empty | — | **refused for that student**, with the name of the field. A synchronisation never erases anything |

Tags, destinations, wishes, learning agreements, documents,
grants and mobility dates stay out of reach: they do not exist in your
system.

## Authenticating

1. An administrator creates an **integration key** in **Settings ▸ Connectors ▸ API**,
   with a role that allows writing student records, and nothing more.
2. Your system exchanges the key for a token: `GET /api/auth/token` with the
   `X-API-KEY` header. The token is valid for one hour.
3. It calls each operation with `Authorization: Bearer <token>`. Here, the token is enough:
   no need to send the key again.

The integration account never signs in with a password, receives neither emails nor
notifications, and does not take up a seat in your team.

## Complete example

Replayed on the demonstration institution, in `test` mode.

**1. Open the synchronisation** — the school year and the mode, once and for all:

```bash
curl https://api.aroundlink.com/api/integration/syncs/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" -H "Content-Type: application/json" \
  -d '{"schoolYear": "2026/2027", "mode": "test"}'
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"open","account":"Student information system (demo)","schoolYear":"2026/2027","received":0,"created":0,"updated":0,"skipped":0,"errors":0,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":null}
```

**2. Send the students** — 500 at most per call, as many calls as needed:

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

Each student has its own line: `created`, `updated`, `skipped` or `error`, with the reason. A
refusal never brings down the others.

**3. Finish** — the full summary, and the archiving of those you no longer send:

```bash
curl -X POST https://api.aroundlink.com/api/integration/syncs/01a2c2b7-7a29-795a-8478-1739b3f36ace/finish/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…"
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"completed","account":"Student information system (demo)","schoolYear":"2026/2027","received":2,"created":1,"updated":0,"skipped":0,"errors":1,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":"2026-12-29T16:52:14+00:00"}
```

**In `test` mode, nothing is written**: the responses say what would happen. Read the
summary, correct, then start again with `"mode": "apply"`.

## A daily synchronisation

1. **Every night, send the whole year**: open, send all the students of the school
   year in batches of 500, finish. A student missing from the 2026/2027 list is missing
   from that year only.
2. **An open file is never archived**, even when missing from your export: a mobility in
   progress, an Erasmus+ grant whose balance has not been paid, a learning agreement awaiting
   the host institution. The student stays active, and the summary counts them in `kept`.
3. **After an outage, simply start again.** An unfinished synchronisation archives
   no one. Sending the same student twice only updates them.
4. **Two circuit breakers.** If more than 20 % of the year's students would leave at once,
   nothing is archived and the synchronisation is refused (`409`, `archive_threshold`). If
   it would create more than 20 % new students for a year that already has some, the
   batch that crosses the threshold is refused (`409`, `create_threshold`). In both cases,
   the mobility team is notified. The very first synchronisation of a year has nothing
   to compare itself with: neither applies.
5. **If nothing arrives for 3 days**, the mobility team is notified that the integration
   has gone silent.

## The email address is the key

**The school email address identifies a student from one synchronisation to the next**, not
their number. If it changes on your side, AroundLink sees a new student. Let us know
before changing the format of your addresses: moving records is simple beforehand, costly
afterwards.

## Three pitfalls

- **`academicLevel`** accepts a generic level (BTS, Bachelor, Master, PhD) or the name
  of one of your programmes. **Without a linked programme, the student does not enter
  matchmaking**, even though the call answers `created`. Send the programme, not the level.
- **`ranking`** is only saved if `headcount` is sent as well and the student has
  a programme. On its own, it does nothing.
- **The identification key is `email`**, not `studentNumber`.

## Other useful operations

| Operation | What it does |
|---|---|
| `GET /api/integration/syncs/` | the latest synchronisations |
| `GET /api/integration/syncs/{id}/rows/` | what happened to each student in a synchronisation |
| `GET /api/integration/students/` | the students your key sees, 100 per page by default, 500 at most |
| `GET /api/integration/managed-fields/` | the fields your system controls |
| `GET /api/integration/archived-students/` | the students who have dropped out of your export |
| `POST /api/integration/archived-students/{id}/restore/` | bring back an archived student |

## Errors

Every refusal has the same envelope, and its message is meant to be read:
`{"error": {"status": 400, "message": "…"}}`.

| Code | What it means | What to do |
|---|---|---|
| `400` | the request is malformed: a field is missing, unknown or of the wrong type. Nothing was written | read the message: it names the field |
| `401` | no valid token: missing, expired or revoked | request a new token |
| `403` | the key's role does not allow this operation; `error.reason` says why | ask an administrator to widen the role |
| `404` | the record does not exist, or belongs to another institution | check the identifier |
| `409` | the action contradicts the current state: synchronisation already finished, or circuit breaker tripped | read the message |
| `422` | a value is refused; `error.violations` lists the fields | correct and send again |

## Limits

- **500 students per call.** A school with 3,000 students makes 8 calls per night.
- **The token is valid for one hour**: a long synchronisation requests a new one.
- **60 token exchanges per minute** per IP address.

## The rest of the application API

The [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) page also describes
the operations AroundLink itself uses: agenda, dashboard, messages,
approvals, imports… They are called with the same token, but they evolve with the
application. See [What you can rely on](index.md#what-you-can-rely-on).
