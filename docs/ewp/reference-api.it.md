# Riferimento delle API EWP (reparti IT / integratori)

!!! info "A chi si rivolge questa pagina"
    Questa pagina è **tecnica**: si rivolge ai **reparti IT, ai team di integrazione
    e ai partner** che collegano il proprio sistema ad AroundLink tramite la rete EWP.
    Per comprendere il valore operativo di ogni componente, vedere la pagina
    [Panoramica](ewp.md).

AroundLink implementa le API della rete **EWP (Erasmus Without Paper)** per scambiare
accordi, contratti pedagogici, certificati di voti e nomination con le
università partner, senza intervento manuale.

## Principi

- **Tutte le API in entrata** (un partner ci chiama) sono esposte sotto
  `‌/ewp/{hei-id}/…`, dove `{hei-id}` è l'identificativo HEI dell'istituto cliente
  AroundLink interessato.
- **Due direzioni**:
    - *In entrata* — il sistema del partner (o il Registro EWP) chiama AroundLink.
    - *In uscita* — AroundLink chiama il partner (recupero / notifica).
- **Autenticazione** — gli scambi sono firmati (HTTP Signature, meccanismo
  standard EWP lato client e server). Il chiamante è identificato dalla sua chiave
  pubblica dichiarata al Registro EWP; è questa identità a **isolare** i
  dati (un partner vede solo gli oggetti che lo riguardano).
- **Scoperta** — un partner trova l'istituto e i suoi servizi tramite il
  **manifest**; può verificare la connettività e l'autenticazione tramite
  **Echo** prima di qualsiasi scambio reale.
- **CNR** (*Change Notification Receiver*) — notifiche leggere « tale dato è
  cambiato, vieni a recuperarlo di nuovo »; mantengono sincronizzate le due copie.

## Come testare la connessione

Una chiamata **firmata** verso `‌/ewp/{hei-id}/echo` restituisce i parametri trasmessi e
l'identità HEI **autenticata** del chiamante. Un `200` con l'HEI corretto conferma che
il collegamento e la firma funzionano — il primo passo da compiere durante un
collegamento.

## Endpoint in entrata (partner → AroundLink)

Percorsi relativi a `‌/ewp/{hei-id}`.

### Scoperta e diagnostica

| Endpoint | Metodo | API (versione) | Ruolo |
| --- | --- | --- | --- |
| `/manifest.xml` | GET | Discovery v6 | Manifest: elenca le API implementate, le loro URL e versioni, il contatto e le chiavi pubbliche di firma. Punto di ingresso di ogni collegamento. |
| `/echo` | GET · POST | Echo v2 | Test di connettività e di autenticazione; restituisce il chiamante autenticato. |
| `/institutions` | GET · POST | Institutions v2 | Risolve uno o più identificativi HEI in nome di istituto (fino a 10). |
| `/factsheet` | GET · POST | Factsheet v1.2 | Serve la scheda pratica dell'istituto (scadenze, contatti alloggio/visto, termini). |

### IIA — accordi interistituzionali

| Endpoint | Metodo | API (versione) | Ruolo |
| --- | --- | --- | --- |
| `/iias/index` | GET · POST | IIAs v7 | Elenca gli identificativi di accordi condivisi con il chiamante (filtri: partner, anno, modificati da). |
| `/iias/get` | GET · POST | IIAs v7 | Contenuto completo di uno o più accordi (fino a 100), con l'hash di versione. |
| `/iias/approval` | GET · POST | iias-approval v2 | La nostra approvazione (id + hash della versione approvata) per gli accordi del chiamante. |
| `/iias/stats` | GET | IIAs v7 | Statistiche di approvazione (recuperabili, approvati da una parte / da entrambe…). |
| `/iia-cnr` | POST | iia-cnr v3 | Notifica: un accordo è cambiato presso il partner → lo recuperiamo di nuovo per revisione. |
| `/iia-approval-cnr` | POST | iia-approval-cnr v2 | Notifica: il partner ha approvato → recuperiamo di nuovo la sua approvazione. |

### OLA — contratti pedagogici (mobilità in uscita)

| Endpoint | Metodo | API (versione) | Ruolo |
| --- | --- | --- | --- |
| `/omobility-las/index` | GET · POST | omobility-las v1.2 | Elenca i contratti pedagogici dei nostri studenti uscenti per l'istituto ospitante chiamante. |
| `/omobility-las/get` | GET · POST | omobility-las v1.2 | Contenuto completo di un contratto (corsi, firme, proposte di modifica). Riservato all'istituto ospitante. |
| `/omobility-las/update` | POST | omobility-las v1.2 | L'istituto ospitante approva o chiede modifiche (firma / commento). |
| `/omobility-las/stats` | GET | omobility-las v1.2 | Contatori per anno (approvati / rifiutati / in attesa). |
| `/omobility-la-cnr` | POST | omobility-la-cnr v1 | Notifica: un contratto è cambiato lato partner → nuovo recupero. |

### ToR — certificati di voti (mobilità in entrata)

| Endpoint | Metodo | API (versione) | Ruolo |
| --- | --- | --- | --- |
| `/imobility-tors/index` | GET · POST | imobility-tors v1 | Elenca i certificati degli studenti entranti per l'istituto di origine chiamante. |
| `/imobility-tors/get` | GET · POST | imobility-tors v1 | Certificato ufficiale in formato **ELMO** (corsi, voti, ECTS). Riservato all'istituto di origine. |
| `/imobility-tors/stats` | GET | imobility-tor-stats v1 | Contatori di certificati per anno. |
| `/imobility-tor-cnr` | POST | imobility-tor-cnr v1 | Notifica: un certificato è cambiato → nuovo recupero. |

### Nomination (mobilità in uscita)

| Endpoint | Metodo | API (versione) | Ruolo |
| --- | --- | --- | --- |
| `/omobilities/index` | GET · POST | omobilities v3 | Elenca le nomination di studenti che inviamo all'istituto ospitante chiamante. |
| `/omobilities/get` | GET · POST | omobilities v3 | Dettaglio di una nomination (identità studente, campo ISCED-F, livello EQF, accordo collegato, stato). Riservato all'istituto ospitante. |
| `/omobilities/update` | POST | omobilities v3 | L'istituto ospitante accetta o rifiuta la nomination; la decisione torna in AroundLink. |
| `/omobility-cnr` | POST | omobility-cnr v1 | Notifica: una nomination è cambiata → nuovo recupero. |

## Chiamate in uscita (AroundLink → partner)

Attivate automaticamente da AroundLink (alla modifica di un oggetto, o alla ricezione
di una CNR). Utilizzano l'URL del servizio del partner, risolta tramite il Registro
EWP, e sono firmate con i nostri identificativi.

| Azione | Attivazione | Effetto |
| --- | --- | --- |
| Recuperare un accordo (IIA) | CNR ricevuta / sincronizzazione | Recupera la versione del partner e prepara una revisione. |
| Recuperare un'approvazione IIA | CNR di approvazione ricevuta | Aggiorna lo stato di approvazione del partner. |
| Notificare una modifica di IIA | Modifica di un accordo da noi | Invia una `iia-cnr` al partner. |
| Recuperare / notificare un OLA | Modifica / CNR | Sincronizza il contratto pedagogico. |
| Recuperare un certificato (ToR) | CNR ricevuta | Aggiorna il certificato. |
| Recuperare una nomination | CNR ricevuta | Aggiorna la nomination e la sua decisione. |
| Recuperare una factsheet partner | Azione manuale dell'ufficio RI | Importa le date/i contatti del partner in AroundLink. |

## Fondamenta

- **Firma HTTP (client + server)** — ogni richiesta e risposta è firmata e
  verificata (finestra temporale breve). L'impronta della chiave identifica il chiamante e
  serve all'isolamento dei dati.
- **Registro EWP (mirror locale)** — catalogo degli istituti, delle API, delle versioni e
  delle chiavi pubbliche della rete; serve a risolvere l'URL di un partner prima di una chiamata
  in uscita e a identificare il chiamante di una chiamata in entrata.
- **Elenco ECHE (mirror)** — la carta Erasmus, utilizzata come fonte
  di istituti.

!!! tip "Buone pratiche di collegamento"
    1. Aggiungere l'istituto (il suo HEI ID) lato partner. 2. Leggere il
    `manifest.xml` per scoprire i servizi e le chiavi. 3. Convalidare il collegamento con
    `echo` **firmato**. 4. Passare agli scambi reali (IIA, OLA, ToR, nomination).

## Riferimenti esterni

### API REST AroundLink

Oltre a EWP, AroundLink espone la propria **API REST** (API Platform / Hydra) per
le sue risorse operative (accordi, studenti, contratti pedagogici, certificati…). La sua
documentazione **interattiva** — contratto, risorse e schemi, sempre aggiornata —
è generata automaticamente:

- :material-api: [Documentazione dell'API AroundLink](https://api.aroundlink.com/apis/docs)

### Specifiche ufficiali EWP

La documentazione generale e le specifiche della rete EWP sono **pubbliche**
e mantenute dal consorzio — utile per un reparto IT che desidera il dettaglio degli schemi:

- :octicons-book-24: [Guida per sviluppatori EWP](https://developers.erasmuswithoutpaper.eu/)
- :octicons-mark-github-16: [Organizzazione GitHub — tutte le specifiche](https://github.com/erasmus-without-paper)
- :octicons-shield-24: [Architettura e sicurezza](https://github.com/erasmus-without-paper/ewp-specs-architecture)
- :octicons-git-branch-24: [Il processo di mobilità spiegato](https://github.com/erasmus-without-paper/ewp-specs-mobility-flowcharts)
- Specifica di ogni API in un repository `ewp-specs-api-<nome>`, per es.
  [IIAs](https://github.com/erasmus-without-paper/ewp-specs-api-iias) ·
  [Institutions](https://github.com/erasmus-without-paper/ewp-specs-api-institutions) ·
  [Outgoing Mobilities](https://github.com/erasmus-without-paper/ewp-specs-api-omobilities)

!!! note
    Le versioni di API elencate sopra corrispondono all'implementazione attuale
    di AroundLink; in caso di dubbio su uno schema, **fanno fede le specifiche
    ufficiali**.
