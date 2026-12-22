# Architettura e tecnologie

!!! info "A chi si rivolge questa pagina"
    Pagina **tecnica**, destinata ai **team IT** (integrazione, due
    diligence, esercizio). Descrive le tecnologie che compongono AroundLink,
    a livello di prodotto — senza configurazioni né segreti.

## Panoramica

AroundLink è un'applicazione **web multi-istituto (SaaS)** in due parti
**separate**:

- un'**interfaccia** web — ciò che i vostri utenti vedono su `app.aroundlink.com`;
- un'**API JSON** — il nucleo applicativo, che porta tutte le regole operative e che
  l'interfaccia interroga per ogni schermata.

L'interfaccia parla al database solo attraverso l'API. Gli scambi della rete
europea *Erasmus Without Paper* passano dalla stessa API, e i vostri sistemi
possono utilizzarla — vedere [E-mail e connettori](../etablissement/emails.md).

## L'interfaccia (front)

| Tecnologia | Ruolo |
| --- | --- |
| **Next.js 16** / **React 19** | Applicazione web, in **TypeScript**. |
| **Tailwind CSS** | Formattazione, design system interno. |
| **TanStack Query** | Scambi con l'API, memorizzazione in cache dei dati visualizzati. |
| **Recharts** | Grafici delle dashboard e delle statistiche. |
| **Leaflet** | Mappe dei partner e dell'[Atlas](../atlas/atlas.md). |

Le tabelle, i filtri e le viste salvate sono sviluppati internamente, senza
libreria di griglia di terze parti.

## Il nucleo applicativo (back)

| Tecnologia | Ruolo |
| --- | --- |
| **PHP 8.3+** / **Symfony 7** | Nucleo applicativo: sicurezza, regole operative, validazione. |
| **API Platform** | Esposizione e documentazione dell'API. |
| **Doctrine ORM** | Accesso ai dati e migrazioni di schema. |
| **Symfony Messenger** | Elaborazioni **asincrone** (e-mail, notifiche, sincronizzazioni EWP). |
| **JWT** | Autenticazione dell'interfaccia presso l'API: senza stato, senza sessione lato server. |

## Database

- **PostgreSQL 16**. Lo schema è versionato tramite **migrazioni**, riproducibili
  da un ambiente all'altro.
- Gli identificativi pubblici degli oggetti sensibili sono **UUID** — non indovinabili,
  non enumerabili — anziché interi sequenziali.

## Documenti ed e-mail

Le **e-mail** e i **documenti PDF** (attestati, contratti pedagogici, certificati,
modelli) sono prodotti lato server, a partire da template. È lì, e solo lì,
che il motore di template **Twig** serve ancora: la vecchia interfaccia che generava
è spenta in produzione.

## Integrazioni e servizi

| Servizio | Uso |
| --- | --- |
| **Mailjet** | Invio delle e-mail. |
| **Gotenberg** / **mPDF** | Generazione dei documenti PDF. |
| **Sentry** | Supervisione degli errori, sia lato interfaccia sia lato API. |
| **Registro EWP** | Mirror del catalogo della rete EWP (istituti, chiavi, versioni di API). |
| **Registro ROR** | Identità di riferimento degli istituti dell'[Atlas](../atlas/atlas.md). |

## Esecuzione e distribuzione

- **FrankenPHP** (server applicativo basato su Caddy) in **modalità worker**: il nucleo
  resta caricato in memoria tra una richiesta e l'altra.
- Immagini **Docker**; all'avvio, l'applicazione attende il database poi applica le
  migrazioni.
- La **produzione è ospitata in Francia, presso OVHcloud**.
- Funziona **dietro un proxy HTTPS**.

## Elaborazioni asincrone

Ciò che non deve far attendere l'utente — invio di e-mail, notifiche,
sincronizzazioni EWP, solleciti programmati, chiusura delle campagne all'ora stabilita —
passa da **Symfony Messenger** e da attività pianificate, elaborate in secondo piano.

## API

- **L'API AroundLink** è documentata in formato **OpenAPI**, consultabile online:
  [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs).
- **L'API EWP** (rete *Erasmus Without Paper*) — punti di accesso, direzioni e versioni
  nel [Riferimento delle API](../ewp/reference-api.md).
