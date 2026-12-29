# Piattaforma e sicurezza

AroundLink è una piattaforma **SaaS multi-istituto**. Questa pagina descrive il
modello trasversale: l'isolamento dei dati, i tipi di account, la gestione dei
diritti, l'accesso e le offerte commerciali. Il funzionamento di dettaglio di ogni
schermata è descritto nei moduli dedicati — qui si definisce il quadro.

## Isolamento dei dati (multi-istituto)

**A cosa serve.** Ogni istituto cliente vede solo i propri dati —
studenti, partner, accordi, campagne, comunicazioni, viste. I dati di un
istituto non sono mai visibili da un altro. È la garanzia di fiducia
fondamentale della piattaforma.

**Per chi.** <span class="al-audience">Tutti gli utenti dello spazio istituto</span>

**Come funziona.** Quando un coordinatore è connesso, la piattaforma limita
automaticamente tutto ciò che consulta al proprio istituto. I dati
realmente condivisi (come la rubrica mondiale [Atlas](../atlas/atlas.md)) sono
trattati separatamente e chiaramente identificati come tali.

**Caso d'uso.**
> Due università clienti usano AroundLink lo stesso giorno; nessuna delle due può vedere
> gli studenti, gli accordi o le borse dell'altra.

## Ciò che scrivete su un partner vi appartiene

**A cosa serve.** Distinguere ciò che descrive un istituto partner da ciò che
**voi**, in quanto clienti, avete annotato sul suo conto. Due scuole possono
lavorare con lo stesso partner senza mai vedere le annotazioni dell'altra.

**Per chi.** <span class="al-audience">responsabile RI / coordinatore</span>

**Come funziona.** I contenuti che inserite su un partner portano
il marchio del vostro istituto e non escono da voi:

- le **informazioni destinate ai vostri studenti** su quel partner (risorse,
  link, domande frequenti);
- il **catalogo dei corsi** che tenete aggiornato per lui;
- i **punteggi di lingua** che dichiarate come requisito;
- i **file** che depositate sulla sua scheda, che conservano traccia del loro autore.

Un altro cliente che lavora con lo stesso partner tiene la propria versione di questi
contenuti, senza interferenze.

**Caso d'uso.**
> Due scuole francesi inviano studenti alla stessa università spagnola.
> Ciascuna vi mantiene il proprio catalogo dei corsi e le proprie istruzioni, senza mai vedere
> quelli dell'altra.

!!! info "L'identità appartiene all'istituto"
    Il nome, il paese, la città e gli identificativi ufficiali di un partner sono
    modificabili **solo da quell'istituto
    stesso**, dal proprio spazio: questa identità è unica e serve a tutti —
    ricerca, Atlas, corrispondenza ROR, scambi EWP. Ciò che controllate sulla sua
    scheda è il **vostro strato**: ciò che sapete di lui, il vostro codice interno,
    i vostri tag, il sito web e gli accreditamenti che gli conoscete, i suoi campus e
    i loro indirizzi, i vostri contatti presso di lui. È visto solo dal vostro istituto.

    Gli identificativi ufficiali — ROR, codice Erasmus, identificativo EWP, SCHAC — non
    sono modificabili da nessuno: fanno fede.

## Tipi di account

**A cosa serve.** Convivono tre profili di utenti, ciascuno con il suo spazio
e i suoi diritti, affinché ogni attore veda solo ciò che lo riguarda.

**Per chi.** <span class="al-audience">Coordinatore RI · studente · partner</span>

**Come funziona.** Si distinguono:

- il **coordinatore RI** (responsabile di mobilità) che lavora nello spazio
  istituto;
- lo **studente** che accede al suo [spazio personale](../etudiant/decouverte-candidature.md);
- il **partner** — un contatto di un istituto partner. Riceve il suo accesso quando
  gli nominate uno studente: arriva nel **suo spazio**, dove ritrova soltanto
  gli studenti che gli inviate e la vostra scheda, mai il resto del vostro.

**Caso d'uso.**
> Una scuola nomina tre studenti presso un partner. La sua responsabile Erasmus riceve il
> messaggio, apre il suo accesso, e consulta i tre fascicoli — senza vedere nient'altro.


## Ruoli e permessi del team (RBAC)

**A cosa serve.** All'interno di un istituto, si definiscono ruoli di team su misura
e si imposta, rubrica per rubrica, ciò che ogni ruolo può fare. Un grande ufficio RI
delega così senza aprire tutto a tutti.

**Per chi.** <span class="al-audience">Coordinatore RI (amministratore dell'istituto)</span>

**Come funziona.** Un ruolo dice **su chi** si applica — ambiti operativi, uscenti o
entranti, campus, coorti — poi **che cosa può fare**, rubrica per rubrica del menu,
con quattro livelli: **Nessuno**, **Consultare**, **Preparare** (il fascicolo avanza da voi),
**Decidere** (esce dallo strumento: validare, inviare, esportare). Impostare una categoria basta,
tutto ciò che contiene segue; si affina sezione per sezione se necessario. Un utente senza
diritto non vede la voce di menu e non può nemmeno accedervi tramite un indirizzo
diretto. Il dettaglio è in [Impostazioni e team](../etablissement/parametres.md#ruoli-e-permessi).

**Caso d'uso.**
> La responsabile crea un ruolo « Addetto agli entranti »: solo entranti, campus di Lione,
> « Decidere » sui documenti, « Consultare » sugli accordi, « Nessuno » sulla borsa.


## Accesso e autenticazione unica (SSO)

**A cosa serve.** Il vostro personale e i vostri studenti si connettono con l'account che
hanno già — Microsoft o Google — anziché con una password in più. Il vostro
istituto può anche imporlo.

**Per chi.** <span class="al-audience">Personale e studenti dell'istituto</span>

**Come funziona.** La schermata di accesso propone a tutti, in permanenza, la
password e i pulsanti **Sign in with Microsoft** e **Sign in with Google**. Ogni
utente **collega lui stesso** il proprio account dal suo profilo, una volta, poi si connette
con esso. L'accesso tramite password propone una reimpostazione tramite link.

**Caso d'uso.**
> Una coordinatrice collega il suo account Microsoft professionale dal suo profilo. Il
> giorno dopo, clicca su « Sign in with Microsoft » ed entra senza password.

!!! info "Siete un reparto IT?"
    Protocollo, permessi richiesti, autenticazione imposta, controlli di sicurezza:
    **[Autenticazione unica (reparto IT)](sso.md)**.


## Accesso applicativo (chiave API e rete EWP)

**A cosa serve.** Accessi macchina, separati dall'accesso di un utente, collegano
AroundLink ai vostri sistemi e autenticano gli scambi con le università della
rete [EWP](../ewp/ewp.md).

**Per chi.** <span class="al-audience">Reparto IT / integrazioni · sistemi delle università partner</span>

**Come funziona.** Due tipi di chiavi, in **Impostazioni ▸ Connectors ▸ API**:

| Chiave | A chi appartiene | Per che cosa |
|---|---|---|
| **Chiave di integrazione** | all'**istituto**, non a una persona — sopravvive alla partenza di chi l'ha creata | un sistema che gira da solo, come il vostro software di segreteria; ha solo i diritti del suo ruolo |
| **Chiave personale** | a **una persona** | un uso puntuale; agisce con tutti i diritti di quella persona |

Una chiave viene mostrata **una sola volta**, alla sua creazione: copiatela subito. Ogni
riga mostra la data di ultimo utilizzo — una data vecchia segnala un'integrazione ferma.
Sostituire o revocare una chiave interrompe subito la precedente. La rete EWP ha la propria
autenticazione, distinta.

L'API è documentata in formato OpenAPI:
[api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs); per la rete EWP,
vedere il [riferimento delle API](../ewp/reference-api.md).
La guida completa per il vostro reparto IT — ottenere una chiave API, prima chiamata, errori, limiti — è in [API e integrazioni (IT)](../api/index.md).


## Aiuto contestuale

**A cosa serve.** Dare a ogni schermata le sue istruzioni per l'uso, senza lasciare la pagina
né cercare in una documentazione separata.

**Per chi.** <span class="al-audience">tutti gli utenti connessi</span>

**Come funziona.** Un pulsante « ? » è presente in alto a destra di ogni
pagina. Apre un pannello che spiega che cosa potete fare qui, in francese
e in inglese, talvolta accompagnato da un breve video. Il pannello si chiude non appena
cambiate pagina: ciò che leggete corrisponde sempre alla schermata che avete davanti.

Ogni testo si conclude con un link per fissare un appuntamento: se la spiegazione non
basta, prenotate uno slot di quindici minuti con il team AroundLink.

**Caso d'uso.**
> Un nuovo membro del team apre la schermata di distribuzione dei posti, clicca
> su « ? », comprende la logica della griglia, e inserisce i dati senza dover chiedere.

## Marketplace di servizi

**A cosa serve.** Un catalogo di servizi di terzi (assicurazione, alloggio, banca…)
che si possono presentare agli studenti, attivabile istituto per istituto.
Uno spazio a valore aggiunto, mostrato solo là dove è attivato.

**Per chi.** <span class="al-audience">Studente (lato consultazione) · AroundLink (selezione)</span>

**Come funziona.** Il catalogo di fornitori e di offerte è tenuto aggiornato da
AroundLink; un interruttore per istituto decide se la marketplace compare
agli studenti di quell'istituto. Quando è attiva, gli studenti vedono le
offerte nel loro [spazio Servizi](../etudiant/pendant-apres-mobilite.md), ordinate
per categoria e che possono mettere tra i preferiti. Un istituto può escludere
individualmente un'offerta che non desidera veder proposta ai suoi studenti. Si
tratta di visualizzazione + affiliazione (link e codici promozionali verso il fornitore): nessun
pagamento transita da AroundLink, lo studente sottoscrive sul sito del partner.

**Caso d'uso.**
> AroundLink aggiunge un'offerta « Assicurazione sanitaria studentesca — da 9 €/mese »; essa
> compare agli studenti degli istituti che hanno attivato la marketplace.

