# KI-Assistent (MCP)

**Wofür es da ist.** Fragen zu Ihren Partnern, Ihren Abkommen und Ihren Mobilitätsströmen
direkt in dem KI-Assistenten stellen, den Sie bereits nutzen — Claude, ChatGPT oder Le Chat von
Mistral —, ohne eine Tabelle zu exportieren: « Welche Abkommen laufen dieses Jahr aus? »,
« Wie viele Plätze sind in Japan geplant? ».

**Für wen.** <span class="al-audience">jedes Mitglied des Mobilitätsteams, dessen Rolle es erlaubt, und die IT-Abteilung, die wissen möchte, was nach außen geht</span>

**Wie es funktioniert.** AroundLink stellt einen **MCP-Server** (Model Context Protocol) bereit, den
offenen Standard, der einen KI-Assistenten mit einer Datenquelle verbindet. Ihr Assistent liest dort
Ihre Daten **nur lesend**, mit dem persönlichen Schlüssel der Person, die die Frage stellt.
Über diesen Zugangsweg wird niemals etwas geschrieben.

## Den eigenen Assistenten anbinden

Unter **Einstellungen ▸ Connectors ▸ MCP** geht jede Person so vor:

1. **den eigenen Schlüssel erstellen** — er beginnt mit `alk_mcp_`, gilt **6 Monate** und wird nur
   bei seiner Erstellung vollständig angezeigt;
2. **den eigenen Assistenten wählen** (Claude, ChatGPT, Mistral): Der Bildschirm zeigt die genauen Schritte,
   mit dem Link zur Connector-Seite des Assistenten;
3. **die erste Frage stellen**, zum Beispiel « Give me an overview of my partners and
   agreements. »

| Assistent | Anzugebende Adresse | Wohin der Schlüssel kommt |
|---|---|---|
| Claude, Mistral | `https://api.aroundlink.com/mcp` | Header `Authorization: Bearer alk_mcp_…` |
| ChatGPT | `https://api.aroundlink.com/mcp/k/alk_mcp_…` | in die Adresse selbst |
| Claude Code | `claude mcp add --transport http aroundlink https://api.aroundlink.com/mcp --header "Authorization: Bearer alk_mcp_…"` | in den Befehl |

!!! warning "Ein Schlüssel pro Person, für sich behalten"
    Der Schlüssel handelt im Namen der Person, die ihn erstellt hat. Ein Connector, der für eine ganze
    Claude-Organisation oder einen ganzen Mistral-Bereich hinzugefügt wird, würde **Ihren** Schlüssel für alle
    Mitglieder senden. Die ChatGPT-Adresse enthält den Schlüssel: Behandeln Sie sie wie ein Passwort. Falls er
    offengelegt worden sein könnte, erzeugen Sie den Schlüssel neu: Der alte funktioniert sofort nicht mehr.

Auf Seiten des Assistenten hängen benutzerdefinierte Connectoren vom Tarif ab: Ein kostenpflichtiger ChatGPT-Plan
ist erforderlich, und bei einem Plan Claude Team oder Enterprise kann nur eine Inhaberin oder ein Inhaber sie
hinzufügen.

## Was der Assistent erhält und was er niemals erhält

| Erhält | Erhält niemals |
|---|---|
| Partner: Name, Land, Zone, Stadt, Status aktiv, vor Studierenden verborgen | Keinen Namen, Vornamen, keine E-Mail, Adresse oder Kennung von Studierenden |
| Abkommen: Typ, Status, Anfangsjahr, Endjahr, Laufzeit | Den Atlas mondial, in keiner Form |
| Geplante Plätze: Jahr, Zeitraum, Studienniveau, Richtung, Anzahl | Die Kontakte der Partner |
| Zahlen über Studierende, nie eine Person: angenommene Mobilitäten, entsandte und aufgenommene, nach Jahr, Zeitraum, Niveau, Partner. 1 oder 2 werden als « weniger als 3 » angezeigt, mit einem Link zur Liste in AroundLink | Die Beträge der kostenpflichtigen Mobilitäten |
| Ihre Einstellungen: Zeiträume, Studienniveaus, Campus | Unterzeichnende, interne Notizen, Bedingungen, Klauseln und PDFs |

Diese Tabelle ist die, die der Bildschirm **Einstellungen ▸ Connectors ▸ MCP** anzeigt.

## Die Werkzeuge

| Werkzeug | Was es beantwortet |
|---|---|
| `mes_parametres` | das laufende und das folgende Studienjahr, die verwendeten Status, Zeiträume, Jahrgänge, Campus und Zonen: Der Assistent ruft es als Erstes auf |
| `resume_etablissement` | die Gesamtübersicht: aktive, inaktive, verborgene Partner und das Netzwerk Zone für Zone |
| `chercher_partenaire` | Partner nach Name, Stadt oder Land, mit Filtern |
| `vue_partenaire` | die Akte eines Partners: Status, geplante Plätze pro Jahr, Abkommen |
| `lister_accords` | die validierten Abkommen, gefiltert nach Familie, Status, Jahr, Zone, Land |
| `accords_a_echeance` | die in einem bestimmten Jahr zu verlängernden Abkommen oder die bereits abgelaufenen, aber noch aktiven |
| `prevu_vs_realise` | pro Partner: geplante Plätze, angenommene und entsandte Studierende, aufgenommene Studierende |
| `flux` | die Mobilitäten nach Land, Zone, Zeitraum oder Jahrgang, über höchstens fünf Jahre |
| `qualite_donnees` | 11 Prüfungen vor einer Kampagne, von der blockierendsten zur am wenigsten blockierenden |
| `guide_import` | wie man Daten importiert oder aktualisiert |
| `aide_produit` | wie man etwas in AroundLink erledigt, auf Grundlage dieser Dokumentation |

Die Listen sind in Seiten unterteilt: Der Assistent sieht, wenn eine Antwort abgeschnitten ist, und fordert die
Fortsetzung an.

## Vollständiges Beispiel

Was ein Assistent tut, von Hand auf der Demo-Hochschule durchgespielt.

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

*Echte Antwort, gekürzt: Der Server liefert denselben Inhalt außerdem als Text,
in `content`, für Assistenten, die nur diesen lesen.*

## Das Aufrufprotokoll

**Einstellungen ▸ Connectors ▸ MCP ▸ Usage journal** zeigt, wer in Ihrer Hochschule den
Assistenten befragt hat, mit welchem Werkzeug, wann und mit welchem Ergebnis. **Was die KI erhalten hat,
wird niemals gespeichert.**

## Fehler

| Code | Antwort | Was zu tun ist |
|---|---|---|
| `401` | `{"error":"MCP key missing."}` | der Assistent sendet den Schlüssel nicht: den Schritt « Add your key » überprüfen |
| `401` | `{"error":"Invalid or expired MCP key."}` | Schlüssel falsch, neu erzeugt oder älter als 6 Monate: einen neuen erstellen |
| `401` | `{"error":"This account no longer has the MCP permission."}` | die Rolle des Kontos erlaubt den Assistenten nicht mehr: mit einer Administratorin oder einem Administrator klären |
| `429` | Header `Retry-After: 60` | zu viele Aufrufe: eine Minute warten |

Ein fehlerhaftes Argument bricht das Gespräch nicht ab: Das Werkzeug antwortet mit einer lesbaren Meldung,
die der Assistent selbst korrigiert, zum Beispiel « Argument inconnu « recherche ». Arguments
acceptés : nom, zone, pays, page, filtre. »

## Grenzen

- **Nur lesend**, ausschließlich für Ihre Hochschule.
- **60 Aufrufe pro Minute** und Schlüssel.
- **20 abgelehnte Schlüssel pro Minute** von derselben IP-Adresse: Darüber hinaus wird die Adresse
  eine Minute lang gedrosselt.
- **Ein Schlüssel pro Person**: Ein neu erstellter ersetzt den vorherigen.
- **Konto und Rechte werden bei jedem Aufruf erneut geprüft**: Ein deaktiviertes Konto oder eine
  eingeschränkte Rolle beendet den Zugriff ab dem nächsten Aufruf.
