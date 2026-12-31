# API e integrazioni (IT)

!!! info "A chi si rivolge questa sezione"
    Questa sezione è **tecnica**: si rivolge ai **reparti IT, agli integratori e ai
    partner tecnici** che collegano i propri sistemi ad AroundLink. Per ciò che ogni
    collegamento apporta all'ufficio relazioni internazionali, vedere
    [Impostazioni e team](../etablissement/parametres.md#connectors-e-mail-calendario-api).

AroundLink si apre ai vostri sistemi attraverso più porte d'ingresso. Ognuna ha il proprio uso, la propria chiave e la
propria pagina. Tutte rispondono allo stesso indirizzo di produzione: `https://api.aroundlink.com`.

## Le porte d'ingresso

| Porta | A cosa serve | Come ci si autentica | Pagina |
|---|---|---|---|
| **API di lettura** | leggere i dati di mobilità del vostro istituto dal vostro sistema informativo, dal vostro ERP o dal vostro data warehouse | chiave API scambiata con un token | [API di lettura](lecture.md) |
| **Sincronizzazione degli studenti** | il vostro software di segreteria alimenta AroundLink, per esempio ogni notte | chiave di integrazione scambiata con un token | [Sincronizzazione degli studenti](synchronisation.md) |
| **Diffusione delle offerte** | un sito web mostra le offerte di servizi agli studenti pubblicate da AroundLink | chiave di sito, rilasciata da AroundLink | [Diffusione delle offerte](offres.md) |
| **Abbonamento all'agenda** | le vostre scadenze in Outlook, Google Calendar o Apple Calendario | link personale | [Abbonamento all'agenda](agenda.md) |
| **Assistente IA (MCP)** | interrogare i vostri dati da Claude, ChatGPT o Le Chat di Mistral | chiave MCP personale | [Assistente IA (MCP)](assistant-ia.md) |
| **Rete EWP** | scambiare accordi, contratti pedagogici e nomination con le università partner | firma HTTP della rete EWP | [Riferimento delle API EWP](../ewp/reference-api.md) |
| **Autenticazione unica** | connettere i vostri utenti con l'account del vostro istituto | il vostro fornitore di identità | [Autenticazione unica](../plateforme/sso.md) |

## Iniziare in 5 minuti

L'obiettivo: fare una prima chiamata all'API di lettura e leggere la risposta. Vi servono un
accesso da amministratore ad AroundLink e un terminale con `curl`.

### 1. Creare una chiave API

In AroundLink, aprite **Impostazioni ▸ Connectors ▸ API** e create una **chiave
di integrazione**. Datele un nome che dica a cosa serve (« Data warehouse ») e un
ruolo che apra solo ciò di cui il vostro sistema ha bisogno. La chiave inizia con `ak_` e viene
mostrata **una sola volta**: copiatela subito nel vostro archivio di segreti.

### 2. Scambiare la chiave con un token

```bash
curl https://api.aroundlink.com/api/auth/token \
  -H "X-API-KEY: ak_…"
```

```json
{"token":"eyJ0eXAiOiJKV1Qi…","expireIn":3600}
```

Il token vale **un'ora** (`expireIn`, in secondi). Quando scade, ne richiedete
un altro: la chiave, invece, resta valida finché non la sostituite.

### 3. Fare una prima chiamata

Ogni chiamata all'API di lettura porta **entrambe le intestazioni**: il token e la chiave.

```bash
curl https://api.aroundlink.com/api/campuses \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" \
  -H "X-API-KEY: ak_…"
```

```json
{
  "@context": "/api/contexts/Campus",
  "@id": "/api/campuses",
  "@type": "Collection",
  "totalItems": 6,
  "member": [
    {
      "@id": "/api/campuses/01a1cf82-9a8b-7016-8855-6e8a083b21a3",
      "@type": "Campus",
      "name": "Botafogo Campus",
      "city": "Rio de Janeiro",
      "country": "BR"
    },
    {
      "@id": "/api/campuses/1f18e8af-c2be-6c7a-a15a-65f217625292",
      "@type": "Campus",
      "name": "Satellite campus",
      "city": "Lyon",
      "country": "FR"
    }
  ]
}
```

*Risposta reale dell'istituto dimostrativo, abbreviata a due campus su sei.*

### 4. Leggere la risposta

- `totalItems` indica il numero totale di record, `member` quelli della pagina.
- `@id` è l'indirizzo del record: un `GET` su questo indirizzo restituisce la sola scheda.
- Gli elenchi procedono per **30 record**; `?page=2` dà la pagina successiva.
- Vedete **solo il vostro istituto**, qualunque sia la chiave.

Avete fatto la vostra prima chiamata. Il seguito dipende da ciò che volete collegare: vedere
[le porte d'ingresso](#le-porte-dingresso) più sopra.

## Le pagine Swagger

Swagger è la pagina web interattiva che elenca le operazioni di un'API e permette di
provarle dal browser. AroundLink ne pubblica due, sull'indirizzo di produzione:

| Pagina | Che cosa descrive |
|---|---|
| [api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs) | l'**API di lettura**: ogni operazione, ogni campo, ogni risposta, in inglese e in francese |
| [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) | l'**API dell'applicazione**: tutte le operazioni che usa AroundLink stesso, tra cui la [sincronizzazione degli studenti](synchronisation.md) — in inglese e in francese |

Entrambe si aprono senza account. Descrivono la produzione: sulla prima, si possono
provare solo le letture.

!!! note "Uno spazio di test per gli integratori"
    È in preparazione uno spazio di test dedicato, con dati fittizi. Il suo indirizzo
    comparirà qui non appena sarà aperto. Nel frattempo, la [sincronizzazione degli
    studenti](synchronisation.md) dispone di una modalità `test` che riesegue tutto senza
    scrivere nulla.

## Ciò su cui potete contare

- **L'API di lettura e la sincronizzazione degli studenti sono fatte per essere chiamate
  dall'esterno.** Ogni modifica che vi riguarda vi è datata in [Cosa è
  cambiato](changements.md).
- **Le altre operazioni dell'API dell'applicazione servono l'applicazione stessa** ed
  evolvono con essa. Per un'integrazione duratura, appoggiatevi sulle prime due. Per un
  bisogno che non coprono: scrivete a support@aroundlink.com.

## Le regole comuni

- **Solo HTTPS**, su `https://api.aroundlink.com`.
- **Una chiave è un segreto.** Viene mostrata solo alla sua creazione; AroundLink ne conserva
  solo un'impronta e non può rimandarvela. Persa o esposta, la si sostituisce:
  la vecchia smette di funzionare immediatamente.
- **Una chiave vede solo il proprio istituto.** Un record di un altro istituto
  risponde `404`, esattamente come un record che non esiste.
- **Le date sono nel formato ISO 8601.** I percorsi e i nomi dei campi sono in inglese.
