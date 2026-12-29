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

## Connecting your assistant

In **Settings ▸ Connectors ▸ MCP**, each person:

1. **creates their key** — it starts with `alk_mcp_`, is valid for **6 months**, and is displayed
   in full only when it is created;
2. **chooses their assistant** (Claude, ChatGPT, Mistral): the screen gives the exact steps,
   with the link to the assistant's connectors page;
3. **asks their first question**, for example "Give me an overview of my partners and
   agreements."

| Assistant | Address to give | Where the key goes |
|---|---|---|
| Claude, Mistral | `https://api.aroundlink.com/mcp` | `Authorization: Bearer alk_mcp_…` header |
| ChatGPT | `https://api.aroundlink.com/mcp/k/alk_mcp_…` | in the address itself |
| Claude Code | `claude mcp add --transport http aroundlink https://api.aroundlink.com/mcp --header "Authorization: Bearer alk_mcp_…"` | in the command |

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
| Student counts, never a person: accepted, outgoing and incoming mobilities by year, period, level, partner. 1 or 2 are shown as "fewer than 3", with a link to the list in AroundLink | The amounts of paid mobilities |
| Your settings: periods, study levels, campuses | Signatories, internal notes, conditions, clauses and PDFs |

This table is the one displayed on the **Settings ▸ Connectors ▸ MCP** screen.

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
queried the assistant, with which tool, when, and with what result. **What the AI received
is never kept.**

## Errors

| Code | Response | What to do |
|---|---|---|
| `401` | `{"error":"MCP key missing."}` | the assistant is not sending the key: go back over the "Add your key" step |
| `401` | `{"error":"Invalid or expired MCP key."}` | wrong key, regenerated, or more than 6 months old: create a new one |
| `401` | `{"error":"This account no longer has the MCP permission."}` | the account's role no longer allows the assistant: check with an administrator |
| `429` | `Retry-After: 60` header | too many calls: wait a minute |

A malformed argument does not break the conversation: the tool answers with a readable message
that the assistant corrects on its own, for example "Argument inconnu « recherche ». Arguments
acceptés : nom, zone, pays, page, filtre." (unknown argument, followed by the accepted ones).

## Limits

- **Read-only**, on your institution only.
- **60 calls per minute** per key.
- **20 refused keys per minute** from the same IP address: beyond that, the address is
  slowed down for a minute.
- **One key per person**: creating a new one replaces the previous one.
- **The account and its rights are checked again on every call**: a deactivated account or a
  restricted role cuts off access from the next call.
