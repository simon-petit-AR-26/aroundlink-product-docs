# Synchronisierung der Studierenden

**Wofür es da ist.** Ihre Studierendenverwaltung speist AroundLink: Die
Studierenden kommen hinzu, werden aktualisiert und verlassen die Liste ohne manuellen Import, zum Beispiel
jede Nacht.

**Für wen.** <span class="al-audience">IT-Abteilung, Integrator</span>

**Wie es funktioniert.** Drei Aufrufe: Man öffnet eine Synchronisierung für ein Studienjahr,
sendet die Studierenden in Paketen und schließt sie ab. Das Mobilitätsteam verfolgt das Ergebnis unter
**Einstellungen ▸ Connectors ▸ Student Sync**. Jede Operation ist beschrieben unter
[api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs).

## Wer was steuert

**Was Ihr System sendet, steuert Ihr System. Was es nicht sendet, bleibt in den
Händen der Hochschule oder der Studierenden.** Sie wählen, was Sie anbinden, indem Sie
wählen, was Sie in Ihren Export aufnehmen.

| | Wer entscheidet | Was passiert |
|---|---|---|
| Ein Feld, das Ihr System sendet | Ihr System | sein Wert ersetzt bei jeder Synchronisierung den in AroundLink, und das Feld ist in AroundLink ausgegraut, für das Team wie für die Studierenden. Ein falscher Wert wird an der Quelle korrigiert |
| Ein Feld, das Ihr System nicht sendet | die Hochschule oder die Studierenden | wird von keiner Synchronisierung je berührt. Senden Sie ein Feld nicht mehr: Nach der nächsten Synchronisierung ist es wieder bearbeitbar |
| Ein leer gesendetes Feld | — | **für diese Studentin oder diesen Studenten abgelehnt**, mit dem Namen des Feldes. Eine Synchronisierung löscht nie etwas |

Tags, Destinationen, Wünsche, Learning Agreements, Dokumente,
Stipendien und Mobilitätsdaten bleiben außer Reichweite: Sie existieren in Ihrem
System nicht.

## Authentifizierung

1. Eine Administratorin oder ein Administrator erstellt einen **Integrationsschlüssel** unter **Einstellungen ▸ Connectors ▸ API**,
   mit einer Rolle, die das Schreiben der Studierendenakten erlaubt, und nichts weiter.
2. Ihr System tauscht den Schlüssel gegen ein Token: `GET /api/auth/token` mit dem Header
   `X-API-KEY`. Das Token gilt eine Stunde.
3. Es ruft jede Operation mit `Authorization: Bearer <token>` auf. Hier genügt das Token:
   Der Schlüssel muss nicht erneut gesendet werden.

Das Integrationskonto meldet sich nie per Passwort an, erhält weder E-Mails noch
Benachrichtigungen und belegt keinen Platz in Ihrem Team.

## Vollständiges Beispiel

Auf der Demo-Hochschule durchgespielt, im Modus `test`.

**1. Die Synchronisierung öffnen** — Studienjahr und Modus, ein für alle Mal:

```bash
curl https://api.aroundlink.com/api/integration/syncs/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" -H "Content-Type: application/json" \
  -d '{"schoolYear": "2026/2027", "mode": "test"}'
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"open","account":"Student information system (demo)","schoolYear":"2026/2027","received":0,"created":0,"updated":0,"skipped":0,"errors":0,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":null}
```

**2. Die Studierenden senden** — höchstens 500 pro Aufruf, so viele Aufrufe wie nötig:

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

Jede und jeder Studierende hat eine eigene Zeile: `created`, `updated`, `skipped` oder `error`, mit dem Grund. Eine
Ablehnung bringt nie die anderen zu Fall.

**3. Abschließen** — die vollständige Bilanz und die Archivierung derjenigen, die Sie nicht mehr senden:

```bash
curl -X POST https://api.aroundlink.com/api/integration/syncs/01a2c2b7-7a29-795a-8478-1739b3f36ace/finish/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…"
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"completed","account":"Student information system (demo)","schoolYear":"2026/2027","received":2,"created":1,"updated":0,"skipped":0,"errors":1,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":"2026-12-29T16:52:14+00:00"}
```

**Im Modus `test` wird nichts geschrieben**: Die Antworten sagen, was geschehen würde. Lesen Sie die
Bilanz, korrigieren Sie, und beginnen Sie dann erneut mit `"mode": "apply"`.

## Eine tägliche Synchronisierung

1. **Senden Sie jede Nacht das ganze Jahr**: öffnen, alle Studierenden des Studienjahres
   in Paketen zu 500 senden, abschließen. Wer in der Liste 2026/2027 fehlt, fehlt
   nur in diesem Jahr.
2. **Ein offenes Dossier wird nie archiviert**, auch wenn es in Ihrem Export fehlt: eine laufende
   Mobilität, ein nicht abgerechnetes Erasmus+-Stipendium, ein Learning Agreement, das auf die
   Gasthochschule wartet. Die oder der Studierende bleibt aktiv, und die Bilanz zählt sie oder ihn unter `kept`.
3. **Nach einem Ausfall beginnen Sie einfach erneut.** Eine nicht abgeschlossene Synchronisierung archiviert
   niemanden. Dieselbe Person zweimal zu senden aktualisiert sie lediglich.
4. **Zwei Schutzschalter.** Würden mehr als 20 % der Studierenden des Jahres auf einmal wegfallen,
   wird nichts archiviert und die Synchronisierung abgelehnt (`409`, `archive_threshold`). Würde
   sie mehr als 20 % neue Studierende für ein Jahr anlegen, das bereits welche zählt, wird das
   Paket abgelehnt, das die Schwelle überschreitet (`409`, `create_threshold`). In beiden Fällen
   wird das Mobilitätsteam benachrichtigt. Die allererste Synchronisierung eines Jahres hat nichts,
   womit sie sich vergleichen könnte: Keiner der beiden greift.
5. **Kommt 3 Tage lang nichts an**, wird das Mobilitätsteam benachrichtigt, dass die Integration
   verstummt ist.

## Die E-Mail-Adresse ist der Schlüssel

**Die E-Mail-Adresse der Hochschule identifiziert eine Studentin oder einen Studenten von einer Synchronisierung zur nächsten**, nicht
die Matrikelnummer. Ändert sie sich auf Ihrer Seite, sieht AroundLink eine neue Person. Informieren Sie uns,
bevor Sie das Format Ihrer Adressen ändern: Die Akten zu verschieben ist vorher einfach, danach
aufwendig.

## Drei Fallstricke

- **`academicLevel`** akzeptiert ein generisches Niveau (BTS, Bachelor, Master, PhD) oder den Namen
  eines Ihrer Studiengänge. **Ohne zugeordneten Studiengang nimmt die oder der Studierende nicht am
  Matchmaking teil**, obwohl der Aufruf `created` antwortet. Senden Sie den Studiengang, nicht das Niveau.
- **`ranking`** wird nur gespeichert, wenn auch `headcount` gesendet wird und die oder der Studierende
  einem Studiengang zugeordnet ist. Allein bewirkt es nichts.
- **Der Identifikationsschlüssel ist `email`**, nicht `studentNumber`.

## Weitere nützliche Operationen

| Operation | Was sie tut |
|---|---|
| `GET /api/integration/syncs/` | die letzten Synchronisierungen |
| `GET /api/integration/syncs/{id}/rows/` | was mit jeder und jedem Studierenden einer Synchronisierung geschehen ist |
| `GET /api/integration/students/` | die Studierenden, die Ihr Schlüssel sieht, standardmäßig 100 pro Seite, höchstens 500 |
| `GET /api/integration/managed-fields/` | die Felder, die Ihr System steuert |
| `GET /api/integration/archived-students/` | die Studierenden, die aus Ihrem Export herausgefallen sind |
| `POST /api/integration/archived-students/{id}/restore/` | eine archivierte Person zurückholen |

## Fehler

Jede Ablehnung hat dieselbe Hülle, und ihre Meldung ist zum Lesen gemacht:
`{"error": {"status": 400, "message": "…"}}`.

| Code | Was es bedeutet | Was zu tun ist |
|---|---|---|
| `400` | die Anfrage ist fehlerhaft: ein fehlendes, unbekanntes oder falsch typisiertes Feld. Es wurde nichts geschrieben | die Meldung lesen: Sie nennt das Feld |
| `401` | kein gültiges Token: fehlend, abgelaufen oder widerrufen | ein neues Token anfordern |
| `403` | die Rolle des Schlüssels erlaubt diese Operation nicht; `error.reason` sagt, warum | eine Administratorin oder einen Administrator bitten, die Rolle zu erweitern |
| `404` | der Datensatz existiert nicht oder gehört zu einer anderen Hochschule | die Kennung prüfen |
| `409` | die Aktion widerspricht dem Zustand: Synchronisierung bereits abgeschlossen oder Schutzschalter ausgelöst | die Meldung lesen |
| `422` | ein Wert wird abgelehnt; `error.violations` listet die Felder auf | korrigieren und erneut senden |

## Grenzen

- **500 Studierende pro Aufruf.** Eine Hochschule mit 3.000 Studierenden braucht 8 Aufrufe pro Nacht.
- **Das Token gilt eine Stunde**: Eine lange Synchronisierung fordert ein neues an.
- **60 Token-Tausche pro Minute** und IP-Adresse.

## Der Rest der Anwendungs-API

Die Seite [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) beschreibt auch
die Operationen, die AroundLink selbst nutzt: Kalender, Dashboard, Nachrichten,
Validierungen, Importe… Sie werden mit demselben Token aufgerufen, entwickeln sich aber mit
der Anwendung weiter. Siehe [Worauf Sie sich verlassen können](index.md#worauf-sie-sich-verlassen-konnen).
