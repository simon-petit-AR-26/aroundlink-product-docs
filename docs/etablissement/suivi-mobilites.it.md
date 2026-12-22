# Monitoraggio delle mobilità

Una volta collegato il [percorso](parcours.md), il monitoraggio risponde all'unica domanda che ci si
pone aprendo un fascicolo: **a che punto è questo studente, e ho qualcosa da fare?**

Lo stesso monitoraggio serve in entrambi i versi — gli studenti che inviate e quelli che
accogliete — con le stesse parole, le stesse viste e gli stessi filtri.

## Le tre fasi di una mobilità

**A cosa serve.** Ordinare i fascicoli nell'ordine del tempo piuttosto che nell'ordine delle
tappe. Non si pilota allo stesso modo chi non è ancora partito e chi è
rientrato.

**Per chi.** <span class="al-audience">tutto il team mobilità</span>

**Come funziona.** Ogni tappa di un percorso dichiara la sua fase, e la fase di un fascicolo
è **la prima che non è conclusa**. Non è quindi dichiarativa: si deduce
dal lavoro realmente svolto.

| Fase | Letta su un fascicolo | Ciò che copre |
|---|---|---|
| **Before the mobility** | *Not departed* | tutto ciò che precede la partenza: documenti, contratto didattico, assicurazione |
| **During the mobility** | *On site* | il soggiorno: arrivo confermato, corsi, monitoraggio sul posto |
| **After the mobility** | *Returned* | il ritorno: attestazione di partenza, transcript of records, feedback |
| **Closed** | *Closed* | il fascicolo è chiuso |

!!! info "Una fase si deduce, non si inserisce"
    Non spostate uno studente da una fase all'altra a mano. Fate avanzare le
    tappe — o lasciate che i riflessi si spuntino — e la fase segue. Un fascicolo terminato lo dice
    anche senza data di chiusura.

## Due viste dello stesso monitoraggio

**A cosa serve.** La tabella per lavorare, il kanban per vedere arrivare le cose.

**Come funziona.** Le due viste condividono la stessa barra degli strumenti: ricerca, ordinamento,
filtri, scelta delle colonne, viste salvate ed esportazione.

La **tabella** allinea i fascicoli in righe, con l'avanzamento in cifre, la tappa in corso e
chi è atteso. Nove colonne facoltative si aggiungono e si ordinano: **Destination**,
**City**, **Country**, **Region**, **Period**, **Level**, **Field of study**,
**Agreement**, **Workflow**.

Il **kanban** dà una colonna per fase e una scheda per studente. Ogni colonna scorre
al proprio interno, il suo titolo resta visibile, e l'indicatore in testa dice quanti fascicoli hanno
**superato** la tappa — riflessi compresi. Scegliete fino a tredici informazioni da far
comparire sulle schede, e tutta la scheda porta al fascicolo.

La ricerca del kanban **propone filtri mentre digitate**: Destination, City,
Country, Region, Period, Level, Field of study, Agreement, Phase.

![Il monitoraggio in vista tabella](../assets/screenshots/suivi-mobilite-tableau.png)

*La vista tabella: l'avanzamento, la fase, ciò che è atteso e da chi, e la colonna Reminder.*

![Il monitoraggio in kanban](../assets/screenshots/suivi-mobilite-kanban.png)

*Il kanban: una colonna per fase, una scheda per studente, e sotto ogni scheda i documenti ancora dovuti.*

!!! tip "L'esportazione riprende ciò che avete sotto gli occhi"
    Il pulsante **Export what is on screen** riprende i vostri filtri, le vostre colonne visualizzate e
    il vostro ordinamento. È disponibile su entrambe le viste e in entrambi i versi.

## Dove trovarlo

**Come funziona.** Il monitoraggio compare in quattro punti, ed è sempre la stessa schermata:

- **Outgoing ▸ Mobility**, che elenca le vostre campagne, poi **la scheda Mobility di una
  campagna** — tutti gli studenti in uscita di questa campagna. Se non è collegato alcun
  percorso, la scheda dice che cosa manca e propone di collegarlo sul posto;
- **Incoming ▸ Mobility**, che elenca le vostre sessioni di accoglienza, poi **una sessione** — tutti
  gli studenti in entrata di questa sessione;
- **la scheda Mobility di una scheda studente** — un blocco per mobilità: uno studente partito due
  volte ha due fascicoli, ciascuno con le sue date e il suo avanzamento;
- **la dashboard**, che ne fornisce il riepilogo per fase.

![L'elenco Outgoing ▸ Mobility](../assets/screenshots/mobilites-sortantes.png)

*Outgoing ▸ Mobility: una riga per campagna, con il suo percorso, il suo anno e i suoi studenti monitorati.*

L'intestazione di una mobilità si legge sempre allo stesso modo: **dove**, **cosa**, **quando** — il
partner con il suo logo, la famiglia di accordo, il periodo. E il percorso di navigazione scende fino alla
sessione aperta.

## Ciò che manca, e sollecitare

**A cosa serve.** Vedere con un colpo d'occhio chi deve ancora che cosa, e reclamarglielo senza cambiare
schermata.

**Come funziona.** Sul kanban, ogni scheda elenca i **documenti ancora dovuti** nella sua
fase — non consegnati o rifiutati —, con un'etichetta **Overdue** quando la scadenza della tappa
è passata. Una tappa validata non deve più nulla, qualunque cosa sia stata depositata. Nella vista
tabella, la colonna **Reminder** indica il numero di documenti dovuti.

Si sollecita in tre modi: la campanella di una scheda (al passaggio del mouse), la campanella di una colonna per
tutti i suoi studenti, o quella della colonna **Reminder**. La finestra propone solo i
documenti ancora dovuti, quelli della fase già spuntati: deselezionate ciò che non volete
chiedere, poi **Send the reminder**.

![La finestra di sollecito di una colonna](../assets/screenshots/suivi-mobilite-relance.png)

*Sollecitare un'intera colonna: i documenti della fase sono spuntati, quelli delle altre fasi proposti sotto.*

!!! warning "Un sollecito recente non blocca nulla"
    Se alcuni studenti sono già stati sollecitati negli ultimi due giorni, la finestra lo
    segnala prima dell'invio — ma riceveranno comunque questo.

I solleciti partono anche verso i vostri **studenti in entrata** — quelli delle vostre sessioni di accoglienza, mai
quelli di un altro istituto.

**Caso d'uso.**
> A fine settembre, la colonna «During the mobility» mostra sei studenti senza attestazione
> di arrivo. Un clic sulla campanella della colonna, il documento è già spuntato: i sei sono
> sollecitati.


## La linea del tempo della mobilità

**A cosa serve.** Leggere una mobilità nel tempo, non in elenco: dalla prima preferenza alla
chiusura.

**Come funziona.** La linea del tempo porta date reali e distingue le sue due fonti — ciò che
viene dalla campagna e ciò che viene dal percorso. Non risale il tempo, e il giorno
stesso non è contato come passato. Le date di campagna vi figurano anche se lo studente non ha
depositato alcuna preferenza.

È anche ciò che l'[agenda](agenda.md) di uno studente mostra: la linea del tempo datata della sua
mobilità, ordinata in **in ritardo**, **in arrivo** e **passato**.

## Chi è atteso

**Come funziona.** Su ogni riga e ogni scheda, **Waiting on** dice chi ha in mano la
palla: lo studente, voi, o nessuno quando la tappa è un riflesso. Una tappa che nulla
blocca è **dovuta**, non in attesa — la sfumatura evita di cercare un blocco che non esiste.

Le scorciatoie portano direttamente all'oggetto nominato: il nome di uno studente apre la sua scheda, il
nome di un percorso apre il suo laboratorio, la pastiglia di un transcript apre la schermata di inserimento.

**Caso d'uso.**
> A fine settembre, la coordinatrice apre la scheda Mobility della campagna. Il kanban mostra
> quattro fascicoli ancora *Not departed* mentre i corsi sono già cominciati. Filtra su
> **Waiting on: voi**, vede tre contratti didattici che attendono la sua firma, li tratta,
> e le tre schede passano da sole a *On site*.
