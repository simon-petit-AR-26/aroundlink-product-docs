# API & Integrationen (IT)

!!! info "An wen sich dieser Bereich richtet"
    Dieser Bereich ist **technisch**: Er richtet sich an **IT-Abteilungen, Integratoren und
    technische Partner**, die ihre eigenen Systeme an AroundLink anbinden. Was jede
    Anbindung dem International Office bringt, lesen Sie unter
    [Einstellungen & Team](../etablissement/parametres.md#connectors-e-mail-kalender-api).

AroundLink öffnet sich Ihren Systemen über mehrere Zugangswege. Jeder hat seinen Zweck, seinen
Schlüssel und seine Seite. Alle antworten unter derselben Produktionsadresse: `https://api.aroundlink.com`.

## Die Zugangswege

| Zugangsweg | Wofür er dient | Wie Sie sich authentifizieren | Seite |
|---|---|---|---|
| **Lese-API** | die Mobilitätsdaten Ihrer Hochschule aus Ihrem Informationssystem, Ihrem ERP oder Ihrem Data Warehouse lesen | API-Schlüssel, gegen ein Token getauscht | [Lese-API](lecture.md) |
| **Synchronisierung der Studierenden** | Ihre Studierendenverwaltung speist AroundLink, zum Beispiel jede Nacht | Integrationsschlüssel, gegen ein Token getauscht | [Synchronisierung der Studierenden](synchronisation.md) |
| **Ausspielung der Angebote** | eine Website zeigt die von AroundLink veröffentlichten Serviceangebote für Studierende an | Website-Schlüssel, von AroundLink ausgestellt | [Ausspielung der Angebote](offres.md) |
| **Kalender-Abonnement** | Ihre Fristen in Outlook, Google Kalender oder Apple Kalender | persönlicher Link | [Kalender-Abonnement](agenda.md) |
| **KI-Assistent (MCP)** | Ihre Daten aus Claude, ChatGPT oder Le Chat von Mistral abfragen | persönlicher MCP-Schlüssel | [KI-Assistent (MCP)](assistant-ia.md) |
| **EWP-Netz** | Abkommen, Learning Agreements und Nominierungen mit den Partnerhochschulen austauschen | HTTP-Signatur des EWP-Netzes | [EWP-API-Referenz](../ewp/reference-api.md) |
| **Single Sign-On** | Ihre Nutzerinnen und Nutzer mit dem Konto Ihrer Hochschule anmelden | Ihr Identitätsanbieter | [Single Sign-On](../plateforme/sso.md) |

## In 5 Minuten starten

Das Ziel: ein erster Aufruf der Lese-API und das Lesen der Antwort. Sie benötigen einen
Administratorzugang zu AroundLink und ein Terminal mit `curl`.

### 1. Einen API-Schlüssel erstellen

Öffnen Sie in AroundLink **Einstellungen ▸ Connectors ▸ API** und erstellen Sie einen
**Integrationsschlüssel**. Geben Sie ihm einen Namen, der seinen Zweck nennt (« Data Warehouse »), und
eine Rolle, die nur das freigibt, was Ihr System benötigt. Der Schlüssel beginnt mit `ak_` und wird
**nur ein einziges Mal** angezeigt: Kopieren Sie ihn sofort in Ihren Secret-Tresor.

### 2. Den Schlüssel gegen ein Token tauschen

```bash
curl https://api.aroundlink.com/api/auth/token \
  -H "X-API-KEY: ak_…"
```

```json
{"token":"eyJ0eXAiOiJKV1Qi…","expireIn":3600}
```

Das Token gilt **eine Stunde** (`expireIn`, in Sekunden). Wenn es abläuft, fordern Sie ein neues
an: Der Schlüssel selbst bleibt gültig, bis Sie ihn ersetzen.

### 3. Einen ersten Aufruf ausführen

Jeder Aufruf der Lese-API trägt **beide Header**: das Token und den Schlüssel.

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

*Echte Antwort der Demo-Hochschule, gekürzt auf zwei von sechs Campus.*

### 4. Die Antwort lesen

- `totalItems` gibt die Gesamtzahl der Datensätze an, `member` die der aktuellen Seite.
- `@id` ist die Adresse des Datensatzes: Ein `GET` auf diese Adresse liefert den einzelnen Datensatz.
- Listen sind in **30 Datensätze** pro Seite unterteilt; `?page=2` liefert die nächste.
- Sie sehen **nur Ihre Hochschule**, unabhängig vom Schlüssel.

Sie haben Ihren ersten Aufruf ausgeführt. Wie es weitergeht, hängt davon ab, was Sie anbinden möchten: siehe
[die Zugangswege](#die-zugangswege) weiter oben.

## Die Swagger-Seiten

Swagger ist die interaktive Webseite, die die Operationen einer API auflistet und sie direkt
im Browser ausprobieren lässt. AroundLink veröffentlicht zwei davon, unter der Produktionsadresse:

| Seite | Was sie beschreibt |
|---|---|
| [api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs) | die **Lese-API**: jede Operation, jedes Feld, jede Antwort, auf Englisch und Französisch |
| [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) | die **Anwendungs-API**: alle Operationen, die AroundLink selbst nutzt, darunter die [Synchronisierung der Studierenden](synchronisation.md) — auf Englisch und Französisch |

Beide lassen sich ohne Konto öffnen. Sie beschreiben die Produktion: Auf der ersten können nur
Lesevorgänge ausprobiert werden.

!!! note "Eine Testumgebung für Integratoren"
    Eine eigene Testumgebung mit fiktiven Daten ist in Vorbereitung. Ihre Adresse
    wird hier stehen, sobald sie verfügbar ist. Bis dahin verfügt die [Synchronisierung der
    Studierenden](synchronisation.md) über einen Modus `test`, der alles durchspielt, ohne
    etwas zu schreiben.

## Worauf Sie sich verlassen können

- **Die Lese-API und die Synchronisierung der Studierenden sind dafür gemacht, von außen
  aufgerufen zu werden.** Jede Änderung, die Sie betrifft, ist dort datiert unter [Was sich
  geändert hat](changements.md).
- **Die übrigen Operationen der Anwendungs-API dienen der Anwendung selbst** und
  entwickeln sich mit ihr weiter. Stützen Sie eine dauerhafte Integration auf die beiden ersten. Für
  einen Bedarf, den sie nicht abdecken: Schreiben Sie an support@aroundlink.com.

## Die gemeinsamen Regeln

- **Nur HTTPS**, unter `https://api.aroundlink.com`.
- **Ein Schlüssel ist ein Geheimnis.** Er wird nur bei seiner Erstellung angezeigt; AroundLink speichert
  nur einen Hash davon und kann ihn Ihnen nicht erneut zusenden. Ist er verloren oder offengelegt, wird er ersetzt:
  Der alte funktioniert sofort nicht mehr.
- **Ein Schlüssel sieht nur seine eigene Hochschule.** Ein Datensatz einer anderen Hochschule
  antwortet mit `404`, genau wie ein Datensatz, der nicht existiert.
- **Datumsangaben folgen ISO 8601.** Pfade und Feldnamen sind auf Englisch.
