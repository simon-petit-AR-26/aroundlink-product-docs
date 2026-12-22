# Architektur & Technologien

!!! info "An wen sich diese Seite richtet"
    **Technische** Seite für **IT-Teams / IT-Abteilungen** (Integration, Due
    Diligence, Betrieb). Sie beschreibt die Technologien, aus denen AroundLink besteht,
    auf Produktebene — ohne Konfiguration und ohne Geheimnisse.

## Überblick

AroundLink ist eine **mandantenfähige Webanwendung für mehrere Hochschulen (SaaS)** aus zwei
**getrennten** Teilen:

- eine Web-**Oberfläche** — das, was Ihre Nutzenden unter `app.aroundlink.com` sehen;
- eine **JSON-API** — der Anwendungskern, der alle Fachregeln trägt und den
  die Oberfläche für jeden Bildschirm abfragt.

Die Oberfläche spricht nur über die API mit der Datenbank. Die Austausche des europäischen
Netzes *Erasmus Without Paper* laufen über dieselbe API, und Ihre eigenen Systeme
können sie nutzen — siehe [E-Mails & Konnektoren](../etablissement/emails.md).

## Die Oberfläche (Front)

| Technologie | Zweck |
| --- | --- |
| **Next.js 16** / **React 19** | Webanwendung, in **TypeScript**. |
| **Tailwind CSS** | Gestaltung, hauseigenes Designsystem. |
| **TanStack Query** | Austausch mit der API, Zwischenspeicherung der angezeigten Daten. |
| **Recharts** | Diagramme der Dashboards und der Statistiken. |
| **Leaflet** | Karten der Partner und des [Atlas](../atlas/atlas.md). |

Die Tabellen, Filter und gespeicherten Ansichten sind intern entwickelt, ohne
fremde Grid-Bibliothek.

## Der Anwendungskern (Back)

| Technologie | Zweck |
| --- | --- |
| **PHP 8.3+** / **Symfony 7** | Anwendungskern: Sicherheit, Fachregeln, Validierung. |
| **API Platform** | Bereitstellung und Dokumentation der API. |
| **Doctrine ORM** | Datenzugriff und Schema-Migrationen. |
| **Symfony Messenger** | **Asynchrone** Verarbeitung (E-Mails, Benachrichtigungen, EWP-Synchronisierungen). |
| **JWT** | Authentifizierung der Oberfläche gegenüber der API: zustandslos, ohne serverseitige Session. |

## Datenbank

- **PostgreSQL 16**. Das Schema wird über **Migrationen** versioniert, die sich
  von einer Umgebung zur anderen reproduzieren lassen.
- Die öffentlichen Kennungen sensibler Objekte sind **UUID** — nicht erratbar,
  nicht aufzählbar — statt fortlaufender Ganzzahlen.

## Dokumente und E-Mails

Die **E-Mails** und die **PDF-Dokumente** (Bescheinigungen, Learning Agreements, Notenspiegel,
Vorlagen) werden serverseitig aus Vorlagen erzeugt. Dort, und nur dort,
dient die Vorlagen-Engine **Twig** noch: Die alte Oberfläche, die sie gerendert hat,
ist in der Produktion abgeschaltet.

## Integrationen & Dienste

| Dienst | Nutzung |
| --- | --- |
| **Mailjet** | Versand der E-Mails. |
| **Gotenberg** / **mPDF** | Erzeugung der PDF-Dokumente. |
| **Sentry** | Überwachung der Fehler, auf Seiten der Oberfläche wie der API. |
| **EWP Registry** | Spiegel des Katalogs des EWP-Netzes (Hochschulen, Schlüssel, API-Versionen). |
| **ROR-Register** | Referenzidentität der Hochschulen des [Atlas](../atlas/atlas.md). |

## Ausführung & Bereitstellung

- **FrankenPHP** (auf Caddy beruhender Anwendungsserver) im **Worker-Modus**: Der Kern
  bleibt zwischen den Anfragen im Speicher geladen.
- **Docker**-Images; beim Start wartet die Anwendung auf die Datenbank und wendet dann die
  Migrationen an.
- Die **Produktion wird in Frankreich bei OVHcloud betrieben**.
- Läuft **hinter einem HTTPS-Proxy**.

## Asynchrone Verarbeitung

Was die Nutzenden nicht warten lassen darf — Versand von E-Mails, Benachrichtigungen,
EWP-Synchronisierungen, geplante Erinnerungen, Schließen der Kampagnen zur festgelegten Stunde —
läuft über **Symfony Messenger** und geplante Aufgaben, die im Hintergrund verarbeitet werden.

## API

- **Die AroundLink-API** ist im Format **OpenAPI** dokumentiert und online einsehbar:
  [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs).
- **Die EWP-API** (Netz *Erasmus Without Paper*) — Zugangspunkte, Richtungen und Versionen
  in der [API-Referenz](../ewp/reference-api.md).
