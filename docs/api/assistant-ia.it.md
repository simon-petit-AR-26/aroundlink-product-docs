# Assistente IA (MCP)

**A cosa serve.** Porre domande sui vostri partner, sui vostri accordi e sui vostri flussi di
mobilità dall'assistente IA che già usate — Claude, ChatGPT o Le Chat di
Mistral — senza esportare tabelle: « Quali accordi giungono a scadenza quest'anno? »,
« Quanti posti previsti in Giappone? ».

**Per chi.** <span class="al-audience">ogni membro del team mobilità il cui ruolo lo consente, e il reparto IT che vuole sapere che cosa esce</span>

**Come funziona.** AroundLink espone un **server MCP** (Model Context Protocol), lo
standard aperto che collega un assistente IA a una fonte di dati. Il vostro assistente vi legge
i vostri dati **in sola lettura**, con la chiave personale di chi pone la domanda.
Nulla viene mai scritto attraverso questa porta.

## Creare la propria chiave e collegare il proprio assistente

In **Impostazioni ▸ Connectors ▸ MCP**:

1. **un amministratore del vostro istituto crea la chiave** — inizia con `alk_mcp_`,
   vale **6 mesi**, e viene mostrata per intero solo alla sua creazione. Gli altri account
   vedono la schermata, ma non il pulsante: chiedono la propria chiave a un amministratore;
2. **sceglie il proprio assistente** (Claude, ChatGPT, Mistral): la schermata fornisce i passaggi esatti,
   con il link alla pagina dei connettori dell'assistente;
3. **pone la sua prima domanda**, per esempio « Give me an overview of my partners and
   agreements. »

| Assistente | Indirizzo da fornire | Dove va la chiave |
|---|---|---|
| Claude, Mistral | `https://api.aroundlink.com/mcp` | intestazione `Authorization: Bearer alk_mcp_…` |
| ChatGPT | `https://api.aroundlink.com/mcp/k/alk_mcp_…` | nell'indirizzo stesso |
| Claude Code | `claude mcp add --transport http aroundlink https://api.aroundlink.com/mcp --header "Authorization: Bearer alk_mcp_…"` | nel comando |

!!! info "Se il vostro client aggiunge una barra o ripete la parola «Bearer»"
    L'indirizzo accetta la **barra finale** che alcuni client aggiungono da soli:
    `https://api.aroundlink.com/mcp/` porta allo stesso punto di `…/mcp`. E la chiave viene
    letta anche se la schermata del connettore ha già scritto `Bearer` davanti, se è tra
    virgolette o se è incollata da sola senza prefisso. Non c'è nulla da correggere.

    Il vostro assistente può anche leggere la scheda pubblica del server,
    `https://api.aroundlink.com/.well-known/oauth-protected-resource`, prima di collegarsi:
    indica che la chiave viaggia nell'intestazione `Authorization` e che **non c'è alcun OAuth
    da configurare** — la chiave si crea in Impostazioni ▸ Connectors ▸ MCP, e basta.

!!! warning "Una chiave per persona, da tenere per sé"
    La chiave agisce a nome di chi l'ha creata. Un connettore aggiunto per un'intera
    organizzazione Claude o per un intero spazio Mistral invierebbe **la vostra** chiave per tutti i suoi
    membri. L'indirizzo ChatGPT contiene la chiave: trattatelo come una password. Se ha
    potuto trapelare, rigenerate la chiave: la vecchia smette di funzionare immediatamente.

Lato assistente, i connettori personalizzati dipendono dall'offerta: è necessario un piano ChatGPT a pagamento,
e su un piano Claude Team o Enterprise solo un proprietario può
aggiungerli.

## Che cosa riceve l'assistente, e che cosa non riceve mai

| Riceve | Non riceve mai |
|---|---|
| Partner: nome, paese, zona, città, stato attivo, nascosto agli studenti | Nessun nome, cognome, e-mail, indirizzo né identificativo di studente |
| Accordi: tipo, stato, anno di inizio, anno di fine, durata | L'Atlas mondiale, in nessuna forma |
| Posti previsti: anno, periodo, livello di studio, direzione, numero | I contatti dei partner |
| Conteggi di studenti, mai una persona: mobilità accettate, in uscita e in entrata per anno, periodo, livello, partner. **Da 1 a 4, la cifra diventa « meno di 5 »**, e ogni numero che permetterebbe di risalirvi per sottrazione viene nascosto. Un link porta all'elenco in AroundLink | Gli importi delle mobilità a pagamento |
| Le vostre impostazioni: periodi, livelli di studio, campus | Firmatari, note interne, condizioni, clausole e PDF |

Questa tabella è quella mostrata dalla schermata **Impostazioni ▸ Connectors ▸ MCP**.

!!! info "Il fornitore dell'assistente, e il vostro contratto con lui"
    La schermata di creazione della chiave mostra questa frase, che il vostro reparto IT deve
    leggere prima di aprire la porta:

    > Answers are sent to the AI assistant you connect, and so to its provider, under your
    > organisation's agreement with it. That provider is not a sub-processor of AroundLink:
    > check that your agreement covers this use, including where the data is processed and
    > whether it may be used to train models.

    In chiaro: le risposte partono verso l'assistente che **voi** collegate, dunque verso il
    suo editore, sotto **il vostro** contratto con lui. Questo editore non è un
    sub-responsabile del trattamento di AroundLink. Verificate che il vostro contratto copra
    questo uso — dove i dati vengono trattati, e se possono servire ad addestrare modelli.

## Gli strumenti

| Strumento | Che cosa risponde |
|---|---|
| `mes_parametres` | l'anno accademico in corso e il successivo, gli stati, i periodi, le promozioni, i campus e le zone utilizzati: l'assistente lo chiama per primo |
| `resume_etablissement` | la panoramica: partner attivi, inattivi, nascosti, e la rete zona per zona |
| `chercher_partenaire` | partner per nome, città o paese, con filtri |
| `vue_partenaire` | la scheda di un partner: stato, posti previsti per anno, accordi |
| `lister_accords` | gli accordi convalidati, filtrati per famiglia, stato, anno, zona, paese |
| `accords_a_echeance` | gli accordi da rinnovare in un dato anno, o già scaduti ma ancora attivi |
| `prevu_vs_realise` | per partner: posti previsti, studenti accettati e partiti, studenti accolti |
| `flux` | le mobilità per paese, zona, periodo o promozione, su cinque anni al massimo |
| `qualite_donnees` | 11 controlli da fare prima di una campagna, dal più bloccante al meno bloccante |
| `guide_import` | come importare o aggiornare dati |
| `aide_produit` | come fare qualcosa in AroundLink, sulla base di questa documentazione |

Gli elenchi procedono per pagine: l'assistente vede quando una risposta è troncata e chiede il
seguito.

Uno strumento può essere **disattivato**: sparisce allora dall'elenco che vede l'assistente, e
una chiamata diretta risponde che non è disponibile. La disattivazione vale già dalla chiamata
successiva, senza toccare la vostra chiave.

## Esempio completo

Ciò che fa un assistente, rieseguito a mano sull'istituto dimostrativo.

```bash
curl https://api.aroundlink.com/mcp \
  -H "Authorization: Bearer alk_mcp_…" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call",
       "params":{"name":"chercher_partenaire","arguments":{"nom":"Japan"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "structuredContent": {
      "partenaires": [
        {"partenaire_id": "1f18e8af-63be-6cca-a2f9-65f217625292", "nom": "Kyoto International University", "pays": "JP", "zone": "Asia & Oceania", "ville": "Kyoto", "actif": true, "masque_aux_etudiants": false, "accord_en_cours": true, "campus_interne": false},
        {"partenaire_id": "1f18e8af-61dd-669a-abe6-65f217625292", "nom": "Osaka International University", "pays": "JP", "zone": "Asia & Oceania", "ville": "Osaka", "actif": true, "masque_aux_etudiants": false, "accord_en_cours": false, "campus_interne": false},
        {"partenaire_id": "1f18e8af-668d-605a-b6eb-65f217625292", "nom": "Tokyo International University", "pays": "JP", "zone": "Asia & Oceania", "ville": "Tokyo", "actif": true, "masque_aux_etudiants": false, "accord_en_cours": false, "campus_interne": false}
      ],
      "total": 3,
      "tronque": false,
      "page": 1,
      "pages": 1
    }
  }
}
```

*Risposta reale, abbreviata: il server restituisce anche lo stesso contenuto in forma di testo,
in `content`, per gli assistenti che leggono solo quello.*

## Il registro delle chiamate

**Impostazioni ▸ Connectors ▸ MCP ▸ Usage journal** mostra chi, nel vostro istituto, ha
interrogato l'assistente: lo strumento chiamato, **i parametri inviati** (colonna
*Parameters*: il paese, l'anno, il partner richiesti), il momento e il risultato.

**La risposta, invece, non viene mai conservata** — né ciò che l'IA ha ricevuto, né ciò che
ne ha fatto. Il registro si conserva **un anno**, poi si cancella da solo.

## Gli errori

| Codice | Risposta | Che cosa fare |
|---|---|---|
| `401` | `{"error":"MCP key missing."}` | l'assistente non invia la chiave: rivedere il passaggio « Add your key » |
| `401` | `{"error":"Invalid or expired MCP key."}` | chiave errata, rigenerata o di oltre 6 mesi: crearne una nuova |
| `401` | `{"error":"This account no longer has the MCP permission."}` | il ruolo dell'account non consente più l'assistente: rivolgersi a un amministratore |
| `429` | `Too many MCP calls. Please wait a minute and try again.` — intestazione `Retry-After: 60` | più di 60 chiamate nel minuto: attendere un minuto |
| `429` | `Daily limit of MCP calls reached for this key. It resets at midnight; the AroundLink team can raise it on request.` | il tetto del giorno è raggiunto: riparte a mezzanotte, oppure il team AroundLink lo alza |

Un argomento malformato non interrompe la conversazione: lo strumento risponde con un messaggio leggibile
che l'assistente corregge da solo, per esempio « Argument inconnu « recherche ». Arguments
acceptés : nom, zone, pays, page, filtre. »

## I limiti: chiamate al minuto, al giorno, durata della chiave

- **Sola lettura**, solo sul vostro istituto.
- **60 chiamate al minuto** e per chiave.
- **1 000 chiamate al giorno** e per chiave, azzerate a mezzanotte. Il contatore del giorno
  è mostrato sulla schermata della chiave (*Requests today*). Il team AroundLink alza questo
  tetto su richiesta; sopravvive alla rigenerazione della chiave.
- **20 chiavi rifiutate al minuto** da uno stesso indirizzo IP: oltre, l'indirizzo viene
  rallentato per un minuto.
- **Una chiave per persona**: crearne una nuova sostituisce la precedente.
- **L'account e i suoi diritti vengono ricontrollati a ogni chiamata**: un account disattivato o un
  ruolo ristretto interrompe l'accesso dalla chiamata successiva.
