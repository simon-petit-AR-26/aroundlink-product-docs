# Accesso Microsoft

I vostri utenti — personale e studenti — possono connettersi ad AroundLink con il loro
**account Microsoft**, professionale o personale, senza alcuna password supplementare da ricordare.

**Non c'è nulla da configurare nel caso corrente.** Ciascuno collega
il proprio account da sé, in due clic, dal suo profilo.

## Il caso corrente: ciascuno collega il proprio account

**A cosa serve.** Connettersi con un clic, senza password, senza pratiche presso il proprio
reparto IT né presso di noi.

**Per chi.** <span class="al-audience">ogni utente di AroundLink</span>

**Come funziona.** In tre tempi.

1. L'utente si connette ad AroundLink **con la sua password**, come al solito.
2. Dal suo profilo, **Link my Microsoft account** collega il suo account — professionale o
   personale. Microsoft mostra sempre il suo selettore di account.
3. Da quel momento, il pulsante **Sign in with Microsoft** della pagina di accesso lo fa
   entrare direttamente.

**Unlink Microsoft account** scollega l'account, a condizione che conservi un altro mezzo
per entrare: una password utilizzabile, o un account Google collegato. Se il vostro istituto
impone Microsoft, il pulsante è disattivato: « You need your Microsoft account to sign in. »

!!! warning "Un indirizzo e-mail identico non basta mai"
    L'accesso riconosce **l'account Microsoft collegato**, non l'indirizzo che porta.
    Qualcuno che arrivasse con un account Microsoft avente lo stesso indirizzo e-mail di uno dei
    vostri utenti non entrerebbe: vedrebbe « This Microsoft account is not linked to
    any AroundLink account. Sign in with your password, then link it from your profile. »

    È ciò che consente di aprire l'accesso Microsoft a tutti senza verificare nulla a monte.

**I messaggi che i vostri utenti possono vedere:**

| Messaggio | Che cosa significa |
|---|---|
| *This Microsoft account is not linked to any AroundLink account…* | Bisogna prima connettersi tramite password e collegare il proprio account |
| *This Microsoft account is already linked to another AroundLink account.* | L'account Microsoft può servire a una sola identità AroundLink |
| *This email domain is not allowed to sign in with Microsoft.* | L'indirizzo non appartiene ad alcuno dei domini autorizzati dell'istituto |
| *Your Microsoft account could not be matched to your AroundLink account…* | Il collegamento automatico non ha trovato l'account: il vostro amministratore deve verificare che esista |
| *This account signs in with Microsoft — there is no password to set.* | Il vostro istituto ha eliminato l'accesso tramite password (modalità rigorosa) |

**Caso d'uso.**
> Una coordinatrice non ne può più di ricordare una password in più. Si connette, apre
> il suo profilo, collega l'account della scuola, e si connette con un clic da quel giorno — senza
> aver dovuto chiedere alcunché a nessuno.

## Il caso dell'SSO imposto

**A cosa serve.** Collegare automaticamente tutti i vostri utenti al loro account Microsoft —
e, se lo volete, fare di Microsoft **l'unico mezzo per entrare**: niente più password
da gestire, e le partenze sono trattate nella vostra rubrica, non da noi.

**Per chi.** <span class="al-audience">reparto IT</span>

**Come funziona.** È il solo caso che richiede uno scambio con il nostro team. Due
impostazioni distinte, che attiviamo per voi:

| Impostazione | Effetto |
|---|---|
| **Attivazione** | I vostri utenti non hanno nulla da collegare: il collegamento avviene **al loro primo accesso**, in base all'identificativo di accesso del loro account Microsoft. |
| **Modalità rigorosa** | Elimina l'accesso tramite password: la vostra rubrica diventa l'unica via d'ingresso. |

Vedere anche [Le impostazioni, per istituto](sso.md#le-impostazioni-per-istituto).

### Ciò che ci aspettiamo da voi

| | Che cosa | Dove trovarlo |
|---|---|---|
| **1** | Il vostro **identificativo di tenant** Microsoft — oppure il vostro nome di dominio principale | Portale Microsoft Entra ▸ Panoramica ▸ ID tenant |
| **2** | L'elenco dei vostri **domini e-mail** autorizzati | Lo conoscete soltanto voi |
| **3** | Se il vostro tenant lo esige, il **consenso amministratore** | Vi inviamo un link: un amministratore del vostro tenant lo concede una volta, sulla pagina di Microsoft |

### Ciò che facciamo in seguito

Registriamo la vostra configurazione e l'attiviamo. Da quel momento, chiunque del vostro
istituto arrivi con un indirizzo di un dominio autorizzato viene collegato al suo account
AroundLink al suo primo accesso.

!!! danger "I domini autorizzati non sono facoltativi"
    Una configurazione attivata **deve** dichiarare almeno un dominio. Senza dominio, nessuno
    viene collegato al suo primo accesso — e, combinato con la modalità rigorosa che toglie la
    password, i vostri utenti si ritroverebbero chiusi fuori. La piattaforma rifiuta quindi una
    configurazione attivata senza dominio.

!!! warning "Gli account devono esistere in anticipo"
    L'autenticazione unica verifica **chi siete**. Non decide che avete il
    diritto di entrare. Un utente che non esiste ancora in AroundLink sarà rifiutato, anche
    con un account Microsoft perfettamente valido. Create o importate i vostri account prima
    di attivare.

**Caso d'uso.**
> L'università impone la propria rubrica per tutti i suoi strumenti. Il suo reparto IT ci trasmette l'identificativo
> di tenant e i suoi due domini. Noi attiviamo. I duecento account già creati in
> AroundLink si collegano da soli nel corso dei primi accessi; una volta verificati i primi
> accessi, viene attivata la modalità rigorosa.

## Ciò che leggiamo della vostra rubrica

| | |
| --- | --- |
| **Dati letti** | nome, indirizzo e-mail, identificativo di account Microsoft |
| **Dati non richiesti** | posta, file, calendario, rubrica, gruppi, appartenenze |
| **Password** | non transitano mai da AroundLink |
| **Applicazione da dichiarare presso di voi** | nessuna |
| **Ambito** | personale dell'istituto **e** studenti |
