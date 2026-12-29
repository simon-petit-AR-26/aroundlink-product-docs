# Sincronizzazione degli studenti

**A cosa serve.** Lasciare che il vostro software di segreteria alimenti AroundLink: gli
studenti arrivano, vengono aggiornati e lasciano l'elenco senza importazione manuale, per esempio
ogni notte.

**Per chi.** <span class="al-audience">reparto IT, integratore</span>

**Come funziona.** Tre chiamate: si apre una sincronizzazione per un anno accademico,
si inviano gli studenti a lotti, la si conclude. Il team mobilità segue il risultato in
**Impostazioni ▸ Connectors ▸ Student Sync**. Ogni operazione è descritta su
[api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs).

## Chi governa cosa

**Ciò che il vostro sistema invia, è lui a governarlo. Ciò che non invia resta nelle
mani dell'istituto o dello studente.** Scegliete che cosa collegare
scegliendo che cosa mettere nella vostra esportazione.

| | Chi decide | Che cosa succede |
|---|---|---|
| Un campo che il vostro sistema invia | il vostro sistema | il suo valore sostituisce quello di AroundLink a ogni sincronizzazione, e il campo è in grigio in AroundLink, per il team come per lo studente. Un valore errato si corregge alla fonte |
| Un campo che il vostro sistema non invia | l'istituto o lo studente | mai toccato da una sincronizzazione. Smettete di inviare un campo: dopo la sincronizzazione successiva, torna modificabile |
| Un campo inviato vuoto | — | **rifiutato per questo studente**, con il nome del campo. Una sincronizzazione non cancella mai nulla |

I tag, le destinazioni, le preferenze, i contratti pedagogici, i documenti, le
borse e le date di mobilità restano fuori portata: non esistono nel vostro
sistema.

## Autenticarsi

1. Un amministratore crea una **chiave di integrazione** in **Impostazioni ▸ Connectors ▸ API**,
   con un ruolo che permetta di scrivere le schede degli studenti, e nulla di più.
2. Il vostro sistema scambia la chiave con un token: `GET /api/auth/token` con l'intestazione
   `X-API-KEY`. Il token vale un'ora.
3. Chiama ogni operazione con `Authorization: Bearer <token>`. Qui il token basta:
   non serve rimandare la chiave.

L'account di integrazione non si connette mai con password, non riceve né e-mail né
notifiche e non occupa un posto nel vostro team.

## Esempio completo

Rieseguito sull'istituto dimostrativo, in modalità `test`.

**1. Aprire la sincronizzazione** — l'anno accademico e la modalità, una volta per tutte:

```bash
curl https://api.aroundlink.com/api/integration/syncs/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" -H "Content-Type: application/json" \
  -d '{"schoolYear": "2026/2027", "mode": "test"}'
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"open","account":"Student information system (demo)","schoolYear":"2026/2027","received":0,"created":0,"updated":0,"skipped":0,"errors":0,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":null}
```

**2. Inviare gli studenti** — 500 al massimo per chiamata, tante chiamate quante necessarie:

```bash
curl https://api.aroundlink.com/api/integration/syncs/01a2c2b7-7a29-795a-8478-1739b3f36ace/students/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" -H "Content-Type: application/json" \
  -d '{"students": [
        {"email": "lea.martin@demo.aroundlink.fr", "firstName": "Léa", "lastName": "Martin",
         "studentNumber": "20230417", "academicLevel": "Master", "nationality": "FR"},
        {"email": "tom.durand@demo.aroundlink.fr", "firstName": "Tom", "lastName": ""}
      ]}'
```

```json
{"syncId":"01a2c2b7-7a29-795a-8478-1739b3f36ace","mode":"test","created":1,"updated":0,"skipped":0,"errors":1,"results":[{"email":"lea.martin@demo.aroundlink.fr","outcome":"created","message":null},{"email":"tom.durand@demo.aroundlink.fr","outcome":"error","message":"`lastName` sent empty. Nothing was written for this student: a field your system sends empty is refused, never erased — leave it out to keep the value AroundLink holds."}]}
```

Ogni studente ha la sua riga: `created`, `updated`, `skipped` o `error`, con il motivo. Un
rifiuto non fa mai cadere gli altri.

**3. Concludere** — il bilancio completo, e l'archiviazione di quelli che non inviate più:

```bash
curl -X POST https://api.aroundlink.com/api/integration/syncs/01a2c2b7-7a29-795a-8478-1739b3f36ace/finish/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…"
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"completed","account":"Student information system (demo)","schoolYear":"2026/2027","received":2,"created":1,"updated":0,"skipped":0,"errors":1,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":"2026-12-29T16:52:14+00:00"}
```

**In modalità `test`, non viene scritto nulla**: le risposte dicono che cosa succederebbe. Leggete il
bilancio, correggete, poi ricominciate con `"mode": "apply"`.

## Una sincronizzazione quotidiana

1. **Ogni notte, inviate l'intero anno**: aprire, inviare tutti gli studenti dell'anno
   accademico a lotti di 500, concludere. Uno studente assente dall'elenco 2026/2027 è assente
   solo da quell'anno.
2. **Una pratica aperta non viene mai archiviata**, anche se assente dalla vostra esportazione: una mobilità in
   corso, una borsa Erasmus+ non saldata, un contratto pedagogico in attesa
   dell'istituto ospitante. Lo studente resta attivo, e il bilancio lo conta in `kept`.
3. **Dopo un guasto, ricominciate semplicemente.** Una sincronizzazione non conclusa non archivia
   nessuno. Inviare due volte lo stesso studente non fa che aggiornarlo.
4. **Due interruttori di sicurezza.** Se più del 20 % degli studenti dell'anno uscisse in un colpo solo,
   nulla viene archiviato e la sincronizzazione viene rifiutata (`409`, `archive_threshold`). Se
   creasse più del 20 % di nuovi studenti per un anno che ne conta già, il
   lotto che supera la soglia viene rifiutato (`409`, `create_threshold`). In entrambi i casi,
   il team mobilità viene avvisato. La primissima sincronizzazione di un anno non ha nulla
   con cui confrontarsi: nessuno dei due si applica.
5. **Se non arriva nulla per 3 giorni**, il team mobilità viene avvisato che l'integrazione
   si è interrotta.

## L'indirizzo e-mail è la chiave

**L'indirizzo e-mail della scuola identifica uno studente da una sincronizzazione all'altra**, non
il suo numero. Se cambia dalla vostra parte, AroundLink vede un nuovo studente. Avvisateci
prima di cambiare il formato dei vostri indirizzi: spostare le schede è semplice prima, costoso
dopo.

## Tre trappole

- **`academicLevel`** accetta un livello generico (BTS, Bachelor, Master, PhD) o il nome
  di uno dei vostri corsi di studio. **Senza un corso di studio collegato, lo studente non entra nel
  matchmaking**, anche se la chiamata risponde `created`. Inviate il corso di studio, non il livello.
- **`ranking`** viene registrato solo se viene inviato anche `headcount` e se lo studente ha
  un corso di studio. Da solo, non fa nulla.
- **La chiave di identificazione è `email`**, non `studentNumber`.

## Le altre operazioni utili

| Operazione | Che cosa fa |
|---|---|
| `GET /api/integration/syncs/` | le ultime sincronizzazioni |
| `GET /api/integration/syncs/{id}/rows/` | che cosa è successo a ogni studente di una sincronizzazione |
| `GET /api/integration/students/` | gli studenti che la vostra chiave vede, 100 per pagina per impostazione predefinita, 500 al massimo |
| `GET /api/integration/managed-fields/` | i campi che il vostro sistema governa |
| `GET /api/integration/archived-students/` | gli studenti usciti dalla vostra esportazione |
| `POST /api/integration/archived-students/{id}/restore/` | far tornare uno studente archiviato |

## Gli errori

Ogni rifiuto ha la stessa struttura, e il suo messaggio è fatto per essere letto:
`{"error": {"status": 400, "message": "…"}}`.

| Codice | Che cosa significa | Che cosa fare |
|---|---|---|
| `400` | la richiesta è malformata: un campo mancante, sconosciuto o del tipo sbagliato. Non è stato scritto nulla | leggere il messaggio: nomina il campo |
| `401` | nessun token valido: assente, scaduto o revocato | richiedere un nuovo token |
| `403` | il ruolo della chiave non consente questa operazione; `error.reason` dice perché | chiedere a un amministratore di ampliare il ruolo |
| `404` | il record non esiste, o appartiene a un altro istituto | verificare l'identificativo |
| `409` | l'azione contraddice lo stato: sincronizzazione già conclusa, o interruttore di sicurezza scattato | leggere il messaggio |
| `422` | un valore viene rifiutato; `error.violations` elenca i campi | correggere e rinviare |

## I limiti

- **500 studenti per chiamata.** Una scuola di 3.000 studenti fa 8 chiamate per notte.
- **Il token vale un'ora**: una sincronizzazione lunga ne richiede uno nuovo.
- **60 scambi di token al minuto** e per indirizzo IP.

## Il resto dell'API dell'applicazione

La pagina [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) descrive anche
le operazioni che usa AroundLink stesso: agenda, dashboard, messaggi,
convalide, importazioni… Vengono chiamate con lo stesso token, ma evolvono con
l'applicazione. Vedere [Ciò su cui potete contare](index.md#cio-su-cui-potete-contare).
