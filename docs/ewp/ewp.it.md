# Rete EWP (Erasmus Without Paper)

EWP (Erasmus Without Paper) è lo standard europeo di interoperabilità che consente
agli uffici delle relazioni internazionali di scambiare i propri dati di mobilità in
modo interamente digitale, senza carta né e-mail manuali. AroundLink collega
il vostro istituto a questa rete: i vostri accordi interistituzionali, contratti
pedagogici, certificati di voti e nomination circolano direttamente da software a
software con le vostre università partner. Concretamente, un accordo firmato da voi
compare presso il partner, un voto inserito qui parte verso l'università di origine
dello studente, e ogni modifica notifica automaticamente l'altra parte.

!!! info "Siete un reparto IT / integratore?"
    Questa pagina descrive il **valore** di ogni componente. Per l'elenco degli endpoint,
    dei metodi, delle versioni di API e i link alle specifiche ufficiali EWP,
    vedere il [Riferimento delle API EWP](reference-api.md).

## Scoperta / Manifest

**A cosa serve.** Il manifest è il biglietto da visita digitale del vostro
istituto sulla rete EWP. Indica a tutte le università partner
quali servizi proponete e come raggiungervi in modo affidabile. Senza di esso,
nessun partner può scoprirvi né scambiare alcunché con voi.

**Per chi.** <span class="al-audience">istituto partner / admin</span>

**Come funziona.** AroundLink pubblica e tiene aggiornato questo manifest per il vostro
istituto. Un partner (o la rubrica centrale della rete) lo consulta per
sapere che siete in grado di scambiare accordi, contratti pedagogici, certificati di voti e
nomination, poi stabilisce una relazione di fiducia. Tutto è automatico: non
avete nulla da pubblicare manualmente.

**Caso d'uso.**
> Un'università spagnola vi aggiunge come partner; il suo software legge il vostro
> manifest e scopre subito che può inviarvi un accordo digitale.


## Echo

**A cosa serve.** Echo è un test di connettività: conferma che il vostro
istituto e un partner riescono effettivamente a raggiungersi e ad autenticarsi
a vicenda. È lo strumento di diagnostica usato al momento di collegare un nuovo
partner, prima che circolino i dati reali.

**Per chi.** <span class="al-audience">istituto partner / admin</span>

**Come funziona.** Una chiamata di prova restituisce esattamente le informazioni
inviate, accompagnate dall'identità verificata del chiamante. Una risposta corretta
dimostra che il collegamento e la fiducia tra i due istituti funzionano.

**Caso d'uso.**
> Durante l'integrazione di un partner, il team invia una chiamata Echo; una risposta
> riuscita conferma che la stretta di mano di fiducia è operativa.


## Institutions

**A cosa serve.** Questo componente pubblica l'identità di base del vostro istituto
(il suo nome ufficiale) a partire dal suo identificativo. Consente ai partner
di mostrare un nome leggibile anziché un codice tecnico nelle loro schermate.

**Per chi.** <span class="al-audience">istituto partner</span>

**Come funziona.** Un partner fornisce uno o più identificativi
di istituto e riceve in cambio i nomi corrispondenti. Le sue interfacce possono
allora presentare i vostri accordi e mobilità con una denominazione umana.

**Caso d'uso.**
> Un partner mostra « Institut Polytechnique des Sciences Avancées » accanto a un
> accordo in entrata, anziché l'identificativo tecnico dell'istituto.


## Factsheet (scheda istituto)

La factsheet è la scheda pratica del vostro istituto: date di nomination e
di candidatura, contatti alloggio / visto / assicurazione, accessibilità, termini di
decisione e di certificato di voti. AroundLink copre tre usi complementari.

### Pubblicare la vostra factsheet

**A cosa serve.** Diffondete a tutta la rete le vostre informazioni pratiche, affinché
i partner informino i loro studenti uscenti senza doverVi scrivere.

**Per chi.** <span class="al-audience">istituto partner</span>

**Come funziona.** Non appena un partner richiede la vostra scheda, AroundLink la
genera a partire dalle informazioni inserite dal vostro ufficio e la restituisce in un
formato conforme alla rete.

**Caso d'uso.**
> Un partner consulta la vostra factsheet e vede le vostre scadenze di candidatura
> senza dover inviare un'e-mail all'ufficio delle relazioni internazionali.

### Modificare la vostra factsheet

**A cosa serve.** Mantenete, da un semplice modulo, il contenuto della
scheda che sarà diffusa all'insieme dei vostri partner.

**Per chi.** <span class="al-audience">responsabile RI</span>

**Come funziona.** Dalla schermata dedicata del vostro spazio, compilate e
aggiornate le rubriche della scheda. I campi compilati male (per esempio un
numero di telefono senza prefisso) vengono segnalati prima del salvataggio.

**Caso d'uso.**
> Il responsabile RI aggiorna le date di nomination del semestre di primavera;
> la nuova scheda è subito disponibile per i partner.

### Recuperare la factsheet di un partner

**A cosa serve.** Importate su richiesta la scheda pratica di un partner,
per ritrovare le sue date e i suoi contatti direttamente in AroundLink anziché
cercarli altrove.

**Per chi.** <span class="al-audience">responsabile RI</span>

**Come funziona.** Dalla scheda di un istituto partner, un'azione di
sincronizzazione va a cercare la sua factsheet sulla rete e la memorizza da voi. I
campi che avete bloccato manualmente non vengono mai sovrascritti; se il
partner non espone alcuna scheda, i vostri dati inseriti a mano vengono conservati.

**Caso d'uso.**
> Prima di una campagna, il responsabile sincronizza la factsheet di un partner per
> mostrare i suoi termini di decisione direttamente nel fascicolo dell'accordo.


## IIA — accordi interistituzionali

Lo scambio di accordi interistituzionali (IIA) è la funzione di punta: negoziare,
confrontare e firmare accordi Erasmus+ bilaterali senza carta, con una copia
condivisa tra i due istituti. Corrisponde agli **accordi** in
AroundLink.

**A cosa serve.** Gestite tutto il ciclo di vita di un accordo — contenuto,
condizioni di mobilità, contatti, date di firma — in modo digitale e
condiviso con il partner. Basta versioni PDF divergenti scambiate per e-mail:
le due parti lavorano su un unico riferimento.

**Per chi.** <span class="al-audience">responsabile RI / istituto partner</span>

**Come funziona.** Il partner può elencare e consultare gli accordi che
condivide con voi. Ogni istituto approva la versione esatta che ha sotto gli
occhi; quando entrambi hanno approvato, l'accordo è in vigore. Qualsiasi modifica da una
parte notifica automaticamente l'altra, che recupera la versione aggiornata.

**Caso d'uso.**
> Modificate il numero di posti di un accordo; il partner viene notificato, recupera
> la nuova versione, la approva, e l'accordo passa a « in vigore » da entrambe le parti.

### Notifica di modifica (CNR) e revisione

**A cosa serve.** Quando un partner modifica un accordo, venite avvisati e
decidete campo per campo che cosa accettate, anziché subire una sovrascrittura
automatica. È la protezione che tutela l'integrità dei vostri dati.

**Per chi.** <span class="al-audience">responsabile RI</span>

**Come funziona.** Una notifica di modifica attiva il recupero della
versione del partner. AroundLink prepara un confronto affiancato e mette la
proposta in attesa di revisione (mai applicata automaticamente); il coordinatore
viene avvisato per e-mail. Accetta i campi desiderati, l'accordo torna allora in
bozza per una nuova approvazione, oppure rifiuta senza toccare i suoi dati.

**Caso d'uso.**
> Un partner cambia una lingua di insegnamento; il coordinatore vede la
> differenza, accetta questa sola modifica e lascia il resto invariato.


## OLA — contratti pedagogici (Learning Agreements)

Scambio e co-firma digitali dei contratti pedagogici (OLA) degli studenti che
inviate in mobilità. Vedere anche la pagina [Learning Agreement](../etablissement/fiche-etudiant.md#contratto-formativo-learning-agreement-ola).

**A cosa serve.** Pubblicate i contratti pedagogici dei vostri studenti uscenti
— corsi seguiti, corsi riconosciuti al ritorno, firme — affinché l'università
ospitante li rilegga e li firmi online. Il va e vieni di convalida avviene senza
carta.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore / istituto partner</span>

**Come funziona.** L'università ospitante può elencare e recuperare i contratti
dei vostri studenti, poi approvarli o chiedere modifiche. All'approvazione,
la sua firma viene registrata; quando entrambe le parti hanno firmato, il contratto è
convalidato. Se il partner segnala una modifica dalla sua parte, AroundLink recupera
automaticamente la versione aggiornata.

**Caso d'uso.**
> L'università ospitante approva online il contratto pedagogico di uno studente; lo
> stato passa a « convalidato » in AroundLink e il riconoscimento è avviato.


## Transcript (ToR — certificato di voti)

Invio digitale dei certificati di voti degli studenti che **accogliete**, verso la loro
università di origine. Vedere anche [Transcript of Records](../etablissement/fiche-etudiant.md#certificato-esami-transcript-of-records).

**A cosa serve.** Trasmettete il certificato ufficiale (corsi, voti, crediti ECTS,
superato / non superato) dei vostri studenti entranti, affinché il loro istituto di origine
importi i risultati e conceda il riconoscimento senza certificato cartaceo.

**Per chi.** <span class="al-audience">coordinatore / istituto partner</span>

**Come funziona.** L'istituto di origine può elencare e recuperare i certificati
dei suoi studenti che hanno studiato da voi. Il certificato viene trasmesso in un formato
europeo normalizzato, pronto per essere importato e riconosciuto automaticamente.

**Caso d'uso.**
> Al termine degli esami, il software del partner recupera il certificato del suo studente
> e riconosce automaticamente i crediti ottenuti.


## Nomination (mobilità in uscita)

Nomination digitale degli studenti che inviate a un partner, e ricezione della
sua decisione. Vedere anche [assegnazione](../etablissement/campagnes.md).

**A cosa serve.** Trasmettete ogni nomination di studente uscente (identità,
ambito di studi, livello, accordo di riferimento) affinché l'università ospitante
l'accetti o la rifiuti digitalmente, con una cronologia tracciata della decisione.

**Per chi.** <span class="al-audience">responsabile RI / istituto partner</span>

**Come funziona.** L'università ospitante può elencare e consultare le
nomination che le indirizzate, poi approvarle o rifiutarle. La decisione
torna in AroundLink e aggiorna lo stato dello studente, con la traccia del
firmatario o del motivo di rifiuto.

**Caso d'uso.**
> Nominate una studentessa a Milano; l'ufficio milanese approva tramite la rete e lo
> stato della studentessa passa a « approvato » in AroundLink, con il firmatario.


## Fondamenta tecniche

**A cosa serve.** Sotto ogni scambio si trovano i meccanismi che garantiscono
che i dati arrivino al partner giusto, intatti e da fonte certificata. Sono
invisibili per l'utente ma indispensabili alla fiducia della rete.

**Per chi.** <span class="al-audience">admin</span>

**Come funziona.** Ogni messaggio scambiato è firmato e verificato, così che
ogni istituto sappia con certezza chi gli parla. Una rubrica centrale della rete
consente di ritrovare l'indirizzo e l'identità di ogni partner prima di
trasmettergli alcunché.

**Caso d'uso.**
> Prima di inviare un accordo, AroundLink consulta la rubrica per localizzare il
> partner e firma il messaggio affinché sia accettato come autentico.

