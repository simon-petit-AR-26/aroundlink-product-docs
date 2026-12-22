# Microsoft-Anmeldung

Ihre Nutzenden — Personal wie Studierende — können sich bei AroundLink mit ihrem
**Microsoft-Konto** anmelden, dienstlich oder privat, ohne ein weiteres Passwort zu behalten.

**Im Regelfall gibt es nichts zu konfigurieren.** Jede Person verbindet
ihr Konto selbst, mit zwei Klicks, aus ihrem Profil heraus.

## Der Regelfall: Jede Person verbindet ihr Konto

**Wofür es da ist.** Sich mit einem Klick anmelden, ohne Passwort, ohne Gang zur eigenen
IT-Abteilung und ohne Gang zu uns.

**Für wen.** <span class="al-audience">alle Nutzenden von AroundLink</span>

**Wie es funktioniert.** In drei Schritten.

1. Die Person meldet sich bei AroundLink **mit ihrem Passwort** an, wie gewohnt.
2. Aus ihrem Profil heraus verbindet **Link my Microsoft account** ihr Konto — dienstlich oder
   privat. Microsoft zeigt dabei stets seine Kontoauswahl.
3. Von da an führt die Schaltfläche **Sign in with Microsoft** auf der Anmeldeseite direkt
   hinein.

**Unlink Microsoft account** löst das Konto wieder, sofern ein anderer Zugangsweg
erhalten bleibt: ein nutzbares Passwort oder ein verbundenes Google-Konto. Wenn Ihre Hochschule
Microsoft vorschreibt, ist die Schaltfläche ausgegraut: « You need your Microsoft account to sign in. »

!!! warning "Eine identische E-Mail-Adresse genügt nie"
    Die Anmeldung erkennt **das verbundene Microsoft-Konto**, nicht die Adresse, die es trägt.
    Wer mit einem Microsoft-Konto käme, das dieselbe E-Mail-Adresse trägt wie eine
    Ihrer nutzenden Personen, käme nicht hinein: Er sähe « This Microsoft account is not linked to
    any AroundLink account. Sign in with your password, then link it from your profile. »

    Genau das erlaubt es, die Microsoft-Anmeldung allen zu öffnen, ohne vorab etwas zu prüfen.

**Die Meldungen, die Ihre Nutzenden sehen können:**

| Meldung | Was sie bedeutet |
|---|---|
| *This Microsoft account is not linked to any AroundLink account…* | Man muss sich zuerst per Passwort anmelden und sein Konto verbinden |
| *This Microsoft account is already linked to another AroundLink account.* | Das Microsoft-Konto kann nur einer einzigen AroundLink-Identität dienen |
| *This email domain is not allowed to sign in with Microsoft.* | Die Adresse gehört zu keiner der zugelassenen Domains der Hochschule |
| *Your Microsoft account could not be matched to your AroundLink account…* | Die automatische Verknüpfung hat das Konto nicht gefunden: Ihre Administration muss prüfen, dass es existiert |
| *This account signs in with Microsoft — there is no password to set.* | Ihre Hochschule hat die Anmeldung per Passwort entfernt (strenger Modus) |

**Anwendungsfall.**
> Eine Koordinatorin hat genug davon, sich ein weiteres Passwort zu merken. Sie meldet sich an, öffnet
> ihr Profil, verbindet ihr Hochschulkonto und meldet sich von diesem Tag an mit einem Klick an — ohne
> irgendjemanden um irgendetwas gebeten zu haben.

## Der Fall des erzwungenen SSO

**Wofür es da ist.** Alle Ihre Nutzenden automatisch mit ihrem Microsoft-Konto verbinden —
und, wenn Sie wollen, Microsoft zum **einzigen Zugangsweg** machen: keine Passwörter
mehr zu verwalten, und Abgänge werden in Ihrem Verzeichnis behandelt, nicht bei uns.

**Für wen.** <span class="al-audience">IT-Abteilung</span>

**Wie es funktioniert.** Das ist der einzige Fall, der einen Austausch mit unserem Team erfordert. Zwei
getrennte Einstellungen, die wir für Sie aktivieren:

| Einstellung | Wirkung |
|---|---|
| **Aktivierung** | Ihre Nutzenden müssen nichts verbinden: Die Verknüpfung erfolgt **bei ihrer ersten Anmeldung**, anhand der Anmeldekennung ihres Microsoft-Kontos. |
| **Strenger Modus** | Entfernt die Anmeldung per Passwort: Ihr Verzeichnis wird der einzige Zugangsweg. |

Siehe auch [Die Einstellungen, je Hochschule](sso.md#die-einstellungen-je-hochschule).

### Was wir von Ihnen brauchen

| | Was | Wo Sie es finden |
|---|---|---|
| **1** | Ihre Microsoft-**Mandantenkennung** — oder Ihren primären Domainnamen | Microsoft-Entra-Portal ▸ Übersicht ▸ Mandanten-ID |
| **2** | Die Liste Ihrer zugelassenen **E-Mail-Domains** | Nur Sie kennen sie |
| **3** | Wenn Ihr Mandant es verlangt, die **Administratorzustimmung** | Wir senden Ihnen einen Link: Eine Administration Ihres Mandanten erteilt sie einmalig, auf der Seite von Microsoft |

### Was wir anschließend tun

Wir hinterlegen Ihre Konfiguration und aktivieren sie. Von da an wird jede Person Ihrer
Hochschule, die mit einer Adresse aus einer zugelassenen Domain kommt, bei ihrer ersten Anmeldung mit ihrem
AroundLink-Konto verbunden.

!!! danger "Die zugelassenen Domains sind nicht optional"
    Eine aktivierte Konfiguration **muss** mindestens eine Domain angeben. Ohne Domain wird niemand
    bei der ersten Anmeldung verbunden — und zusammen mit dem strengen Modus, der das Passwort
    entfernt, wären Ihre Nutzenden ausgesperrt. Die Plattform verweigert daher eine
    aktivierte Konfiguration ohne Domain.

!!! warning "Die Konten müssen vorher bestehen"
    Das Single Sign-On prüft, **wer Sie sind**. Es entscheidet nicht, dass Sie das
    Recht haben, hineinzukommen. Wer in AroundLink noch nicht existiert, wird abgewiesen, auch
    mit einem vollkommen gültigen Microsoft-Konto. Legen Sie Ihre Konten an oder importieren Sie sie, bevor Sie
    aktivieren.

**Anwendungsfall.**
> Die Universität schreibt ihr Verzeichnis für alle ihre Werkzeuge vor. Ihre IT-Abteilung übermittelt uns ihre
> Mandantenkennung und ihre zwei Domains. Wir aktivieren. Die zweihundert bereits in
> AroundLink angelegten Konten verbinden sich im Zuge der ersten Anmeldungen von selbst; sobald die ersten
> Anmeldungen geprüft sind, wird der strenge Modus aktiviert.

## Was wir aus Ihrem Verzeichnis lesen

| | |
| --- | --- |
| **Gelesene Daten** | Name, E-Mail-Adresse, Kennung des Microsoft-Kontos |
| **Nicht angeforderte Daten** | Postfach, Dateien, Kalender, Verzeichnis, Gruppen, Zugehörigkeiten |
| **Passwörter** | laufen nie über AroundLink |
| **Bei Ihnen zu registrierende Anwendung** | keine |
| **Geltungsbereich** | Personal der Hochschule **und** Studierende |
