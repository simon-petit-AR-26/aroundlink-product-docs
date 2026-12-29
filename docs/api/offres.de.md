# Ausspielung der Angebote

**Wofür es da ist.** Die von AroundLink veröffentlichten Serviceangebote für Studierende auf einer Website
anzeigen — Unterkunft, Versicherung, Bank, Mobilfunk… — und die richtigen Angebote auf
die richtige Seite setzen: die für Spanien geltenden auf die Seite Spanien, die für Barcelona auf
die Seite Barcelona.

**Für wen.** <span class="al-audience">das Webteam einer Partner-Website</span>

**Wie es funktioniert.** Der Server Ihrer Website ruft eine einzige Operation auf, mit seinem Schlüssel.
Er erhält die Angebote, die für die angefragte Destination gelten. **Keine Daten
von Hochschulen oder Studierenden laufen über diesen Zugangsweg**: Er kennt nur den Katalog
der Angebote.

## Authentifizierung

Jede Website hat **ihren eigenen Website-Schlüssel**, von AroundLink auf Anfrage an
support@aroundlink.com ausgestellt. Er beginnt mit `als_` und wird nur einmal angezeigt. Ein Schlüssel lässt sich
widerrufen, ohne die anderen Websites abzuschneiden.

Der Schlüssel wird im Header `X-Site-Key` übertragen, von **Ihrem Server** aus: Platzieren Sie ihn niemals
im Code einer Seite, wo jede Besucherin und jeder Besucher ihn lesen könnte.

## Die Operation

`GET /api/public/offers/`

| Parameter | Pflicht | Was er bewirkt |
|---|---|---|
| `country` | nein | zweistelliger ISO-Ländercode (`ES`, `JP`…). Fügt die Angebote hinzu, die auf dieses Land oder seine Zone zielen |
| `city` | nein, und nur zusammen mit `country` | die Stadt so, wie Ihre Website sie schreibt (`barcelona`, `Barcelona`); Groß- und Kleinschreibung sowie Akzente werden ignoriert. Fügt die Angebote hinzu, die auf diese Stadt zielen |

**Was Sie je nach Anfrage erhalten:**

| Anfrage | Zurückgegebene Angebote |
|---|---|
| ohne Parameter | die überall gültigen Angebote |
| `country` | die überall gültigen Angebote und die, die auf dieses Land oder seine Zone zielen |
| `country` und `city` | dieselben und die, die auf diese Stadt zielen |

AroundLink entscheidet, wo ein Angebot gilt: Ihre Website muss diese Regeln nicht kennen.

## Vollständiges Beispiel

```bash
curl "https://api.aroundlink.com/api/public/offers/?country=ES" \
  -H "X-Site-Key: als_…"
```

```json
{
  "country": "ES",
  "city": null,
  "offers": [
    {
      "id": "1f197b1e-448a-6c26-949e-b19d9cc20b08",
      "title": "Erasmus health insurance",
      "description": "EU-wide health cover accepted by clinics and hospitals, English support.",
      "priceLabel": "From €12/month",
      "url": "https://example.com/globecover/health",
      "promoCode": "ERASMUS15",
      "promoAdvantage": "15% student discount",
      "categories": ["insurance", "health"],
      "provider": "GlobeCover",
      "sponsored": false
    },
    {
      "id": "1f197b1e-449c-6d40-9ec6-b19d9cc20b08",
      "title": "Unlimited data SIM",
      "description": "Unlimited 5G data with EU roaming, no commitment.",
      "priceLabel": "€19.99/month",
      "url": "https://example.com/flowmobile/unlimited",
      "promoCode": "DATA5",
      "promoAdvantage": "€5 off for 6 months",
      "categories": ["mobile_internet"],
      "provider": "FlowMobile",
      "sponsored": false
    }
  ]
}
```

*Echte Antwort des Demo-Katalogs.*

## Die Felder eines Angebots

| Feld | Inhalt |
|---|---|
| `id` | stabile Kennung des Angebots |
| `title` | Titel des Angebots |
| `description` | Beschreibungstext oder `null` |
| `priceLabel` | Preis, wie er angezeigt wird, oder `null` |
| `url` | der Link zum Angebot, unverändert zu verwenden |
| `promoCode` | Aktionscode oder `null` |
| `promoAdvantage` | was der Code bringt, oder `null` |
| `categories` | Themen des Angebots (`housing`, `insurance`, `banking`, `mobile_internet`…) |
| `provider` | Name des Anbieters |
| `sponsored` | `true` für ein gesponsertes Angebot, auf Ihrer Website als solches zu kennzeichnen |

Die Angebote kommen nach Titel sortiert an. Eine leere Liste ist kein Fehler: Kein veröffentlichtes
Angebot gilt für diese Destination.

## Fehler

| Code | Antwort | Was zu tun ist |
|---|---|---|
| `401` | `{"error":"A valid site key is required."}` | Schlüssel fehlt, ist unbekannt oder widerrufen: den Header `X-Site-Key` prüfen |
| `400` | `{"error":"country must be an ISO-2 code."}` | einen zweistelligen Code senden (`ES`), keinen Ländernamen |
| `400` | `{"error":"city requires country."}` | eine Stadt wird zusammen mit ihrem Land gesendet |

## Grenzen

- **Nur lesend**, und nur die Angebote, die AroundLink öffentlich gemacht hat.
- **Keine Paginierung**: Die Antwort enthält alle Angebote der Destination.
- Die Angebote ändern sich: Rufen Sie die Operation auf, wenn die Seite angezeigt wird, oder halten Sie die
  Antwort höchstens einige Stunden im Cache.
