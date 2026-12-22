# Percorsi di mobilità

Un **percorso** è l'elenco di ciò che uno studente deve fare durante la sua mobilità. Lo
componete una volta, poi lo applicate a un gruppo di studenti: ciascuno lo segue al proprio
ritmo, e voi vedete a che punto è ognuno.

Lo stesso laboratorio serve per gli studenti che inviate **e** per quelli che accogliete.

!!! info "Dove si svolge"
    **Settings ▸ Workflows** per fabbricare un percorso. Lo si **collega** altrove: a
    una campagna per gli studenti in uscita, a una sessione di accoglienza per quelli in entrata. Un percorso
    che non è collegato da nessuna parte non fa nulla.

## Un percorso per verso di mobilità

**A cosa serve.** Partire e accogliere non richiedono gli stessi documenti. Il verso è
scelto alla creazione e non cambia più: decide i punti in cui il percorso potrà
servire.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.**

| Verso | Per chi | Ciò che di solito vi si mette |
|---|---|---|
| **Outgoing** | gli studenti che inviate | dal sì del partner al ritorno: documento d'identità, assicurazione, contratto didattico, attestazioni di arrivo e di partenza, transcript of records |
| **Incoming** | gli studenti che accogliete | dall'arrivo al transcript: verifica delle informazioni, documenti, carta, scelta del campus e dei corsi, feedback |

Due meccanismi valgono solo per un verso, e la schermata lo dice prima che lo scopriate
vedendovi rifiutare la tappa:

- **Scegliere il proprio campus** esiste solo in accoglienza — è l'istituto ospitante ad avere
  più sedi;
- **Scegliere i propri corsi** anche — legge il catalogo dell'ospitante e alimenta il transcript
  dello studente in entrata. Per uno studente che inviate, l'equivalente è il contratto didattico, che
  vive nel proprio modulo.

!!! tip "Partite da un percorso esistente"
    L'icona di copia su ogni riga duplica un percorso sotto un nuovo nome. È più
    rapido della pagina bianca, e due percorsi vicini restano comparabili.

## Collegare il percorso

**A cosa serve.** Un percorso da solo non avvia nulla. Si mette in moto quando lo
attaccate a un gruppo.

**Come funziona.**

- **Studenti in uscita** — aprite una campagna, **Edit**, scheda delle impostazioni, campo **Mobility
  workflow**. Ogni studente accettato da un partner riceve allora il percorso
  automaticamente. Il campo è facoltativo: potete collegarlo più tardi dalla scheda
  **Mobility** della campagna.
- **Studenti in entrata** — sotto **Incoming ▸ Mobility**, create una **sessione di accoglienza**, datele un nome, scegliete
  il suo percorso. Quando accettate una nomina, designate la sessione a cui lo studente
  si unisce.

Uno stesso percorso può servire più campagne o sessioni. La colonna **Used by** dell'
elenco dice quante.

!!! warning "Modificare una tappa riguarda anche chi è già in corso"
    Un percorso in servizio non è immutabile: un cambiamento di tappa raggiunge tutti gli studenti
    che lo seguono già. Guardate la colonna **Used by** prima di toccare una tappa, e la
    colonna **Students** per sapere quanti fascicoli sono interessati.

!!! note "Cambiare il percorso di una campagna si conferma"
    La sostituzione avviene dalla schermata che esso governa, e richiede una conferma: gli
    studenti in corso passano al nuovo percorso.

## Ciò che una tappa può richiedere

**A cosa serve.** Ogni tappa porta **un tipo di azione**, che decide chi agisce e che cosa
fa passare lo studente al seguito.

**Come funziona.** Il catalogo è **chiuso**, ed è voluto: ogni tipo collega una
funzione che esiste già nello strumento — un tipo di documento, un modello, il catalogo dei
corsi, la coda di validazione. Una tappa non è quindi mai un campo di testo libero: il
percorso **ordina funzioni esistenti** e le rende obbligatorie al momento giusto.

| Tipo di tappa | Disponibile per | Chi agisce | Ciò che fa avanzare |
|---|---|---|---|
| **Complete profile** | entrambi i versi | lo studente | ha compilato i campi che avete designato, verificato il resto e confermato che le sue informazioni sono esatte |
| **Deposit documents** | entrambi i versi | lo studente | tutti i documenti richiesti sono depositati |
| **Request a language test** | entrambi i versi | lo studente | il test richiesto è fornito, certificato **e** punteggi |
| **Generate a document** | entrambi i versi | nessuno — automatico | la piattaforma produce il documento; lo studente conferma di averlo letto e scaricato |
| **Generate, then collect signed** | entrambi i versi | lo studente | restituisce firmato il documento emesso dalla piattaforma |
| **Choose campus** | solo accoglienza | lo studente | ha scelto uno dei vostri campus |
| **Read and accept** | entrambi i versi | lo studente | spunta di aver letto e accettato — il testo accettato è conservato **così com'era quel giorno** |
| **Choose courses** | solo accoglienza | lo studente | ha consegnato la sua selezione di corsi |
| **Give feedback** | entrambi i versi | lo studente | scrive il suo feedback, voi lo moderate nella coda di validazione: accettato su tutti i temi richiesti, la tappa si chiude; rifiutato, torna in riscrittura |
| **Mirror something done elsewhere** | entrambi i versi | nessuno — riflesso | vedi qui sotto |

!!! note "Un test di lingua non è un documento come un altro"
    Elencate i test accettati — IELTS, TOEFL iBT, Duolingo — e **uno di essi basta**.
    Ciò che si attende non è soltanto un PDF scansionato, ma il risultato strutturato: tipo
    di test, punteggio globale, le quattro competenze, il livello europeo. È questo che vi
    permette di decidere.

!!! tip "La data obiettivo non blocca nulla"
    Ogni tappa può portare una data indicativa. Guida lo studente, nulla di più:
    consegnare dopo non blocca la tappa. Lasciatela vuota se non la volete.

## Le tappe che si spuntano da sole

**A cosa serve.** La maggior parte delle tappe di un percorso non sono cose che si fanno
*dentro* il percorso. Esse **sorvegliano un oggetto che esiste già altrove** in AroundLink
— un contratto didattico firmato, un documento validato, un versamento di borsa — e si spuntano
da sole quando esso cambia. Si deselezionano anche, se l'oggetto torna indietro.

**Come funziona.** È per questo che non si possono spuntare a mano, e che esse
non compaiono nell'elenco dei tipi quando aggiungete una tappa: **è la
piattaforma a porle**, con l'oggetto che osservano. I percorsi forniti con
AroundLink ne contengono già — «contratto didattico firmato dalle tre parti»,
«conferma di arrivo», «transcript validato».

!!! info "Un riflesso non ricopia nulla"
    La tappa non duplica il dato: legge l'oggetto di origine. Non ci sono quindi mai due
    versioni di uno stesso fatto, e una firma ritirata fa tornare la tappa in attesa.

## Ordinare, richiudere, archiviare

**Come funziona.** Le tappe si riorganizzano **trascinandole** da un riquadro all'altro,
e ogni tappa dichiara la **fase** a cui appartiene — prima, durante o dopo la
mobilità. È questa fase ad alimentare il [monitoraggio delle mobilità](suivi-mobilites.md).

L'elenco dei percorsi si ordina e si filtra. La sua colonna **State** parla: *With steps*, *With
students*, *Not in use*, *Inactive*. Un percorso che non volete più si ripone negli
archivi — **Archive**, poi **View archived workflows** per ritrovarlo e ripristinarlo.

**Caso d'uso.**
> La scuola compone due percorsi: uno in uscita in nove tappe, uno in entrata in sette. Quello in uscita
> è collegato alla campagna dell'anno; quello in entrata alla sessione «Autumn 2026 intake».
> Le quattro tappe di contratto didattico e di transcript sono dei riflessi: nessuno le
> spunta, seguono i documenti. La coordinatrice sorveglia quindi solo le cinque tappe
> che richiedono davvero qualcosa.
