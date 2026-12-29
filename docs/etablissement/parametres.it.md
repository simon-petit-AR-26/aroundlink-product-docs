---
questions:
  - Come importo i miei studenti?
  - Come aggiungo un collega e gli assegno un ruolo?
  - Dove imposto i periodi di mobilità?
  - Dove imposto il termine di sollecito delle nomination?
---
# Impostazioni e team

Le **Impostazioni** riuniscono la configurazione amministrativa del vostro
istituto: la sua struttura (campus, componenti, livelli di studio), la gestione
del team e dei suoi diritti, la rubrica degli utenti, le viste di lavoro
personalizzate e il collegamento ai sistemi esterni. È la centrale di controllo
dell'ufficio relazioni internazionali.

**Come ci si sposta.** Le grandi famiglie — Account, Institution, Documents,
Workflows, Integrations, Imports, Connectors, EWP, History — formano la barra delle schede
in alto. All'interno di una famiglia, le sottosezioni si scelgono in un **pannello
laterale sinistro**, che resta visibile mentre lavorate; il percorso di navigazione
ricorda sempre dove vi trovate, e l'indirizzo di ogni schermata si condivide così com'è.

## Campus

**A cosa serve.** Dichiarare i campus del vostro istituto (nome, città, paese,
un campus principale), per collegare gli studenti a un campus e rispecchiare
la vostra struttura reale.

**Per chi.** <span class="al-audience">responsabile RI / admin</span>

**Come funziona.** Una schermata di gestione (**Impostazioni ▸ Institution ▸ Campuses**) elenca i
campus con il numero di studenti collegati a ciascuno. L'eliminazione è bloccata
se vi sono ancora studenti collegati, per evitare qualsiasi perdita di legame.

**Ogni campus porta il proprio indirizzo postale e la propria e-mail.** Lo stesso modulo serve
ovunque — qui, in Il mio istituto e sulla scheda di un partner: nome, indirizzo,
città, paese, e-mail, campus principale. Un campus senza indirizzo né e-mail propri mostra,
in grigio, quelli del campus principale. L'indirizzo e l'e-mail di un istituto risiedono
quindi sul suo campus principale.

Tre colonne contano gli studenti di ogni campus: **Total students**, **Incoming** e
**Outgoing**. Finché alcuni dei vostri studenti non hanno alcun campus, un riquadro li elenca: li
spuntate e scegliete il campus a cui collegarli (**Attach to**). Nulla viene collegato
automaticamente; il riquadro scompare quando ciascuno ha il suo campus.

![Schermata dei campus](../assets/screenshots/parametres-campus.png)

*Le vostre sedi fisiche, con il numero di studenti collegati a ciascuna.*

**Caso d'uso.**
> Una scuola con più sedi dichiara i campus di Parigi e di Lione, poi vi assegna
> i suoi studenti.


## Componenti (OUnits)

**A cosa serve.** Tenere aggiornate le componenti EWP del vostro istituto
(facoltà, dipartimenti), affinché gli scambi di dati Erasmus (EWP) facciano
riferimento alle sottostrutture corrette.

**Per chi.** <span class="al-audience">responsabile RI / admin</span>

**Come funziona.** Una schermata di gestione elenca le componenti, ciascuna con un
nome, una descrizione facoltativa e un identificativo. Il funzionamento riprende
quello dei campus.

**Caso d'uso.**
> L'ufficio dichiara la « Facoltà di ingegneria » come componente con il suo
> identificativo EWP.


## Livelli di studio personalizzati

**A cosa serve.** Denominare i vostri livelli di studio con il vostro vocabolario (per
esempio « Aéro 4 », « M1 Ingé ») mantenendo in secondo piano una
corrispondenza standard (EQF) — affinché i menu a tendina risultino familiari
al vostro team e gli scambi EWP restino conformi agli standard.

**Per chi.** <span class="al-audience">responsabile RI / admin</span>

**Come funziona.** Una schermata di gestione (**Impostazioni ▸ Institution ▸ Academic Levels**) consente di
creare, modificare ed eliminare le vostre etichette di livello, ciascuna associata a un livello
EQF. Ogni riga indica quanti posti o accordi utilizzano quel livello. Le
etichette doppie vengono rifiutate.

![Livelli di studio personalizzati](../assets/screenshots/parametres-niveaux.png)

*Le vostre etichette di livello, ciascuna collegata a un livello europeo e con la sua direzione, con il numero di studenti, di istituti e di posti che ne dipendono.*

**Caso d'uso.**
> Una scuola di ingegneria definisce « Aéro 4 » associato all'EQF 7, per filtrare
> campagne e accordi secondo i suoi veri nomi di livello.


## I percorsi di mobilità

**A cosa serve.** Comporre, in **Settings ▸ Workflows**, l'elenco di ciò che uno
studente deve fare durante la sua mobilità — sia per chi inviate sia per chi
accogliete.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.** È il laboratorio: qui si costruisce un percorso, lo si duplica, lo
si archivia. Il collegamento, invece, avviene altrove — su una campagna o su una sessione
di accoglienza. Tutto è dettagliato nella pagina [Percorsi di mobilità](parcours.md), e una
**guida** è posta accanto al laboratorio nello strumento.

Il **monitoraggio degli studenti** di un percorso non si legge più qui: vive dove seguite
le mobilità — la scheda **Mobility** di una campagna per gli uscenti,
**Incoming ▸ Mobility** per gli entranti. In queste tabelle, il nome del percorso riporta
al suo editor; un vecchio link di monitoraggio apre direttamente l'editor del percorso.

## Connectors: e-mail, calendario, API

**A cosa serve.** Riunire nello stesso posto i tre modi di collegare AroundLink a ciò
che già usate.

**Per chi.** <span class="al-audience">tutto il team mobilità, e il vostro reparto IT per l'API</span>

**Come funziona.** **Impostazioni ▸ Connectors** porta tre sezioni:

| Collegamento | Che cosa fa |
|---|---|
| **Email** | l'add-in Outlook archivia i vostri scambi sulla scheda del contatto — vedere [E-mail e connettori](emails.md) |
| **Calendar** | la vostra [agenda](agenda.md) letta da Outlook, Google Calendar o Apple Calendario, in sola lettura |
| **API** | i vostri sistemi leggono e scrivono dati AroundLink |

La sezione **API** propone due tipi di chiavi:

| Chiave | A chi appartiene | I suoi diritti |
|---|---|---|
| **Chiave di integrazione** | all'istituto; porta un nome (« Software di segreteria ») e sopravvive alla partenza di chi l'ha creata | quelli del ruolo scelto alla sua creazione, nulla di più |
| **Chiave personale** | a voi soltanto; rigenerarla lascia funzionare quella di un collega | tutti i vostri |

Per un sistema che gira da solo, prendete una **chiave di integrazione** e assegnate al suo ruolo
solo ciò di cui l'integrazione ha bisogno. Una chiave viene mostrata una sola volta: copiatela
subito. La data di ultimo utilizzo, su ogni riga, dice se l'integrazione gira ancora.

Il dettaglio tecnico per il vostro reparto IT — autenticazione, esempi, errori, limiti — è in [API e integrazioni (IT)](../api/index.md).

!!! warning "Una chiave è una credenziale sensibile"
    Non diffondetela mai pubblicamente. Se ha potuto essere esposta, sostituitela: la vecchia
    smette di funzionare immediatamente.

**Caso d'uso.**
> Il reparto IT della scuola crea una chiave di integrazione « Software di segreteria » con un ruolo limitato
> agli studenti uscenti. Quando lo sviluppatore che l'ha creata lascia l'istituto, il suo
> account viene eliminato: l'integrazione continua a girare.


## Importare un file

**A cosa serve.** Caricare i vostri dati da un foglio di calcolo, vedendo che cosa accadrà
prima che nulla venga scritto.

**Per chi.** <span class="al-audience">responsabile RI / admin</span>

**Come funziona.** **Impostazioni ▸ Imports**, oppure il pulsante **Import / Export** di un
elenco. Quattro fasi:

1. **File** — che cosa importate (studenti, classifica, borsisti, istituti,
   contatti, le quattro famiglie di accordi, contenuti studenti, FAQ, link, corsi, campus),
   poi il vostro file: xlsx, xls o csv, 10 000 righe al massimo. **Download a template**
   fornisce il modello. Una riga la cui chiave esiste già aggiorna la scheda; altrimenti la crea.
2. **Match your columns** — ogni colonna del vostro file di fronte al campo AroundLink; i
   campi obbligatori sono segnalati.
3. **Review before importing** — ogni riga: pronta, in errore o da decidere. Le celle
   si correggono sul posto. Un valore sconosciuto non viene **mai creato senza il vostro accordo**. Per
   un duplicato, scegliete se compilare solo i campi vuoti, sostituire, o creare
   una nuova scheda. Quando il valore in errore indica qualcosa che vi appartiene —
   un partner, un campus, un livello, un periodo, un tag — la schermata propone di **scegliere
   la scheda giusta nel vostro stesso elenco**, con una ricerca; se lo stesso valore ricorre
   su più righe, una casella corregge tutte quelle righe in una volta, e potete
   sempre digitare un altro valore al suo posto.
4. **Import N rows**. Oltre le 500 righe, l'importazione gira in secondo piano: una
   notifica e un'e-mail vi avvisano alla fine.

![La prima fase dell'importazione](../assets/screenshots/parametres-import.png)

*Impostazioni ▸ Imports: si sceglie che cosa importare, si deposita il file, e le quattro fasi si susseguono in alto.*

La scheda **History** elenca le vostre importazioni. **Undo import** ritira ciò che un'importazione ha creato e
ripristina ciò che ha modificato — tranne ciò che qualcuno ha cambiato da allora, e tranne se ha toccato
studenti già impegnati in una mobilità.

Le vecchie pagine di importazione di **Impostazioni ▸ Integrations** restano disponibili.

**Caso d'uso.**
> L'ufficio carica 2 000 studenti. L'anteprima segnala 12 coorti sconosciute: le crea
> con un clic, corregge tre e-mail, avvia l'importazione e chiude la scheda; l'e-mail di fine arriva
> dieci minuti dopo.


## Eliminazioni protette

**A cosa serve.** Impedirvi di eliminare un'impostazione ancora usata da qualche
parte, e dirvi precisamente dove serve.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.** I vostri campus, periodi, livelli di studio, tipi di documenti
e tag mostrano un contatore di utilizzo. Finché non è a zero, l'eliminazione
viene rifiutata e il dettaglio vi indica che cosa vi è collegato — un accordo,
una campagna, un fascicolo studente.

Restate liberi di rinominare un elemento in qualsiasi momento: la modifica si propaga
ovunque compaia, senza rompere nulla.

**Caso d'uso.**
> Il coordinatore vuole eliminare un periodo diventato inutile; il contatore gli
> mostra che serve ancora in tre accordi, che corregge prima di riprovare.

## Tag

**A cosa serve.** Creare le vostre etichette per organizzare i vostri studenti e
i vostri istituti partner secondo i vostri criteri — una coorte, un
programma, un gruppo di destinazioni, un punto di attenzione.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.** Ogni tag porta un nome e un colore, e si applica a
uno dei tre perimetri seguenti:

- **Generale** — proposto sia sugli studenti sia sui partner
- **Studente** — proposto solo sugli studenti
- **Istituto** — proposto solo sui partner, e utilizzabile come
  filtro di campagna

Una volta creati i vostri tag, li applicate dagli elenchi di studenti o di
partner. Selezionate più righe per aggiungerne o toglierne
all'intera selezione in una sola volta.

![Schermata dei tag](../assets/screenshots/parametres-tags.png)

*I vostri tag, il loro perimetro e il loro colore, con il numero di istituti e di studenti su cui ciascuno è applicato.*

**Caso d'uso.**
> Il coordinatore crea un tag « Scambio doppio diploma » sul perimetro
> Istituto, lo applica ai suoi dodici partner interessati, poi se ne serve
> per restringere le destinazioni di una campagna.

!!! warning "Perimetro e filtri di campagna"
    Un tag che cambia perimetro dopo essere stato usato in una campagna smette
    di esservi preso in considerazione. Verificate le vostre campagne in corso prima di modificare il
    perimetro di un tag esistente.

## Filtri studenti

**A cosa serve.** Descrivere i vostri studenti con i vostri criteri — e, quando
lo decidete, rendere questi criteri visibili ai vostri studenti nella loro ricerca
di destinazione.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.** Un filtro studente porta un nome e un colore, e
si applica agli studenti o agli istituti. Lo applicate dalla scheda
di uno studente, proprio accanto ai suoi tag, e lo ritrovate come colonna nei
vostri elenchi: si ordina e si filtra come le sue vicine.

La differenza con un tag sta in una frase: **un tag resta da voi, un
filtro studente si mostra**. Spuntate « Visible aux étudiants » e il valore
compare in « Find your exchange », dove i vostri studenti lo scelgono come un
paese o una lingua. « Match my profile » preseleziona allora i valori che
lo studente porta già.

![Filtri studenti](../assets/screenshots/parametres-filtres-etudiants.png)

*I vostri filtri, il loro colore, e il numero di istituti e di studenti su cui ciascuno è applicato.*

**Caso d'uso.**
> Il coordinatore crea il filtro « Doppio diploma », lo applica agli studenti
> interessati e lo rende visibile. Uno studente che lo porta apre la sua ricerca di
> destinazione: il filtro è già spuntato, e vede solo le destinazioni che
> lo riguardano.

### Tag o filtro studente?

I due oggetti si somigliano — un nome, un colore, applicati su schede — ed è
proprio questo che li fa confondere. Rispondono però a due domande
opposte.

| | Tag | Filtro studente |
|---|---|---|
| **Chi vede il valore** | Il vostro istituto, e lui soltanto | Anche i vostri studenti, non appena spuntate « Visible aux étudiants » |
| **A che cosa serve** | Organizzare il vostro lavoro | Aiutare lo studente a riconoscersi e a scegliere |
| **Dove compare** | I vostri elenchi, i vostri filtri di campagna | I vostri elenchi **e** la schermata di ricerca di destinazione dello studente |
| **« Match my profile »** | Senza effetto | Preseleziona i valori che lo studente porta |
| **Perimetri possibili** | Generale, Studente, Istituto | Studenti, Istituti |

![Applicare filtri studenti su una selezione](../assets/screenshots/partenaires-filtres-etudiants.png)

*I filtri studenti applicati su una selezione di istituti — sono questi che i vostri studenti ritroveranno nella loro ricerca.*

![Applicare tag sulla stessa selezione](../assets/screenshots/partenaires-tags.png)

*I tag, nello stesso posto e sulla stessa selezione — ma loro non escono dal vostro istituto.*

La regola di decisione sta in una domanda: **chi deve vedere questo valore?**

Un punto di attenzione interno, un promemoria per il team, un controllo amministrativo, una nota che
appartiene solo a voi: è un **tag**. Una caratteristica che lo studente riconosce
come propria e sulla quale sceglierà la sua destinazione: è un **filtro studente**.

!!! note "La parola « tag » non compare mai in questa schermata"
    È voluto. Mescolare i due vocabolari è esattamente ciò che porta a mettere
    un'informazione interna là dove gli studenti la leggeranno.

## Viste salvate

**A cosa serve.** Ritrovare con un clic un'impostazione di tabella — colonne, filtri, ordinamento
— senza ricostruirla.

**Come funziona.** Vedere [I vostri elenchi](listes.md#salvare-una-vista): le viste sono
condivise con il vostro team, e il segnalibro dice se la schermata corrisponde ancora alla vista.


## Team e inviti

**A cosa serve.** Gestire i membri del vostro ufficio: preparare i loro account in
anticipo, poi aprire loro l'accesso al momento giusto. Ideale per un avvio collettivo il
giorno del lancio.

**Per chi.** <span class="al-audience">admin</span>

**Come funziona.** Create gli account del team in uno stato « in
attesa », senza invio di e-mail. Il giorno previsto, aprite l'accesso singolarmente
oppure per tutti gli account in attesa insieme: ogni membro riceve allora il suo
invito. Gli invii sono tolleranti agli errori — un singolo fallimento non interrompe
l'insieme.

**Caso d'uso.**
> Durante l'avvio, l'admin prepara 8 account (in attesa), poi clicca
> su « Invia tutti gli accessi » il giorno del lancio.


## Ciò che i vostri studenti vedono

**A cosa serve.** Impostare due informazioni sensibili che i vostri studenti vedono — o non
vedono — senza che ciò cambi nulla per il vostro team.

**Per chi.** <span class="al-audience">admin</span>

**Come funziona.** Due interruttori, indipendenti l'uno dall'altro.

**La classifica.** Per impostazione predefinita, uno studente vede la sua posizione nella sua coorte sul proprio
profilo. Potete nascondergliela: voi e il vostro team continuate a vederla, lui no.

**Il numero di posti.** Per impostazione predefinita, i vostri studenti vedono quanti posti aprite su
ogni partner e ogni periodo. Potete mostrare soltanto l'esistenza di un posto
disponibile, senza il numero.

![Impostazioni della vista studente](../assets/screenshots/parametres-vue-etudiante.png)

*I due interruttori, con sotto ciascuno la frase che dice che cosa vedrà lo studente.*

**Caso d'uso.**
> L'istituto non desidera che la classifica circoli tra gli studenti prima della
> commissione. L'admin la nasconde per la durata della campagna, e la ripristina poi — i
> coordinatori, invece, l'hanno vista per tutto il tempo.

## Ruoli e permessi

**A cosa serve.** Definire chi può fare che cosa, e **su chi** — adattando gli accessi alla
vostra organizzazione anziché a una suddivisione imposta.

**Per chi.** <span class="al-audience">admin</span>

**Come funziona.** Un ruolo si costruisce in due tempi.

**Prima il suo perimetro**, cioè ciò su cui si applica. Quattro domande, in questo
ordine: gli **ambiti operativi** interessati, la **direzione** (solo uscenti, solo
entranti, o entrambi), i **campus**, le **coorti**. Gli elenchi proposti sono
quelli delle vostre impostazioni, mai un elenco generico. Non spuntare nulla sui campus o
sulle coorti significa « tutti ».

L'ambito si sceglie per primo perché sfoltisce il seguito: impostare dei diritti e poi
scoprire che la metà scompare sarebbe lavoro buttato.

**Poi i suoi diritti**, riga per riga, con quattro livelli:

| Livello | Che cosa consente |
|---|---|
| **Nessuno** | Nulla. Applicato su una categoria, chiude tutto ciò che essa contiene. |
| **Consultare** | Consultare e cercare. Nessuna modifica esce dallo strumento. |
| **Preparare** | Creare, modificare, depositare — il fascicolo avanza, all'interno. |
| **Decidere** | Validare, rifiutare, inviare, eliminare, esportare — questo esce dallo strumento. |

Il confine utile è questo: **« Preparare » fa avanzare un fascicolo da voi,
« Decidere » lo fa uscire**. I quattro livelli sono posti fianco a fianco su ogni riga,
senza menu a tendina: vedere il valore vicino fa parte dell'informazione.

![Il selettore di livelli](../assets/screenshots/parametres-role-niveaux.png)

*Una riga di diritti: i quattro livelli allineati, quello che si applica a colori, e la freccia che riporta la riga a ciò da cui eredita.*

![Il perimetro di un ruolo](../assets/screenshots/parametres-role-perimetre.png)

*La fase del perimetro: gli ambiti operativi, la direzione, i campus e le coorti. Non spuntare nulla sui campus o sulle coorti equivale a coprirli tutti.*

![L'albero dei diritti](../assets/screenshots/parametres-roles.png)

*L'albero completo: ogni sezione dell'applicazione, e sotto di essa le azioni che un ruolo può portare.*

**Confrontare due ruoli.** Un pulsante mostra lo stesso albero con una colonna per ruolo. È
così che si risponde a « chi può validare una borsa, esattamente? » senza aprire i ruoli uno
per uno — e che si scopre in tempo che nessuno lo può fare, perché ciascuno credeva che
fosse l'altro.

![Confronto di ruoli](../assets/screenshots/parametres-roles-comparaison.png)

*Lo stesso albero, una colonna per ruolo: si legge d'un fiato chi decide, chi prepara e chi non vede nulla.*

**Che cosa copre il perimetro.** Un ruolo limitato a dei campus, delle coorti, una direzione
o degli ambiti operativi vede solo i suoi studenti **ovunque**: elenchi, fascicoli, contratti
pedagogici, documenti, campagne e nomination, accoglienza degli entranti, solleciti,
comunicazioni, borsa, esportazioni. Può agire solo su di loro; un link diretto verso uno
studente fuori perimetro viene rifiutato. Uno studente senza campus non è visibile a un ruolo
limitato a certi campus.

**Ogni livello conta.** **Consultare** non consente alcuna modifica, **Preparare** non consente
di decidere né di eliminare: ogni azione verifica il livello del ruolo.

**Una rete di sicurezza.** Non potete togliere l'ultimo amministratore del vostro istituto, e
ogni account del team ha un ruolo: un invito senza ruolo viene rifiutato.

**Che cosa vedono gli altri.** Quando un diritto manca, la schermata lo dice invece di far
finta: una fascia annuncia la sola lettura, e una nota spiega che uno studente è
fuori dal vostro perimetro.

**Caso d'uso.**
> La responsabile crea un ruolo « Addetto agli entranti »: perimetro limitato agli entranti e al
> campus di Lione, « Decidere » sui documenti, « Consultare » sugli accordi, « Nessuno »
> sulla borsa.

## I miei permessi

**A cosa serve.** Vedere da soli che cosa si ha il diritto di fare, e su chi.

**Per chi.** <span class="al-audience">ogni membro del team</span>

**Come funziona.** La schermata enuncia i vostri diritti in chiaro e ricorda il vostro perimetro.

Non è protetta da alcun permesso, ed è voluto: più un ruolo è ristretto,
più la persona ha bisogno di capire perché una schermata le è chiusa. Senza di essa, ogni
restrizione sembra un guasto, e qualcuno deve andare a leggere la configurazione al suo posto.

![I miei permessi](../assets/screenshots/parametres-mes-permissions.png)

*I vostri diritti enunciati in frasi — di chi vedete i fascicoli, e che cosa potete fare in ogni sezione.*

## Scheda di un contatto

**A cosa serve.** Riunire su un'unica schermata tutto ciò che sapete di un contatto, che sia
una persona della vostra rubrica, un membro del vostro team, o entrambi.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.** Un contatto di rubrica e un account di accesso indicavano
in precedenza due schede distinte, senza legame tra loro. Ora si tratta di **un solo
contatto, una sola pagina**: le vostre griglie di contatti e l'elenco del vostro team portano allo
stesso posto, e vi vedete sia i suoi recapiti sia lo stato del suo accesso.

## Rubrica degli utenti

**A cosa serve.** Una visione d'insieme, in sola lettura, di tutti gli
utenti collegati al vostro istituto — studenti, membri del team e
utenti partner invitati — filtrabile per tipo, stato e ricerca libera.

**Per chi.** <span class="al-audience">responsabile RI / admin</span>

**Come funziona.** Una pagina raggruppa l'insieme degli utenti
dell'organizzazione e consente di filtrarli per categoria, per stato o per
nome/e-mail.

**Caso d'uso.**
> L'admin cerca un utente per e-mail per verificarne lo stato e la
> categoria.

