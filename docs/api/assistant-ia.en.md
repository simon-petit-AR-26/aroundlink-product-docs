# AI assistant (MCP)

**What it's for.** Asking questions about your partners, your agreements and your mobility
flows from the AI assistant you already use — Claude, ChatGPT or Mistral's
Le Chat — without exporting a spreadsheet: "Which agreements expire this year?",
"How many places are planned in Japan?".

**Who it's for.** <span class="al-audience">every member of the mobility team whose role allows it, and the IT department that wants to know what goes out</span>

**How it works.** AroundLink exposes an **MCP server** (Model Context Protocol), the
open standard that connects an AI assistant to a data source. Your assistant reads
your data there **read-only**, with the personal key of the person asking the question.
Nothing is ever written through this entry point.

## Creating your key and connecting your assistant

In **Settings ▸ Connectors ▸ MCP**:

1. **an administrator of your institution creates the key** — it starts with `alk_mcp_`,
   is valid for **6 months**, and is displayed in full only when it is created. Other
   accounts see the screen, but not the button: they ask an administrator for their key;
2. **chooses their assistant** (Claude, ChatGPT, Mistral): the screen gives the exact steps,
   with the link to the assistant's connectors page;
3. **asks their first question**, for example "Give me an overview of my partners and
   agreements."

| Assistant | Address to give | Where the key goes |
|---|---|---|
| Claude, Mistral | `https://api.aroundlink.com/mcp` | `Authorization: Bearer alk_mcp_…` header |
| ChatGPT | `https://api.aroundlink.com/mcp/k/alk_mcp_…` | in the address itself |
| Claude Code | `claude mcp add --transport http aroundlink https://api.aroundlink.com/mcp --header "Authorization: Bearer alk_mcp_…"` | in the command |

!!! info "If your client adds a slash, or repeats the word “Bearer”"
    The address accepts the **trailing slash** some clients add on their own:
    `https://api.aroundlink.com/mcp/` leads to the same place as `…/mcp`. And the key is read
    even if the connector screen has already written `Bearer` in front of it, if it sits in
    quotation marks, or if it is pasted on its own with no prefix. You have nothing to fix.

    Your assistant can also read the server's public card,
    `https://api.aroundlink.com/.well-known/oauth-protected-resource`, before connecting: it
    states that the key travels in the `Authorization` header, and that there is **no OAuth to
    configure** — the key is created in Settings ▸ Connectors ▸ MCP, and that is all.

!!! warning "One key per person, kept to yourself"
    The key acts on behalf of whoever created it. A connector added for a whole
    Claude organisation or an entire Mistral workspace would send **your** key for all its
    members. The ChatGPT address contains the key: treat it like a password. If it may
    have leaked, regenerate the key: the old one stops working immediately.

On the assistant side, custom connectors depend on the plan: a paid ChatGPT plan
is required, and on a Claude Team or Enterprise plan only an owner can
add them.

## What the assistant receives, and what it never receives

| Receives | Never receives |
|---|---|
| Partners: name, country, zone, city, active status, hidden from students | No student surname, first name, email, address or identifier |
| Agreements: type, status, start year, end year, duration | The world Atlas, in any form |
| Planned places: year, period, study level, direction, number | Partners' contacts |
| Student counts, never a person: accepted, outgoing and incoming mobilities by year, period, level, partner. **From 1 to 4, the figure becomes "fewer than 5"**, and any number that would let it be recovered by subtraction is hidden. A link leads to the list in AroundLink | The amounts of paid mobilities |
| Your settings: periods, study levels, campuses | Signatories, internal notes, conditions, clauses and PDFs |

This table is the one displayed on the **Settings ▸ Connectors ▸ MCP** screen.

!!! info "The assistant's provider, and your agreement with it"
    The key creation screen displays this sentence, which your IT department should read
    before opening the door:

    > Answers are sent to the AI assistant you connect, and so to its provider, under your
    > organisation's agreement with it. That provider is not a sub-processor of AroundLink:
    > check that your agreement covers this use, including where the data is processed and
    > whether it may be used to train models.

    In plain terms: the answers go to the assistant **you** connect, and so to its
    publisher, under **your** agreement with it. That publisher is not a sub-processor of
    AroundLink. Check that your agreement covers this use — where the data is processed,
    and whether it may be used to train models.

## The tools

| Tool | What it answers |
|---|---|
| `mes_parametres` | the current and next school years, the statuses, periods, cohorts, campuses and zones in use: the assistant calls it first |
| `resume_etablissement` | the overview: active, inactive and hidden partners, and the network zone by zone |
| `chercher_partenaire` | partners by name, city or country, with filters |
| `vue_partenaire` | a partner's record: status, planned places per year, agreements |
| `lister_accords` | validated agreements, filtered by family, status, year, zone, country |
| `accords_a_echeance` | the agreements to renew in a given year, or already expired but still active |
| `prevu_vs_realise` | per partner: planned places, students accepted and departed, students received |
| `flux` | mobilities by country, zone, period or cohort, over five years at most |
| `qualite_donnees` | 11 checks to run before a campaign, from most to least blocking |
| `guide_import` | how to import or update data |
| `aide_produit` | how to do something in AroundLink, based on this documentation |

Lists come in pages: the assistant sees when a response is truncated and asks for the
rest.

A tool can be **switched off**: it then disappears from the list the assistant sees, and a
direct call answers that it is not available. The cut-off applies from the very next call,
without touching your key.

## Complete example

What an assistant does, replayed by hand on the demonstration institution.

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

*Real response, shortened: the server also returns the same content as text,
in `content`, for assistants that read only that.*

## The call log

**Settings ▸ Connectors ▸ MCP ▸ Usage journal** shows who, in your institution, has
queried the assistant: the tool called, **the parameters sent** (*Parameters* column: the
country, the year, the partner asked for), the time and the result.

**The answer itself is never kept** — neither what the AI received, nor what it did with
it. The journal is kept for **one year**, then erases itself.

## Errors

| Code | Response | What to do |
|---|---|---|
| `401` | `{"error":"MCP key missing."}` | the assistant is not sending the key: go back over the "Add your key" step |
| `401` | `{"error":"Invalid or expired MCP key."}` | wrong key, regenerated, or more than 6 months old: create a new one |
| `401` | `{"error":"This account no longer has the MCP permission."}` | the account's role no longer allows the assistant: check with an administrator |
| `429` | `Too many MCP calls. Please wait a minute and try again.` — `Retry-After: 60` header | more than 60 calls in the minute: wait a minute |
| `429` | `Daily limit of MCP calls reached for this key. It resets at midnight; the AroundLink team can raise it on request.` | the day's cap is reached: it starts again at midnight, or the AroundLink team raises it |

A malformed argument does not break the conversation: the tool answers with a readable message
that the assistant corrects on its own, for example "Argument inconnu « recherche ». Arguments
acceptés : nom, zone, pays, page, filtre." (unknown argument, followed by the accepted ones).

## Limits: calls per minute, calls per day, key lifetime

- **Read-only**, on your institution only.
- **60 calls per minute** per key.
- **1,000 calls per day** per key, reset to zero at midnight. The day's counter is shown
  on the key's screen (*Requests today*). The AroundLink team raises this cap on request;
  it survives a regeneration of the key.
- **20 refused keys per minute** from the same IP address: beyond that, the address is
  slowed down for a minute.
- **One key per person**: creating a new one replaces the previous one.
- **The account and its rights are checked again on every call**: a deactivated account or a
  restricted role cuts off access from the next call.
