# Assistant IA (MCP)

**À quoi ça sert.** Poser des questions sur vos partenaires, vos accords et vos flux de
mobilité depuis l'assistant IA que vous utilisez déjà — Claude, ChatGPT ou Le Chat de
Mistral — sans exporter de tableau : « Quels accords arrivent à échéance cette année ? »,
« Combien de places prévues au Japon ? ».

**Pour qui.** <span class="al-audience">chaque membre de l'équipe mobilité dont le rôle le permet, et la DSI qui veut savoir ce qui sort</span>

**Comment ça marche.** AroundLink expose un **serveur MCP** (Model Context Protocol), le
standard ouvert qui relie un assistant IA à une source de données. Votre assistant y lit
vos données **en lecture seule**, avec la clé personnelle de celui qui pose la question.
Rien ne s'écrit jamais par cette porte.

## Créer sa clé et brancher son assistant

Dans **Paramètres ▸ Connectors ▸ MCP** :

1. **un administrateur de votre établissement crée la clé** — elle commence par `alk_mcp_`,
   vaut **6 mois**, et ne s'affiche en entier qu'à sa création. Les autres comptes voient
   l'écran, mais pas le bouton : ils demandent leur clé à un administrateur ;
2. **choisit son assistant** (Claude, ChatGPT, Mistral) : l'écran donne les étapes exactes,
   avec le lien vers la page de connecteurs de l'assistant ;
3. **pose sa première question**, par exemple « Give me an overview of my partners and
   agreements. »

| Assistant | Adresse à donner | Où va la clé |
|---|---|---|
| Claude, Mistral | `https://api.aroundlink.com/mcp` | en-tête `Authorization: Bearer alk_mcp_…` |
| ChatGPT | `https://api.aroundlink.com/mcp/k/alk_mcp_…` | dans l'adresse elle-même |
| Claude Code | `claude mcp add --transport http aroundlink https://api.aroundlink.com/mcp --header "Authorization: Bearer alk_mcp_…"` | dans la commande |

!!! info "Si votre client ajoute une barre, ou répète le mot « Bearer »"
    L'adresse accepte la **barre finale** que certains clients ajoutent d'eux-mêmes :
    `https://api.aroundlink.com/mcp/` mène au même endroit que `…/mcp`. Et la clé est lue même
    si l'écran du connecteur a déjà écrit `Bearer` devant, si elle est entre guillemets, ou si
    elle est collée seule sans préfixe. Vous n'avez rien à corriger.

    Votre assistant peut aussi lire la fiche publique du serveur,
    `https://api.aroundlink.com/.well-known/oauth-protected-resource`, avant de se brancher :
    elle indique que la clé voyage dans l'en-tête `Authorization`, et qu'il **n'y a aucun OAuth
    à configurer** — la clé se crée dans Paramètres ▸ Connectors ▸ MCP, et c'est tout.

!!! warning "Une clé par personne, gardée pour soi"
    La clé agit au nom de celui qui l'a créée. Un connecteur ajouté pour toute une
    organisation Claude ou un espace Mistral entier enverrait **votre** clé pour tous ses
    membres. L'adresse ChatGPT contient la clé : traitez-la comme un mot de passe. Si elle a
    pu fuiter, régénérez la clé : l'ancienne cesse de fonctionner aussitôt.

Côté assistant, les connecteurs personnalisés dépendent de l'offre : un plan ChatGPT payant
est nécessaire, et sur un plan Claude Team ou Enterprise seul un propriétaire peut les
ajouter.

## Ce que l'assistant reçoit, et ce qu'il ne reçoit jamais

| Reçoit | Ne reçoit jamais |
|---|---|
| Partenaires : nom, pays, zone, ville, statut actif, masqué aux étudiants | Aucun nom, prénom, e-mail, adresse ni identifiant d'étudiant |
| Accords : type, statut, année de début, année de fin, durée | L'Atlas mondial, sous aucune forme |
| Places prévues : année, période, niveau d'études, sens, nombre | Les contacts des partenaires |
| Des comptes d'étudiants, jamais une personne : mobilités acceptées, parties et reçues par année, période, niveau, partenaire. **De 1 à 4, le chiffre devient « moins de 5 »**, et tout nombre qui permettrait de le retrouver par soustraction est masqué. Un lien mène à la liste dans AroundLink | Les montants des mobilités payantes |
| Vos paramètres : périodes, niveaux d'études, campus | Signataires, notes internes, conditions, clauses et PDF |

Ce tableau est celui qu'affiche l'écran **Paramètres ▸ Connectors ▸ MCP**.

!!! info "Le fournisseur de l'assistant, et votre contrat avec lui"
    L'écran de création de clé affiche cette phrase, que votre DSI doit lire avant d'ouvrir
    la porte :

    > Answers are sent to the AI assistant you connect, and so to its provider, under your
    > organisation's agreement with it. That provider is not a sub-processor of AroundLink:
    > check that your agreement covers this use, including where the data is processed and
    > whether it may be used to train models.

    En clair : les réponses partent vers l'assistant que **vous** branchez, donc vers son
    éditeur, sous **votre** contrat avec lui. Cet éditeur n'est pas un sous-traitant
    d'AroundLink. Vérifiez que votre contrat couvre cet usage — où les données sont traitées,
    et si elles peuvent servir à entraîner des modèles.

## Les outils

| Outil | Ce qu'il répond |
|---|---|
| `mes_parametres` | l'année scolaire en cours et la suivante, les statuts, périodes, promos, campus et zones utilisés : l'assistant l'appelle en premier |
| `resume_etablissement` | la vue d'ensemble : partenaires actifs, inactifs, masqués, et le réseau zone par zone |
| `chercher_partenaire` | des partenaires par nom, ville ou pays, avec des filtres |
| `vue_partenaire` | la fiche d'un partenaire : statut, places prévues par année, accords |
| `lister_accords` | les accords validés, filtrés par famille, statut, année, zone, pays |
| `accords_a_echeance` | les accords à renouveler une année donnée, ou déjà échus mais encore actifs |
| `prevu_vs_realise` | par partenaire : places prévues, étudiants acceptés et partis, étudiants reçus |
| `flux` | les mobilités par pays, zone, période ou promo, sur cinq années au plus |
| `qualite_donnees` | 11 contrôles à faire avant une campagne, du plus bloquant au moins bloquant |
| `guide_import` | comment importer ou mettre à jour des données |
| `aide_produit` | comment faire quelque chose dans AroundLink, d'après cette documentation |

Les listes vont par pages : l'assistant voit quand une réponse est tronquée et demande la
suite.

Un outil peut être **coupé** : il disparaît alors de la liste que voit l'assistant, et un
appel direct répond qu'il n'est pas disponible. La coupure vaut dès l'appel suivant, sans
toucher à votre clé.

## Exemple complet

Ce que fait un assistant, rejoué à la main sur l'établissement de démonstration.

```bash
curl https://api.aroundlink.com/mcp \
  -H "Authorization: Bearer alk_mcp_…" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call",
       "params":{"name":"chercher_partenaire","arguments":{"nom":"Japan"}}}'
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "structuredContent": {
      "partenaires": [
        {"partenaire_id": "1f18e8af-63be-6cca-a2f9-65f217625292", "nom": "Kyoto International University", "pays": "JP", "zone": "Asia & Oceania", "ville": "Kyoto", "actif": true, "masque_aux_etudiants": false, "accord_en_cours": true, "campus_interne": false},
        {"partenaire_id": "1f18e8af-61dd-669a-abe6-65f217625292", "nom": "Osaka International University", "pays": "JP", "zone": "Asia & Oceania", "ville": "Osaka", "actif": true, "masque_aux_etudiants": false, "accord_en_cours": false, "campus_interne": false},
        {"partenaire_id": "1f18e8af-668d-605a-b6eb-65f217625292", "nom": "Tokyo International University", "pays": "JP", "zone": "Asia & Oceania", "ville": "Tokyo", "actif": true, "masque_aux_etudiants": false, "accord_en_cours": false, "campus_interne": false}
      ],
      "total": 3,
      "tronque": false,
      "page": 1,
      "pages": 1
    }
  }
}
```

*Réponse réelle, abrégée : le serveur renvoie aussi le même contenu sous forme de texte,
dans `content`, pour les assistants qui ne lisent que celui-là.*

## Le journal des appels

**Paramètres ▸ Connectors ▸ MCP ▸ Usage journal** montre qui, dans votre établissement, a
interrogé l'assistant : l'outil appelé, **les paramètres envoyés** (colonne *Parameters* :
le pays, l'année, le partenaire demandés), le moment et le résultat.

**La réponse, elle, n'est jamais conservée** — ni ce que l'IA a reçu, ni ce qu'elle en a
fait. Le journal se garde **un an**, puis s'efface de lui-même.

## Les erreurs

| Code | Réponse | Quoi faire |
|---|---|---|
| `401` | `{"error":"MCP key missing."}` | l'assistant n'envoie pas la clé : revoir l'étape « Add your key » |
| `401` | `{"error":"Invalid or expired MCP key."}` | clé fausse, régénérée ou de plus de 6 mois : en créer une nouvelle |
| `401` | `{"error":"This account no longer has the MCP permission."}` | le rôle du compte ne permet plus l'assistant : voir avec un administrateur |
| `429` | `Too many MCP calls. Please wait a minute and try again.` — en-tête `Retry-After: 60` | plus de 60 appels dans la minute : attendre une minute |
| `429` | `Daily limit of MCP calls reached for this key. It resets at midnight; the AroundLink team can raise it on request.` | le plafond du jour est atteint : il repart à minuit, ou l'équipe AroundLink le relève |

Un argument mal formé ne coupe pas la conversation : l'outil répond avec un message lisible
que l'assistant corrige seul, par exemple « Argument inconnu « recherche ». Arguments
acceptés : nom, zone, pays, page, filtre. »

## Les limites : appels par minute, par jour, durée de la clé

- **Lecture seule**, sur votre établissement seulement.
- **60 appels par minute** et par clé.
- **1 000 appels par jour** et par clé, remis à zéro à minuit. Le compteur du jour s'affiche
  sur l'écran de la clé (*Requests today*). L'équipe AroundLink relève ce plafond sur
  demande ; il survit à la régénération de la clé.
- **20 clés refusées par minute** depuis une même adresse IP : au-delà, l'adresse est
  freinée une minute.
- **Une clé par personne** : en créer une nouvelle remplace la précédente.
- **Le compte et ses droits sont revérifiés à chaque appel** : un compte désactivé ou un
  rôle restreint coupe l'accès dès l'appel suivant.
