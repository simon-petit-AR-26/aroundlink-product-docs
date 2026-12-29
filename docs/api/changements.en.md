# What has changed

Every change visible to an integrator — addition, renaming, new behaviour,
removal — with its date, most recent first. If a line concerns you: reread the
page indicated.

| Date | Entry point | What changes | Page |
|---|---|---|---|
| 2026-12-30 | AI assistant | The address accepts a trailing slash (`/mcp/`), the key is read even when preceded by “Bearer” or wrapped in quotation marks, and a public card states how to authenticate — no OAuth to configure | [AI assistant (MCP)](assistant-ia.md) |
| 2026-12-29 | Application API | The `/apis/docs` Swagger page is now described in English **and in French**, like the read API's | [Get started in 5 minutes](index.md) |
| 2026-12-28 | AI assistant | Only an institution administrator creates a key; cap of 1,000 calls per day per key; the journal records the call's parameters and is kept for one year; head counts from 1 to 4 come out as "fewer than 5" | [AI assistant (MCP)](assistant-ia.md) |
| 2026-12-29 | All | Publication of this section: one page per entry point, with examples, errors and limits | [Get started in 5 minutes](index.md) |
| 2026-12-16 | AI assistant | The `aide_produit` tool answers based on this public documentation | [AI assistant (MCP)](assistant-ia.md) |
| 2026-12-15 | AI assistant | Next pages on lists, filters by zone, country and partner, current school year, `qualite_donnees` with 11 checks, readable error messages | [AI assistant (MCP)](assistant-ia.md) |
| 2026-12-03 | AI assistant | Personal address `/mcp/k/<key>` for ChatGPT | [AI assistant (MCP)](assistant-ia.md) |
| 2026-11-30 | Read API | Pagination can no longer be turned off: 30 records per page, always | [Read API](lecture.md) |
| 2026-11-24 | AI assistant | Launch of the read-only MCP server | [AI assistant (MCP)](assistant-ia.md) |
| 2026-11-10 | Read API | Campuses: `postalAddress` and `emailAddress` fields | [Read API](lecture.md) |
| 2026-11-10 | Read API | The Swagger page describes every operation and every field, in English and in French | [Read API](lecture.md) |
| 2026-10-16 | Synchronisation | One synchronisation per school year; a student whose file is open is never archived | [Student synchronisation](synchronisation.md) |

The EWP pages follow the versions of the network's official specifications: see the
[EWP API reference](../ewp/reference-api.md).
