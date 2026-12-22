# Single Sign-On (IT-Abteilung)

!!! info "An wen sich diese Seite richtet"
    Diese Seite ist **technisch**: Sie richtet sich an **IT-Abteilungen und
    Infrastrukturteams**, die wissen wollen, wie sich ihre Nutzenden bei
    AroundLink anmelden. Zum fachlichen Nutzen siehe die Seite
    [Überblick](plateforme.md).

Die Nutzenden von AroundLink — Personal der International Offices wie auch
Studierende — können sich mit dem **Konto ihrer Hochschule** anmelden, ohne ein
zusätzliches Passwort anzulegen oder zu verwalten.

Die Anbindung wird **je Hochschule** konfiguriert. Jede wählt ihren Modus:
nur Single Sign-On, oder Single Sign-On und Passwort
parallel für die Dauer des Übergangs.

## Identitätsanbieter

| Anbieter | Stand | Leitfaden |
| --- | --- | --- |
| **Microsoft Entra ID** (Azure AD) | ✅ Verfügbar | [Anbindungsleitfaden](sso-microsoft.md) |
| **Shibboleth / SAML 2.0** (RENATER, eduGAIN, SWITCHaai …) | 🗺️ Roadmap | — |
| **Google** (Workspace oder privates Konto) | ✅ Verfügbar | siehe unten |

### Mit Google anmelden

**Zu tun ist: nichts, auf Seiten der IT-Abteilung.** Jede nutzende Person **verknüpft ihr
Google-Konto selbst** — Workspace oder privat — aus ihrem Profil heraus und meldet sich dann damit an. Es gibt
weder eine Mandantenkennung zu liefern noch eine Administratorzustimmung zu erteilen.

**Die Anmeldung erfolgt über die verknüpfte Identität**, nie über die Adresse allein: Eine Adresse,
die einem Ihrer Konten ähnelt, öffnet nichts, solange die Verknüpfung nicht von
der Person selbst vorgenommen wurde.

!!! warning "Bei erzwungenem Single Sign-On"
    Wenn Ihre Hochschule das Single Sign-On erzwingt, erfolgt die Verknüpfung
    bei der ersten Anmeldung automatisch — **aber nur, wenn die Workspace-Domain des
    Kontos zu Ihren zugelassenen Domains gehört**. Ein **privates** Google-Konto, das auf eine
    Adresse Ihrer Hochschule angelegt wurde, wird abgelehnt.

!!! note "Roadmap"
    Die hochschulische Identitätsföderation (Shibboleth / SAML, RENATER, eduGAIN) steht auf
    unserer Roadmap, bislang ohne angekündigtes Datum.

    Wenn sich Ihre Hochschule auf einem dieser Wege authentifiziert, sagen Sie es uns:
    Die Anfragen der Hochschulen bestimmen die Reihenfolge, in der wir sie
    freischalten. Bis dahin bleibt die Anmeldung per Passwort verfügbar, mit
    Zurücksetzen über einen einmalig gültigen Link — siehe
    [Sicherheit &amp; Daten](securite.md).

![Anmeldebildschirm mit Single Sign-On](../assets/screenshots/connexion.png)

*Der Anmeldebildschirm: das Passwort, und die Anmeldung über ein Microsoft- oder Google-Konto, allen dauerhaft angeboten. Es gibt keine Kontoanlage — die Zugänge werden vom International Office eröffnet.*

## Was für alle Anbieter gilt

Die folgenden Punkte hängen nicht vom Protokoll ab. Sie gelten für Microsoft wie für
Google und werden für die Anbieter gelten, die wir noch hinzufügen.

### Die Konten müssen vorher bestehen

!!! danger "Die Voraussetzung, die am häufigsten zu spät entdeckt wird"
    Single Sign-On **verbindet** Konten, es **erstellt** sie nicht.
    Wer in AroundLink nicht vorhanden ist, wird abgewiesen, auch mit einem
    vollkommen gültigen Hochschulkonto.

Die Konten werden vorab von der Hochschule angelegt: Import der Liste der
Studierenden oder Anlage durch das International Office. Siehe
[Einstellungen &amp; Team](../etablissement/parametres.md).

Es gibt **keinerlei Verzeichnissynchronisierung** (kein SCIM) und **keine
Synchronisierung der Gruppen oder Rollen**: Die AroundLink-Rechte werden
in AroundLink vergeben.

### Der Anmeldeweg

Die Schaltflächen **« Mit Microsoft anmelden »** und **« Mit Google anmelden »** stehen auf der Startseite, für
alle und dauerhaft. Es gibt nichts zu suchen und nichts vorab zu melden.

Was danach geschieht, hängt von einer einzigen Sache ab: **Ist das Microsoft-Konto mit einem
AroundLink-Konto verbunden?**

1. **Ja** — die Person kommt hinein. Die Regeln Ihres Verzeichnisses greifen dabei
   (Passwort, zweiter Faktor, bedingter Zugriff): Sie gehören Ihnen, nicht uns.
2. **Nein** — der Zugang wird verweigert, mit der Erklärung: zuerst per Passwort
   anmelden, dann das Konto aus dem eigenen Profil heraus verbinden.

Die Erkennung stützt sich auf **das verbundene Konto**, nie auf die E-Mail-Adresse allein. Genau das
erlaubt es, die Microsoft-Anmeldung allen ohne vorherige Prüfung zu öffnen.

### Die Einstellungen, je Hochschule

Im Regelfall gibt es **keinerlei Einstellung**: Jede Person verbindet ihr Konto selbst. Die
folgenden Einstellungen betreffen nur die Hochschulen, die das Single Sign-On
**erzwingen** wollen.

| Einstellung | Wirkung |
| --- | --- |
| **Aktivierung** | Ihre Nutzenden werden bei ihrer ersten Anmeldung anhand ihrer Adresse automatisch verbunden. |
| **Strenger Modus** | Entfernt die Anmeldung per Passwort: Ihr Verzeichnis wird der einzige Zugangsweg. |
| **Zugelassene E-Mail-Domains** | Die Domains, deren Adressen diese automatische Verknüpfung auslösen. Ab der Aktivierung verpflichtend. |

!!! danger "Warum die Domains verpflichtend sind"
    Ohne angegebene Domain wird niemand bei der ersten Anmeldung verbunden. Zusammen mit dem strengen
    Modus, der das Passwort entfernt, wären Ihre Nutzenden ausgesperrt.
    Die Plattform verweigert daher eine Aktivierung ohne Domain.

!!! warning "Den strengen Modus nicht zuerst aktivieren"
    Der strenge Modus entfernt den Rückfall auf das Passwort. Aktivieren Sie ihn erst, nachdem Sie
    geprüft haben, dass mindestens ein Konto tatsächlich über das Single Sign-On hineinkommt.

### Abgänge und Zugänge

| Ereignis bei Ihnen | Wirkung in AroundLink |
| --- | --- |
| Hochschulkonto deaktiviert (Abgang) | Die Person kann sich sofort nicht mehr anmelden. |
| Authentifizierungsregeln geändert (MFA, Passwort) | Auf Seiten von AroundLink nichts zu tun: Diese Regeln gehören Ihnen. |
| Neuzugang | Das AroundLink-Konto muss vorab angelegt werden. |

### AroundLink-Administrationskonten

Die internen Konten des Herstellers laufen konstruktionsbedingt **nie** über das
Single Sign-On eines Kunden.

---

Siehe auch: [Microsoft Entra ID — Anbindungsleitfaden](sso-microsoft.md) ·
[Sicherheit &amp; Daten](securite.md) ·
[Überblick über die Plattform](plateforme.md)
