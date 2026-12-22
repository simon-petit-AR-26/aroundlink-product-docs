# Sicurezza e dati

!!! info "A chi si rivolge questa pagina"
    Pagina **tecnica**, per i **reparti IT / responsabili della sicurezza** che valutano AroundLink. Descrive le
    misure di sicurezza **a livello di prodotto**. Non contiene volutamente alcun
    dettaglio di configurazione, segreto o elemento sfruttabile. Una documentazione di
    sicurezza più dettagliata può essere fornita su richiesta in un contesto appropriato.

## Autenticazione

- **Autenticazione unica Microsoft e Google (OpenID Connect)** — gli utenti
  si connettono con il loro account istituzionale esistente; l'autenticazione unica
  può essere **imposta** per istituto, con **domini e-mail autorizzati**.
  Procedura di collegamento, permessi richiesti e controlli effettuati:
  [Autenticazione unica (reparto IT)](sso.md).
- **Accesso tramite password** (quando l'SSO non è imposto) — password
  **sottoposte a hash** (mai memorizzate in chiaro), **minimo di 12 caratteri**, **controllo di
  robustezza** alla creazione, e **reimpostazione** tramite link monouso e di durata
  limitata. Una modifica della password **avvisa il titolare dell'account** e **chiude le sue
  sessioni su tutti i suoi dispositivi**.
- **Durata della sessione** — una sessione dura al massimo sei ore e non passa mai da un
  giorno all'altro; non si interrompe per inattività, per non perdere un
  inserimento in corso. Un account disattivato è bloccato già dalla richiesta successiva.
- **Limitazione di frequenza** (*rate limiting*) sui tentativi di accesso e di
  reimpostazione, per frenare gli attacchi a forza bruta.

## Autorizzazione e isolamento

- **Isolamento multi-istituto** — ogni richiesta è automaticamente limitata
  ai dati dell'istituto dell'utente connesso; un istituto non vede
  mai i dati di un altro.
- **Ruoli e permessi (RBAC)** — quattro livelli (nessuno / consultare / preparare /
  decidere) su ogni rubrica e ogni funzione, e un perimetro per ruolo,
  **applicati lato server** (nascondere il menu non basta: anche l'accesso diretto è
  bloccato). Vedere la [Panoramica](plateforme.md).
- **Controlli di appartenenza** sugli oggetti accessibili tramite identificativo, a
  complemento dell'isolamento, per impedire l'accesso a una risorsa altrui.

## API e rete

- **API applicativa** — **chiavi API** scambiate con un **token JWT** firmato, di
  breve durata. Una **chiave di integrazione** appartiene all'istituto e ha solo i
  diritti del suo ruolo; una chiave revocata non ottiene più alcun token, e quello che deteneva
  scade entro un'ora.
- **Rete EWP** — ogni scambio in entrata e in uscita è **firmato e verificato**
  (firme HTTP RSA, standard EWP); il chiamante è identificato dalla sua chiave pubblica
  dichiarata al Registro EWP, il che condiziona l'accesso ai dati.

## Protezione dei dati

- **Cifratura in transito** — l'applicazione funziona dietro **HTTPS** (proxy
  di fiducia configurati).
- **Identificativi non enumerabili** — gli oggetti sensibili (assegnazioni, contratti,
  file studenti…) sono referenziati tramite **UUID**.
- **Protezione CSRF** sui moduli e sulle azioni sensibili.
- **Blocco dei documenti convalidati** — un documento convalidato non può più essere
  alterato o eliminato lato studente.
- **Minimizzazione** — vengono raccolti soltanto i dati necessari al processo di mobilità;
  i dati personali degli studenti (identità, recapiti, voti)
  sono trattati solo in questo contesto.

## Supervisione e continuità

- **Supervisione degli errori** applicativi (Sentry) per rilevare e diagnosticare
  gli incidenti.
- **Backup del database** su richiesta, con **conservazione** e
  download, dalla console di amministrazione.
- **Registrazione e cronologia** — le decisioni chiave (convalide di documenti,
  modifiche di accordi, decisioni di nomination) conservano una cronologia con data e ora
  e l'autore, mantenuta per cinque anni e consultabile dall'istituto in **Settings ▸
  History**.

## Conformità e hosting

- AroundLink si inserisce nel quadro **Erasmus+ / EWP**, lo standard europeo
  di interoperabilità della mobilità.
- La **produzione è ospitata in Francia, presso OVHcloud** — hosting francese,
  soggetto al diritto francese ed europeo. I dati personali degli studenti non
  lasciano l'Unione europea, conformemente al **GDPR**.

!!! note
    Questa pagina è una panoramica. Per un questionario di sicurezza, un audit o
    precisazioni contrattuali, contattate il team AroundLink.
