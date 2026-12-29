# EWP-API-Referenz (IT-Abteilung / Integratoren)

!!! info "An wen sich diese Seite richtet"
    Diese Seite ist **technisch**: Sie richtet sich an **IT-Abteilungen, Integrationsteams
    und Partner**, die ihr System über das EWP-Netz an AroundLink anbinden.
    Für das fachliche Verständnis jedes Bausteins siehe die Seite
    [Überblick](ewp.md).

AroundLink implementiert die APIs des Netzes **EWP (Erasmus Without Paper)**, um
Abkommen, Learning Agreements, Notenspiegel und Nominierungen mit den
Partnerhochschulen ohne manuellen Eingriff auszutauschen.

## Grundsätze

- **Alle eingehenden APIs** (ein Partner ruft uns auf) werden unter
  `‌/ewp/{hei-id}/…` bereitgestellt, wobei `{hei-id}` die HEI-Kennung der betroffenen
  AroundLink-Kundenhochschule ist.
- **Zwei Richtungen**:
    - *Eingehend* — das System des Partners (oder die EWP Registry) ruft AroundLink auf.
    - *Ausgehend* — AroundLink ruft den Partner auf (Abruf / Benachrichtigung).
- **Authentifizierung** — die Austausche sind signiert (HTTP Signature, EWP-Standardmechanismus
  auf Client- und Serverseite). Der Aufrufende wird über seinen bei der EWP Registry
  hinterlegten öffentlichen Schlüssel identifiziert; diese Identität **trennt** die
  Daten (ein Partner sieht nur die Objekte, die ihn betreffen).
- **Discovery** — ein Partner findet die Hochschule und ihre Dienste über das
  **Manifest**; er kann Verbindung und Authentifizierung über
  **Echo** prüfen, bevor echte Daten fließen.
- **CNR** (*Change Notification Receiver*) — leichtgewichtige Benachrichtigungen « dieses Datum hat
  sich geändert, hol es dir neu »; sie halten die beiden Kopien synchron.

## Wie man die Verbindung testet

Ein **signierter** Aufruf an `‌/ewp/{hei-id}/echo` gibt die übergebenen Parameter und die
**authentifizierte** HEI-Identität des Aufrufenden zurück. Ein `200` mit der richtigen HEI bestätigt, dass
Verbindung und Signatur funktionieren — der erste Schritt bei einer
Anbindung.

## Eingehende Endpoints (Partner → AroundLink)

Pfade relativ zu `‌/ewp/{hei-id}`.

### Discovery & Diagnose

| Endpoint | Methode | API (Version) | Zweck |
| --- | --- | --- | --- |
| `/manifest.xml` | GET | Discovery v6 | Manifest: listet die implementierten APIs, ihre URLs und Versionen, den Kontakt und die öffentlichen Signaturschlüssel. Einstiegspunkt jeder Anbindung. |
| `/echo` | GET · POST | Echo v2 | Test der Verbindung und der Authentifizierung; gibt den authentifizierten Aufrufenden zurück. |
| `/institutions` | GET · POST | Institutions v2 | Löst eine oder mehrere HEI-Kennungen in den Hochschulnamen auf (bis zu 10). |
| `/factsheet` | GET · POST | Factsheet v1.2 | Liefert den praktischen Steckbrief der Hochschule (Fristen, Kontakte Unterkunft/Visum, Bearbeitungszeiten). |

### IIA — Hochschulabkommen

| Endpoint | Methode | API (Version) | Zweck |
| --- | --- | --- | --- |
| `/iias/index` | GET · POST | IIAs v7 | Listet die Kennungen der mit dem Aufrufenden geteilten Abkommen (Filter: Partner, Jahr, geändert seit). |
| `/iias/get` | GET · POST | IIAs v7 | Vollständiger Inhalt eines oder mehrerer Abkommen (bis zu 100), mit dem Versions-Hash. |
| `/iias/approval` | GET · POST | iias-approval v2 | Unsere Genehmigung (id + Hash der genehmigten Fassung) für die Abkommen des Aufrufenden. |
| `/iias/stats` | GET | IIAs v7 | Genehmigungsstatistiken (abrufbar, von einer Seite / von beiden genehmigt …). |
| `/iia-cnr` | POST | iia-cnr v3 | Benachrichtigung: Ein Abkommen hat sich beim Partner geändert → wir holen es zur Prüfung neu. |
| `/iia-approval-cnr` | POST | iia-approval-cnr v2 | Benachrichtigung: Der Partner hat genehmigt → wir holen seine Genehmigung neu. |

### OLA — Learning Agreements (ausgehende Mobilitäten)

| Endpoint | Methode | API (Version) | Zweck |
| --- | --- | --- | --- |
| `/omobility-las/index` | GET · POST | omobility-las v1.2 | Listet die Learning Agreements unserer ausgehenden Studierenden für die aufrufende Gasthochschule. |
| `/omobility-las/get` | GET · POST | omobility-las v1.2 | Vollständiger Inhalt eines Agreements (Kurse, Unterschriften, Änderungsvorschläge). Der Gasthochschule vorbehalten. |
| `/omobility-las/update` | POST | omobility-las v1.2 | Die Gasthochschule genehmigt oder verlangt Änderungen (Unterschrift / Kommentar). |
| `/omobility-las/stats` | GET | omobility-las v1.2 | Zähler je Jahr (genehmigt / abgelehnt / ausstehend). |
| `/omobility-la-cnr` | POST | omobility-la-cnr v1 | Benachrichtigung: Ein Agreement hat sich beim Partner geändert → erneuter Abruf. |

### ToR — Notenspiegel (eingehende Mobilitäten)

| Endpoint | Methode | API (Version) | Zweck |
| --- | --- | --- | --- |
| `/imobility-tors/index` | GET · POST | imobility-tors v1 | Listet die Notenspiegel der eingehenden Studierenden für die aufrufende Heimathochschule. |
| `/imobility-tors/get` | GET · POST | imobility-tors v1 | Offizieller Notenspiegel im Format **ELMO** (Kurse, Noten, ECTS). Der Heimathochschule vorbehalten. |
| `/imobility-tors/stats` | GET | imobility-tor-stats v1 | Zähler der Notenspiegel je Jahr. |
| `/imobility-tor-cnr` | POST | imobility-tor-cnr v1 | Benachrichtigung: Ein Notenspiegel hat sich geändert → erneuter Abruf. |

### Nominierungen (ausgehende Mobilitäten)

| Endpoint | Methode | API (Version) | Zweck |
| --- | --- | --- | --- |
| `/omobilities/index` | GET · POST | omobilities v3 | Listet die Nominierungen der Studierenden, die wir an die aufrufende Gasthochschule senden. |
| `/omobilities/get` | GET · POST | omobilities v3 | Details einer Nominierung (Identität der studierenden Person, Feld ISCED-F, Niveau EQF, verknüpftes Abkommen, Status). Der Gasthochschule vorbehalten. |
| `/omobilities/update` | POST | omobilities v3 | Die Gasthochschule nimmt die Nominierung an oder lehnt sie ab; die Entscheidung kommt nach AroundLink zurück. |
| `/omobility-cnr` | POST | omobility-cnr v1 | Benachrichtigung: Eine Nominierung hat sich geändert → erneuter Abruf. |

## Ausgehende Aufrufe (AroundLink → Partner)

Werden von AroundLink automatisch ausgelöst (beim Bearbeiten eines Objekts oder beim Empfang
einer CNR). Sie nutzen die über die EWP Registry aufgelöste Dienst-URL des Partners
und werden mit unseren Zugangsdaten signiert.

| Aktion | Auslöser | Wirkung |
| --- | --- | --- |
| Ein Abkommen abrufen (IIA) | CNR empfangen / Synchronisierung | Holt die Fassung des Partners und bereitet eine Prüfung vor. |
| Eine IIA-Genehmigung abrufen | Genehmigungs-CNR empfangen | Aktualisiert den Genehmigungsstand des Partners. |
| Eine IIA-Änderung melden | Bearbeitung eines Abkommens bei uns | Sendet eine `iia-cnr` an den Partner. |
| Ein OLA abrufen / melden | Bearbeitung / CNR | Synchronisiert das Learning Agreement. |
| Einen Notenspiegel abrufen (ToR) | CNR empfangen | Aktualisiert den Notenspiegel. |
| Eine Nominierung abrufen | CNR empfangen | Aktualisiert die Nominierung und ihre Entscheidung. |
| Ein Partner-Factsheet abrufen | Manuelle Aktion des International Office | Importiert Fristen/Kontakte des Partners nach AroundLink. |

## Grundlagen

- **HTTP Signature (Client + Server)** — jede Anfrage und jede Antwort wird signiert und
  geprüft (kurzes Zeitfenster). Der Schlüsselabdruck identifiziert den Aufrufenden und
  dient der Datentrennung.
- **EWP Registry (lokaler Spiegel)** — Katalog der Hochschulen, APIs, Versionen und
  öffentlichen Schlüssel des Netzes; dient dazu, vor einem ausgehenden Aufruf die URL eines Partners
  aufzulösen und den Aufrufenden eines eingehenden Aufrufs zu identifizieren.
- **ECHE-Liste (Spiegel)** — die Erasmus-Charta, genutzt als Quelle
  für Hochschulen.

!!! tip "Gute Praxis bei der Anbindung"
    1. Die Hochschule (ihre HEI ID) auf Partnerseite hinzufügen. 2. Die
    `manifest.xml` lesen, um Dienste und Schlüssel zu entdecken. 3. Die Verbindung mit
    **signiertem** `echo` prüfen. 4. Zu den echten Austauschen übergehen (IIA, OLA, ToR, Nominierungen).

## Externe Referenzen

### AroundLink REST-API

Über EWP hinaus öffnet sich AroundLink Ihren Systemen über weitere Zugänge: die
Lese-API für Ihre Daten, die Synchronisierung der Studierenden aus Ihrem
Campus-Management-System, die Ausspielung der Angebote, das Kalender-Abonnement und den
KI-Assistenten. Jeder Zugang ist mit Beispielen, Fehlern und Grenzen beschrieben im
Bereich:

- :material-api: [API & Integrationen (IT)](../api/index.md)

### Offizielle EWP-Spezifikationen

Die allgemeine Dokumentation und die Spezifikationen des EWP-Netzes sind **öffentlich**
und werden vom Konsortium gepflegt — nützlich für eine IT-Abteilung, die die Schemata im Detail braucht:

- :octicons-book-24: [EWP-Entwicklerleitfaden](https://developers.erasmuswithoutpaper.eu/)
- :octicons-mark-github-16: [GitHub-Organisation — alle Spezifikationen](https://github.com/erasmus-without-paper)
- :octicons-shield-24: [Architektur & Sicherheit](https://github.com/erasmus-without-paper/ewp-specs-architecture)
- :octicons-git-branch-24: [Der Mobilitätsprozess erklärt](https://github.com/erasmus-without-paper/ewp-specs-mobility-flowcharts)
- Spezifikation jeder API in einem Repository `ewp-specs-api-<nom>`, z. B.
  [IIAs](https://github.com/erasmus-without-paper/ewp-specs-api-iias) ·
  [Institutions](https://github.com/erasmus-without-paper/ewp-specs-api-institutions) ·
  [Outgoing Mobilities](https://github.com/erasmus-without-paper/ewp-specs-api-omobilities)

!!! note
    Die oben aufgeführten API-Versionen entsprechen der aktuellen Implementierung
    von AroundLink; im Zweifelsfall über ein Schema **sind die offiziellen Spezifikationen
    maßgeblich**.
