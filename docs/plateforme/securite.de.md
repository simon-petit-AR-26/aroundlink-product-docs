# Sicherheit & Daten

!!! info "An wen sich diese Seite richtet"
    **Technische** Seite für **IT-Leitungen / IT-Sicherheitsbeauftragte**, die AroundLink bewerten. Sie beschreibt die
    Sicherheitsmaßnahmen **auf Produktebene**. Sie enthält bewusst keine
    Konfigurationsdetails, keine Geheimnisse und nichts Ausnutzbares. Eine ausführlichere
    Sicherheitsdokumentation kann auf Anfrage in einem geeigneten Rahmen bereitgestellt werden.

## Authentifizierung

- **Single Sign-On mit Microsoft und Google (OpenID Connect)** — die Nutzenden
  melden sich mit ihrem bestehenden Hochschulkonto an; das Single Sign-On
  kann je Hochschule **erzwungen** werden, mit **zugelassenen E-Mail-Domains**.
  Anbindungsverfahren, angeforderte Berechtigungen und durchgeführte Kontrollen:
  [Single Sign-On (IT-Abteilung)](sso.md).
- **Anmeldung per Passwort** (wenn SSO nicht erzwungen ist) — Passwörter werden
  **gehasht** (nie im Klartext gespeichert), **mindestens 12 Zeichen**, **Prüfung der
  Stärke** bei der Anlage, und **Zurücksetzen** über einen einmalig und zeitlich begrenzt
  gültigen Link. Eine Passwortänderung **benachrichtigt die Kontoinhaberin oder den Kontoinhaber** und **beendet deren
  Sitzungen auf allen Geräten**.
- **Sitzungsdauer** — eine Sitzung dauert höchstens sechs Stunden und reicht nie von einem
  Tag in den nächsten; sie bricht nicht wegen Inaktivität ab, damit keine laufende
  Eingabe verloren geht. Ein deaktiviertes Konto wird mit der nächsten Anfrage gesperrt.
- **Durchsatzbegrenzung** (*rate limiting*) bei Anmelde- und
  Zurücksetzversuchen, um Brute-Force-Angriffe zu bremsen.

## Autorisierung & Datentrennung

- **Trennung zwischen den Hochschulen** — jede Anfrage wird automatisch auf
  die Daten der Hochschule der angemeldeten Person beschränkt; eine Hochschule sieht
  nie die Daten einer anderen.
- **Rollen & Berechtigungen (RBAC)** — vier Stufen (keine / einsehen / vorbereiten /
  entscheiden) für jede Rubrik und jede Funktion, sowie ein Geltungsbereich je Rolle,
  **serverseitig durchgesetzt** (das Ausblenden des Menüs genügt nicht: der direkte Zugriff wird
  ebenfalls blockiert). Siehe den [Überblick](plateforme.md).
- **Zugehörigkeitsprüfungen** bei Objekten, die über eine Kennung erreichbar sind,
  ergänzend zur Datentrennung, um den Zugriff auf fremde Ressourcen zu verhindern.

## API & Netz

- **Anwendungs-API** — **API-Schlüssel**, die gegen ein signiertes, kurzlebiges
  **JWT-Token** eingetauscht werden. Ein **Integrationsschlüssel** gehört der Hochschule und hat nur die
  Rechte seiner Rolle; ein widerrufener Schlüssel erhält kein Token mehr, und das bereits erhaltene
  läuft binnen einer Stunde ab.
- **EWP-Netz** — jeder eingehende und ausgehende Austausch wird **signiert und geprüft**
  (HTTP-Signaturen mit RSA, EWP-Standard); der Aufrufende wird über seinen bei der EWP Registry
  hinterlegten öffentlichen Schlüssel identifiziert, was den Datenzugriff bestimmt.

## Datenschutz

- **Verschlüsselung bei der Übertragung** — die Anwendung läuft hinter **HTTPS**
  (vertrauenswürdige Proxys konfiguriert).
- **Nicht aufzählbare Kennungen** — sensible Objekte (Zuteilungen, Agreements,
  Studierendendateien …) werden über **UUID** referenziert.
- **CSRF-Schutz** bei Formularen und sensiblen Aktionen.
- **Sperrung bestätigter Dokumente** — ein bestätigter Nachweis kann auf Seiten der
  studierenden Person nicht mehr verändert oder gelöscht werden.
- **Datenminimierung** — es werden nur die für den Mobilitätsprozess nötigen Daten
  erhoben; die personenbezogenen Daten der Studierenden (Identität, Kontaktdaten, Noten)
  werden ausschließlich in diesem Rahmen verarbeitet.

## Überwachung & Kontinuität

- **Überwachung der Anwendungsfehler** (Sentry), um Vorfälle zu erkennen und zu
  diagnostizieren.
- **Datenbanksicherungen** auf Anfrage, mit **Aufbewahrung** und
  Download, aus der Administrationskonsole.
- **Protokollierung & Historie** — die wichtigen Entscheidungen (Bestätigungen von Dokumenten,
  Änderungen an Abkommen, Nominierungsentscheidungen) behalten eine mit Zeitstempel versehene Historie
  samt Urheber, fünf Jahre lang aufbewahrt und von der Hochschule einsehbar unter **Settings ▸
  History**.

## Konformität & Hosting

- AroundLink fügt sich in den Rahmen **Erasmus+ / EWP** ein, den europäischen Standard
  für Interoperabilität in der Mobilität.
- Die **Produktion wird in Frankreich bei OVHcloud betrieben** — ein französischer Hoster,
  dem französischen und europäischen Recht unterworfen. Die personenbezogenen Daten der Studierenden
  verlassen die Europäische Union nicht, im Einklang mit der **DSGVO**.

!!! note
    Diese Seite ist ein Überblick. Für einen Sicherheitsfragebogen, ein Audit oder
    vertragliche Präzisierungen wenden Sie sich an das AroundLink-Team.
