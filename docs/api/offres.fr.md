# Diffusion des offres

**À quoi ça sert.** Afficher sur un site web les offres de services aux étudiants publiées
par AroundLink — logement, assurance, banque, téléphonie… — et poser les bonnes offres sur
la bonne page : celles qui valent en Espagne sur la page Espagne, celles de Barcelone sur
la page Barcelone.

**Pour qui.** <span class="al-audience">l'équipe web d'un site partenaire</span>

**Comment ça marche.** Le serveur de votre site appelle une seule opération, avec sa clé.
Il reçoit les offres qui valent pour la destination demandée. **Aucune donnée
d'établissement ni d'étudiant ne passe par cette porte** : elle ne connaît que le catalogue
d'offres.

## S'authentifier

Chaque site a **sa propre clé de site**, délivrée par AroundLink sur demande à
support@aroundlink.com. Elle commence par `als_` et ne s'affiche qu'une fois. Une clé se
révoque sans couper les autres sites.

La clé voyage dans l'en-tête `X-Site-Key`, depuis **votre serveur** : ne la placez jamais
dans le code d'une page, où n'importe quel visiteur la lirait.

## L'opération

`GET /api/public/offers/`

| Paramètre | Obligatoire | Ce qu'il fait |
|---|---|---|
| `country` | non | code pays ISO à deux lettres (`ES`, `JP`…). Ajoute les offres qui visent ce pays ou sa zone |
| `city` | non, et seulement avec `country` | la ville telle que votre site l'écrit (`barcelona`, `Barcelona`) ; majuscules et accents sont ignorés. Ajoute les offres qui visent cette ville |

**Ce que vous recevez selon la demande :**

| Demande | Offres renvoyées |
|---|---|
| sans paramètre | les offres valables partout |
| `country` | les offres valables partout, et celles qui visent ce pays ou sa zone |
| `country` et `city` | les mêmes, et celles qui visent cette ville |

C'est AroundLink qui décide où vaut une offre : votre site n'a pas à connaître ces règles.

## Exemple complet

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

*Réponse réelle du catalogue de démonstration.*

## Les champs d'une offre

| Champ | Contenu |
|---|---|
| `id` | identifiant stable de l'offre |
| `title` | titre de l'offre |
| `description` | texte de présentation, ou `null` |
| `priceLabel` | prix tel qu'il s'affiche, ou `null` |
| `url` | le lien vers l'offre, à utiliser tel quel |
| `promoCode` | code promotionnel, ou `null` |
| `promoAdvantage` | ce que le code apporte, ou `null` |
| `categories` | thèmes de l'offre (`housing`, `insurance`, `banking`, `mobile_internet`…) |
| `provider` | nom du prestataire |
| `sponsored` | `true` pour une offre sponsorisée, à signaler comme telle sur votre site |

Les offres arrivent triées par titre. Une liste vide n'est pas une erreur : aucune offre
publiée ne vaut pour cette destination.

## Les erreurs

| Code | Réponse | Quoi faire |
|---|---|---|
| `401` | `{"error":"A valid site key is required."}` | clé absente, inconnue ou révoquée : vérifier l'en-tête `X-Site-Key` |
| `400` | `{"error":"country must be an ISO-2 code."}` | envoyer un code à deux lettres (`ES`), pas un nom de pays |
| `400` | `{"error":"city requires country."}` | une ville s'envoie avec son pays |

## Les limites

- **Lecture seule**, et seulement les offres qu'AroundLink a rendues publiques.
- **Pas de pagination** : la réponse contient toutes les offres de la destination.
- Les offres changent : appelez l'opération au moment d'afficher la page, ou gardez la
  réponse en cache quelques heures au plus.
