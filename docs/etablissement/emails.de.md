# E-Mails &amp; Konnektoren

Der Austausch mit Ihren Partnern lebt in Ihrem Postfach, und die Akte des Studierenden lebt
in AroundLink. Die **abgelegten E-Mails** bringen beides zusammen: Eine Nachricht, die mit
einem Kontakt ausgetauscht wurde, findet sich in seinem Profil wieder, ohne dass sie jemand
abtippen müsste.

!!! info "Wo das geschieht"
    **Settings ▸ Connectors** versammelt die drei Anbindungen: **Email**, **Calendar** und
    **API**. Die abgelegten Nachrichten liest man danach in den Profilen — Partner, Kontakt,
    Studierende.

## E-Mails ablegen, ohne Outlook zu verlassen

**Wofür es da ist.** Sechs Monate später wiederfinden, was einem Partner gesagt wurde — ohne
im Postfach einer Kollegin zu suchen, die im Urlaub ist.

**Für wen.** <span class="al-audience">das gesamte Mobilitätsteam</span>

**Wie es funktioniert.** Ein **Outlook-Add-in** legt die E-Mails, die Sie mit Ihren Kontakten
austauschen, im richtigen Profil ab — direkt aus Ihrem Postfach. Eine Nachricht wird nur
abgelegt, wenn sie **authentifiziert** ist und wenn sie einen **in AroundLink vorhandenen
Kontakt** betrifft. Das Fenster nennt Ihnen jetzt **die Profile**, in denen die Nachricht
abgelegt wurde — die Person und ihre Einrichtung — statt eines bloßen „abgelegt".

Eine Nachricht, die mit einer Person ausgetauscht wurde, die noch nicht in Ihren Kontakten
steht, **zwingt Sie nicht mehr aus dem Postfach**: Das Fenster bietet an, **den Kontakt an Ort
und Stelle anzulegen**. Sie geben Vor- und Nachnamen an; das Add-in erkennt die Einrichtung an
der Domain der Adresse und schlägt sie vor, und Sie können eine andere suchen. Der Kontakt wird
bei diesem Partner angelegt, und die bereits mit dieser Adresse ausgetauschten Nachrichten
finden sich in seinem Profil ein.

Zwei Sicherungen. Steht die Adresse schon unter Ihren Kontakten, **zeigt Ihnen das Add-in das
bestehende Profil**, statt ein zweites anzulegen. Und eine Adresse, die einer **Kollegin oder
einem Kollegen Ihrer eigenen Einrichtung** gehört, wird abgelehnt: Daraus einen Partnerkontakt
zu machen, würde nichts Reales abbilden und die Geschichte der Beziehung verwischen.

Wenn Sie diese Personen lieber auf einmal bearbeiten, listet die Seite
[Kontakte](contacts.md#die-personen-die-ihnen-geschrieben-haben) sie weiterhin auf — eine
wartende Nachricht bleibt dort höchstens zwölf Monate.

Die Installation erfolgt in sechs Schritten, die direkt auf der Seite stehen — Microsoft
erlaubt das Hinzufügen eines Add-ins nur über eine tief vergrabene Seite der eigenen Website,
und die zweite Hälfte der Anleitung (wohin in Outlook zu klicken ist, sobald das Add-in
installiert ist) steht in keiner Microsoft-Dokumentation. Jeder heikle Schritt trägt sein
Bildschirmfoto.

1. die Datei des Add-ins herunterladen — eine einzige Datei, bis Schritt 3 aufzubewahren;
2. seine Outlook-Add-ins öffnen, linke Spalte, **My add-ins**;
3. unter **Custom add-ins** auf **Add a custom add-in**, dann **Add from file**;
4. eine E-Mail öffnen, dann die Schaltfläche **Apps** in der Leiste der Nachricht;
5. **AroundLink for Outlook** in der Liste wählen;
6. das Fenster anheften, damit es von einer Nachricht zur nächsten geöffnet bleibt.

!!! tip "Ohne das Add-in: die Adresse in Kopie"
    Wenn das Add-in keine Option ist, setzen Sie die **Adresse Ihrer Hochschule** in Kopie,
    wenn Sie einem Kontakt schreiben: Die Nachricht landet in seinem Profil. Sie lässt sich
    per Schaltfläche von der Seite Connectors kopieren. Das ist ein Rückfall, nicht die
    Lösung: Man muss bei jeder Nachricht daran denken, und genau dafür gibt es das Add-in.

## Den Austausch in einem Profil lesen

**Wofür es da ist.** Die Geschichte einer Beziehung dort sehen, wo man arbeitet.

**Wie es funktioniert.** Die abgelegten Nachrichten erscheinen **unverändert auf drei
Bildschirmen**: im Profil eines Partners, Reiter **Relationship ▸ All emails** (die Summe der
E-Mails seiner Kontakte), im Profil eines Kontakts und in der Akte eines Studierenden,
Reiter **Emails**.

- eine **Karte pro Nachricht**, immer nur eine geöffnet;
- die Richtung des Austauschs ist gekennzeichnet — empfangen oder gesendet;
- die **Namen sind Links**, wenn die Person bei Ihnen erfasst ist; eine unbekannte Adresse
  bleibt Text, was der Wahrheit entspricht;
- die Anhänge lassen sich von der Karte herunterladen;
- **Reply** und **Forward** öffnen Ihr Postfach mit der zitierten Nachricht.

In der Akte eines Studierenden werden die E-Mails seinen Adressen zugeordnet — der der
Hochschule und der privaten. Die Liste ist dort **schreibgeschützt**: Eine Nachricht wird
über das Profil des Kontakts verwaltet, der sie trägt.

In den Kontaktlisten gibt eine Spalte **Last contact** das Datum des letzten Austauschs an.

!!! warning "Hier wird nichts gelöscht"
    Die E-Mail-Bildschirme tragen keine zerstörende Geste. Eine versehentlich abgelegte
    Nachricht wird auf Verwaltungsseite behandelt, nicht aus einem Profil heraus — eine
    Beziehungsgeschichte, die ein Klick leeren könnte, wäre keine Geschichte.

## Der Kalender und die API

**Wie es funktioniert.** Die beiden anderen Anbindungen leben am selben Ort.

- **Calendar** — Ihren AroundLink-[Kalender](agenda.md) in Outlook, Google Kalender oder
  Apple Kalender lesen. Der hier kopierte Link trägt Ihren gesamten Kalender (der von der Seite Agenda kann Ihre Filter übernehmen) und geht **nur in eine Richtung**: Ihr
  Kalender liest, er ändert nichts.
- **API** — Ihre eigenen Systeme AroundLink-Daten lesen und schreiben lassen. Diese
  Anbindung richtet sich an die IT-Abteilung Ihrer Hochschule: Ein **Integrationsschlüssel**
  gehört der Hochschule und hat nur die Rechte seiner Rolle, ein **persönlicher Schlüssel**
  handelt mit allen Ihren — siehe [Einstellungen](parametres.md#connectors-e-mail-kalender-api).

**Anwendungsfall.**
> Die Verantwortliche schreibt ihrer Kollegin in Bologna, um die Semestertermine abzustimmen.
> Das AroundLink-Fenster ist in ihrem Outlook angeheftet: Die Nachricht wird im Profil des
> Kontakts abgelegt. Drei Monate später öffnet ihre Kollegin das Profil des Partners, liest
> den Austausch und antwortet von der Karte aus, ohne im eigenen Postfach zu suchen.
