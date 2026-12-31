# API & intégrations (DSI)

!!! info "À qui s'adresse cette rubrique"
    Cette rubrique est **technique** : elle s'adresse aux **DSI, intégrateurs et
    partenaires techniques** qui relient leurs propres systèmes à AroundLink. Pour ce que
    chaque branchement apporte au bureau des relations internationales, voir
    [Paramètres & équipe](../etablissement/parametres.md#connectors-e-mail-calendrier-api).

AroundLink s'ouvre à vos systèmes par plusieurs portes. Chacune a son usage, sa clé et sa
page. Toutes répondent à la même adresse de production : `https://api.aroundlink.com`.

## Les portes d'entrée

| Porte | À quoi elle sert | Comment on s'authentifie | Page |
|---|---|---|---|
| **API de lecture** | lire les données de mobilité de votre établissement depuis votre SI, votre ERP ou votre entrepôt de données | clé d'API échangée contre un jeton | [API de lecture](lecture.md) |
| **Synchronisation des étudiants** | votre logiciel de scolarité alimente AroundLink, par exemple chaque nuit | clé d'intégration échangée contre un jeton | [Synchronisation des étudiants](synchronisation.md) |
| **Diffusion des offres** | un site web affiche les offres de services aux étudiants publiées par AroundLink | clé de site, délivrée par AroundLink | [Diffusion des offres](offres.md) |
| **Abonnement d'agenda** | vos échéances dans Outlook, Google Agenda ou Apple Calendrier | lien personnel | [Abonnement d'agenda](agenda.md) |
| **Assistant IA (MCP)** | interroger vos données depuis Claude, ChatGPT ou Le Chat de Mistral | clé MCP personnelle | [Assistant IA (MCP)](assistant-ia.md) |
| **Réseau EWP** | échanger accords, contrats pédagogiques et nominations avec les universités partenaires | signature HTTP du réseau EWP | [Référence des API EWP](../ewp/reference-api.md) |
| **Authentification unique** | connecter vos utilisateurs avec le compte de votre établissement | votre fournisseur d'identité | [Authentification unique](../plateforme/sso.md) |

## Démarrer en 5 minutes

Le but : faire un premier appel à l'API de lecture et lire la réponse. Il vous faut un
accès administrateur à AroundLink, et un terminal avec `curl`.

### 1. Créer une clé d'API

Dans AroundLink, ouvrez **Paramètres ▸ Connectors ▸ API** et créez une **clé
d'intégration**. Donnez-lui un nom qui dit à quoi elle sert (« Entrepôt de données ») et un
rôle qui n'ouvre que ce dont votre système a besoin. La clé commence par `ak_` et ne
s'affiche **qu'une seule fois** : copiez-la tout de suite dans votre coffre à secrets.

### 2. Échanger la clé contre un jeton

```bash
curl https://api.aroundlink.com/api/auth/token \
  -H "X-API-KEY: ak_…"
```

```json
{"token":"eyJ0eXAiOiJKV1Qi…","expireIn":3600}
```

Le jeton vaut **une heure** (`expireIn`, en secondes). Quand il expire, vous en redemandez
un : la clé, elle, reste valable jusqu'à ce que vous la remplaciez.

### 3. Faire un premier appel

Chaque appel à l'API de lecture porte **les deux en-têtes** : le jeton et la clé.

```bash
curl https://api.aroundlink.com/api/campuses \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" \
  -H "X-API-KEY: ak_…"
```

```json
{
  "@context": "/api/contexts/Campus",
  "@id": "/api/campuses",
  "@type": "Collection",
  "totalItems": 6,
  "member": [
    {
      "@id": "/api/campuses/01a1cf82-9a8b-7016-8855-6e8a083b21a3",
      "@type": "Campus",
      "name": "Botafogo Campus",
      "city": "Rio de Janeiro",
      "country": "BR"
    },
    {
      "@id": "/api/campuses/1f18e8af-c2be-6c7a-a15a-65f217625292",
      "@type": "Campus",
      "name": "Satellite campus",
      "city": "Lyon",
      "country": "FR"
    }
  ]
}
```

*Réponse réelle de l'établissement de démonstration, abrégée à deux campus sur six.*

### 4. Lire la réponse

- `totalItems` donne le nombre total d'enregistrements, `member` ceux de la page.
- `@id` est l'adresse de l'enregistrement : `GET` sur cette adresse renvoie la fiche seule.
- Les listes vont par **30 enregistrements** ; `?page=2` donne la suivante.
- Vous ne voyez **que votre établissement**, quelle que soit la clé.

Vous avez fait votre premier appel. La suite dépend de ce que vous voulez brancher : voir
[les portes d'entrée](#les-portes-dentree) plus haut.

## Les pages Swagger

Swagger est la page web interactive qui liste les opérations d'une API et permet de les
essayer depuis le navigateur. AroundLink en publie deux, sur l'adresse de production :

| Page | Ce qu'elle décrit |
|---|---|
| [api.aroundlink.com/api/docs](https://api.aroundlink.com/api/docs) | l'**API de lecture** : chaque opération, chaque champ, chaque réponse, en anglais et en français |
| [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) | l'**API de l'application** : toutes les opérations qu'utilise AroundLink lui-même, dont la [synchronisation des étudiants](synchronisation.md) — en anglais et en français |

Les deux s'ouvrent sans compte. Elles décrivent la production : sur la première, seules
les lectures peuvent y être essayées.

!!! note "Un espace de test pour les intégrateurs"
    Un espace de test dédié, avec des données fictives, est en préparation. Son adresse
    figurera ici dès son ouverture. D'ici là, la [synchronisation des
    étudiants](synchronisation.md) dispose d'un mode `test` qui rejoue tout sans rien
    écrire.

## Ce sur quoi vous pouvez compter

- **L'API de lecture et la synchronisation des étudiants sont faites pour être appelées de
  l'extérieur.** Tout changement qui vous concerne y est daté dans [Ce qui a
  changé](changements.md).
- **Les autres opérations de l'API de l'application servent l'application elle-même** et
  évoluent avec elle. Pour une intégration durable, appuyez-vous sur les deux premières. Un
  besoin qu'elles ne couvrent pas : écrivez à support@aroundlink.com.

## Les règles communes

- **HTTPS seulement**, sur `https://api.aroundlink.com`.
- **Une clé est un secret.** Elle ne s'affiche qu'à sa création ; AroundLink n'en garde
  qu'une empreinte et ne peut pas vous la renvoyer. Perdue ou exposée, on la remplace :
  l'ancienne cesse de fonctionner aussitôt.
- **Une clé ne voit que son établissement.** Un enregistrement d'un autre établissement
  répond `404`, exactement comme un enregistrement qui n'existe pas.
- **Les dates sont au format ISO 8601.** Les chemins et les noms de champs sont en anglais.
