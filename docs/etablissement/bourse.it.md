---
questions:
  - Come assegno una borsa a uno studente?
  - Perché il bonifico non parte?
  - Chi convalida il RIB di uno studente?
  - Come pago un anticipo?
  - Come dichiaro i miei studenti al Beneficiary Module?
  - Perché il saldo è bloccato anche se tutto è stato caricato?
  - Come correggo un bonifico già registrato?
---
# Borsa di mobilità

La borsa di mobilità gestisce la parte finanziaria Erasmus+ — e quella degli altri vostri
finanziamenti: i vostri programmi di borse, l'assegnazione agli studenti, i documenti che
condizionano ogni versamento, il circuito di pagamento fino al contabile e il file
atteso dal Beneficiary Module della Commissione.

## I programmi di borse

**A cosa serve.** Tenere separato ogni finanziamento: la convenzione Erasmus+ dell'anno,
una borsa regionale, un aiuto di campus. Ciascuno ha il suo budget, i suoi tariffari e le sue pratiche.

**Per chi.** <span class="al-audience">ufficio borse / coordinatore RI</span>

**Come funziona.** **Borsa** apre l'elenco dei vostri programmi; **New program** ne
crea uno: nome, anno accademico, tipo (**Erasmus+ KA131** oppure **Other (regional,
campus…)**), numero della convenzione di sovvenzione, date di inizio e di fine, e stato:

| Stato | Ciò che permette |
|---|---|
| **Draft** | il programma si prepara |
| **Open** | accetta borse |
| **Closed** | nessuna nuova borsa |

Uno studente ha al massimo una borsa per programma. L'anno è portato dal programma: non lo
si sceglie sulla schermata.

**Caso d'uso.**
> L'ufficio borse crea «Erasmus+ KA131 2026-2027» con il numero della sua convenzione, lo
> lascia in Draft il tempo di inserire i suoi tariffari, poi lo apre.

## La schermata di un programma

**A cosa serve.** Vedere a che punto è il denaro e soprattutto **ciò che resta da fare**, pratica
per pratica.

**Per chi.** <span class="al-audience">ufficio borse / coordinatore RI</span>

**Come funziona.** In testa, la dotazione e ciò che ne è stato: **Allocation**, poi
**Awarded** (assegnato), **Engaged (signed)** (impegnato con una convenzione firmata), **Paid**
(versato) e **Left to award** (ciò che resta da assegnare), ciascuno con la sua percentuale.

Sotto la barra degli strumenti, una tabella dà una riga per pratica:

| Colonna | Ciò che dice |
|---|---|
| **Status** | a che punto è la pratica: *To award*, *Contract to generate*, *Contract sent*, *Advance to pay*, *In mobility*, *Balance paid*, *Closed* |
| **Documents** | un pallino per documento richiesto — verde quando è convalidato, rosso quando manca — e il conteggio, «4/6» |
| **Student says** | ciò che lo studente ha risposto, e quando: *Applying*, oppure *No answer yet* |
| **Next action** | **il gesto che spetta a voi**, e il suo ritardo: «Waiting for the signed contract — 4 days late», «Advance to pay», «To award — or set aside» |

È **Next action** a reggere la schermata: non serve più indovinare quale pratica richiede un
gesto, lo dice la colonna, e il ritardo compare in rosso. L'ordinamento, i filtri e la scelta
delle colonne si regolano come negli altri vostri elenchi, e spuntare delle righe fa comparire la
barra delle azioni di gruppo.

![La schermata di un programma di borse](../assets/screenshots/bourse-programme.png)

*La dotazione in testa, poi ogni pratica con i suoi documenti, ciò che lo studente ha risposto e il gesto che resta da fare.*

**Caso d'uso.**
> Arrivando al mattino, l'addetta ordina su **Next action**: due contratti da inviare,
> un anticipo da pagare e un certificato esami in ritardo di sette giorni. La sua giornata è fatta.

## Assegnare le borse

**A cosa serve.** Creare le pratiche a partire dalle mobilità già registrate e fissare
gli importi senza calcoli a mano.

**Per chi.** <span class="al-audience">ufficio borse</span>

**Come funziona.**

- **Add students** propone gli studenti che hanno un'assegnazione attiva verso un paese dotato
  di un tariffario — destinazione, periodo, tipo suggerito —; quelli che hanno già una borsa sono
  in grigio. **Add N** crea le pratiche.
- **New grant** crea una pratica singola. Accanto all'importo, **Suggest** calcola una
  proposta e la dettaglia: soggiorno, viaggio, integrazioni tirocinio, inclusione e viaggio
  sostenibile, totale, poi anticipo e saldo.
- In vista **Table**, spuntare delle pratiche apre una barra di decisione: un importo (o il
  tariffario), poi **Award**, **Zero grant** oppure **Hold** per tutta la selezione.
- **Import CSV** carica borse in blocco, con un'anteprima che segnala ogni riga in
  errore; una cella di importo vuota riceve l'importo suggerito.

**Le protezioni del budget.** Creare una borsa, importare o assegnare in blocco rifiuta ciò che
supererebbe la dotazione dell'anno — «This grant would exceed the remaining allocation for
the year by X €» — o la dotazione interessata. Senza una dotazione inserita, la schermata lo dice invece
di lasciar passare.

**Caso d'uso.**
> La responsabile aggiunge in un colpo solo i 48 studenti collocati per l'anno, spunta quelli che
> partono per la Germania e clicca su **Award** con il tariffario: 14 pratiche passano a
> «Contract to generate».

## La pratica di una borsa

**A cosa serve.** Tutto ciò che riguarda la borsa di uno studente, dall'assegnazione al saldo.

**Per chi.** <span class="al-audience">ufficio borse</span>

**Come funziona.** La finestra segue l'ordine del percorso: la **mobilità** (tipo, date
previste, esigenze particolari, motivo di inclusione), poi l'**importo** — **Suggest** lo
calcola dal tariffario —, poi **l'anticipo e il saldo affiancati**.

Ciascuno di questi due riquadri è un **elenco dei documenti che lo sbloccano**: una spunta verde
quando il documento è convalidato, un orologio quando attende il vostro controllo, un cerchio vuoto
quando manca. Un clic su una riga scende fino al documento interessato. Il riquadro porta
lo stato del versamento: *Ready to pay*, *Waiting*, *In request*, *Paid*, e anche
**RIB to check** oppure **After the stay** quando è questo a trattenere il denaro.

Una volta pagato, il riquadro dice **chi ha pagato e quando**, fornisce la contabile bancaria da
rivedere o scaricare, e mostra **la risposta dello studente**: *Received, says the
student*, *NOT received, says the student*, oppure *Student hasn't confirmed*.

Potete superare un blocco — **Pay anyway (override)** — scrivendo perché. La
mancanza resta poi visibile, con il vostro nome e la data: nulla scompare.

Più in basso, **un unico elenco di documenti**, raggruppato per tappa del percorso, ciascuno con il suo
stato e chi l'ha caricato. Un documento in attesa si **convalida o si rifiuta dalla sua anteprima**; un
rifiuto richiede una motivazione, che lo studente legge prima di ricaricare. Un documento che ricevete
per e-mail si carica dalla pratica, con le sue date; una riga convalidata dal contratto
formativo online lo dice — *Validated via Online Learning Agreement*.

![La pratica di una borsa: la mobilità, l'importo, poi l'anticipo e il saldo affiancati
con i documenti che li sbloccano.](../assets/screenshots/bourse-dossier.png)

*L'anticipo e il saldo faccia a faccia: ogni riquadro elenca i suoi documenti, spunta ciò che è convalidato, e mostra ciò che trattiene il denaro.*

Una pratica si **elimina** finché nulla è stato versato; in seguito si **annulla** (motivo
obbligatorio) e può essere **riaperta**: il denaro già versato resta nei conti, la pratica
esce dal circuito di pagamento. Il suo **storico** dice chi ha cambiato cosa, e quando.

!!! tip "Il saldo attende la fine del soggiorno"
    I documenti di fine mobilità possono arrivare in anticipo, **non il saldo**: è
    pagabile solo una volta passata la data di fine prevista. Fino ad allora, il riquadro mostra
    **After the stay**. Sul versante studente, la stessa attesa si legge in chiaro: *Your mobility
    ends — 14 Dec 2026*.

**Caso d'uso.**
> L'anticipo di uno studente resta bloccato: il suo riquadro indica che il contratto formativo non è
> firmato. Lo è il giorno dopo, la spunta diventa verde e l'anticipo diventa pagabile.

## Validare un RIB, e ciò che comanda

**A cosa serve.** Fare bonifici solo su un conto verificato, senza riscrivere un IBAN.

**Per chi.** <span class="al-audience">ufficio borse · studente</span>

**Come funziona.** Lo studente inserisce lui stesso il suo IBAN e carica il suo RIB. Voi
confrontate l'uno con l'altro, poi convalidate: la riga porta allora **Validated** con la sua
data e la dicitura «Entered by the student — checked against the RIB». Finché
attende, la pratica mostra **RIB to check**.

Non è più un'impostazione tra le altre: **nessun bonifico parte senza RIB convalidato**. Là
dove un versamento è trattenuto per questo motivo, la schermata lo dice — «RIB not validated» —
invece di lasciar cercare.

Una volta convalidato il RIB, **lo studente non può più cambiare il suo numero** senza caricare un
nuovo RIB: ciò che avete verificato non si muove più alle vostre spalle.

L'IBAN non compare mai in chiaro: resta mascherato, e **Reveal** lo svela su
richiesta, per un minuto. Ogni volta che qualcuno lo rivela, **il suo nome e l'ora vengono
registrati**. Lo studente, dal canto suo, rilegge le proprie coordinate mascherate.

![Le coordinate bancarie di una pratica di borsa](../assets/screenshots/bourse-rib.png)

*Il RIB convalidato: l'IBAN mascherato, l'intestatario e la dicitura che ogni rivelazione è tracciata.*

**Caso d'uso.**
> Una studentessa carica il suo RIB il lunedì; l'addetta confronta, convalida, e l'anticipo
> diventa pagabile lo stesso giorno — senza una sola cifra riscritta.

## I tariffari e le regole

**A cosa serve.** Fissare una volta per tutte le regole di calcolo e di versamento del
programma.

**Per chi.** <span class="al-audience">ufficio borse</span>

**Come funziona.** **Rates** apre le impostazioni del programma: budget e dotazioni,
durata finanziata, tariffe di soggiorno, tariffario di viaggio, integrazioni, percentuale di anticipo,
documenti richiesti, blocchi di versamento — con ciò che si discosta dall'impostazione predefinita della
Commissione —, solleciti (primo promemoria dopo la fine della mobilità, poi ogni N giorni) e
chiusura del programma. Il RIB non vi figura più: la sua convalida comanda ormai ogni
versamento, senza impostazioni da definire.

Le regole che valgono per tutta la scuola hanno invece lasciato il programma: vivono
in **Settings ▸ Institution ▸ Grants**.

**Caso d'uso.**
> Per la sua borsa regionale, la scuola fissa l'anticipo al 70 % e decide che il certificato esami
> non blocca nulla.

## Pagare: richieste, approvazione, contabilità

**A cosa serve.** Far passare il denaro da tre mani distinte: chi prepara, chi
approva, chi fa il bonifico.

**Per chi.** <span class="al-audience">ufficio borse · approvatore · contabile</span>

**Come funziona.**

1. **Preparare.** **Payments ▸ New payment request**: anticipo o saldo, poi le pratiche da
   pagare. Quelle che non possono esserlo dicono perché (bloccata, già in una richiesta,
   pratica annullata), e un **IBAN assente o non valido** è segnalato fin da questa tappa.
   **Submit for approval** invia la richiesta.
2. **Approvare.** La persona che porta la funzione **Payment approval** la vede in
   **Awaiting your approval**, poi **Approve** oppure **Send back** con una motivazione. Né la
   persona che ha preparato la richiesta né quella che l'ha presentata possono approvarla:
   serve un secondo sguardo.
3. **Fare il bonifico.** Il contabile apre **Payments**, una sezione tutta sua sotto **Institution**:
   **un unico elenco piatto**, una riga per versamento, con lo studente e la sua foto, il
   versamento interessato (*Advance* oppure *Balance*), l'importo, l'IBAN mascherato e l'intestatario —
   entrambi copiabili con un clic — il RIB da scaricare e il programma. Un bonifico
   è contrassegnato come pagato **solo con la sua contabile bancaria**; una volta registrato, la sua data
   o la sua contabile si correggono. Non vede alcuna pratica studente, e l'elenco dei
   bonifici resta chiuso agli approvatori.

| Stato di una richiesta | |
|---|---|
| **In preparation** | in corso di costituzione |
| **Submitted** | in attesa di approvazione |
| **Returned for correction** | rinviata con una motivazione |
| **Approved** | da bonificare |
| **Paid** | bonificata |

![La schermata dei bonifici](../assets/screenshots/bourse-virements.png)

*L'elenco dei bonifici del contabile: lo studente, il versamento, l'IBAN mascherato, l'intestatario e il RIB da scaricare.*

In testa a **Payments**, due riquadri: **To approve**, per chi porta la funzione
di approvazione, e **Reported by students** — i bonifici che uno studente dice di non aver
ricevuto. Nove volte su dieci, sono le coordinate bancarie.

Lo studente viene avvisato quando un versamento è registrato; la persona che ha preparato
la richiesta e quella che l'ha approvata lo sono a ogni bonifico, con un riepilogo quando
tutto il blocco è pagato.

**Caso d'uso.**
> L'addetta prepara la richiesta degli anticipi di ottobre, la direttrice l'approva, il
> contabile fa i bonifici e li contrassegna come pagati: le 14 pratiche passano a «Advance paid».

## Dichiarare i vostri studenti all'Agenzia

**A cosa serve.** Produrre il file del Beneficiary Module senza mettersi a caccia dei
dati mancanti.

**Per chi.** <span class="al-audience">ufficio borse</span>

**Come funziona.** **Declare to the Agency**, dalla schermata del programma, apre una
pagina costruita attorno a un solo gesto: **Download the Excel file**. Accanto al pulsante, il
conteggio è detto senza giri di parole — quanti studenti partono nel file, quanti sono
**da completare prima** e quanti **attendono AroundLink**.

Ciò che manca non è più un elenco di errori da decifrare: **ogni mancanza è un piccolo
compito**, nominato e quantificato — «Add birth date · 1 student», «Add nationality»,
«Add previous Erasmus+ months at this level», «Add means of transport» — con, sotto
ciascuno, gli studenti interessati e **il campo per rispondere sul posto**. Non lasciate
la pagina.

Ciò che non potete compilare — gli identificativi che solo il registro Erasmus attribuisce
agli istituti — è segnalato a parte: **«AroundLink completes this. Nothing to do on
your side.»** E quando tutti i vostri studenti hanno già il loro numero, lo dice una sola riga
verde.

Il file si scarica dopo le partenze, poi di nuovo dopo i rientri: la seconda
volta aggiorna gli stessi studenti. Due pratiche non possono portare lo stesso numero di
Beneficiary Module in un programma — l'esportazione lo rifiuta. **Check for changes made in the
Beneficiary Module** confronta ciò che l'Agenzia ha registrato con le vostre pratiche, e
**Files already sent** conserva lo storico.

![La pagina di dichiarazione all'Agenzia](../assets/screenshots/bourse-beneficiary-module.png)

*Ogni dato mancante diventa un compito, con il campo per rispondere senza lasciare la pagina.*

**Caso d'uso.**
> Prima della relazione intermedia, la responsabile apre la pagina: tre date di nascita
> e due mezzi di trasporto da compilare, che riempie in due minuti nei menu.
> Il file parte completo al primo colpo.

## Sul versante studente

La scheda **Borsa** della sua mobilità sta in una schermata: in alto, le domande che
condizionano il calcolo — mesi Erasmus+ già fatti a questo livello, mezzo di trasporto, altre
lingue —, poi **l'importo**, e sotto **i suoi due versamenti**, ciascuno con l'elenco
dei documenti che lo sbloccano, spuntati man mano.

Quando un versamento è registrato, lo strumento glielo chiede francamente: *«Your balance of
€474.90 was paid on 18 December 2026 — did you receive it?»*, con **Yes, I received it**
oppure **No, something is wrong**. La sua risposta risale nella vostra colonna **Student says**.

![La scheda Borsa di uno studente](../assets/screenshots/bourse-etudiant-versements.png)

*I suoi due versamenti, i documenti che li sbloccano e la domanda posta dopo ogni bonifico.*

Vedi lo [spazio studente](../etudiant/decouverte-candidature.md).
