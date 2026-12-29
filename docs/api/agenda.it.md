# Abbonamento all'agenda

**A cosa serve.** Ritrovare le date di AroundLink — scadenze di nomination, campagne,
semestri, eventi — in Outlook, Google Calendar o Apple Calendario, aggiornate
automaticamente.

**Per chi.** <span class="al-audience">tutto il team mobilità, gli studenti, e il reparto IT che vuole sapere che cosa transita</span>

**Come funziona.** AroundLink pubblica l'agenda nel formato iCalendar (`.ics`), il formato
aperto che leggono tutti i calendari. Il vostro calendario va a leggere un indirizzo personale
a intervalli regolari. **Nulla da autorizzare né da configurare lato reparto IT**: non è
un'integrazione Microsoft né Google. Il funzionamento lato utente è descritto in
[Agenda](../etablissement/agenda.md#ritrovare-le-vostre-date-in-outlook).

## Autenticarsi

L'indirizzo **è** l'autenticazione: porta un token personale di 64 caratteri.

```text
https://api.aroundlink.com/calendar/<token>.ics
```

- Ciascuno ottiene il proprio in **Impostazioni ▸ Connectors ▸ Calendar**, oppure dalla pagina
  Agenda con i filtri visualizzati.
- Viene mostrato una sola volta. Richiederne uno nuovo **disattiva il vecchio**: nessuno
  conserva due indirizzi validi.
- Esiste anche in `webcal://…`, che apre direttamente la finestra di abbonamento
  di Outlook o di Apple Calendario.

## Filtrare il flusso

Due parametri facoltativi, che riprendono i filtri della pagina Agenda. Più
valori si separano con una virgola.

| Parametro | Valori |
|---|---|
| `family` | `nomination`, `application`, `semester`, `campaign`, `onboarding`, `event` |
| `audience` | `partners`, `incoming`, `outgoing`, `team` |

Uno stesso indirizzo può così servire più abbonamenti: `?family=nomination` in un
calendario, `?family=event` in un altro.

## Esempio completo

```bash
curl "https://api.aroundlink.com/calendar/<token>.ics?family=nomination"
```

```text
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//AroundLink//Agenda//EN
CALSCALE:GREGORIAN
METHOD:PUBLISH
X-WR-CALNAME:AroundLink — EAIE International University
X-WR-TIMEZONE:Europe/Paris
REFRESH-INTERVAL;VALUE=DURATION:PT2H
X-PUBLISHED-TTL:PT2H
BEGIN:VEVENT
UID:nomination_spring-01a14a88-448e-7199-8d99-a7fb640e3e59-opens@api.aroundlink.com
DTSTAMP:20261229T165247Z
DTSTART;VALUE=DATE:20260901
DTEND;VALUE=DATE:20260902
SUMMARY:Utrecht International University — Nomination deadline — Spring
TRANSP:TRANSPARENT
DESCRIPTION:2026/2027
END:VEVENT
END:VCALENDAR
```

*Risposta reale dell'istituto dimostrativo, abbreviata a un evento; le righe lunghe, che il formato ripiega, sono qui distese.*

## Che cosa contiene il flusso

- **Date e la loro denominazione**, nient'altro: nessun nome di studente, nessun dato
  personale.
- Un coordinatore riceve l'agenda del suo team; uno studente riceve la propria. Mai quella
  di un altro istituto.
- La finestra copre **gli ultimi 3 mesi e i prossimi 18**.
- Il flusso chiede ai calendari di tornare **ogni 2 ore**. Ogni calendario
  resta padrone del proprio ritmo: Outlook e Google possono distanziare di più.
- **La sincronizzazione va in un solo senso**: il vostro calendario legge, non modifica nulla.

## Gli errori

| Codice | Che cosa significa | Che cosa fare |
|---|---|---|
| `404` | il token è sconosciuto, o è stato sostituito da un nuovo indirizzo | richiedere l'indirizzo in AroundLink e riabbonare il calendario |
| `400` | un valore di `family` o di `audience` non esiste; il messaggio fornisce l'elenco | correggere il parametro |

Un token sconosciuto e un token sostituito rispondono allo stesso modo, volutamente.

!!! warning "L'indirizzo è personale"
    Dà accesso all'agenda del suo proprietario. Non pubblicatelo e non condividetelo:
    ciascuno crea il proprio dal suo account.
