---
questions:
  - Comment j'importe mes étudiants ?
  - Comment j'ajoute un collègue et je lui donne un rôle ?
  - Où je règle les périodes de mobilité ?
  - Où je règle le délai de relance des nominations ?
---
# Paramètres & équipe

Les **Paramètres** rassemblent la configuration administrative de votre
établissement : sa structure (campus, composantes, niveaux d'études), la gestion
de l'équipe et de ses droits, l'annuaire des utilisateurs, les vues de travail
personnalisées et la connexion aux systèmes externes. C'est le centre de contrôle
du bureau des relations internationales.

**Comment on s'y déplace.** Les grandes familles — Account, Institution, Documents,
Workflows, Integrations, Imports, Connectors, EWP, History — forment la barre d'onglets
du haut. À l'intérieur d'une famille, les sous-sections se choisissent dans un **volet
latéral gauche**, qui reste visible pendant que vous travaillez ; le fil d'Ariane
rappelle toujours où vous êtes, et l'adresse de chaque écran se partage telle quelle.

## Campus

**À quoi ça sert.** Déclarer les campus de votre établissement (nom, ville, pays,
un campus principal), afin de rattacher les étudiants à un campus et de refléter
votre structure réelle.

**Pour qui.** <span class="al-audience">gestionnaire RI / admin</span>

**Comment ça marche.** Un écran de gestion (**Paramètres ▸ Institution ▸ Campuses**) liste les
campus avec le nombre d'étudiants rattachés à chacun. La suppression est bloquée
si des étudiants y sont encore rattachés, pour éviter toute perte de lien.

**Chaque campus porte son adresse postale et son e-mail.** Le même formulaire sert
partout — ici, dans Mon établissement et sur la fiche d'un partenaire : nom, adresse,
ville, pays, e-mail, campus principal. Un campus sans adresse ni e-mail à lui affiche,
en grisé, ceux du campus principal. L'adresse et l'e-mail d'un établissement se tiennent
donc sur son campus principal.

Trois colonnes comptent les étudiants de chaque campus : **Total students**, **Incoming** et
**Outgoing**. Tant que certains de vos étudiants n'ont aucun campus, un encart les liste : vous
les cochez et choisissez le campus où les rattacher (**Attach to**). Rien n'est rattaché
automatiquement ; l'encart disparaît quand chacun a son campus.

![Écran des campus](../assets/screenshots/parametres-campus.png)

*Vos sites physiques, avec le nombre d'étudiants rattachés à chacun.*

**Cas d'usage.**
> Une école multi-sites déclare les campus de Paris et de Lyon, puis y affecte
> ses étudiants.


## Composantes (OUnits)

**À quoi ça sert.** Tenir à jour les composantes EWP de votre établissement
(facultés, départements), pour que les échanges de données Erasmus (EWP) fassent
référence aux bonnes sous-structures.

**Pour qui.** <span class="al-audience">gestionnaire RI / admin</span>

**Comment ça marche.** Un écran de gestion liste les composantes, chacune avec un
nom, une description optionnelle et un identifiant. Le fonctionnement reprend
celui des campus.

**Cas d'usage.**
> Le bureau déclare la « Faculté d'ingénierie » comme composante avec son
> identifiant EWP.


## Niveaux d'études personnalisés

**À quoi ça sert.** Nommer vos niveaux d'études avec votre propre vocabulaire (par
exemple « Aéro 4 », « M1 Ingé ») tout en conservant en arrière-plan une
correspondance standard (EQF) — pour que les listes déroulantes soient familières
à votre équipe et que les échanges EWP restent conformes aux standards.

**Pour qui.** <span class="al-audience">gestionnaire RI / admin</span>

**Comment ça marche.** Un écran de gestion (**Paramètres ▸ Institution ▸ Academic Levels**) permet de
créer, modifier et supprimer vos libellés de niveaux, chacun associé à un niveau
EQF. Chaque ligne indique combien de places ou d'accords utilisent ce niveau. Les
libellés en double sont refusés.

![Niveaux d'études personnalisés](../assets/screenshots/parametres-niveaux.png)

*Vos propres libellés de niveaux, chacun rattaché à un niveau européen et portant sa direction, avec le nombre d'étudiants, d'établissements et de places qui en dépendent.*

**Cas d'usage.**
> Une école d'ingénieurs définit « Aéro 4 » associé à l'EQF 7, afin de filtrer
> campagnes et accords par ses véritables intitulés de niveau.


## Les parcours de mobilité

**À quoi ça sert.** Composer, dans **Settings ▸ Workflows**, la liste de ce qu'un
étudiant a à faire pendant sa mobilité — pour ceux que vous envoyez comme pour ceux
que vous accueillez.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** C'est l'atelier : on y fabrique un parcours, on le duplique, on
l'archive. Le branchement, lui, se fait ailleurs — sur une campagne ou sur une session
d'accueil. Tout est détaillé sur la page [Parcours de mobilité](parcours.md), et un
**guide** est posé à côté de l'atelier dans l'outil.

Le **suivi des étudiants** d'un parcours ne se lit plus ici : il vit là où vous suivez
les mobilités — l'onglet **Mobility** d'une campagne pour les sortants,
**Incoming ▸ Mobility** pour les entrants. Sur ces tableaux, le nom du parcours ramène
à son éditeur ; un ancien lien de suivi ouvre directement l'éditeur du parcours.

## Connectors : e-mail, calendrier, API

**À quoi ça sert.** Réunir au même endroit les trois façons de relier AroundLink à ce
que vous utilisez déjà.

**Pour qui.** <span class="al-audience">toute l'équipe mobilité, et votre DSI pour l'API</span>

**Comment ça marche.** **Paramètres ▸ Connectors** porte trois sections :

| Branchement | Ce qu'il fait |
|---|---|
| **Email** | l'add-in Outlook classe vos échanges sur la fiche du contact — voir [Emails & connecteurs](emails.md) |
| **Calendar** | votre [agenda](agenda.md) lu depuis Outlook, Google Agenda ou Apple Calendrier, en lecture seule |
| **API** | vos propres systèmes lisent et écrivent des données AroundLink |

La section **API** propose deux sortes de clés :

| Clé | À qui elle appartient | Ses droits |
|---|---|---|
| **Clé d'intégration** | à l'établissement ; elle porte un nom (« Logiciel de scolarité ») et survit au départ de qui l'a créée | ceux du rôle choisi à sa création, rien de plus |
| **Clé personnelle** | à vous seul ; la régénérer laisse celle d'un collègue fonctionner | tous les vôtres |

Pour un système qui tourne seul, prenez une **clé d'intégration** et donnez à son rôle
juste ce dont l'intégration a besoin. Une clé n'est affichée qu'une fois : copiez-la tout
de suite. La date de dernier usage, sur chaque ligne, dit si l'intégration tourne encore.

Le détail technique pour votre DSI — authentification, exemples, erreurs, limites — est dans [API & intégrations (DSI)](../api/index.md).

!!! warning "Une clé est un identifiant sensible"
    Ne la diffusez jamais publiquement. Si elle a pu être exposée, remplacez-la : l'ancienne
    cesse de fonctionner aussitôt.

**Cas d'usage.**
> La DSI de l'école crée une clé d'intégration « Logiciel de scolarité » avec un rôle limité
> aux étudiants sortants. Quand le développeur qui l'a posée quitte l'établissement, son
> compte est supprimé : l'intégration continue de tourner.


## Importer un fichier

**À quoi ça sert.** Charger vos données depuis un tableur, en voyant ce qui va se passer
avant que rien ne s'écrive.

**Pour qui.** <span class="al-audience">gestionnaire RI / admin</span>

**Comment ça marche.** **Paramètres ▸ Imports**, ou le bouton **Import / Export** d'une
liste. Quatre étapes :

1. **File** — ce que vous importez (étudiants, classement, boursiers, établissements,
   contacts, les quatre familles d'accords, contenus étudiants, FAQ, liens, cours, campus),
   puis votre fichier : xlsx, xls ou csv, 10 000 lignes au plus. **Download a template**
   donne le modèle. Une ligne dont la clé existe déjà met à jour la fiche ; sinon, elle la crée.
2. **Match your columns** — chaque colonne de votre fichier face au champ AroundLink ; les
   champs obligatoires sont marqués.
3. **Review before importing** — chaque ligne : prête, en erreur ou à trancher. Les cellules
   se corrigent sur place. Une valeur inconnue n'est **jamais créée sans votre accord**. Pour
   un doublon, vous choisissez de ne remplir que les champs vides, de remplacer, ou de créer
   une nouvelle fiche. Quand la valeur en défaut désigne quelque chose qui vous appartient —
   un partenaire, un campus, un niveau, une période, un tag — l'écran propose de **choisir
   la bonne fiche dans votre propre liste**, avec une recherche ; si la même valeur revient
   sur plusieurs lignes, une case corrige toutes ces lignes d'un coup, et vous pouvez
   toujours taper une autre valeur à la place.
4. **Import N rows**. Au-delà de 500 lignes, l'import tourne en arrière-plan : une
   notification et un e-mail vous préviennent à la fin.

![La première étape de l'import](../assets/screenshots/parametres-import.png)

*Paramètres ▸ Imports : on choisit ce qu'on importe, on dépose le fichier, et les quatre étapes se suivent en haut.*

L'onglet **History** liste vos imports. **Undo import** retire ce qu'un import a créé et
remet ce qu'il a modifié — sauf ce que quelqu'un a changé depuis, et sauf s'il a touché des
étudiants déjà engagés dans une mobilité.

Les anciennes pages d'import de **Paramètres ▸ Integrations** restent disponibles.

**Cas d'usage.**
> Le bureau charge 2 000 étudiants. L'aperçu signale 12 promotions inconnues : il les crée
> d'un clic, corrige trois e-mails, lance l'import et ferme l'onglet ; l'e-mail de fin arrive
> dix minutes plus tard.


## Suppressions protégées

**À quoi ça sert.** Vous empêcher de supprimer un réglage encore utilisé quelque
part, et vous dire précisément où il sert.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Vos campus, périodes, niveaux d'études, types de documents
et tags affichent un compteur d'utilisation. Tant qu'il n'est pas à zéro, la
suppression est refusée et le détail vous indique ce qui s'y rattache — un accord,
une campagne, un dossier étudiant.

Vous restez libre de renommer un élément à tout moment : le changement se propage
partout où il apparaît, sans rien casser.

**Cas d'usage.**
> Le coordinateur veut supprimer une période devenue inutile ; le compteur lui
> montre qu'elle sert encore dans trois accords, qu'il ajuste avant de recommencer.

## Tags

**À quoi ça sert.** Créer vos propres étiquettes pour organiser vos étudiants et
vos établissements partenaires selon vos critères à vous — une promotion, un
programme, un groupe de destinations, un point de vigilance.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Chaque tag porte un nom et une couleur, et s'applique à
l'un des trois périmètres suivants :

- **Général** — proposé à la fois sur les étudiants et sur les partenaires
- **Étudiant** — proposé sur les étudiants uniquement
- **Établissement** — proposé sur les partenaires uniquement, et utilisable comme
  filtre de campagne

Une fois vos tags créés, vous les posez depuis les listes d'étudiants ou de
partenaires. Sélectionnez plusieurs lignes pour en ajouter ou en retirer à
l'ensemble de la sélection en une seule fois.

![Écran des tags](../assets/screenshots/parametres-tags.png)

*Vos tags, leur périmètre et leur couleur, avec le nombre d'établissements et d'étudiants sur lesquels chacun est posé.*

**Cas d'usage.**
> Le coordinateur crée un tag « Échange double diplôme » sur le périmètre
> Établissement, l'applique à ses douze partenaires concernés, puis s'en sert
> pour restreindre les destinations d'une campagne.

!!! warning "Périmètre et filtres de campagne"
    Un tag change de périmètre après avoir été utilisé dans une campagne cesse
    d'y être pris en compte. Vérifiez vos campagnes en cours avant de modifier le
    périmètre d'un tag existant.

## Filtres étudiants

**À quoi ça sert.** Décrire vos étudiants avec vos propres critères — et, quand
vous le décidez, rendre ces critères visibles à vos étudiants dans leur recherche
de destination.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Un filtre étudiant porte un nom et une couleur, et
s'applique aux étudiants ou aux établissements. Vous le posez depuis la fiche
d'un étudiant, juste à côté de ses tags, et vous le retrouvez comme colonne dans
vos listes : elle se trie et se filtre comme ses voisines.

La différence avec un tag tient en une phrase : **un tag reste chez vous, un
filtre étudiant se montre**. Cochez « Visible aux étudiants » et la valeur
apparaît dans « Find your exchange », où vos étudiants la choisissent comme un
pays ou une langue. « Match my profile » présélectionne alors les valeurs que
l'étudiant porte déjà.

![Filtres étudiants](../assets/screenshots/parametres-filtres-etudiants.png)

*Vos filtres, leur couleur, et le nombre d'établissements et d'étudiants sur lesquels chacun est posé.*

**Cas d'usage.**
> Le coordinateur crée le filtre « Double diplôme », le pose sur les étudiants
> concernés et le rend visible. Un étudiant qui le porte ouvre sa recherche de
> destination : le filtre est déjà coché, et il ne voit que les destinations qui
> le concernent.

### Tag ou filtre étudiant ?

Les deux objets se ressemblent — un nom, une couleur, posés sur des fiches — et c'est
précisément ce qui fait qu'on les confond. Ils répondent pourtant à deux questions
opposées.

| | Tag | Filtre étudiant |
|---|---|---|
| **Qui voit la valeur** | Votre établissement, et lui seul | Vos étudiants aussi, dès que vous cochez « Visible aux étudiants » |
| **À quoi elle sert** | Organiser votre travail | Aider l'étudiant à se reconnaître et à choisir |
| **Où elle apparaît** | Vos listes, vos filtres de campagne | Vos listes **et** l'écran de recherche de destination de l'étudiant |
| **« Match my profile »** | Sans effet | Présélectionne les valeurs que l'étudiant porte |
| **Portées possibles** | Général, Étudiant, Établissement | Étudiants, Établissements |

![Poser des filtres étudiants sur une sélection](../assets/screenshots/partenaires-filtres-etudiants.png)

*Les filtres étudiants posés sur une sélection d'établissements — ce sont eux que vos étudiants retrouveront dans leur recherche.*

![Poser des tags sur la même sélection](../assets/screenshots/partenaires-tags.png)

*Les tags, au même endroit et sur la même sélection — mais eux ne sortent pas de votre établissement.*

La règle de décision tient en une question : **qui doit voir cette valeur ?**

Un point de vigilance interne, un rappel d'équipe, un suivi administratif, une note qui
n'appartient qu'à vous : c'est un **tag**. Une caractéristique que l'étudiant reconnaît
comme sienne et sur laquelle il choisira sa destination : c'est un **filtre étudiant**.

!!! note "Le mot « tag » n'apparaît jamais sur cet écran"
    C'est volontaire. Mélanger les deux vocabulaires est exactement ce qui conduit à poser
    une information interne là où les étudiants la liront.

## Vues enregistrées

**À quoi ça sert.** Retrouver en un clic une mise en page de tableau — colonnes, filtres, tri
— sans la reconstruire.

**Comment ça marche.** Voir [Vos listes](listes.md#enregistrer-une-vue) : les vues sont
partagées avec votre équipe, et le signet dit si l'écran correspond encore à la vue.


## Équipe & invitations

**À quoi ça sert.** Gérer les membres de votre bureau : préparer leurs comptes en
amont, puis leur ouvrir l'accès au bon moment. Idéal pour un démarrage groupé le
jour du lancement.

**Pour qui.** <span class="al-audience">admin</span>

**Comment ça marche.** Vous créez les comptes de l'équipe dans un état « en
attente », sans envoi d'e-mail. Le jour venu, vous ouvrez l'accès individuellement
ou pour tous les comptes en attente à la fois : chaque membre reçoit alors son
invitation. Les envois sont tolérants aux erreurs — un échec isolé n'interrompt
pas l'ensemble.

**Cas d'usage.**
> Pendant la mise en route, l'admin prépare 8 comptes (en attente), puis clique
> sur « Envoyer tous les accès » le jour du lancement.


## Ce que vos étudiants voient

**À quoi ça sert.** Régler deux informations sensibles que vos étudiants voient — ou ne
voient pas — sans que cela change quoi que ce soit pour votre équipe.

**Pour qui.** <span class="al-audience">admin</span>

**Comment ça marche.** Deux interrupteurs, indépendants l'un de l'autre.

**Le classement.** Par défaut, un étudiant voit son rang dans sa promotion sur son propre
profil. Vous pouvez le lui masquer : vous et votre équipe continuez de le voir, lui non.

**Le nombre de places.** Par défaut, vos étudiants voient combien de places vous ouvrez sur
chaque partenaire et chaque période. Vous pouvez n'afficher que l'existence d'une place
disponible, sans le nombre.

![Réglages de la vue étudiante](../assets/screenshots/parametres-vue-etudiante.png)

*Les deux interrupteurs, avec sous chacun la phrase qui dit ce que l'étudiant verra.*

**Cas d'usage.**
> L'établissement ne souhaite pas que le classement circule entre étudiants avant la
> commission. L'admin le masque le temps de la campagne, et le rétablit ensuite — les
> coordinateurs, eux, l'ont vu tout du long.

## Rôles & permissions

**À quoi ça sert.** Définir qui peut faire quoi, et **sur qui** — en adaptant les accès à
votre organisation plutôt qu'à un découpage imposé.

**Pour qui.** <span class="al-audience">admin</span>

**Comment ça marche.** Un rôle se construit en deux temps.

**D'abord son périmètre**, c'est-à-dire ce sur quoi il porte. Quatre questions, dans cet
ordre : les **domaines métier** concernés, la **direction** (sortants seulement, entrants
seulement, ou les deux), les **campus**, les **promotions**. Les listes proposées sont
celles de vos propres réglages, jamais une liste générique. Ne rien cocher sur les campus ou
les promotions signifie « tous ».

Le métier se choisit en premier parce qu'il élague la suite : régler des droits puis
découvrir que la moitié disparaît serait du travail jeté.

**Ensuite ses droits**, ligne par ligne, avec quatre niveaux :

| Niveau | Ce qu'il permet |
|---|---|
| **Aucun** | Rien. Posé sur une catégorie, il ferme tout ce qu'elle contient. |
| **Consulter** | Consulter et chercher. Aucune modification ne sort de l'outil. |
| **Préparer** | Créer, modifier, déposer — le dossier avance, à l'intérieur. |
| **Décider** | Valider, refuser, envoyer, supprimer, exporter — cela sort de l'outil. |

La frontière utile est celle-ci : **« Préparer » fait avancer un dossier chez vous,
« Décider » le fait sortir**. Les quatre niveaux sont posés côte à côte sur chaque ligne,
sans menu déroulant : voir la valeur voisine fait partie de l'information.

![Le sélecteur de niveaux](../assets/screenshots/parametres-role-niveaux.png)

*Une ligne de droits : les quatre niveaux alignés, celui qui s'applique en couleur, et la flèche qui rend la ligne à ce dont elle hérite.*

![Le périmètre d'un rôle](../assets/screenshots/parametres-role-perimetre.png)

*L'étape du périmètre : les domaines métier, la direction, les campus et les promotions. Ne rien cocher sur les campus ou les promotions revient à tous les couvrir.*

![L'arbre des droits](../assets/screenshots/parametres-roles.png)

*L'arbre complet : chaque section de l'application, et sous elle les actions qu'un rôle peut porter.*

**Comparer deux rôles.** Un bouton affiche le même arbre avec une colonne par rôle. C'est
ainsi qu'on répond à « qui peut valider une bourse, au juste ? » sans ouvrir les rôles un
par un — et qu'on découvre à temps que personne ne le peut, parce que chacun croyait que
c'était l'autre.

![Comparaison de rôles](../assets/screenshots/parametres-roles-comparaison.png)

*Le même arbre, une colonne par rôle : on lit d'un trait qui décide, qui prépare et qui ne voit rien.*

**Ce que le périmètre couvre.** Un rôle limité à des campus, des promotions, une direction
ou des domaines métier ne voit que ses étudiants **partout** : listes, dossiers, contrats
pédagogiques, documents, campagnes et nominations, accueil des entrants, relances,
communications, bourse, exports. Il ne peut agir que sur eux ; un lien direct vers un
étudiant hors périmètre est refusé. Un étudiant sans campus n'est pas visible d'un rôle
limité à certains campus.

**Chaque niveau compte.** **Consulter** ne permet aucune modification, **Préparer** ne permet
pas de décider ni de supprimer : chaque action vérifie le niveau du rôle.

**Un filet.** Vous ne pouvez pas retirer le dernier administrateur de votre établissement, et
chaque compte de l'équipe a un rôle : une invitation sans rôle est refusée.

**Ce que voient les autres.** Quand un droit manque, l'écran le dit au lieu de faire
semblant : un bandeau annonce la lecture seule, et une mention explique qu'un étudiant est
hors de votre périmètre.

**Cas d'usage.**
> La responsable crée un rôle « Chargé des entrants » : périmètre limité aux entrants et au
> campus de Lyon, « Décider » sur les documents, « Consulter » sur les accords, « Aucun »
> sur la bourse.

## Mes permissions

**À quoi ça sert.** Voir soi-même ce qu'on a le droit de faire, et sur qui.

**Pour qui.** <span class="al-audience">tout membre de l'équipe</span>

**Comment ça marche.** L'écran énonce vos droits en clair et rappelle votre périmètre.

Il n'est protégé par aucune permission, et c'est volontaire : plus un rôle est restreint,
plus la personne a besoin de comprendre pourquoi un écran lui est fermé. Sans lui, chaque
restriction ressemble à une panne, et quelqu'un doit aller lire la configuration à sa place.

![Mes permissions](../assets/screenshots/parametres-mes-permissions.png)

*Vos droits énoncés en phrases — de qui vous voyez les dossiers, et ce que vous pouvez faire dans chaque section.*

## Fiche d'un contact

**À quoi ça sert.** Réunir sur un seul écran tout ce que vous savez d'un contact, qu'il
soit une personne de votre annuaire, un membre de votre équipe, ou les deux.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Un contact d'annuaire et un compte de connexion désignaient
auparavant deux fiches distinctes, sans lien entre elles. C'est désormais **un seul
contact, une seule page** : vos grilles de contacts et la liste de votre équipe mènent au
même endroit, et vous y voyez aussi bien ses coordonnées que l'état de son accès.

## Annuaire des utilisateurs

**À quoi ça sert.** Une vue d'ensemble, en lecture seule, de tous les
utilisateurs liés à votre établissement — étudiants, membres de l'équipe et
utilisateurs partenaires invités — filtrable par type, statut et recherche libre.

**Pour qui.** <span class="al-audience">gestionnaire RI / admin</span>

**Comment ça marche.** Une page regroupe l'ensemble des utilisateurs de
l'organisation et permet de les filtrer par catégorie, par statut ou par
nom/e-mail.

**Cas d'usage.**
> L'admin recherche un utilisateur par e-mail pour vérifier son statut et sa
> catégorie.

