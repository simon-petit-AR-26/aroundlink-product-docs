---
questions:
  - Comment j'ouvre l'accès d'un étudiant ?
  - Comment je réponds à l'appel d'un partenaire ?
  - Comment j'envoie un message à une sélection d'étudiants ?
---
# Étudiants sortants

Les étudiants que vous envoyez en mobilité. Ceux que vous accueillez ont
[leur propre liste](etudiants-entrants.md), et chacun a [son dossier](fiche-etudiant.md).

## Étudiants sortants

**À quoi ça sert.** Retrouver la totalité des étudiants de votre établissement qui
partent en mobilité, suivre où en est chacun, et agir sur plusieurs d'entre eux à
la fois.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Chaque ligne est un étudiant. La liste se trie et se filtre
sur toutes ses colonnes — niveau, campus, année, campagnes, tags, statut d'accès.
Presque tous les filtres acceptent **plusieurs valeurs à la fois** — deux nationalités,
trois promotions, deux états de nomination — et proposent une valeur « vide » pour
retrouver ce qui n'est pas renseigné. Deux colonnes disent où en est son compte :
**Access** — l'invitation est-elle partie — et **Connected** — s'en est-il servi.

En sélectionnant plusieurs étudiants, vous leur ouvrez les accès, posez ou retirez
des tags, envoyez un e-mail, un message interne ou une relance — en une seule
opération. **Select all N** étend la sélection à tout ce que les filtres retiennent,
au-delà de la page affichée. La liste s'importe et s'exporte depuis un tableur.

**Mobility status** montre **une pastille par campagne**, la plus récente d'abord : campagne,
statut, période, destination, type d'accord — chaque élément dès qu'il est connu. Une
mobilité hors campagne a sa pastille « No campaign » ; une pastille grisée est une mobilité
qui ne se fera pas (vœu refusé, désistement, nomination refusée). Un clic ouvre la mobilité
dans le dossier de l'étudiant.

Le filtre de la colonne croise **Status**, **Campaign**, **Period**, **Destination** et
**Agreement type**, et tous les critères doivent tenir **sur la même pastille** : « campagne
A + Accepted » ne retrouve pas un étudiant accepté dans une autre campagne.

![Liste des étudiants sortants avec la barre d'actions groupées](../assets/screenshots/etudiants-sortants.png)

*Vos étudiants sortants. La barre du haut apparaît dès qu'une sélection est faite et regroupe les actions applicables à tout le lot. Cliquez sur l'image pour l'agrandir.*

**Cas d'usage.**
> Le coordinateur filtre sur la promotion Master, sélectionne les 40 étudiants
> concernés et leur ouvre l'accès à la plateforme en une fois.

!!! note "Nommer un étudiant"
    La nomination chez un partenaire ne part pas de cette liste : elle intervient
    depuis la [campagne](campagnes.md), une fois l'étudiant affecté à une
    destination.

## Sortir le rapport de mobilité Erasmus+

**À quoi ça sert.** Produire, en un geste, le tableau que l'Agence attend sur vos mobilités :
une ligne par mobilité, avec les codes et les durées, au lieu de le reconstituer à la main.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Dans **Import / Export**, l'entrée **Erasmus+ mobility report** donne
un classeur d'**une ligne par mobilité acceptée** — un étudiant parti deux fois compte deux
lignes. Les colonnes sont fixes, dans l'ordre attendu : sens, nom, prénom, établissement
partenaire et son pays, **code Erasmus** du partenaire, type d'accord, type de mobilité
(études ou stage), **niveau EQF**, **code ISCED**, dates de début et de fin, et la **durée en
mois** calculée sur des mois de trente jours.

L'export suit votre écran : **les lignes cochées** si vous en avez coché, sinon **tous les
étudiants que vos filtres laissent voir**. Le filtre **Année** vaut donc sélection d'année ;
sans lui, toutes les années partent.

La même entrée existe sur la liste des [étudiants entrants](etudiants-entrants.md) : la
colonne de sens distingue les deux.

![Le menu Import / Export ouvert sur *Erasmus+ mobility report* ](../assets/screenshots/etudiants-export-erasmus.png)

*Le menu **Import / Export** ouvert sur *Erasmus+ mobility report* : la description sous l'entrée rappelle ce que le classeur contient.*

!!! note "Une date absente reste une case vide"
    Les dates viennent d'abord des arrivées et départs **certifiés**, puis des dates du
    contrat pédagogique, puis de la fenêtre de référence de la période. Si rien de tout cela
    n'existe, la case reste **vide** : jamais une date inventée, qui fausserait la durée et
    le rapport.

**Cas d'usage.**
> Pour le rapport de fin d'année, la gestionnaire filtre sur l'année scolaire, sort le
> classeur, et n'a plus qu'à vérifier les quelques lignes dont les dates manquent.

## Répondre aux appels de vos partenaires

**À quoi ça sert.** Quand un partenaire vous demande vos nominations par un appel, tout se
passe sur une seule page — plus de listes d'étudiants envoyées par e-mail.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** **Outgoing ▸ Calls** liste les appels reçus ; une pastille compte
ceux qui attendent encore votre réponse. La page d'un appel rappelle ses périodes, sa date
limite et l'accord concerné, puis vous composez votre liste dans **Students you nominate** :
glissez vos étudiants, ajoutez-les un par un avec **Add a student**, ou déposez un fichier
avec **Import a list**. **Send N nominations** envoie tout au partenaire.

Votre liste change après l'envoi ? Corrigez-la et cliquez **Update your nominations** : le
partenaire voit exactement la même chose que vous. Et si vous n'envoyez personne cette
année, **No nomination this year** le lui dit proprement — ses relances s'arrêtent.

Quand vous nominez depuis une [campagne](campagnes.md), la fenêtre vous propose de répondre
à un appel en cours ou de nominer **hors appel** : la nomination arrive alors rangée dans le
bon dossier chez le partenaire.

![La page de réponse à un appel à nomination](../assets/screenshots/appels-repondre.png)

*L'appel d'un partenaire : ses attentes à gauche, votre liste d'étudiants à nominer, et l'envoi en un clic.*

**Cas d'usage.**
> Un partenaire espagnol demande ses nominations pour l'automne. La coordinatrice glisse
> ses quatre étudiants affectés, en ajoute un cinquième à la main, et envoie — le
> partenaire est prévenu dans la minute.
