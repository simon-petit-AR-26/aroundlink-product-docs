# Autenticazione unica (reparto IT)

!!! info "A chi si rivolge questa pagina"
    Questa pagina è **tecnica**: si rivolge ai **reparti IT e ai team
    di infrastruttura** che desiderano sapere come i loro utenti si
    connettono ad AroundLink. Per il valore operativo, vedere la pagina
    [Panoramica](plateforme.md).

Gli utenti di AroundLink — sia il personale delle relazioni internazionali sia gli
studenti — possono connettersi con l'**account del loro istituto**, senza
alcuna password supplementare da creare o da gestire.

Il collegamento si configura **per istituto**. Ciascuno sceglie la propria modalità:
autenticazione unica soltanto, oppure autenticazione unica e password in
parallelo per il tempo della transizione.

## Provider di identità

| Provider | Stato | Guida |
| --- | --- | --- |
| **Microsoft Entra ID** (Azure AD) | ✅ Disponibile | [Guida al collegamento](sso-microsoft.md) |
| **Shibboleth / SAML 2.0** (RENATER, eduGAIN, SWITCHaai…) | 🗺️ Roadmap | — |
| **Google** (Workspace o account personale) | ✅ Disponibile | vedere qui sotto |

### Connettersi con Google

**Che cosa c'è da fare: nulla, lato reparto IT.** Ogni utente **collega lui stesso** il proprio
account Google — Workspace o personale — dal suo profilo, poi si connette con esso. Non c'è
né un identificativo di tenant da fornire, né un consenso amministratore da concedere.

**L'accesso avviene sull'identità collegata**, mai sul solo indirizzo: un indirizzo
che somiglia a quello di uno dei vostri account non apre nulla finché il collegamento non è stato
effettuato dalla persona stessa.

!!! warning "Con l'autenticazione unica imposta"
    Se il vostro istituto impone l'autenticazione unica, il collegamento avviene
    automaticamente al primo accesso — **ma solo se il dominio Workspace
    dell'account figura tra i vostri domini autorizzati**. Un account Google **personale** creato su un
    indirizzo del vostro istituto viene rifiutato.

!!! note "Roadmap"
    La federazione di identità universitaria (Shibboleth / SAML, RENATER, eduGAIN) figura nella
    nostra roadmap, senza una data annunciata a questo stadio.

    Se il vostro istituto si autentica per una di queste vie, ditecelo:
    sono le richieste degli istituti a decidere l'ordine in cui le
    apriamo. Nel frattempo, l'accesso tramite password resta disponibile, con
    reimpostazione tramite link monouso — vedere
    [Sicurezza e dati](securite.md).

![Schermata di accesso con l'autenticazione unica](../assets/screenshots/connexion.png)

*La schermata di accesso: la password, e l'accesso tramite account Microsoft o Google, proposto a tutti in permanenza. Non esiste una creazione di account — gli accessi vengono aperti dall'ufficio delle relazioni internazionali.*

## Ciò che vale per tutti i provider

I punti seguenti non dipendono dal protocollo. Valgono per Microsoft come per
Google, e varranno per i provider che aggiungeremo.

### Gli account devono esistere in anticipo

!!! danger "Il prerequisito più spesso scoperto troppo tardi"
    L'autenticazione unica **collega** degli account, non li **crea**.
    Un utente assente da AroundLink si vede rifiutare l'ingresso, anche con un
    account istituzionale perfettamente valido.

Gli account vengono creati in anticipo dall'istituto: importazione dell'elenco degli
studenti, oppure creazione da parte dell'ufficio delle relazioni internazionali. Vedere
[Impostazioni e team](../etablissement/parametres.md).

Non esiste **alcuna sincronizzazione di rubrica** (niente SCIM), e **nessuna
sincronizzazione dei gruppi né dei ruoli**: i diritti AroundLink si assegnano
in AroundLink.

### Il percorso di accesso

I pulsanti **« Sign in with Microsoft »** e **« Sign in with Google »** sono presenti nella pagina iniziale, per
tutti e in permanenza. Non c'è nulla da cercare né da dichiarare in anticipo.

Ciò che accade poi dipende da una sola cosa: **l'account Microsoft è collegato a un
account AroundLink?**

1. **Sì** — l'utente entra. Le regole della vostra rubrica si applicano al passaggio
   (password, doppio fattore, accesso condizionale): sono vostre, non nostre.
2. **No** — l'ingresso viene rifiutato, con la spiegazione: connettersi prima tramite
   password, poi collegare il proprio account dal profilo.

Il riconoscimento riguarda **l'account collegato**, mai il solo indirizzo e-mail. È ciò
che consente di aprire l'accesso Microsoft a tutti senza verifica preliminare.

### Le impostazioni, per istituto

Nel caso corrente, **non c'è alcuna impostazione**: ciascuno collega il proprio account da sé. Le
impostazioni qui sotto riguardano soltanto gli istituti che vogliono **imporre**
l'autenticazione unica.

| Impostazione | Effetto |
| --- | --- |
| **Attivazione** | I vostri utenti vengono collegati automaticamente al loro primo accesso, in base al loro indirizzo. |
| **Modalità rigorosa** | Elimina l'accesso tramite password: la vostra rubrica diventa l'unica via d'ingresso. |
| **Domini e-mail autorizzati** | I domini i cui indirizzi attivano questo collegamento automatico. Obbligatori fin dall'attivazione. |

!!! danger "Perché i domini sono obbligatori"
    Senza alcun dominio dichiarato, nessuno viene collegato al suo primo accesso. Combinato con la modalità
    rigorosa, che toglie la password, i vostri utenti si ritroverebbero chiusi fuori.
    La piattaforma rifiuta quindi un'attivazione senza dominio.

!!! warning "Non attivare per prima la modalità rigorosa"
    La modalità rigorosa toglie il ripiego tramite password. Attivatela soltanto dopo aver
    verificato che almeno un account entra realmente tramite l'autenticazione unica.

### Partenze e arrivi

| Evento presso di voi | Effetto in AroundLink |
| --- | --- |
| Account istituzionale disattivato (partenza) | La persona non può più connettersi, immediatamente. |
| Regole di autenticazione modificate (MFA, password) | Nulla da fare lato AroundLink: queste regole sono vostre. |
| Nuovo arrivato | Il suo account AroundLink deve essere creato in anticipo. |

### Account di amministrazione AroundLink

Gli account interni dell'editore non passano **mai** dall'autenticazione
unica di un cliente, per costruzione.

---

Vedere anche: [Microsoft Entra ID — guida al collegamento](sso-microsoft.md) ·
[Sicurezza e dati](securite.md) ·
[Panoramica della piattaforma](plateforme.md)
