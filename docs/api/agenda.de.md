# Kalender-Abonnement

**Wofür es da ist.** Die Termine aus AroundLink — Nominierungsfristen, Kampagnen,
Semester, Veranstaltungen — in Outlook, Google Kalender oder Apple Kalender wiederfinden, automatisch
aktualisiert.

**Für wen.** <span class="al-audience">das gesamte Mobilitätsteam, die Studierenden und die IT-Abteilung, die wissen möchte, was übertragen wird</span>

**Wie es funktioniert.** AroundLink veröffentlicht den Kalender im Format iCalendar (`.ics`), dem
offenen Format, das alle Kalender lesen. Ihr Kalender ruft in regelmäßigen Abständen eine persönliche
Adresse ab. **Seitens der IT ist nichts freizugeben oder zu konfigurieren**: Es handelt sich weder um eine
Microsoft- noch um eine Google-Integration. Die Nutzung aus Anwendersicht ist beschrieben unter
[Kalender](../etablissement/agenda.md#ihre-termine-in-outlook-wiederfinden).

## Authentifizierung

Die Adresse **ist** die Authentifizierung: Sie enthält ein persönliches Token mit 64 Zeichen.

```text
https://api.aroundlink.com/calendar/<token>.ics
```

- Jede Person erhält ihre eigene unter **Einstellungen ▸ Connectors ▸ Calendar** oder über die Seite
  Kalender mit den angezeigten Filtern.
- Sie wird nur einmal angezeigt. Eine neue anzufordern **deaktiviert die alte**: Niemand
  behält zwei gültige Adressen.
- Sie existiert auch als `webcal://…`, was direkt das Abonnementfenster
  von Outlook oder Apple Kalender öffnet.

## Den Feed filtern

Zwei optionale Parameter, die die Filter der Seite Kalender übernehmen. Mehrere
Werte werden durch ein Komma getrennt.

| Parameter | Werte |
|---|---|
| `family` | `nomination`, `application`, `semester`, `campaign`, `onboarding`, `event` |
| `audience` | `partners`, `incoming`, `outgoing`, `team` |

Dieselbe Adresse kann so mehreren Abonnements dienen: `?family=nomination` in einem
Kalender, `?family=event` in einem anderen.

## Vollständiges Beispiel

```bash
curl "https://api.aroundlink.com/calendar/<token>.ics?family=nomination"
```

```text
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//AroundLink//Agenda//EN
CALSCALE:GREGORIAN
METHOD:PUBLISH
X-WR-CALNAME:AroundLink — EAIE International University
X-WR-TIMEZONE:Europe/Paris
REFRESH-INTERVAL;VALUE=DURATION:PT2H
X-PUBLISHED-TTL:PT2H
BEGIN:VEVENT
UID:nomination_spring-01a14a88-448e-7199-8d99-a7fb640e3e59-opens@api.aroundlink.com
DTSTAMP:20261229T165247Z
DTSTART;VALUE=DATE:20260901
DTEND;VALUE=DATE:20260902
SUMMARY:Utrecht International University — Nomination deadline — Spring
TRANSP:TRANSPARENT
DESCRIPTION:2026/2027
END:VEVENT
END:VCALENDAR
```

*Echte Antwort der Demo-Hochschule, gekürzt auf ein Ereignis; die langen Zeilen, die das Format umbricht, sind hier ausgeschrieben.*

## Was der Feed enthält

- **Termine und ihre Bezeichnung**, sonst nichts: kein Name von Studierenden, keine
  personenbezogenen Daten.
- Eine Koordinatorin oder ein Koordinator erhält den Kalender des eigenen Teams; Studierende erhalten ihren eigenen. Nie den
  einer anderen Hochschule.
- Das Zeitfenster umfasst **die letzten 3 Monate und die nächsten 18**.
- Der Feed bittet die Kalender, **alle 2 Stunden** erneut abzurufen. Jeder Kalender
  bestimmt seinen Rhythmus selbst: Outlook und Google können längere Abstände wählen.
- **Die Synchronisierung geht nur in eine Richtung**: Ihr Kalender liest, er ändert nichts.

## Fehler

| Code | Was es bedeutet | Was zu tun ist |
|---|---|---|
| `404` | das Token ist unbekannt oder wurde durch eine neue Adresse ersetzt | die Adresse in AroundLink neu anfordern und den Kalender neu abonnieren |
| `400` | ein Wert von `family` oder `audience` existiert nicht; die Meldung nennt die Liste | den Parameter korrigieren |

Ein unbekanntes und ein ersetztes Token antworten absichtlich gleich.

!!! warning "Die Adresse ist persönlich"
    Sie gewährt Zugriff auf den Kalender ihrer Inhaberin oder ihres Inhabers. Veröffentlichen Sie sie nicht und geben Sie sie
    nicht weiter: Jede Person erstellt ihre eigene über ihr eigenes Konto.
