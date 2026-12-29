# Plattform & Sicherheit

AroundLink ist eine **mandantenfähige SaaS-Plattform für mehrere Hochschulen**. Diese Seite
beschreibt das übergreifende Modell: die Trennung der Daten, die Kontotypen, die Verwaltung der
Rechte, die Anmeldung und die kommerziellen Angebote. Wie jeder einzelne Bildschirm im Detail
funktioniert, steht in den jeweiligen Modulen — hier wird der Rahmen gesetzt.

## Datentrennung (mehrere Hochschulen)

**Wofür es da ist.** Jede Kundenhochschule sieht nur ihre eigenen Daten —
Studierende, Partner, Abkommen, Kampagnen, Aussendungen, Ansichten. Die Daten einer
Hochschule sind für eine andere nie sichtbar. Das ist die grundlegende
Vertrauensgarantie der Plattform.

**Für wen.** <span class="al-audience">Alle Nutzenden des Hochschulbereichs</span>

**Wie es funktioniert.** Wenn eine Koordination angemeldet ist, beschränkt die Plattform
automatisch alles, was sie einsieht, auf ihre eigene Hochschule. Die tatsächlich
geteilten Daten (wie das weltweite Verzeichnis [Atlas](../atlas/atlas.md)) werden
getrennt behandelt und klar als solche gekennzeichnet.

**Anwendungsfall.**
> Zwei Kundenuniversitäten nutzen AroundLink am selben Tag; keine kann die
> Studierenden, Abkommen oder Stipendien der anderen sehen.

## Was Sie über einen Partner schreiben, gehört Ihnen

**Wofür es da ist.** Unterscheiden, was eine Partnerhochschule beschreibt, von dem, was
**Sie** als Kunde über sie festgehalten haben. Zwei Hochschulen können
mit demselben Partner arbeiten, ohne je die Notizen der anderen zu sehen.

**Für wen.** <span class="al-audience">IO-Verantwortliche / Koordination</span>

**Wie es funktioniert.** Die Inhalte, die Sie zu einem Partner eintragen, tragen
die Marke Ihrer Hochschule und verlassen Ihr Haus nicht:

- die **für Ihre Studierenden bestimmten Informationen** über diesen Partner (Ressourcen,
  Links, häufige Fragen);
- der **Kurskatalog**, den Sie für ihn pflegen;
- die **Sprachnachweise**, die Sie als Anforderung festlegen;
- die **Dateien**, die Sie in seinem Profil ablegen und die ihren Urheber festhalten.

Ein anderer Kunde, der mit demselben Partner arbeitet, pflegt seine eigene Fassung dieser
Inhalte, ohne Überschneidung.

**Anwendungsfall.**
> Zwei französische Hochschulen entsenden Studierende an dieselbe spanische Universität.
> Jede pflegt dort ihren Kurskatalog und ihre Hinweise, ohne je
> die der anderen zu sehen.

!!! info "Die Identität gehört der Hochschule"
    Name, Land, Stadt und offizielle Kennungen eines Partners sind
    **nur durch diese Hochschule
    selbst** änderbar, aus deren eigenem Bereich heraus: Diese Identität ist eindeutig und dient allen —
    Suche, Atlas, ROR-Zuordnung, EWP-Austausch. Was Sie in seinem
    Profil steuern, ist **Ihre eigene Schicht** — das, was Sie über ihn wissen: Ihr interner Code,
    Ihre Tags, die Website und die Akkreditierungen, die Sie von ihm kennen, seine Campus und
    deren Adressen, Ihre Kontakte bei ihm. Sie wird nur von Ihrer Hochschule gesehen.

    Die offiziellen Kennungen — ROR, Erasmus-Code, EWP-Kennung, SCHAC — sind
    von niemandem änderbar: Sie sind maßgeblich.

## Kontotypen

**Wofür es da ist.** Drei Nutzerprofile bestehen nebeneinander, jedes mit seinem Bereich
und seinen Rechten, damit jeder Beteiligte nur das sieht, was ihn betrifft.

**Für wen.** <span class="al-audience">IO-Koordination · studierende Person · Partner</span>

**Wie es funktioniert.** Man unterscheidet:

- die **IO-Koordination** (Mobilitätsverantwortliche), die im Hochschulbereich
  arbeitet;
- die **studierende Person**, die ihren [persönlichen Bereich](../etudiant/decouverte-candidature.md) nutzt;
- den **Partner** — einen Kontakt einer Partnerhochschule. Er erhält seinen Zugang, wenn
  Sie ihm eine studierende Person nominieren: Er landet in **seinem eigenen Bereich**, wo er nur
  die Studierenden findet, die Sie ihm schicken, und Ihr Profil, nie den Rest Ihres Bereichs.

**Anwendungsfall.**
> Eine Hochschule nominiert drei Studierende bei einem Partner. Dessen Erasmus-Verantwortliche erhält die
> Nachricht, öffnet ihren Zugang und sieht die drei Akten ein — ohne irgendetwas anderes zu sehen.


## Rollen & Berechtigungen des Teams (RBAC)

**Wofür es da ist.** Innerhalb einer Hochschule legt man maßgeschneiderte Teamrollen fest
und regelt Rubrik für Rubrik, was jede Rolle tun darf. Ein großes International Office
delegiert so, ohne allen alles zu öffnen.

**Für wen.** <span class="al-audience">IO-Koordination (Administration der Hochschule)</span>

**Wie es funktioniert.** Eine Rolle sagt, **auf wen** sie sich bezieht — Fachbereiche, Outgoings oder
Incomings, Campus, Jahrgänge — und dann, **was sie tun darf**, Rubrik für Rubrik des Menüs,
mit vier Stufen: **Keine**, **Einsehen**, **Vorbereiten** (die Akte kommt bei Ihnen voran),
**Entscheiden** (es verlässt das Werkzeug: bestätigen, senden, exportieren). Eine Kategorie zu
regeln genügt, alles darin folgt; bei Bedarf verfeinert man Abschnitt für Abschnitt. Wer kein
Recht hat, sieht den Menüeintrag nicht und kann ihn auch nicht über eine direkte
Adresse erreichen. Die Einzelheiten stehen in [Einstellungen & Team](../etablissement/parametres.md#rollen-berechtigungen).

**Anwendungsfall.**
> Die Verantwortliche legt eine Rolle « Zuständig für Incomings » an: nur Incomings, Campus Lyon,
> « Entscheiden » bei den Dokumenten, « Einsehen » bei den Abkommen, « Keine » beim Stipendium.


## Anmeldung & Single Sign-On (SSO)

**Wofür es da ist.** Ihr Personal und Ihre Studierenden melden sich mit dem Konto an, das sie
schon haben — Microsoft oder Google — statt mit einem weiteren Passwort. Ihre
Hochschule kann es auch vorschreiben.

**Für wen.** <span class="al-audience">Personal und Studierende der Hochschule</span>

**Wie es funktioniert.** Der Anmeldebildschirm bietet allen dauerhaft das
Passwort und die Schaltflächen **Sign in with Microsoft** und **Sign in with Google** an. Jede
nutzende Person **verknüpft ihr Konto selbst** aus ihrem Profil heraus, einmalig, und meldet sich
dann damit an. Die Anmeldung per Passwort bietet ein Zurücksetzen per Link.

**Anwendungsfall.**
> Eine Koordinatorin verknüpft ihr dienstliches Microsoft-Konto aus ihrem Profil heraus. Am
> nächsten Tag klickt sie auf « Sign in with Microsoft » und kommt ohne Passwort hinein.

!!! info "Sie sind IT-Abteilung?"
    Protokoll, angeforderte Berechtigungen, erzwungene Authentifizierung, Sicherheitskontrollen:
    **[Single Sign-On (IT-Abteilung)](sso.md)**.


## Anwendungszugang (API-Schlüssel & EWP-Netz)

**Wofür es da ist.** Maschinenzugänge, getrennt von der Anmeldung einer Person, verbinden
AroundLink mit Ihren eigenen Systemen und authentifizieren die Austausche mit den Universitäten des
[EWP](../ewp/ewp.md)-Netzes.

**Für wen.** <span class="al-audience">IT-Abteilung / Integrationen · Systeme der Partnerhochschulen</span>

**Wie es funktioniert.** Zwei Arten von Schlüsseln, unter **Settings ▸ Connectors ▸ API**:

| Schlüssel | Wem er gehört | Wofür |
|---|---|---|
| **Integrationsschlüssel** | der **Hochschule**, nicht einer Person — er überdauert den Weggang derjenigen Person, die ihn angelegt hat | ein System, das allein läuft, etwa Ihre Campus-Management-Software; er hat nur die Rechte seiner Rolle |
| **Persönlicher Schlüssel** | **einer Person** | eine punktuelle Nutzung; er handelt mit allen Rechten dieser Person |

Ein Schlüssel wird **nur einmal** angezeigt, bei seiner Erstellung: Kopieren Sie ihn sofort. Jede
Zeile zeigt das Datum der letzten Nutzung — ein altes Datum weist auf eine stillgelegte Integration hin.
Einen Schlüssel zu ersetzen oder zu widerrufen trennt den alten sofort ab. Das EWP-Netz hat seine eigene,
davon getrennte Authentifizierung.

Die API ist im OpenAPI-Format dokumentiert:
[api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs); für das EWP-Netz
siehe die [API-Referenz](../ewp/reference-api.md).
Die vollständige Anleitung für Ihre IT-Abteilung — API-Schlüssel erhalten, erster Aufruf, Fehler, Grenzen — finden Sie unter [API & Integrationen (IT)](../api/index.md).


## Kontextbezogene Hilfe

**Wofür es da ist.** Jedem Bildschirm seine Bedienungsanleitung geben, ohne die Seite zu
verlassen oder in einer getrennten Dokumentation zu suchen.

**Für wen.** <span class="al-audience">alle angemeldeten Nutzenden</span>

**Wie es funktioniert.** Eine Schaltfläche « ? » steht oben rechts auf jeder
Seite. Sie öffnet ein Panel, das erklärt, was Sie hier tun können, auf Französisch
und auf Englisch, manchmal mit einem kurzen Video. Das Panel schließt sich, sobald
Sie die Seite wechseln: Was Sie lesen, passt immer zum Bildschirm vor Ihnen.

Jeder Text endet mit einem Link zur Terminbuchung: Reicht die Erklärung nicht
aus, buchen Sie einen Termin von fünfzehn Minuten mit dem AroundLink-Team.

**Anwendungsfall.**
> Ein neues Teammitglied öffnet den Bildschirm der Platzverteilung, klickt
> auf « ? », versteht die Logik des Rasters und trägt ein, ohne fragen zu müssen.

## Marketplace für Dienste

**Wofür es da ist.** Ein Katalog von Diensten Dritter (Versicherung, Unterkunft, Bank …),
die man den Studierenden zeigen kann, hochschulweise aktivierbar.
Ein Bereich mit Mehrwert, der nur dort erscheint, wo er aktiviert ist.

**Für wen.** <span class="al-audience">Studierende (einsehend) · AroundLink (Kuratierung)</span>

**Wie es funktioniert.** Der Katalog der Anbieter und Angebote wird von
AroundLink gepflegt; ein Schalter je Hochschule entscheidet, ob die Marketplace
den Studierenden dieser Hochschule erscheint. Ist sie aktiv, sehen die Studierenden die
Angebote in ihrem [Bereich Services](../etudiant/pendant-apres-mobilite.md), nach
Kategorie geordnet und als Favorit markierbar. Eine Hochschule kann einzelne
Angebote ausschließen, die sie ihren Studierenden nicht vorschlagen möchte. Es
geht um Anzeige + Affiliation (Links und Gutscheincodes zum Anbieter): Keine
Zahlung läuft über AroundLink, die studierende Person schließt auf der Website des Partners ab.

**Anwendungsfall.**
> AroundLink fügt ein Angebot « Studentische Krankenversicherung — ab 9 €/Monat » hinzu; es
> erscheint den Studierenden der Hochschulen, die die Marketplace aktiviert haben.
