# Offers feed

**What it's for.** Displaying on a website the student service offers published
by AroundLink — housing, insurance, banking, mobile phone plans… — and placing the right offers on
the right page: those valid in Spain on the Spain page, those for Barcelona on
the Barcelona page.

**Who it's for.** <span class="al-audience">the web team of a partner site</span>

**How it works.** Your site's server calls a single operation, with its key.
It receives the offers valid for the requested destination. **No institution
or student data goes through this entry point**: it only knows the catalogue
of offers.

## Authenticating

Each site has **its own site key**, issued by AroundLink on request to
support@aroundlink.com. It starts with `als_` and is displayed only once. A key can be
revoked without cutting off the other sites.

The key travels in the `X-Site-Key` header, from **your server**: never place it
in a page's code, where any visitor could read it.

## The operation

`GET /api/public/offers/`

| Parameter | Required | What it does |
|---|---|---|
| `country` | no | two-letter ISO country code (`ES`, `JP`…). Adds the offers aimed at this country or its zone |
| `city` | no, and only with `country` | the city as your site writes it (`barcelona`, `Barcelona`); case and accents are ignored. Adds the offers aimed at this city |

**What you receive depending on the request:**

| Request | Offers returned |
|---|---|
| no parameter | the offers valid everywhere |
| `country` | the offers valid everywhere, and those aimed at this country or its zone |
| `country` and `city` | the same, and those aimed at this city |

AroundLink decides where an offer is valid: your site does not need to know these rules.

## Complete example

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

*Real response from the demonstration catalogue.*

## The fields of an offer

| Field | Content |
|---|---|
| `id` | stable identifier of the offer |
| `title` | title of the offer |
| `description` | presentation text, or `null` |
| `priceLabel` | price as displayed, or `null` |
| `url` | the link to the offer, to be used as is |
| `promoCode` | promotional code, or `null` |
| `promoAdvantage` | what the code brings, or `null` |
| `categories` | themes of the offer (`housing`, `insurance`, `banking`, `mobile_internet`…) |
| `provider` | name of the provider |
| `sponsored` | `true` for a sponsored offer, to be flagged as such on your site |

Offers arrive sorted by title. An empty list is not an error: no published offer
is valid for this destination.

## Errors

| Code | Response | What to do |
|---|---|---|
| `401` | `{"error":"A valid site key is required."}` | key missing, unknown or revoked: check the `X-Site-Key` header |
| `400` | `{"error":"country must be an ISO-2 code."}` | send a two-letter code (`ES`), not a country name |
| `400` | `{"error":"city requires country."}` | a city is sent with its country |

## Limits

- **Read-only**, and only the offers AroundLink has made public.
- **No pagination**: the response contains all the offers for the destination.
- Offers change: call the operation when displaying the page, or cache the
  response for a few hours at most.
