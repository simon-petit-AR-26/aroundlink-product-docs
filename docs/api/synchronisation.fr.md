# Synchronisation des étudiants

**À quoi ça sert.** Laisser votre logiciel de scolarité alimenter AroundLink : les
étudiants arrivent, sont mis à jour et quittent la liste sans import manuel, par exemple
chaque nuit.

**Pour qui.** <span class="al-audience">DSI, intégrateur</span>

**Comment ça marche.** Trois appels : on ouvre une synchronisation pour une année scolaire,
on envoie les étudiants par lots, on la termine. L'équipe mobilité suit le résultat dans
**Paramètres ▸ Connectors ▸ Student Sync**. Chaque opération est décrite sur
[api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs).

## Qui pilote quoi

**Ce que votre système envoie, c'est lui qui le pilote. Ce qu'il n'envoie pas reste entre
les mains de l'établissement ou de l'étudiant.** Vous choisissez ce que vous branchez en
choisissant ce que vous mettez dans votre export.

| | Qui décide | Ce qui se passe |
|---|---|---|
| Un champ que votre système envoie | votre système | sa valeur remplace celle d'AroundLink à chaque synchronisation, et le champ est grisé dans AroundLink, pour l'équipe comme pour l'étudiant. Une valeur fausse se corrige à la source |
| Un champ que votre système n'envoie pas | l'établissement ou l'étudiant | jamais touché par une synchronisation. Cessez d'envoyer un champ : après la synchronisation suivante, il redevient modifiable |
| Un champ envoyé vide | — | **refusé pour cet étudiant**, avec le nom du champ. Une synchronisation n'efface jamais rien |

Les tags, les destinations, les vœux, les contrats pédagogiques, les documents, les
bourses et les dates de mobilité restent hors de portée : ils n'existent pas dans votre
système.

## S'authentifier

1. Un administrateur crée une **clé d'intégration** dans **Paramètres ▸ Connectors ▸ API**,
   avec un rôle qui permet d'écrire les fiches étudiantes, et rien de plus.
2. Votre système échange la clé contre un jeton : `GET /api/auth/token` avec l'en-tête
   `X-API-KEY`. Le jeton vaut une heure.
3. Il appelle chaque opération avec `Authorization: Bearer <token>`. Ici, le jeton suffit :
   pas besoin de renvoyer la clé.

Le compte d'intégration ne se connecte jamais par mot de passe, ne reçoit ni e-mail ni
notification et n'occupe pas de place dans votre équipe.

## Exemple complet

Rejoué sur l'établissement de démonstration, en mode `test`.

**1. Ouvrir la synchronisation** — l'année scolaire et le mode, une fois pour toutes :

```bash
curl https://api.aroundlink.com/api/integration/syncs/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" -H "Content-Type: application/json" \
  -d '{"schoolYear": "2026/2027", "mode": "test"}'
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"open","account":"Student information system (demo)","schoolYear":"2026/2027","received":0,"created":0,"updated":0,"skipped":0,"errors":0,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":null}
```

**2. Envoyer les étudiants** — 500 au plus par appel, autant d'appels que nécessaire :

```bash
curl https://api.aroundlink.com/api/integration/syncs/01a2c2b7-7a29-795a-8478-1739b3f36ace/students/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…" -H "Content-Type: application/json" \
  -d '{"students": [
        {"email": "lea.martin@demo.aroundlink.fr", "firstName": "Léa", "lastName": "Martin",
         "studentNumber": "20230417", "academicLevel": "Master", "nationality": "FR"},
        {"email": "tom.durand@demo.aroundlink.fr", "firstName": "Tom", "lastName": ""}
      ]}'
```

```json
{"syncId":"01a2c2b7-7a29-795a-8478-1739b3f36ace","mode":"test","created":1,"updated":0,"skipped":0,"errors":1,"results":[{"email":"lea.martin@demo.aroundlink.fr","outcome":"created","message":null},{"email":"tom.durand@demo.aroundlink.fr","outcome":"error","message":"`lastName` sent empty. Nothing was written for this student: a field your system sends empty is refused, never erased — leave it out to keep the value AroundLink holds."}]}
```

Chaque étudiant a sa ligne : `created`, `updated`, `skipped` ou `error`, avec la raison. Un
refus ne fait jamais tomber les autres.

**3. Terminer** — le bilan complet, et l'archivage de ceux que vous n'envoyez plus :

```bash
curl -X POST https://api.aroundlink.com/api/integration/syncs/01a2c2b7-7a29-795a-8478-1739b3f36ace/finish/ \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1Qi…"
```

```json
{"id":"01a2c2b7-7a29-795a-8478-1739b3f36ace","kind":"full","dryRun":true,"mode":"test","status":"completed","account":"Student information system (demo)","schoolYear":"2026/2027","received":2,"created":1,"updated":0,"skipped":0,"errors":1,"archived":0,"kept":0,"refusalReason":null,"startedAt":"2026-12-29T16:52:13+00:00","completedAt":"2026-12-29T16:52:14+00:00"}
```

**En mode `test`, rien n'est écrit** : les réponses disent ce qui se passerait. Lisez le
bilan, corrigez, puis recommencez avec `"mode": "apply"`.

## Une synchronisation quotidienne

1. **Chaque nuit, envoyez toute l'année** : ouvrir, envoyer tous les étudiants de l'année
   scolaire par lots de 500, terminer. Un étudiant absent de la liste 2026/2027 n'est absent
   que de cette année-là.
2. **Un dossier ouvert n'est jamais archivé**, même absent de votre export : une mobilité en
   cours, une bourse Erasmus+ non soldée, un contrat pédagogique en attente de
   l'établissement d'accueil. L'étudiant reste actif, et le bilan le compte dans `kept`.
3. **Après une panne, recommencez simplement.** Une synchronisation non terminée n'archive
   personne. Envoyer deux fois le même étudiant ne fait que le mettre à jour.
4. **Deux disjoncteurs.** Si plus de 20 % des étudiants de l'année partiraient d'un coup,
   rien n'est archivé et la synchronisation est refusée (`409`, `archive_threshold`). Si
   elle créerait plus de 20 % de nouveaux étudiants pour une année qui en compte déjà, le
   lot qui franchit le seuil est refusé (`409`, `create_threshold`). Dans les deux cas,
   l'équipe mobilité est prévenue. La toute première synchronisation d'une année n'a rien
   à quoi se comparer : aucun des deux ne s'applique.
5. **Si rien n'arrive pendant 3 jours**, l'équipe mobilité est prévenue que l'intégration
   s'est tue.

## L'adresse e-mail est la clé

**L'adresse e-mail de l'école identifie un étudiant d'une synchronisation à l'autre**, pas
son numéro. Si elle change de votre côté, AroundLink voit un nouvel étudiant. Prévenez-nous
avant de changer le format de vos adresses : déplacer les fiches est simple avant, coûteux
après.

## Trois pièges

- **`academicLevel`** accepte un niveau générique (BTS, Bachelor, Master, PhD) ou le nom
  d'une de vos formations. **Sans formation rattachée, l'étudiant n'entre pas dans le
  matchmaking**, alors que l'appel répond `created`. Envoyez la formation, pas le niveau.
- **`ranking`** n'est enregistré que si `headcount` est envoyé aussi et que l'étudiant a
  une formation. Seul, il ne fait rien.
- **La clé d'identification est `email`**, pas `studentNumber`.

## Les autres opérations utiles

| Opération | Ce qu'elle fait |
|---|---|
| `GET /api/integration/syncs/` | les dernières synchronisations |
| `GET /api/integration/syncs/{id}/rows/` | ce qui est arrivé à chaque étudiant d'une synchronisation |
| `GET /api/integration/students/` | les étudiants que votre clé voit, 100 par page par défaut, 500 au plus |
| `GET /api/integration/managed-fields/` | les champs que votre système pilote |
| `GET /api/integration/archived-students/` | les étudiants sortis de votre export |
| `POST /api/integration/archived-students/{id}/restore/` | faire revenir un étudiant archivé |

## Les erreurs

Chaque refus a la même enveloppe, et son message est fait pour être lu :
`{"error": {"status": 400, "message": "…"}}`.

| Code | Ce que ça veut dire | Quoi faire |
|---|---|---|
| `400` | la requête est mal formée : un champ manquant, inconnu ou du mauvais type. Rien n'a été écrit | lire le message : il nomme le champ |
| `401` | pas de jeton valide : absent, expiré ou révoqué | redemander un jeton |
| `403` | le rôle de la clé ne permet pas cette opération ; `error.reason` dit pourquoi | demander à un administrateur d'élargir le rôle |
| `404` | l'enregistrement n'existe pas, ou appartient à un autre établissement | vérifier l'identifiant |
| `409` | l'action contredit l'état : synchronisation déjà terminée, ou disjoncteur déclenché | lire le message |
| `422` | une valeur est refusée ; `error.violations` liste les champs | corriger et renvoyer |

## Les limites

- **500 étudiants par appel.** Une école de 3 000 étudiants fait 8 appels par nuit.
- **Le jeton vaut une heure** : une synchronisation longue en redemande un.
- **60 échanges de jeton par minute** et par adresse IP.

## Le reste de l'API de l'application

La page [api.aroundlink.com/apis/docs](https://api.aroundlink.com/apis/docs) décrit aussi
les opérations qu'utilise AroundLink lui-même : agenda, tableau de bord, messages,
validations, imports… Elles s'appellent avec le même jeton, mais elles évoluent avec
l'application. Voir [Ce sur quoi vous pouvez compter](index.md#ce-sur-quoi-vous-pouvez-compter).
