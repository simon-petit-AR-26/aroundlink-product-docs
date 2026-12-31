---
questions:
  - Comment je crée une campagne ?
  - Comment j'ouvre ma campagne aux étudiants ?
  - Comment je lance l'affectation ?
  - Pourquoi un étudiant ne voit aucune destination ?
  - Comment je nomine mes étudiants chez un partenaire ?
---
# Campagnes de mobilité

Le module Campagnes structure les sessions de candidature : les étudiants éligibles
classent leurs vœux parmi les offres du catalogue, et le bureau RI pilote
l'ensemble — de l'ouverture au placement final — sans reconstituer la liste à la main.

## Campagnes de mobilité

**À quoi ça sert.** Permet à un bureau des relations internationales d'organiser une
session de candidature cadrée, où les étudiants classent leurs vœux d'échange, dans la limite que vous fixez,
dans une période donnée. La campagne détermine automatiquement quels étudiants et quelles
offres partenaires en font partie, ce qui évite de sélectionner chaque participant
manuellement.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Le coordinateur crée une campagne en choisissant l'année
universitaire, le nombre de vœux autorisés, les niveaux d'études visés, les périodes de
mobilité, les types d'accords éligibles et un filtre optionnel par tag de partenaire. À
l'enregistrement, le système constitue automatiquement le vivier d'étudiants participants
et le vivier d'offres éligibles selon ces critères. La campagne passe de Brouillon à
Prête (ouverture aux étudiants), puis Ouverte et Terminée. Ses réglages restent
modifiables ensuite — l'écran vous dit alors ce que le changement touche —, sauf la date
de début, libre seulement en brouillon, et le refus de mobilité, qu'on ne retire plus
une fois qu'un étudiant l'a utilisé.

**L'heure de fin clôt la campagne d'elle-même.** À la minute fixée, la campagne passe
en Terminée sans que personne ait à cliquer : les vœux encore à l'état de
brouillon deviennent des vœux, vos étudiants sont prévenus et vous recevez le bilan —
exactement ce que fait le bouton « Terminer ».

Si la clôture vous paraît prématurée, le bouton « Rouvrir » rend à vos étudiants le droit
de modifier leurs vœux. Rouverte après son heure de fin, elle reste ouverte jusqu'à ce que
vous la clôturiez : la clôture automatique ne la referme pas.

![Liste des campagnes, avec le nombre de campagnes en brouillon, ouvertes et terminées](../assets/screenshots/campagnes-liste.png)

*Vos campagnes, tous statuts confondus. Les quatre compteurs du haut donnent l'état du parc en un coup d'œil. Cliquez sur l'image pour l'agrandir.*

**Cas d'usage.**
> Le bureau RI ouvre une campagne « 2026/2027 – Semestre 1 – Master », 5 vœux autorisés,
> limitée aux partenaires Erasmus+ tagués « Ingénierie » ; tous les étudiants de Master
> avec une période Semestre 1 sont inscrits automatiquement.


## Paramétrer une campagne, réglage par réglage

**À quoi ça sert.** Comprendre ce que change chaque réglage avant de l'activer — plusieurs
d'entre eux ne se reviennent pas une fois que vos étudiants ont commencé à répondre.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

### L'identité

**Nom**, **année scolaire**, **ouverture** et **fermeture**. La fin ne peut pas précéder
le début, et elle n'est pas décorative.

**Vous choisissez l'heure, pas seulement le jour.** Une campagne s'ouvre et se ferme **à la
minute** : fermez à 18:00 et un vœu déposé à 18:01 est refusé. C'est ce qui permet d'aligner
une clôture sur une réunion de commission plutôt que sur un minuit arbitraire.

Les écrans affichent l'heure **de votre établissement** et nomment son fuseau — le vôtre et
celui de vos étudiants, pas celui d'un serveur.

!!! tip "Votre geste l'emporte sur l'heure"
    Si vous rouvrez une campagne après son heure de fermeture, elle **reste ouverte** :
    l'outil ne la refermera pas dans la minute qui suit. Repoussez la fermeture et elle se
    fermera à la nouvelle heure. Autrement dit, la fermeture automatique ne se déclenche
    qu'au moment où l'heure est franchie — jamais a posteriori contre votre décision.

### Le vivier d'étudiants

Qui participe. Vous combinez autant de critères que nécessaire :

- **Niveau d'études** et **libellé de niveau** — le nom que vous avez donné à vos
  promotions (« Aero 4 », « PGE 26-27 ») ;
- **Campus** — ou tous ;
- **Tags généraux** et **filtres étudiants** ;
- des **ajouts manuels**, étudiant par étudiant, pour les cas particuliers.

### Le vivier de destinations

Où ils peuvent partir :

- **Types d'accord** — échange, double diplôme, mobilité payante, stage ;
- **Type de mobilité** — y compris les mobilités de personnel, enseignement et formation ;
- **Périodes** ;
- **Partenaires** — tous, ou restreints par vos tags et filtres d'établissement.

Là aussi, vous pouvez ajouter ou retirer un accord à la main.

### Les vœux

**Minimum** et **maximum**, tous deux facultatifs. Le minimum bloque autant que le maximum :
un étudiant qui n'a pas atteint le nombre demandé ne peut pas valider sa liste.

### Le dossier de l'étudiant

Vous désignez les **documents requis**, puis vous choisissez ce qui se passe quand il en
manque un :

- **Le montrer et affecter quand même** *(recommandé)* — le manque est signalé, la décision
  reste la vôtre ;
- **Bloquer l'affectation** tant que tout n'est pas là.

### L'étudiant peut-il dire qu'il ne part pas ?

- **Non** — une liste de vœux vide veut simplement dire « pas encore répondu » ;
- **Oui** — il peut déclarer qu'il ne souhaite pas partir. Il répond une fois, **aucun motif
  ne lui est demandé**, et il cesse aussitôt d'apparaître dans vos relances et dans le
  matchmaking. Sa réponse reste réversible tant que la campagne est ouverte.

!!! warning "Ce réglage ne se rattrape pas en cours de route"
    Une campagne qui n'a jamais posé la question ne se met pas à la poser seule. Et une fois
    que des réponses sont arrivées, il n'est plus possible de revenir en arrière — sans quoi
    des décisions déjà prises par vos étudiants deviendraient illisibles.

### Qui confirme la destination

- **L'étudiant accepte ou refuse** la proposition ;
- **Le coordinateur affecte directement** — l'étape d'acceptation disparaît, votre décision
  crée l'affectation.

### Le parcours de la mobilité

Le champ **Mobility workflow** branche sur la campagne le [parcours](parcours.md) que
suivront les étudiants, du oui du partenaire jusqu'à leur retour. Seuls les parcours
**sortants** sont proposés.

Il est **facultatif** : vous pouvez le brancher plus tard depuis l'onglet **Mobility** de la
campagne. Sans parcours, la campagne fonctionne — elle ne donne simplement aucune tâche à
ses étudiants après l'affectation.

### La note aux étudiants

Un texte libre, facultatif, affiché à ceux qui participent.

### L'aperçu avant d'enregistrer

Avant de valider vos changements, un récapitulatif vous dit ce que la sauvegarde va
**ajouter, conserver et retirer** — destinations comme étudiants. Retirer un partenaire
emporte tous ses accords de la campagne, et les vœux déjà posés dessus : l'aperçu vous le
dit avant, pas après.

!!! note "L'étudiant ne voit que ce qui lui est réellement ouvert"
    Une destination n'apparaît dans sa liste, et ne peut être demandée, que si **sa ligne de
    la matrice** — son année, son niveau, son libellé de niveau, son semestre — déclare des places.
    Une destination déclarée mais **pleine** reste demandable ; une destination jamais
    ouverte à sa promotion ne l'est pas.

    Vous, coordinateur, gardez toute votre liberté : ajouter un vœu, pré-affecter, nominer —
    rien ne change de votre côté.

## Ce que le matchmaking exige

**À quoi ça sert.** Savoir ce qu'il faut avoir préparé pour qu'un tour d'affectation puisse
tourner — et pourquoi il refuse parfois de démarrer.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Le moteur place chaque étudiant sur la case de **son propre
libellé de niveau** — « Aero 4 » n'est pas « Aero 5 » — et il ne devine jamais. Trois conditions sont
donc exigées de chaque participant :

| Condition | Pourquoi |
|---|---|
| **Un profil** | Sans dossier, il n'y a rien à placer. |
| **Un libellé de niveau** | C'est lui qui désigne la case. Sans libellé, aucune case ne lui correspond. |
| **Un classement importé** | Le tour est un **ordre** : il sert le premier classé, et ce qui reste va au suivant. Sans rang, l'étudiant n'a pas de place dans cet ordre. |

S'il manque l'une des trois à un participant, **le tour refuse de démarrer** et nomme les
étudiants concernés, avec la raison. Il ne part jamais en silence.

!!! warning "Le libellé de niveau est exigé même si vous n'en utilisez pas"
    Si votre établissement ne distingue pas de promotions, donnez-vous un libellé par
    niveau utilisé — « Licence », « Master ». Un seul mécanisme porte alors tous les cas, et
    rien n'est jamais déduit à votre place.

!!! info "Le classement s'importe avant, jamais pendant"
    Le tour ne fabrique pas de classement. Importez-le d'abord ; sinon les étudiants sans
    rang seraient servis en dernier, ce qui serait une décision que personne n'a prise.

**Ces trois conditions ne valent que pour le tour automatique.** À la main, vous restez
libre d'affecter qui vous voulez, où vous voulez, classé ou non. Deux limites seulement : un
étudiant déjà nominé ne se réaffecte pas, et si la campagne est réglée sur **Block the
assignment until everything is in hand**, le dossier complet est exigé à la main aussi.

Un tour peut être relancé autant de fois que nécessaire — ce n'est pas un geste unique.

## Vœux, propositions et affectations

**À quoi ça sert.** Transforme la liste de vœux classés de chaque étudiant en une
affectation confirmée, en respectant les places réellement disponibles et le rang de
l'étudiant. Automatise l'attribution « qui va où » que les bureaux gèrent sinon sur
tableur, tout en laissant le coordinateur ajuster et l'étudiant accepter ou refuser.

**Pour qui.** <span class="al-audience">coordinateur / étudiant</span>

**Comment ça marche.** Les étudiants soumettent une liste de vœux ordonnée. Le
coordinateur lance l'attribution automatique, qui traite les étudiants par rang (GPA) et
propose à chacun le premier vœu disposant encore d'une place sur sa période ; ceux qui ne
peuvent être placés sont signalés. Le coordinateur peut ensuite pré-affecter (forcer),
refuser ou annuler une proposition — chaque action recalcule le reste — puis envoyer les
propositions aux étudiants, qui acceptent (créant une nomination auprès du partenaire) ou
refusent (ce qui annule leurs autres vœux et libère la place). Quand une proposition est
envoyée ou qu'un étudiant est affecté, celui-ci peut être prévenu — par e-mail et/ou dans
l'application ; ces notifications sont paramétrables et peuvent être désactivées par
l'établissement.

![Écran d'affectation : les étudiants et leurs vœux à gauche, les destinations et leurs places à droite](../assets/screenshots/campagne-suivi-affectation.png)

*Le suivi d'une campagne : en tête, ce qu'elle contient, ce qui est placé et la satisfaction des vœux ; en dessous, vos étudiants dans l'ordre du classement, avec leurs vœux tels qu'ils les ont rangés.*

**Cas d'usage.**
> Deux étudiants classent Berlin en vœu n°1 : le mieux classé (GPA) reçoit la proposition,
> l'autre bascule automatiquement sur son vœu n°2. Le coordinateur pré-affecte ensuite un
> cas particulier, et le système redistribue la place libérée.


## Ce que le tour d'affectation a fait

**À quoi ça sert.** Savoir précisément ce qu'un tour d'affectation a placé, ce qu'il n'a
pas pu placer, et **qui** il a laissé de côté.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** À la fin du tour, un compte rendu vous dit combien d'étudiants ont
été servis et lesquels ont été écartés. Les étudiants écartés sont **nommés**, avec la
raison — un simple total vous obligerait à parcourir toute la promotion pour les retrouver.

Un profil, un libellé de niveau et un classement manquants empêchent le tour de démarrer
(voir ci-dessus). Pendant le tour, un étudiant est mis de côté quand **son dossier est
incomplet** et que la campagne est réglée sur **Block the assignment until everything is in
hand** : le moteur passe alors à son vœu suivant, ou le laisse sans place.

Un tour qui ne place personne le dit maintenant clairement, au lieu de s'annoncer terminé.

**Cas d'usage.**
> Le coordinateur lance le tour et lit le compte rendu : quarante-deux étudiants placés,
> trois écartés faute de classement. Il les nomme, importe leur rang, et relance le tour.

## Suivi, résultats et exports

**À quoi ça sert.** Offre au coordinateur un tableau de bord opérationnel de la campagne
en cours (qui a soumis, qui est placé, complétude des dossiers), des vues résultats et
acceptés, ainsi que des exports CSV pour la suite du traitement. Une campagne devient un
processus traçable et exploitable.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** La page de suivi agrège les participants, leurs vœux par rang, les
propositions et affectations, avec des graphiques et un compteur de dossiers complets. Les
vœux sont également regroupés par **zone géographique** — Europe, Amérique du Nord, Amérique
latine, Asie-Océanie, Afrique, Moyen-Orient — pour lire d'un coup d'œil où se porte la
demande. Des pages dédiées présentent les résultats et les acceptés, et deux exports
produisent la liste de tous les vœux et celle des affectations finales.

**Fiabilité des compteurs.** Les décomptes de destinations et d'établissements ne retiennent
que ce qui est réellement ouvert aux étudiants : les partenaires masqués ou inactifs en sont
exclus, tout comme les destinations sans place disponible. Les chiffres affichés
correspondent donc à ce que l'étudiant verra.

**Cas d'usage.**
> À mi-parcours, le coordinateur constate que 60 % des étudiants ont soumis leurs vœux et
> que 12 sont placés ; après clôture, il exporte les affectations finales pour l'équipe
> mobilité.

## L'onglet Mobility : après l'affectation

**À quoi ça sert.** Le suivi s'arrêtait à l'affectation. L'onglet **Mobility** prend la
suite : il montre ce que font les étudiants placés, de la réponse du partenaire à leur
retour.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** L'onglet s'ouvre comme les trois autres et porte le
[suivi des mobilités](suivi-mobilites.md) : tableau ou kanban, les trois phases, la recherche
qui propose des filtres, l'export de ce qui est à l'écran.

Si aucun parcours n'est branché, l'onglet **dit ce qui manque et où le régler** — et vous
permet de le brancher sans quitter l'écran. Changer le parcours d'une campagne en service
demande une confirmation : les étudiants en cours basculent sur le nouveau.

!!! tip "Retirer un vœu, même déposé par l'étudiant"
    Le coordinateur peut retirer n'importe quel vœu, y compris ceux que l'étudiant a ajoutés
    lui-même. Le retrait d'un vœu ajouté par l'étudiant demande une confirmation explicite.

## Nominations chez vos partenaires

**À quoi ça sert.** Prévenir officiellement l'établissement d'accueil que vous lui envoyez
un étudiant, puis consigner sa réponse.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Chaque ligne est un étudiant affecté à une destination. Vous le
nominez, et le partenaire reçoit l'information. Quand il répond, vous enregistrez sa
décision en précisant par quel canal elle vous est parvenue : la plateforme, le réseau EWP,
un e-mail ou un appel. Un refus s'accompagne de son motif.

L'onglet apparaît dès qu'une place est tenue dans la campagne. Vous pouvez nominer toute une
sélection d'un seul geste : le lot se traite par tranches, son avancement reste visible, et
un lot interrompu reprend là où il s'est arrêté au lieu de repartir de zéro.

Sur une grosse campagne, l'onglet se filtre comme vos autres listes : **destination,
période, niveau, tags, état, et qui a confirmé**. De quoi ne traiter qu'un partenaire à la
fois, ou ne regarder que ce qui n'a pas encore répondu.

![Le filtre de la colonne Destination, ouvert sur la liste des universités d'accueil de la
campagne.](../assets/screenshots/campagne-nominations-filtres.png)

Si le partenaire vous a demandé vos nominations par un [appel](etudiants.md#repondre-aux-appels-de-vos-partenaires),
la fenêtre propose d'y répondre — ou de nominer hors appel : votre envoi arrive rangé dans
le bon dossier chez lui.

**Ce que reçoit le partenaire.** Un message **à vos couleurs** — votre logo, votre nom, la
signature de la personne qui suit le dossier — qui liste les étudiants nommés avec leur
niveau, et rien d'autre. Une nomination de huit étudiants part en **un seul message**, pas
en huit. Le destinataire y reçoit un **accès à son propre espace**, créé sans invitation
séparée : il y retrouve les dossiers que vous lui envoyez et votre fiche, jamais le reste
de votre espace.

![Le menu d'actions de la campagne](../assets/screenshots/campagne-actions-ewp.png)

*Le menu de la campagne : *EWP Dashboard file* pour les nominations, *EWP Dashboard OLA file* pour les contrats pédagogiques des nominations acceptées.*

!!! warning "Sans contact joignable, la nomination ne part pas"
    Le message va au **contact principal** du partenaire ; à défaut, au signataire de
    l'accord, puis au contact de l'accord, puis à un coordinateur du partenaire déjà sur
    AroundLink — qui devient alors son contact. Si personne n'a d'adresse e-mail, rien ne
    part, l'étudiant reste affecté, et l'écran vous propose d'ajouter un contact.

Tant que le partenaire n'a pas répondu, deux actions vous évitent de sortir de l'outil :

- **Relancer** — un rappel part chez le partenaire sans passer par votre boîte mail. Une
  relance par vingt-quatre heures : le bouton se grise ensuite.
- **Retirer** — vous annulez la nomination en expliquant pourquoi. Le partenaire est prévenu
  qu'aucune décision n'est plus attendue, et l'étudiant redevient disponible pour une autre
  destination.

!!! tip "La relance automatique"
    Une nomination restée sans réponse au-delà du délai que vous fixez — **six jours par
    défaut**, réglable de 1 à 60 — est relancée **une fois, automatiquement**. Elle a son
    propre compteur : elle ne consomme pas votre relance manuelle, vous pouvez donc toujours
    relancer à la main le même jour. Une nomination acceptée, refusée ou retirée n'est jamais
    relancée. Le délai se règle dans **Paramètres ▸ Institution ▸ Nominations**.

![Le réglage du délai de relance automatique](../assets/screenshots/parametres-nominations.png)

*Paramètres ▸ Institution ▸ Nominations : le nombre de jours au-delà duquel une nomination sans réponse est relancée, une fois, avec un nouveau lien d'accès.*

![Écran des nominations d'une campagne, avec l'état de chaque nomination et le canal de confirmation](../assets/screenshots/campagne-nominations.png)

*L'état de chaque nomination, et pour les confirmées, comment la réponse est arrivée.*

**Cas d'usage.**
> Le coordinateur nomine douze étudiants ; huit confirmations reviennent par la plateforme
> ou par EWP, deux par téléphone qu'il saisit à la main, et une destination refuse faute de
> place dans la spécialité demandée.


!!! note "Relances documentaires"
    Les rappels automatiques aux étudiants dont le dossier est incomplet sont couverts par
    les [relances documentaires](communications.md).

### Exporter les nominations pour le Dashboard EWP

**À quoi ça sert.** Éviter la double saisie. Cinquante étudiants nominés dans AroundLink, et
cinquante saisies à la main dans le Dashboard : l'export produit le fichier au format
attendu.

**Comment ça marche.** Le bouton **Export** de la page de suivi réunit tous les exports et
vous demande ensuite lequel. Celui des nominations ouvre un **aperçu avant téléchargement**,
qui dit :

- combien de lignes partiront ;
- **qui reste à quai, et pourquoi** — un étudiant écarté est nommé, jamais perdu en silence ;
- combien sont déjà parties dans un fichier précédent — elles ne repartent pas deux fois ;
- et si l'export est vide, la raison : des étudiants ont une place mais ne sont pas encore
  nominés.

!!! info "Ce qui part, et ce qui ne part pas"
    L'export ne retient que les nominations **en attente de réponse** : une nomination déjà
    confirmée n'a plus rien à faire dans le Dashboard. Les stages restent dehors, et les
    disciplines sont vérifiées avant l'écriture du fichier.

#### Ce que cet export ne fait pas

Quatre limites, à connaître avant le premier envoi. Le bouton **?** de la fenêtre d'export
les rappelle et renvoie ici.

1. **Le fichier crée des nominations, il n'en annule aucune.** Une nomination envoyée par
   erreur se retire dans le Dashboard, à la main.
2. **Il ne met pas à jour une nomination déjà envoyée.** Une date ou un niveau corrigé dans
   AroundLink ne se propage pas : la correction se fait des deux côtés.
3. **Les réponses du partenaire ne reviennent pas dans AroundLink.** Ce qu'il accepte ou
   refuse dans le Dashboard, vous l'enregistrez ici vous-même, en indiquant le canal.
4. **Le même étudiant envoyé deux fois est nominé deux fois.** Le Dashboard ne reconnaît pas
   un doublon. C'est pourquoi l'aperçu écarte les lignes déjà parties.

**L'ordre à tenir** : nominez d'abord dans AroundLink, envoyez ensuite, **une seule fois**.

### Exporter les contrats pédagogiques pour le Dashboard EWP

**À quoi ça sert.** Créer dans le Dashboard EWP les contrats pédagogiques de vos étudiants
nominés, sans les ressaisir un par un.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Dans l'onglet de gestion des vœux, **Campaign actions ▸ EWP Dashboard
OLA file**. Comme pour les nominations, un **aperçu** s'ouvre avant le téléchargement : le
nombre de contrats qui partiront, ceux déjà envoyés qui restent dehors, et **la liste
nominative de ceux qui restent à quai, avec la raison** — dates de mobilité inconnues,
e-mail de l'étudiant manquant, code Erasmus de l'établissement d'accueil absent, ou l'un des
quatre interlocuteurs de l'accord non renseigné. **Download the file** produit le fichier.

Sur le Dashboard, il se dépose sous **Mobilities (OLA 3.0) ▸ Upload**.

!!! info "Ce que porte ce fichier, et ce qu'il ne porte pas"
    Le fichier **crée le contrat** et nomme ses interlocuteurs : l'étudiant, ses dates, votre
    établissement, celui d'accueil, et les quatre personnes inscrites sur l'accord — contact
    et signataire de chaque côté. **Il ne porte aucun cours** : le tableau A se remplit
    ensuite, dans le Dashboard ou dans AroundLink.

    Ne partent que les contrats des nominations **acceptées par le partenaire**, sur des
    **accords inter-institutionnels** — les stages restent dehors. Comme pour les
    nominations, **rien ne revient** : ce que le partenaire décide sur le Dashboard ne
    remonte pas ici.

!!! warning "Un contrat déjà envoyé ne repart pas"
    L'aperçu écarte les contrats partis dans un fichier précédent, et le téléchargement les
    marque comme envoyés. Une case permet de **les inclure à nouveau** — elle n'apparaît
    qu'après un premier envoi, et ne sert qu'à **rattraper un envoi qui a échoué** : le
    Dashboard ne sait que créer, un étudiant envoyé deux fois a deux contrats.

## Les statistiques d'une campagne

**À quoi ça sert.** Savoir où en est une campagne, pourquoi des étudiants ne sont pas
placés, et sortir un rapport présentable en commission.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Les statistiques ont leur **propre adresse** : un onglet à part
entière, au même niveau que la gestion des vœux et les nominations. Vous pouvez donc
envoyer le lien à un collègue, et il arrivera sur les mêmes chiffres.

Tout ce qui s'affiche vient de **la même source que l'écran d'affectation**. Les tableaux
et les graphiques ne peuvent pas se contredire.

**Les chiffres de tête.** Le taux d'affectation, le vœu moyen obtenu, et la répartition de
ceux qui restent : en attente d'une décision, tous vœux refusés, mobilité déclinée, annulé.
Chaque ligne est une chose différente à faire — ce n'est pas le même geste de relancer un
étudiant qui attend et un étudiant dont tous les vœux ont été refusés.

**Les répartitions.** Par type d'accord, par pays, par zone, par période.

**La demande et la tension par destination** : où l'on se bouscule, et où il reste de la
place.

!!! note "Deux règles qui évitent de se mentir"
    Le **vœu moyen obtenu** se calcule sur les étudiants **affectés seulement**. Dire
    « 80 % ont eu leur premier vœu » en comptant tout le monde flatterait une campagne qui
    n'a placé personne.

    Une **répartition de moins de cinq étudiants ne s'affiche pas**. Sur une petite
    promotion, un pourcentage est une personne : il se lit comme une tendance alors que
    c'est une anecdote.

![Les statistiques d'une campagne](../assets/screenshots/campagne-statistiques.png)

*Les quatre chiffres de tête, le vœu obtenu par rang, « pourquoi ils ne sont pas placés », puis les répartitions par pays, zone, type d'accord et période — et la tension destination par destination.*

**Le rapport s'imprime.** L'en-tête rappelle les réglages de la campagne — année scolaire,
dates d'ouverture, type de mobilité, nombre de vœux autorisés, qui confirme la destination,
dossier bloquant ou non — et se répète en haut de chaque page, avec votre logo et la date.
Les graphiques survivent à l'impression, et un bloc qui ne tient pas descend à la page
suivante au lieu d'être coupé.

![Le rapport de statistiques imprimé](../assets/screenshots/campagne-statistiques-rapport.png)

*Les deux pages du rapport tel qu'il sort : les réglages de la campagne en tête, les quatre chiffres, le rang de vœu obtenu et les raisons de non-placement ; puis la tension destination par destination.*

[:material-file-pdf-box: **Télécharger un exemple de rapport**](../assets/exemples/aroundlink-statistiques-campagne.pdf){ .md-button } — PDF, 2 pages, données de démonstration.

**L'export de données.** À côté du rapport, un classeur de trois feuilles :

| Feuille | Ce qu'elle contient |
|---|---|
| **Students** | Une ligne par étudiant : rang de classement, identité, niveau, parcours, année, scores de langue, puis **chaque vœu** avec son code, son université, sa ville, son pays, son type de place et sa période |
| **By university** | La même campagne vue par destination |
| **Final assignments** | Les affectations retenues |

[:material-microsoft-excel: **Télécharger un exemple de classeur**](../assets/exemples/aroundlink-statistiques-campagne.xlsx){ .md-button } — Excel, 3 feuilles, identités remplacées par des valeurs d'exemple.

Le rapport sert à montrer, le classeur à retravailler : l'un part en commission, l'autre
dans un tableur.

**Cas d'usage.**
> Avant la commission, la coordinatrice ouvre les statistiques, imprime le rapport en PDF et
> le joint à sa convocation. Les membres arrivent en ayant vu les mêmes chiffres qu'elle, et
> la discussion porte sur les douze étudiants non placés plutôt que sur la lecture des
> tableaux.
