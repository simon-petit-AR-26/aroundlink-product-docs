# Lese-API

**Wofür es da ist.** Die Mobilitätsdaten Ihrer Hochschule aus Ihren eigenen
Systemen lesen — Informationssystem, ERP, Data Warehouse, Steuerungswerkzeug — ohne
manuellen Export.

**Für wen.** <span class="al-audience">IT-Abteilung, Integrator</span>

**Wie es funktioniert.** Eine **reine Lese-API**, Operation für Operation beschrieben unter
[api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs), auf Englisch und
Französisch.

## Authentifizierung

Die Authentifizierung erfolgt in zwei Schritten.

1. **Den Schlüssel gegen ein Token tauschen**: `GET /api/auth/token`, mit dem Header
   `X-API-KEY`. Das Token gilt eine Stunde.
2. **Die API mit beiden Headern aufrufen**: `Authorization: Bearer <token>` und
   `X-API-KEY: <key>`. Der Schlüssel muss zum selben Konto gehören wie das Token.

Der Schlüssel wird unter **Einstellungen ▸ Connectors ▸ API** erstellt. Es gibt zwei Arten von Schlüsseln:

| Schlüssel | Wem er gehört | Was er sieht |
|---|---|---|
| **Integrationsschlüssel** | der Hochschule; er überdauert den Weggang der Person, die ihn erstellt hat | das, was die bei seiner Erstellung gewählte Rolle erlaubt |
| **Persönlicher Schlüssel** | einem Teammitglied | alles, was dieses Mitglied sieht |

Für ein System, das selbstständig läuft, nehmen Sie einen **Integrationsschlüssel**.

## Was Sie lesen können

| Pfad | Was er liefert |
|---|---|
| `/api/campuses` | die Campus Ihrer Hochschule |
| `/api/mobility_periods` | die von Ihnen definierten Mobilitätszeiträume (Herbst, Frühjahr, ganzes Jahr…) |
| `/api/student_users` | die Konten der Studierenden: Kennungen und personenbezogene Daten |
| `/api/student_profiles/{id}` | das Mobilitätsprofil einer oder eines Studierenden: Niveau, gewünschter Zeitraum, Notendurchschnitt |
| `/api/student_ratings` | die Ergebnisse der Sprachtests und die Notendurchschnitte |
| `/api/student_files` | die von den Studierenden hochgeladenen Nachweise und deren Prüfstatus; `/download` liefert die Datei |
| `/api/campaign_wishes` | die Wünsche der Studierenden in Ihren Kampagnen, mit ihrem Rang und ihrem Bearbeitungsstand |
| `/api/exchanges/{id}` | ein Abkommen mit einem Partner, mit dem IIA bei einem Erasmus+-Abkommen |
| `/api/exchange_affectations` | die Zuteilungen: die Mobilität, die eine Studentin oder ein Student bei einem Partner absolvieren wird |
| `/api/learning_agreements` | die Learning Agreements |
| `/api/learning_agreement_courses` | die Kurse der Learning Agreements, mit der Note, sobald sie erfasst ist |
| `/api/transcript_of_records` | die Notenspiegel der Mobilität und der Stand ihrer Validierung |
| `/api/mobility_grants` | die Erasmus+-Mobilitätsstipendien, von der Vergabe bis zur Zahlung des Restbetrags |
| `/api/feedback` | die Bewertungen der Studierenden zu den Partnern, nur angenommene und veröffentlichte |
| `/api/feedback_photos` | die Angaben zu den Fotos, die diesen Bewertungen beigefügt sind (nicht das Bild selbst) |

Jede Liste hat ihr Gegenstück `/{id}`, um einen einzelnen Datensatz zu lesen. Die Details zu jedem
Feld stehen auf der Swagger-Seite.

## Vollständiges Beispiel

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

*Echte Antwort der Demo-Hochschule.*

## Listen und Paginierung

- **30 Datensätze pro Seite**, ausnahmslos: Die Paginierung kann nicht deaktiviert werden.
- `?page=2`, `?page=3`… zum Weiterblättern. `totalItems` gibt die Gesamtzahl an.
- Gibt es mehrere Seiten, enthält die Antwort einen Block `view` mit den Links zur
  ersten, vorherigen, nächsten und letzten Seite.

## Das Antwortformat

Die Antworten sind in **JSON-LD** (`application/ld+json`), dem Standardformat: Senden Sie
keinen `Accept`-Header oder genau diesen. Ein `Accept: application/json` wird mit
einem `406` abgelehnt.

## Fehler

| Code | Antwort | Was es bedeutet | Was zu tun ist |
|---|---|---|---|
| `401` | `{"error":"API Key missing"}` | der Token-Tausch hat keinen `X-API-KEY`-Header erhalten | den Header hinzufügen |
| `401` | `{"error":"Invalid API Key"}` | der Schlüssel ist unbekannt oder wurde ersetzt | den Schlüssel prüfen oder einen neuen erstellen |
| `401` | `{"error":"API Key is required"}` | ein Leseaufruf ohne den Header `X-API-KEY` | beide Header senden |
| `401` | `{"error":{"status":401,"message":"Token expired.","reason":"token_expired"}}` | das Token hat seine Stunde überschritten | ein neues Token anfordern |
| `401` | `{"error":{"status":401,"message":"Invalid token.","reason":"token_invalid"}}` | das Token ist falsch kopiert oder gefälscht | ein neues Token anfordern |
| `403` | `{"error":"API Key does not belong to the authenticated user"}` | Schlüssel und Token stammen von zwei verschiedenen Konten | den Schlüssel senden, mit dem das Token bezogen wurde |
| `404` | `{"error":{"status":404,"message":"This item could not be found."}}` | der Datensatz existiert nicht oder gehört zu einer anderen Hochschule | die Kennung prüfen |
| `406` | `Requested format "application/json" is not supported.` | der `Accept`-Header verlangt ein nicht bereitgestelltes Format | den `Accept`-Header entfernen |

## Grenzen

- **Nur lesend**: Keine Operation schreibt.
- **60 Token-Tausche pro Minute** und IP-Adresse. Darüber hinaus antwortet der Tausch mit `401` und
  der Aufforderung, eine Minute zu warten. Ein Token pro Stunde genügt: Behalten Sie es bis zu seinem
  Ablauf.
- **Nur Ihre Hochschule**: ihre Studierenden, ihre Abkommen, ihre Zeiträume.
