---
questions:
  - Come chiedo le loro nomine ai miei partner?
  - Come importo un elenco di studenti in entrata?
  - Come so chi ha risposto al mio invito?
  - Un partner non nomina nessuno quest'anno, come me lo dice?
---
# Studenti in entrata

Gli studenti che accogliete, compresi quelli che i vostri partner vi nominano. Quelli che
inviate hanno [il loro elenco](etudiants.md), e ciascuno ha [la sua pratica](fiche-etudiant.md).

## Studenti in entrata

**A cosa serve.** Seguire gli studenti che i vostri partner vi inviano, dalla
nomina fino alla fine del loro soggiorno.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.** Due schede separano ciò che vi viene proposto da ciò che avete
accettato: *Nominations* per le proposte in attesa della vostra decisione,
*I miei studenti* per quelli che accogliete effettivamente. Uno studente in entrata
compare fin dalla nomina, ancor prima di avere un account.

Una volta accettata la nomina, gli aprite il suo accesso: riceve le sue
credenziali e può completare la sua pratica. L'elenco si ordina, si filtra e si
tagga esattamente come quello degli studenti in uscita.

![Elenco degli studenti in entrata](../assets/screenshots/etudiants-entrants.png)

*I vostri studenti in entrata, con il loro livello, il loro anno e lo stato del loro accesso alla piattaforma.*

**Caso d'uso.**
> Un'università partner nomina dodici studenti; il coordinatore ne accetta
> undici, ne rifiuta uno, poi apre gli accessi agli undici selezionati.

## Gli inviti alla nomina (Calls)

**A cosa serve.** Chiedere ufficialmente ai vostri partner di nominare gli studenti
che vi inviano, senza sollecitare per e-mail — se ne occupa lo strumento, e voi vedete chi ha
risposto.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.** **Incoming ▸ Calls**, pulsante **Ask nomination**. La finestra *Ask for
their nominations* si compila in due tappe:

- **Settings** — il titolo, l'anno accademico, i periodi richiesti, le informazioni
  richieste per ogni studente (periodo di mobilità, livello, ambito di studi, nazionalità,
  data di nascita, GPA, livello di lingua) e un messaggio personale facoltativo. Due
  interruttori: **Blocking deadline** (passata la data, il partner non può più inviare
  studenti) e **Partner may exceed the planned places**. Potete collegare gli
  studenti ricevuti a un percorso di accoglienza, oppure scegliere **No workflow for now**.
- **Recipients** — gli istituti destinatari, ciascuno con il suo indirizzo, il suo accordo e
  i suoi posti previsti; **Plan places** si imposta senza uscire dalla finestra.

**Ask N** invia tutto. Ogni partner riceve **un'e-mail al suo contatto principale** con
un pulsante che lo porta dritto alla pagina di risposta — **Nominate my students** se ha già un
account, altrimenti un accesso gratuito viene creato al passaggio — più una notifica nella sua
campanella se usa già lo strumento.

!!! tip "I solleciti sono automatici"
    Un promemoria parte **7 giorni** dopo l'invio se il partner non ha ancora nominato
    nessuno, poi **48 ore prima di ogni scadenza**. Non dovete fare nulla, e un partner
    che ha risposto «nessuna nomina quest'anno» non viene più sollecitato.

La tabella degli inviti segue il resto: lo stato di ogni invito (**Open**, **Closed**, **Always
open**), quanti istituti hanno risposto, quanti studenti restano da decidere e il
dettaglio per partner — *Answered*, *No nomination this year* oppure *No answer yet*. Una riga
a parte raggruppa le nomine inviate **al di fuori di ogni invito**. A ogni risposta, una
notifica vi avvisa.

Un invito già inviato si modifica: **Edit call** riapre la finestra precompilata, i nuovi
destinatari vengono invitati, e un istituto rimosso viene avvisato che non si attende più nulla
da lui.

![La tabella degli inviti alla nomina](../assets/screenshots/appels-suivi.png)

*Ogni invito con la sua scadenza, gli istituti che hanno risposto e gli studenti che restano da decidere.*

**Caso d'uso.**
> A febbraio, la coordinatrice invia un invito «Fall 2027» ai suoi trenta partner
> europei. Venti rispondono nella settimana; gli altri dieci vengono sollecitati
> automaticamente, senza che lei scriva una sola e-mail.

## Importare studenti in entrata in una sessione di accoglienza

**A cosa serve.** Far entrare in un colpo solo un elenco di studenti in entrata — ricevuto per
e-mail o estratto da un altro strumento — direttamente in un percorso di accoglienza.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.** Nell'elenco degli studenti in entrata, **Import / Export ▸ Import** apre
l'importazione *Incoming students*. Il file porta l'e-mail dello studente, il suo nome e il suo
cognome, il suo istituto di origine (codice, dominio o identificativo del registro mondiale), il suo
livello e la **sessione di accoglienza** che lo riceve.

Ogni riga fa esattamente ciò che farebbe **Accept**: la nomina è approvata
sull'accordo con l'istituto di origine, e lo studente entra nel percorso della
sessione. **Nessun accesso viene inviato**: aprite gli account quando lo decidete voi.
L'e-mail funge da chiave: reimportare lo stesso file aggiorna invece di duplicare, e
la schermata di controllo annuncia queste righe come aggiornamenti.

Una riga viene rifiutata — e dice perché — quando nessun accordo vi lega all'istituto
di origine, quando l'e-mail appartiene a uno studente di un altro istituto, oppure quando il
percorso della sessione è vuoto o archiviato.

**Caso d'uso.**
> Un'università partner invia il suo elenco di quattordici studenti in allegato. Il
> coordinatore lo carica così com'è: quattordici studenti in entrata raggiungono la sessione «Spring
> intake», già collegati all'accordo giusto.
