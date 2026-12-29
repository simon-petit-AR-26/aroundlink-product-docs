# API de lecture

**À quoi ça sert.** Lire les données de mobilité de votre établissement depuis vos propres
systèmes — système d'information, ERP, entrepôt de données, outil de pilotage — sans
export manuel.

**Pour qui.** <span class="al-audience">DSI, intégrateur</span>

**Comment ça marche.** Une API en **lecture seule**, décrite opération par opération sur
[api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs), en anglais et en
français.

## S'authentifier

L'authentification se fait en deux temps.

1. **Échanger la clé contre un jeton** : `GET /api/auth/token`, avec l'en-tête
   `X-API-KEY`. Le jeton vaut une heure.
2. **Appeler l'API avec les deux en-têtes** : `Authorization: Bearer <token>` et
   `X-API-KEY: <key>`. La clé doit appartenir au même compte que le jeton.

La clé se crée dans **Paramètres ▸ Connectors ▸ API**. Deux sortes de clés existent :

| Clé | À qui elle appartient | Ce qu'elle voit |
|---|---|---|
| **Clé d'intégration** | à l'établissement ; elle survit au départ de qui l'a créée | ce que permet le rôle choisi à sa création |
| **Clé personnelle** | à un membre de l'équipe | tout ce que voit ce membre |

Pour un système qui tourne seul, prenez une **clé d'intégration**.

## Ce que vous pouvez lire

| Chemin | Ce qu'il renvoie |
|---|---|
| `/api/campuses` | les campus de votre établissement |
| `/api/mobility_periods` | les périodes de mobilité que vous avez définies (automne, printemps, année complète…) |
| `/api/student_users` | les comptes étudiants : identifiants et données personnelles |
| `/api/student_profiles/{id}` | le profil de mobilité d'un étudiant : niveau, période demandée, moyenne |
| `/api/student_ratings` | les résultats de tests de langue et les moyennes |
| `/api/student_files` | les justificatifs déposés par les étudiants et l'état de leur vérification ; `/download` donne le fichier |
| `/api/campaign_wishes` | les vœux des étudiants dans vos campagnes, avec leur rang et leur avancement |
| `/api/exchanges/{id}` | un accord avec un partenaire, avec l'IIA pour un accord Erasmus+ |
| `/api/exchange_affectations` | les affectations : la mobilité qu'un étudiant effectuera chez un partenaire |
| `/api/learning_agreements` | les contrats pédagogiques |
| `/api/learning_agreement_courses` | les cours des contrats pédagogiques, avec la note une fois saisie |
| `/api/transcript_of_records` | les relevés de notes de mobilité et l'état de leur validation |
| `/api/mobility_grants` | les bourses de mobilité Erasmus+, de l'attribution au versement du solde |
| `/api/feedback` | les avis des étudiants sur les partenaires, acceptés et publiés seulement |
| `/api/feedback_photos` | les informations des photos jointes à ces avis (pas l'image elle-même) |

Chaque liste a son pendant `/{id}` pour lire un enregistrement seul. Le détail de chaque
champ est sur la page Swagger.

## Exemple complet

```bash
# 1. The token
curl https://api.aroundlink.com/api/auth/token -H "X-API-KEY: ak_…"

# 2. One campus
curl https://api.aroundlink.com/api/campuses/1f18e8af-c2be-6c7a-a15a-65f217625292 \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" \
  -H "X-API-KEY: ak_…"
```

```json
{
  "@context": "/api/contexts/Campus",
  "@id": "/api/campuses/1f18e8af-c2be-6c7a-a15a-65f217625292",
  "@type": "Campus",
  "name": "Satellite campus",
  "city": "Lyon",
  "country": "FR"
}
```

*Réponse réelle de l'établissement de démonstration.*

## Les listes et la pagination

- **30 enregistrements par page**, sans exception : la pagination ne peut pas être désactivée.
- `?page=2`, `?page=3`… pour avancer. `totalItems` donne le total.
- Quand il y a plusieurs pages, la réponse porte un bloc `view` avec les liens vers la
  première, la précédente, la suivante et la dernière page.

## Le format des réponses

Les réponses sont en **JSON-LD** (`application/ld+json`), le format par défaut : n'envoyez
pas d'en-tête `Accept`, ou envoyez celui-là. Un `Accept: application/json` est refusé avec
un `406`.

## Les erreurs

| Code | Réponse | Ce que ça veut dire | Quoi faire |
|---|---|---|---|
| `401` | `{"error":"API Key missing"}` | l'échange de jeton n'a pas reçu d'en-tête `X-API-KEY` | ajouter l'en-tête |
| `401` | `{"error":"Invalid API Key"}` | la clé est inconnue ou a été remplacée | vérifier la clé, ou en créer une nouvelle |
| `401` | `{"error":"API Key is required"}` | un appel de lecture sans l'en-tête `X-API-KEY` | envoyer les deux en-têtes |
| `401` | `{"error":{"status":401,"message":"Token expired.","reason":"token_expired"}}` | le jeton a dépassé son heure | redemander un jeton |
| `401` | `{"error":{"status":401,"message":"Invalid token.","reason":"token_invalid"}}` | le jeton est mal copié ou falsifié | redemander un jeton |
| `403` | `{"error":"API Key does not belong to the authenticated user"}` | la clé et le jeton viennent de deux comptes différents | envoyer la clé qui a servi à obtenir le jeton |
| `404` | `{"error":{"status":404,"message":"This item could not be found."}}` | l'enregistrement n'existe pas, ou appartient à un autre établissement | vérifier l'identifiant |
| `406` | `Requested format "application/json" is not supported.` | l'en-tête `Accept` demande un format non servi | retirer l'en-tête `Accept` |

## Les limites

- **Lecture seule** : aucune opération n'écrit.
- **60 échanges de jeton par minute** et par adresse IP. Au-delà, l'échange répond `401` en
  demandant d'attendre une minute. Un jeton par heure suffit : gardez-le jusqu'à son
  expiration.
- **Votre établissement seulement** : ses étudiants, ses accords, ses périodes.
