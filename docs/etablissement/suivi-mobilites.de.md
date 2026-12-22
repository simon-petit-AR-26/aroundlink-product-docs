# Mobilitätsverfolgung

Sobald der [Workflow](parcours.md) angeschlossen ist, beantwortet die Verfolgung genau die
Frage, die man sich beim Öffnen einer Akte stellt: **Wo steht diese studierende Person, und
habe ich etwas zu tun?**

Dieselbe Verfolgung dient in beide Richtungen — für die Studierenden, die Sie entsenden, und
für die, die Sie aufnehmen — mit denselben Wörtern, denselben Ansichten und denselben Filtern.

## Die drei Phasen einer Mobilität

**Wofür es da ist.** Die Akten nach der Zeit ordnen statt nach den Schritten. Jemanden, der
noch nicht abgereist ist, steuert man anders als jemanden, der zurück ist.

**Für wen.** <span class="al-audience">das gesamte Mobilitätsteam</span>

**Wie es funktioniert.** Jeder Schritt eines Workflows gibt seine Phase an, und die Phase
einer Akte ist **die erste, die noch nicht abgeschlossen ist**. Sie wird also nicht erklärt,
sondern aus der tatsächlich geleisteten Arbeit abgeleitet.

| Phase | Auf einer Akte zu lesen | Was sie umfasst |
|---|---|---|
| **Before the mobility** | *Not departed* | alles vor der Abreise: Nachweise, Learning Agreement, Versicherung |
| **During the mobility** | *On site* | der Aufenthalt: bestätigte Ankunft, Kurse, Betreuung vor Ort |
| **After the mobility** | *Returned* | die Rückkehr: Abreisebestätigung, Notenspiegel, Erfahrungsbericht |
| **Closed** | *Closed* | die Akte ist abgeschlossen |

!!! info "Eine Phase wird abgeleitet, nicht eingetragen"
    Sie verschieben eine studierende Person nicht von Hand von einer Phase in die nächste.
    Bringen Sie die Schritte voran — oder lassen Sie die Spiegelungen sich abhaken — und die
    Phase folgt. Eine abgeschlossene Akte sagt es auch ohne Abschlussdatum.

## Zwei Ansichten derselben Verfolgung

**Wofür es da ist.** Die Tabelle zum Abarbeiten, das Kanban zum Vorausschauen.

**Wie es funktioniert.** Beide Ansichten teilen sich dieselbe Werkzeugleiste: Suche,
Sortierung, Filter, Spaltenauswahl, gespeicherte Ansichten und Export.

Die **Tabelle** reiht die Akten als Zeilen auf, mit dem Fortschritt in Zahlen, dem laufenden
Schritt und der Angabe, wer an der Reihe ist. Neun optionale Spalten lassen sich hinzufügen
und sortieren: **Destination**, **City**, **Country**, **Region**, **Period**, **Level**,
**Field of study**, **Agreement**, **Workflow**.

Das **Kanban** zeigt eine Spalte je Phase und eine Karte je studierende Person. Jede Spalte
scrollt für sich, ihr Titel bleibt sichtbar, und die Anzeige im Kopf nennt, wie viele Akten
den Schritt **passiert** haben — Spiegelungen eingeschlossen. Sie wählen bis zu dreizehn
Angaben, die auf den Karten erscheinen sollen, und die ganze Karte führt zur Akte.

Die Suche im Kanban **schlägt Filter vor, während Sie tippen**: Destination, City, Country,
Region, Period, Level, Field of study, Agreement, Phase.

![Die Verfolgung in der Tabellenansicht](../assets/screenshots/suivi-mobilite-tableau.png)

*Die Tabellenansicht: der Fortschritt, die Phase, was von wem erwartet wird, und die Spalte Reminder.*

![Die Verfolgung im Kanban](../assets/screenshots/suivi-mobilite-kanban.png)

*Das Kanban: eine Spalte je Phase, eine Karte je studierende Person, und unter jeder Karte die noch fehlenden Dokumente.*

!!! tip "Der Export übernimmt, was Sie vor Augen haben"
    Die Schaltfläche **Export what is on screen** übernimmt Ihre Filter, Ihre angezeigten
    Spalten und Ihre Sortierung. Sie steht in beiden Ansichten und in beiden Richtungen zur
    Verfügung.

## Wo Sie sie finden

**Wie es funktioniert.** Die Verfolgung erscheint an vier Stellen, und es ist immer derselbe
Bildschirm:

- **Outgoing ▸ Mobility**, wo Ihre Kampagnen aufgelistet sind, dann **der Reiter Mobility
  einer Kampagne** — alle Outgoings dieser Kampagne. Wenn kein Workflow angeschlossen ist,
  sagt der Reiter, was fehlt, und bietet an, ihn gleich dort anzuschließen;
- **Incoming ▸ Mobility**, wo Ihre Aufnahmesessions aufgelistet sind, dann **eine Session** —
  alle Incomings dieser Session;
- **der Reiter Mobility einer Studierendenakte** — ein Block je Mobilität: Wer zweimal
  ausgereist ist, hat zwei Akten, jede mit ihren Daten und ihrem Fortschritt;
- **das Dashboard**, das die Zusammenfassung nach Phase liefert.

![Die Liste Outgoing ▸ Mobility](../assets/screenshots/mobilites-sortantes.png)

*Outgoing ▸ Mobility: eine Zeile je Kampagne, mit ihrem Workflow, ihrem Jahr und ihren verfolgten Studierenden.*

Der Kopf einer Mobilität liest sich immer gleich: **wo**, **was**, **wann** — der Partner mit
seinem Logo, die Abkommensfamilie, der Zeitraum. Und die Brotkrumennavigation reicht bis zur
geöffneten Session hinunter.

## Was fehlt, und erinnern

**Wofür es da ist.** Auf einen Blick sehen, wer noch was schuldet, und es einfordern, ohne den
Bildschirm zu wechseln.

**Wie es funktioniert.** Im Kanban listet jede Karte die **noch fehlenden Dokumente** ihrer
Phase auf — nicht eingereicht oder abgelehnt —, mit der Kennzeichnung **Overdue**, wenn die
Frist des Schritts verstrichen ist. Ein bestätigter Schritt schuldet nichts mehr, was auch
immer eingereicht wurde. In der Tabellenansicht nennt die Spalte **Reminder** die Anzahl der
fälligen Dokumente.

Erinnert wird auf drei Arten: über die Glocke einer Karte (beim Überfahren), über die Glocke
einer Spalte für alle ihre Studierenden oder über die der Spalte **Reminder**. Das Fenster
bietet nur die noch fehlenden Dokumente an, die der Phase bereits angehakt: Haken Sie ab, was
Sie nicht anfordern wollen, dann **Send the reminder**.

![Das Erinnerungsfenster einer Spalte](../assets/screenshots/suivi-mobilite-relance.png)

*Eine ganze Spalte erinnern: Die Nachweise der Phase sind angehakt, die der anderen Phasen werden darunter angeboten.*

!!! warning "Eine kürzliche Erinnerung blockiert nichts"
    Wenn einzelne Studierende in den letzten zwei Tagen bereits erinnert wurden, weist das
    Fenster vor dem Versand darauf hin — sie erhalten diese Erinnerung dennoch.

Erinnerungen gehen auch an Ihre **Incomings** — die Ihrer eigenen Aufnahmesessions, nie die
einer anderen Hochschule.

**Anwendungsfall.**
> Ende September zeigt die Spalte « During the mobility » sechs Studierende ohne
> Ankunftsbestätigung. Ein Klick auf die Glocke der Spalte, der Nachweis ist schon angehakt:
> Alle sechs werden erinnert.


## Die Zeitleiste der Mobilität

**Wofür es da ist.** Eine Mobilität in der Zeit lesen, nicht als Liste: vom ersten Wunsch bis
zum Abschluss.

**Wie es funktioniert.** Die Zeitleiste trägt echte Daten und unterscheidet ihre beiden
Quellen — was aus der Kampagne kommt und was aus dem Workflow. Sie geht nicht in der Zeit
zurück, und der laufende Tag gilt nicht als vergangen. Die Kampagnendaten erscheinen dort auch
dann, wenn die studierende Person keinen einzigen Wunsch eingereicht hat.

Das ist auch, was der [Kalender](agenda.md) einer studierenden Person anzeigt: die datierte
Zeitleiste ihrer Mobilität, geordnet nach **überfällig**, **bevorstehend** und **vergangen**.

## Wer an der Reihe ist

**Wie es funktioniert.** In jeder Zeile und auf jeder Karte sagt **Waiting on**, bei wem der
Ball liegt: bei der studierenden Person, bei Ihnen oder bei niemandem, wenn der Schritt eine
Spiegelung ist. Ein Schritt, den nichts blockiert, ist **fällig**, nicht wartend — die
Unterscheidung erspart die Suche nach einer Blockade, die es nicht gibt.

Die Verknüpfungen führen direkt zum genannten Objekt: Der Name einer studierenden Person
öffnet ihre Akte, der Name eines Workflows öffnet seine Werkstatt, das Symbol eines
Notenspiegels öffnet den Eingabebildschirm.

**Anwendungsfall.**
> Ende September öffnet die Koordinatorin den Reiter Mobility der Kampagne. Das Kanban zeigt
> vier Akten noch als *Not departed*, obwohl die Kurse begonnen haben. Sie filtert auf
> **Waiting on: Sie**, sieht drei Learning Agreements, die auf ihre Unterschrift warten,
> bearbeitet sie, und die drei Karten wechseln von selbst zu *On site*.
