# API di lettura

**A cosa serve.** Leggere i dati di mobilità del vostro istituto dai vostri
sistemi — sistema informativo, ERP, data warehouse, strumento di pilotaggio — senza
esportazione manuale.

**Per chi.** <span class="al-audience">reparto IT, integratore</span>

**Come funziona.** Un'API in **sola lettura**, descritta operazione per operazione su
[api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs), in inglese e in
francese.

## Autenticarsi

L'autenticazione avviene in due tempi.

1. **Scambiare la chiave con un token**: `GET /api/auth/token`, con l'intestazione
   `X-API-KEY`. Il token vale un'ora.
2. **Chiamare l'API con entrambe le intestazioni**: `Authorization: Bearer <token>` e
   `X-API-KEY: <key>`. La chiave deve appartenere allo stesso account del token.

La chiave si crea in **Impostazioni ▸ Connectors ▸ API**. Esistono due tipi di chiavi:

| Chiave | A chi appartiene | Che cosa vede |
|---|---|---|
| **Chiave di integrazione** | all'istituto; sopravvive alla partenza di chi l'ha creata | ciò che consente il ruolo scelto alla sua creazione |
| **Chiave personale** | a un membro del team | tutto ciò che vede quel membro |

Per un sistema che gira da solo, prendete una **chiave di integrazione**.

## Che cosa potete leggere

| Percorso | Che cosa restituisce |
|---|---|
| `/api/campuses` | i campus del vostro istituto |
| `/api/mobility_periods` | i periodi di mobilità che avete definito (autunno, primavera, anno intero…) |
| `/api/student_users` | gli account degli studenti: identificativi e dati personali |
| `/api/student_profiles/{id}` | il profilo di mobilità di uno studente: livello, periodo richiesto, media |
| `/api/student_ratings` | i risultati dei test di lingua e le medie |
| `/api/student_files` | i giustificativi caricati dagli studenti e lo stato della loro verifica; `/download` fornisce il file |
| `/api/campaign_wishes` | le preferenze degli studenti nelle vostre campagne, con il loro rango e il loro avanzamento |
| `/api/exchanges/{id}` | un accordo con un partner, con l'IIA per un accordo Erasmus+ |
| `/api/exchange_affectations` | le assegnazioni: la mobilità che uno studente svolgerà presso un partner |
| `/api/learning_agreements` | i contratti pedagogici |
| `/api/learning_agreement_courses` | i corsi dei contratti pedagogici, con il voto una volta inserito |
| `/api/transcript_of_records` | i certificati dei voti di mobilità e lo stato della loro convalida |
| `/api/mobility_grants` | le borse di mobilità Erasmus+, dall'assegnazione al versamento del saldo |
| `/api/feedback` | le recensioni degli studenti sui partner, solo quelle accettate e pubblicate |
| `/api/feedback_photos` | le informazioni delle foto allegate a queste recensioni (non l'immagine stessa) |

Ogni elenco ha il suo corrispondente `/{id}` per leggere un singolo record. Il dettaglio di ogni
campo è sulla pagina Swagger.

## Esempio completo

```bash
# 1. The token
curl https://api.aroundlink.com/api/auth/token -H "X-API-KEY: ak_…"

# 2. One campus
curl https://api.aroundlink.com/api/campuses/1f18e8af-c2be-6c7a-a15a-65f217625292 \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" \
  -H "X-API-KEY: ak_…"
```

```json
{
  "@context": "/api/contexts/Campus",
  "@id": "/api/campuses/1f18e8af-c2be-6c7a-a15a-65f217625292",
  "@type": "Campus",
  "name": "Satellite campus",
  "city": "Lyon",
  "country": "FR"
}
```

*Risposta reale dell'istituto dimostrativo.*

## Gli elenchi e la paginazione

- **30 record per pagina**, senza eccezioni: la paginazione non può essere disattivata.
- `?page=2`, `?page=3`… per avanzare. `totalItems` indica il totale.
- Quando ci sono più pagine, la risposta porta un blocco `view` con i link verso la
  prima, la precedente, la successiva e l'ultima pagina.

## Il formato delle risposte

Le risposte sono in **JSON-LD** (`application/ld+json`), il formato predefinito: non inviate
alcuna intestazione `Accept`, oppure inviate questa. Un `Accept: application/json` viene rifiutato con
un `406`.

## Gli errori

| Codice | Risposta | Che cosa significa | Che cosa fare |
|---|---|---|---|
| `401` | `{"error":"API Key missing"}` | lo scambio del token non ha ricevuto l'intestazione `X-API-KEY` | aggiungere l'intestazione |
| `401` | `{"error":"Invalid API Key"}` | la chiave è sconosciuta o è stata sostituita | verificare la chiave, o crearne una nuova |
| `401` | `{"error":"API Key is required"}` | una chiamata di lettura senza l'intestazione `X-API-KEY` | inviare entrambe le intestazioni |
| `401` | `{"error":{"status":401,"message":"Token expired.","reason":"token_expired"}}` | il token ha superato la sua ora | richiedere un nuovo token |
| `401` | `{"error":{"status":401,"message":"Invalid token.","reason":"token_invalid"}}` | il token è stato copiato male o è falsificato | richiedere un nuovo token |
| `403` | `{"error":"API Key does not belong to the authenticated user"}` | la chiave e il token provengono da due account diversi | inviare la chiave che è servita a ottenere il token |
| `404` | `{"error":{"status":404,"message":"This item could not be found."}}` | il record non esiste, o appartiene a un altro istituto | verificare l'identificativo |
| `406` | `Requested format "application/json" is not supported.` | l'intestazione `Accept` chiede un formato non servito | togliere l'intestazione `Accept` |

## I limiti

- **Sola lettura**: nessuna operazione scrive.
- **60 scambi di token al minuto** e per indirizzo IP. Oltre, lo scambio risponde `401`
  chiedendo di attendere un minuto. Un token all'ora basta: conservatelo fino alla sua
  scadenza.
- **Solo il vostro istituto**: i suoi studenti, i suoi accordi, i suoi periodi.
