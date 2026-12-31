---
questions:
  - Wie öffne ich den Zugang einer studierenden Person?
  - Wie beantworte ich den Aufruf eines Partners?
  - Wie sende ich eine Nachricht an eine Auswahl von Studierenden?
---
# Ausgehende Studierende

Die Studierenden, die Sie in die Mobilität entsenden. Die, die Sie aufnehmen, haben
[ihre eigene Liste](etudiants-entrants.md), und jede Person hat [ihr Dossier](fiche-etudiant.md).

## Ausgehende Studierende

**Wofür es da ist.** Sämtliche Studierenden Ihrer Hochschule wiederfinden, die in die
Mobilität gehen, verfolgen, wo jede Person steht, und auf mehrere von ihnen zugleich
einwirken.

**Für wen.** <span class="al-audience">IO-Verantwortliche / Koordination</span>

**Wie es funktioniert.** Jede Zeile ist eine studierende Person. Die Liste lässt sich nach
all ihren Spalten sortieren und filtern — Niveau, Campus, Jahr, Kampagnen, Tags, Zugangsstatus.
Fast alle Filter nehmen **mehrere Werte zugleich** an — zwei Staatsangehörigkeiten,
drei Jahrgänge, zwei Nominierungszustände — und bieten einen Wert « leer », um
wiederzufinden, was nicht ausgefüllt ist. Zwei Spalten sagen, wo das Konto steht:
**Access** — ist die Einladung hinausgegangen — und **Connected** — hat die Person sie genutzt.

Indem Sie mehrere Studierende auswählen, öffnen Sie ihnen die Zugänge, setzen oder entfernen
Tags, senden eine E-Mail, eine interne Nachricht oder eine Erinnerung — in einem einzigen
Vorgang. **Select all N** erweitert die Auswahl auf alles, was die Filter behalten,
über die angezeigte Seite hinaus. Die Liste lässt sich aus einer Tabellenkalkulation importieren und dorthin exportieren.

**Mobility status** zeigt **eine Markierung je Kampagne**, die jüngste zuerst: Kampagne,
Status, Zeitraum, Destination, Art des Abkommens — jedes Element, sobald es bekannt ist. Eine
Mobilität außerhalb einer Kampagne hat ihre Markierung « No campaign »; eine graue Markierung ist eine Mobilität,
die nicht zustande kommt (abgelehnter Wunsch, Rücktritt, abgelehnte Nominierung). Ein Klick öffnet die Mobilität
im Dossier der studierenden Person.

Der Filter der Spalte kreuzt **Status**, **Campaign**, **Period**, **Destination** und
**Agreement type**, und alle Kriterien müssen **auf derselben Markierung** zutreffen: « Kampagne
A + Accepted » findet keine studierende Person, die in einer anderen Kampagne angenommen wurde.

![Liste der ausgehenden Studierenden mit der Leiste für Sammelaktionen](../assets/screenshots/etudiants-sortants.png)

*Ihre ausgehenden Studierenden. Die obere Leiste erscheint, sobald eine Auswahl getroffen ist, und bündelt die Aktionen, die auf das ganze Paket anwendbar sind. Klicken Sie auf das Bild, um es zu vergrößern.*

**Anwendungsfall.**
> Der Koordinator filtert auf den Master-Jahrgang, wählt die 40 betroffenen Studierenden
> aus und öffnet ihnen auf einmal den Zugang zur Plattform.

!!! note "Eine studierende Person nominieren"
    Die Nominierung bei einem Partner geht nicht von dieser Liste aus: Sie erfolgt
    aus der [Kampagne](campagnes.md) heraus, sobald die Person einer Destination
    zugeteilt ist.

## Den Erasmus+-Mobilitätsbericht ausgeben

**Wofür es da ist.** Mit einem Handgriff die Tabelle erzeugen, die die Agentur zu Ihren
Mobilitäten erwartet: eine Zeile pro Mobilität, mit den Codes und den Laufzeiten, statt sie
von Hand zusammenzustellen.

**Für wen.** <span class="al-audience">IO-Verantwortliche / Koordination</span>

**Wie es funktioniert.** Unter **Import / Export** liefert der Eintrag
**Erasmus+ mobility report** eine Arbeitsmappe mit **einer Zeile pro angenommener Mobilität** —
eine studierende Person, die zweimal hinausgegangen ist, zählt zwei Zeilen. Die Spalten liegen
fest, in der erwarteten Reihenfolge: Richtung, Name, Vorname, Partnerhochschule und ihr Land,
**Erasmus-Code** des Partners, Abkommensart, Mobilitätsart (Studium oder Praktikum),
**EQF-Niveau**, **ISCED-Code**, Anfangs- und Enddatum sowie die **Dauer in Monaten**,
berechnet auf Monate zu dreißig Tagen.

Der Export folgt Ihrem Bildschirm: **die angehakten Zeilen**, wenn Sie welche angehakt haben,
sonst **alle Studierenden, die Ihre Filter sehen lassen**. Der Filter **Jahr** gilt also als
Jahresauswahl; ohne ihn gehen alle Jahre hinaus.

Denselben Eintrag gibt es auf der Liste der [eingehenden
Studierenden](etudiants-entrants.md): Die Richtungsspalte unterscheidet die beiden.

![Das Menü Import / Export, geöffnet auf *Erasmus+ mobility report*](../assets/screenshots/etudiants-export-erasmus.png)

*Das Menü **Import / Export**, geöffnet auf *Erasmus+ mobility report*: Die Beschreibung unter dem Eintrag nennt den Inhalt der Arbeitsmappe.*

!!! note "Ein fehlendes Datum bleibt eine leere Zelle"
    Die Daten stammen zuerst aus den **bestätigten** Ankünften und Abreisen, dann aus den
    Daten der Lernvereinbarung, dann aus dem Referenzfenster des Zeitraums. Gibt es nichts
    davon, bleibt die Zelle **leer**: niemals ein erfundenes Datum, das die Dauer und den
    Bericht verfälschen würde.

**Anwendungsfall.**
> Für den Jahresabschlussbericht filtert die Verantwortliche auf das Studienjahr, gibt die
> Arbeitsmappe aus und muss nur noch die wenigen Zeilen prüfen, bei denen Daten fehlen.

## Auf die Aufrufe Ihrer Partner antworten

**Wofür es da ist.** Wenn ein Partner Sie mit einem Aufruf um Ihre Nominierungen bittet, geschieht alles
auf einer einzigen Seite — Schluss mit Studierendenlisten per E-Mail.

**Für wen.** <span class="al-audience">IO-Verantwortliche / Koordination</span>

**Wie es funktioniert.** **Outgoing ▸ Calls** listet die erhaltenen Aufrufe; eine Markierung zählt
die, die noch auf Ihre Antwort warten. Die Seite eines Aufrufs erinnert an seine Zeiträume, seine
Frist und das betroffene Abkommen, dann stellen Sie Ihre Liste in **Students you nominate** zusammen:
Ziehen Sie Ihre Studierenden hinein, fügen Sie sie einzeln mit **Add a student** hinzu, oder legen Sie eine Datei
mit **Import a list** ab. **Send N nominations** sendet alles an den Partner.

Ihre Liste ändert sich nach dem Versand? Korrigieren Sie sie und klicken Sie **Update your nominations**: Der
Partner sieht genau dasselbe wie Sie. Und wenn Sie in diesem Jahr niemanden entsenden,
sagt **No nomination this year** es ihm sauber — seine Erinnerungen hören auf.

Wenn Sie aus einer [Kampagne](campagnes.md) heraus nominieren, bietet Ihnen das Fenster an, auf einen
laufenden Aufruf zu antworten oder **außerhalb eines Aufrufs** zu nominieren: Die Nominierung kommt dann im
richtigen Dossier beim Partner eingeordnet an.

![Die Seite zur Antwort auf einen Nominierungsaufruf](../assets/screenshots/appels-repondre.png)

*Der Aufruf eines Partners: seine Erwartungen links, Ihre Liste der zu nominierenden Studierenden, und der Versand mit einem Klick.*

**Anwendungsfall.**
> Ein spanischer Partner bittet um seine Nominierungen für den Herbst. Die Koordinatorin zieht
> ihre vier zugeteilten Studierenden hinein, fügt eine fünfte Person von Hand hinzu und sendet — der
> Partner ist binnen einer Minute informiert.
