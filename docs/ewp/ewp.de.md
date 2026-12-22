# EWP-Netz (Erasmus Without Paper)

EWP (Erasmus Without Paper) ist der europäische Interoperabilitätsstandard, der es
den International Offices erlaubt, ihre Mobilitätsdaten vollständig digital
auszutauschen, ohne Papier und ohne manuelle E-Mails. AroundLink verbindet
Ihre Hochschule mit diesem Netz: Ihre Hochschulabkommen, Learning
Agreements, Notenspiegel und Nominierungen laufen direkt von Software zu
Software mit Ihren Partnerhochschulen. Konkret heißt das: Ein bei Ihnen unterzeichnetes Abkommen
erscheint beim Partner, eine hier eingetragene Note geht an die Heimathochschule der
studierenden Person, und jede Änderung benachrichtigt die andere Seite automatisch.

!!! info "Sie sind IT-Abteilung / Integrator?"
    Diese Seite beschreibt den **Nutzen** jedes Bausteins. Die Liste der Endpoints,
    Methoden, API-Versionen und die Links zu den offiziellen EWP-Spezifikationen
    finden Sie in der [EWP-API-Referenz](reference-api.md).

## Discovery / Manifest

**Wofür es da ist.** Das Manifest ist die digitale Visitenkarte Ihrer
Hochschule im EWP-Netz. Es sagt allen Partnerhochschulen,
welche Dienste Sie anbieten und wie man Sie zuverlässig erreicht. Ohne das Manifest
kann Sie kein Partner entdecken und auch nichts mit Ihnen austauschen.

**Für wen.** <span class="al-audience">Partnerhochschule / Admin</span>

**Wie es funktioniert.** AroundLink veröffentlicht dieses Manifest für Ihre
Hochschule und hält es aktuell. Ein Partner (oder das zentrale Verzeichnis des Netzes) ruft es ab,
um zu erfahren, dass Sie Abkommen, Learning Agreements, Notenspiegel und
Nominierungen austauschen können, und baut dann eine Vertrauensbeziehung auf. Alles läuft
automatisch: Sie müssen nichts von Hand veröffentlichen.

**Anwendungsfall.**
> Eine spanische Universität fügt Sie als Partner hinzu; ihre Software liest Ihr
> Manifest und erkennt sofort, dass sie Ihnen ein digitales Abkommen senden kann.


## Echo

**Wofür es da ist.** Echo ist ein Verbindungstest: Er bestätigt, dass Ihre
Hochschule und ein Partner einander tatsächlich erreichen und sich gegenseitig
authentifizieren können. Es ist das Diagnosewerkzeug beim Anschluss eines neuen
Partners, bevor echte Daten fließen.

**Für wen.** <span class="al-audience">Partnerhochschule / Admin</span>

**Wie es funktioniert.** Ein Testaufruf gibt genau die gesendeten Informationen
zurück, zusammen mit der geprüften Identität des Aufrufenden. Eine korrekte Antwort
beweist, dass Verbindung und Vertrauen zwischen den beiden Hochschulen funktionieren.

**Anwendungsfall.**
> Beim Anschluss eines Partners sendet das Team einen Echo-Aufruf; eine erfolgreiche
> Antwort bestätigt, dass der Vertrauens-Handshake funktioniert.


## Institutions

**Wofür es da ist.** Dieser Baustein veröffentlicht die Grundidentität Ihrer Hochschule
(ihren offiziellen Namen) ausgehend von ihrer Kennung. Er erlaubt es den Partnern,
in ihren Bildschirmen einen lesbaren Namen statt eines technischen Codes anzuzeigen.

**Für wen.** <span class="al-audience">Partnerhochschule</span>

**Wie es funktioniert.** Ein Partner liefert eine oder mehrere
Hochschulkennungen und erhält die zugehörigen Namen zurück. Seine Oberflächen können
dann Ihre Abkommen und Mobilitäten mit einer menschenlesbaren Bezeichnung zeigen.

**Anwendungsfall.**
> Ein Partner zeigt « Institut Polytechnique des Sciences Avancées » neben einem
> eingehenden Abkommen an, statt der technischen Kennung der Hochschule.


## Factsheet (Hochschulsteckbrief)

Das Factsheet ist der praktische Steckbrief Ihrer Hochschule: Nominierungs- und
Bewerbungsfristen, Kontakte für Unterkunft / Visum / Versicherung, Barrierefreiheit, Fristen
für Entscheidung und Notenspiegel. AroundLink deckt drei ergänzende Anwendungen ab.

### Ihr Factsheet veröffentlichen

**Wofür es da ist.** Sie verbreiten Ihre praktischen Informationen im gesamten Netz, damit
die Partner ihre ausgehenden Studierenden informieren können, ohne Ihnen schreiben zu müssen.

**Für wen.** <span class="al-audience">Partnerhochschule</span>

**Wie es funktioniert.** Sobald ein Partner Ihren Steckbrief anfragt, erzeugt AroundLink ihn
aus den von Ihrem Dienst eingetragenen Informationen und gibt ihn in einem
netzkonformen Format zurück.

**Anwendungsfall.**
> Ein Partner ruft Ihr Factsheet ab und sieht Ihre Bewerbungsfristen,
> ohne eine E-Mail an das International Office schicken zu müssen.

### Ihr Factsheet bearbeiten

**Wofür es da ist.** Sie pflegen über ein einfaches Formular den Inhalt des
Steckbriefs, der an alle Ihre Partner verbreitet wird.

**Für wen.** <span class="al-audience">IO-Verantwortliche</span>

**Wie es funktioniert.** Über den eigens dafür vorgesehenen Bildschirm Ihres Bereichs füllen Sie
die Rubriken des Steckbriefs aus und halten sie aktuell. Falsch ausgefüllte Felder (zum Beispiel eine
Telefonnummer ohne Vorwahl) werden vor dem Speichern gemeldet.

**Anwendungsfall.**
> Die IO-Verantwortliche aktualisiert die Nominierungsfristen des Frühjahrssemesters;
> der neue Steckbrief steht den Partnern sofort zur Verfügung.

### Das Factsheet eines Partners abrufen

**Wofür es da ist.** Sie importieren auf Anfrage den praktischen Steckbrief eines Partners,
um seine Fristen und Kontakte direkt in AroundLink zu haben, statt sie
anderswo zu suchen.

**Für wen.** <span class="al-audience">IO-Verantwortliche</span>

**Wie es funktioniert.** Vom Profil einer Partnerhochschule aus holt eine
Synchronisierungsaktion deren Factsheet aus dem Netz und speichert es bei Ihnen. Die
Felder, die Sie von Hand gesperrt haben, werden nie überschrieben; stellt der
Partner keinen Steckbrief bereit, bleiben Ihre von Hand eingetragenen Daten erhalten.

**Anwendungsfall.**
> Vor einer Kampagne synchronisiert die IO-Verantwortliche das Factsheet eines Partners, um
> dessen Entscheidungsfristen direkt in der Akte des Abkommens anzuzeigen.


## IIA — Hochschulabkommen

Der Austausch von Hochschulabkommen (IIA) ist die Vorzeigefunktion: bilaterale
Erasmus+-Abkommen papierlos verhandeln, vergleichen und unterzeichnen, mit einer zwischen
beiden Hochschulen geteilten Fassung. Das entspricht den **Abkommen** in
AroundLink.

**Wofür es da ist.** Sie verwalten den gesamten Lebenszyklus eines Abkommens — Inhalt,
Mobilitätsbedingungen, Kontakte, Unterschriftsdaten — digital und
geteilt mit dem Partner. Schluss mit abweichenden PDF-Fassungen, die per E-Mail hin und her gehen:
Beide Seiten arbeiten an derselben Referenz.

**Für wen.** <span class="al-audience">IO-Verantwortliche / Partnerhochschule</span>

**Wie es funktioniert.** Der Partner kann die Abkommen auflisten und einsehen, die er
mit Ihnen teilt. Jede Hochschule genehmigt genau die Fassung, die sie vor
Augen hat; wenn beide genehmigt haben, ist das Abkommen in Kraft. Jede Änderung auf einer
Seite benachrichtigt automatisch die andere, die sich die frische Fassung holt.

**Anwendungsfall.**
> Sie passen die Zahl der Plätze eines Abkommens an; der Partner wird benachrichtigt, holt
> die neue Fassung, genehmigt sie, und das Abkommen wechselt auf beiden Seiten zu « in Kraft ».

### Änderungsbenachrichtigung (CNR) und Prüfung

**Wofür es da ist.** Wenn ein Partner ein Abkommen ändert, werden Sie benachrichtigt und
entscheiden Feld für Feld, was Sie annehmen, statt ein automatisches Überschreiben
hinzunehmen. Das ist der Schutz, der die Integrität Ihrer Daten wahrt.

**Für wen.** <span class="al-audience">IO-Verantwortliche</span>

**Wie es funktioniert.** Eine Änderungsbenachrichtigung löst den Abruf der
Fassung des Partners aus. AroundLink bereitet einen Vergleich nebeneinander vor und stellt den
Vorschlag zur Prüfung zurück (nie automatisch angewandt); die Koordination
wird per E-Mail informiert. Sie nimmt die gewünschten Felder an, das Abkommen geht dann
wieder in den Entwurf für eine erneute Genehmigung, oder sie lehnt ab, ohne ihre Daten anzurühren.

**Anwendungsfall.**
> Ein Partner ändert eine Unterrichtssprache; die Koordination sieht den
> Unterschied, nimmt nur diese eine Änderung an und lässt den Rest unverändert.


## OLA — Learning Agreements

Digitaler Austausch und Mitunterzeichnung der Learning Agreements (OLA) der Studierenden, die
Sie in die Mobilität entsenden. Siehe auch die Seite [Learning Agreement](../etablissement/fiche-etudiant.md#lernvereinbarung-learning-agreement-ola).

**Wofür es da ist.** Sie veröffentlichen die Learning Agreements Ihrer ausgehenden Studierenden
— belegte Kurse, bei der Rückkehr anerkannte Kurse, Unterschriften —, damit die
Gasthochschule sie prüft und online unterzeichnet. Der Bestätigungsweg hin und zurück verläuft ohne
Papier.

**Für wen.** <span class="al-audience">IO-Verantwortliche / Koordination / Partnerhochschule</span>

**Wie es funktioniert.** Die Gasthochschule kann die Agreements Ihrer Studierenden
auflisten und abrufen und sie dann genehmigen oder Änderungen verlangen. Bei der Genehmigung
wird ihre Unterschrift gespeichert; wenn beide Seiten unterzeichnet haben, ist das Agreement
bestätigt. Meldet der Partner eine Änderung auf seiner Seite, holt AroundLink
automatisch die aktuelle Fassung.

**Anwendungsfall.**
> Die Gasthochschule genehmigt das Learning Agreement einer studierenden Person online; der
> Status wechselt in AroundLink zu « bestätigt », und die Anerkennung ist angestoßen.


## Transcript (ToR — Notenspiegel)

Digitaler Versand der Notenspiegel der Studierenden, die Sie **aufnehmen**, an deren
Heimathochschule. Siehe auch [Transcript of Records](../etablissement/fiche-etudiant.md#notenspiegel-transcript-of-records).

**Wofür es da ist.** Sie übermitteln den offiziellen Notenspiegel (Kurse, Noten, ECTS-Credits,
bestanden / nicht bestanden) Ihrer eingehenden Studierenden, damit deren Heimathochschule
die Ergebnisse importiert und die Anerkennung ohne Papiernachweis erteilt.

**Für wen.** <span class="al-audience">Koordination / Partnerhochschule</span>

**Wie es funktioniert.** Die Heimathochschule kann die Notenspiegel ihrer Studierenden
auflisten und abrufen, die bei Ihnen studiert haben. Der Notenspiegel wird in einem normierten
europäischen Format übermittelt, bereit zum Import und zur automatischen Anerkennung.

**Anwendungsfall.**
> Nach den Prüfungen holt die Software des Partners den Notenspiegel ihrer studierenden Person
> und erkennt die erzielten Credits automatisch an.


## Nominierungen (ausgehende Mobilitäten)

Digitale Nominierung der Studierenden, die Sie zu einem Partner entsenden, und Empfang
seiner Entscheidung. Siehe auch [Zuteilung](../etablissement/campagnes.md).

**Wofür es da ist.** Sie übermitteln jede Nominierung einer ausgehenden studierenden Person (Identität,
Studienbereich, Niveau, zugehöriges Abkommen), damit die Gasthochschule
sie digital annimmt oder ablehnt, mit nachvollziehbarer Historie der Entscheidung.

**Für wen.** <span class="al-audience">IO-Verantwortliche / Partnerhochschule</span>

**Wie es funktioniert.** Die Gasthochschule kann die Nominierungen auflisten und einsehen,
die Sie ihr schicken, und sie dann genehmigen oder ablehnen. Die Entscheidung
kommt nach AroundLink zurück und aktualisiert den Status der studierenden Person, mit der Spur
der unterzeichnenden Person oder der Ablehnungsbegründung.

**Anwendungsfall.**
> Sie nominieren eine Studentin für Mailand; das Mailänder Büro genehmigt über das Netz, und der
> Status der Studentin wechselt in AroundLink zu « genehmigt », mit der unterzeichnenden Person.


## Technische Grundlagen

**Wofür es da ist.** Unter jedem Austausch liegen die Mechanismen, die sicherstellen,
dass die Daten beim richtigen Partner ankommen, unversehrt und aus zertifizierter Quelle. Sie
sind für die Nutzenden unsichtbar, aber für das Vertrauen im Netz unverzichtbar.

**Für wen.** <span class="al-audience">Admin</span>

**Wie es funktioniert.** Jede ausgetauschte Nachricht wird signiert und geprüft, sodass
jede Hochschule mit Sicherheit weiß, wer mit ihr spricht. Ein zentrales Verzeichnis des Netzes
erlaubt es, Adresse und Identität jedes Partners zu finden, bevor man ihm
irgendetwas übermittelt.

**Anwendungsfall.**
> Vor dem Versand eines Abkommens ruft AroundLink das Verzeichnis ab, um den
> Partner zu lokalisieren, und signiert die Nachricht, damit sie als authentisch angenommen wird.
