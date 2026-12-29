# Diffusione delle offerte

**A cosa serve.** Mostrare su un sito web le offerte di servizi agli studenti pubblicate
da AroundLink — alloggio, assicurazione, banca, telefonia… — e collocare le offerte giuste sulla
pagina giusta: quelle valide in Spagna sulla pagina Spagna, quelle di Barcellona sulla
pagina Barcellona.

**Per chi.** <span class="al-audience">il team web di un sito partner</span>

**Come funziona.** Il server del vostro sito chiama una sola operazione, con la propria chiave.
Riceve le offerte valide per la destinazione richiesta. **Nessun dato
di istituto né di studente passa da questa porta**: conosce solo il catalogo
delle offerte.

## Autenticarsi

Ogni sito ha **la propria chiave di sito**, rilasciata da AroundLink su richiesta a
support@aroundlink.com. Inizia con `als_` e viene mostrata una sola volta. Una chiave si
revoca senza interrompere gli altri siti.

La chiave viaggia nell'intestazione `X-Site-Key`, dal **vostro server**: non inseritela mai
nel codice di una pagina, dove qualsiasi visitatore potrebbe leggerla.

## L'operazione

`GET /api/public/offers/`

| Parametro | Obbligatorio | Che cosa fa |
|---|---|---|
| `country` | no | codice paese ISO di due lettere (`ES`, `JP`…). Aggiunge le offerte destinate a questo paese o alla sua zona |
| `city` | no, e solo con `country` | la città così come la scrive il vostro sito (`barcelona`, `Barcelona`); maiuscole e accenti vengono ignorati. Aggiunge le offerte destinate a questa città |

**Che cosa ricevete in base alla richiesta:**

| Richiesta | Offerte restituite |
|---|---|
| senza parametri | le offerte valide ovunque |
| `country` | le offerte valide ovunque, e quelle destinate a questo paese o alla sua zona |
| `country` e `city` | le stesse, e quelle destinate a questa città |

È AroundLink a decidere dove vale un'offerta: il vostro sito non ha bisogno di conoscere queste regole.

## Esempio completo

```bash
curl "https://api.aroundlink.com/api/public/offers/?country=ES" \
  -H "X-Site-Key: als_…"
```

```json
{
  "country": "ES",
  "city": null,
  "offers": [
    {
      "id": "1f197b1e-448a-6c26-949e-b19d9cc20b08",
      "title": "Erasmus health insurance",
      "description": "EU-wide health cover accepted by clinics and hospitals, English support.",
      "priceLabel": "From €12/month",
      "url": "https://example.com/globecover/health",
      "promoCode": "ERASMUS15",
      "promoAdvantage": "15% student discount",
      "categories": ["insurance", "health"],
      "provider": "GlobeCover",
      "sponsored": false
    },
    {
      "id": "1f197b1e-449c-6d40-9ec6-b19d9cc20b08",
      "title": "Unlimited data SIM",
      "description": "Unlimited 5G data with EU roaming, no commitment.",
      "priceLabel": "€19.99/month",
      "url": "https://example.com/flowmobile/unlimited",
      "promoCode": "DATA5",
      "promoAdvantage": "€5 off for 6 months",
      "categories": ["mobile_internet"],
      "provider": "FlowMobile",
      "sponsored": false
    }
  ]
}
```

*Risposta reale del catalogo dimostrativo.*

## I campi di un'offerta

| Campo | Contenuto |
|---|---|
| `id` | identificativo stabile dell'offerta |
| `title` | titolo dell'offerta |
| `description` | testo di presentazione, o `null` |
| `priceLabel` | prezzo così come viene mostrato, o `null` |
| `url` | il link all'offerta, da usare così com'è |
| `promoCode` | codice promozionale, o `null` |
| `promoAdvantage` | ciò che il codice offre, o `null` |
| `categories` | temi dell'offerta (`housing`, `insurance`, `banking`, `mobile_internet`…) |
| `provider` | nome del fornitore |
| `sponsored` | `true` per un'offerta sponsorizzata, da segnalare come tale sul vostro sito |

Le offerte arrivano ordinate per titolo. Un elenco vuoto non è un errore: nessuna offerta
pubblicata vale per questa destinazione.

## Gli errori

| Codice | Risposta | Che cosa fare |
|---|---|---|
| `401` | `{"error":"A valid site key is required."}` | chiave assente, sconosciuta o revocata: verificare l'intestazione `X-Site-Key` |
| `400` | `{"error":"country must be an ISO-2 code."}` | inviare un codice di due lettere (`ES`), non il nome di un paese |
| `400` | `{"error":"city requires country."}` | una città si invia con il suo paese |

## I limiti

- **Sola lettura**, e solo le offerte che AroundLink ha reso pubbliche.
- **Nessuna paginazione**: la risposta contiene tutte le offerte della destinazione.
- Le offerte cambiano: chiamate l'operazione al momento di mostrare la pagina, oppure conservate la
  risposta in cache per qualche ora al massimo.
