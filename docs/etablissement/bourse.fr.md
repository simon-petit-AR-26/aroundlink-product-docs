---
questions:
  - Comment j'attribue une bourse à un étudiant ?
  - Pourquoi le virement ne part pas ?
  - Qui valide le RIB d'un étudiant ?
  - Comment je paie une avance ?
  - Comment je déclare mes étudiants au Beneficiary Module ?
  - Pourquoi le solde est bloqué alors que tout est déposé ?
  - Comment je corrige un virement déjà enregistré ?
---
# Bourse de mobilité

La bourse de mobilité gère le volet financier Erasmus+ — et celui de vos autres
financements : vos programmes de bourse, l'attribution aux étudiants, les pièces qui
conditionnent chaque versement, le circuit de paiement jusqu'au comptable, et le fichier
attendu par le Beneficiary Module de la Commission.

## Les programmes de bourse

**À quoi ça sert.** Ranger chaque financement à part : la convention Erasmus+ de l'année,
une bourse régionale, une aide de campus. Chacun a son budget, ses barèmes et ses dossiers.

**Pour qui.** <span class="al-audience">service bourse / coordinateur RI</span>

**Comment ça marche.** **Bourse** ouvre la liste de vos programmes ; **New program** en
crée un : nom, année académique, type (**Erasmus+ KA131** ou **Other (regional,
campus…)**), numéro de convention de subvention, dates de début et de fin, et statut :

| Statut | Ce qu'il permet |
|---|---|
| **Draft** | le programme se prépare |
| **Open** | il accepte des bourses |
| **Closed** | plus aucune nouvelle bourse |

Un étudiant a au plus une bourse par programme. L'année est portée par le programme : on ne
la choisit pas sur l'écran.

**Cas d'usage.**
> Le service bourse crée « Erasmus+ KA131 2026-2027 » avec le numéro de sa convention, le
> laisse en Draft le temps de saisir ses barèmes, puis l'ouvre.

## L'écran d'un programme

**À quoi ça sert.** Voir où en est l'argent, et surtout **ce qu'il reste à faire**, dossier
par dossier.

**Pour qui.** <span class="al-audience">service bourse / coordinateur RI</span>

**Comment ça marche.** En tête, l'enveloppe et ce qu'elle est devenue : **Allocation**, puis
**Awarded** (attribué), **Engaged (signed)** (engagé par une convention signée), **Paid**
(versé) et **Left to award** (ce qu'il reste à attribuer), chacun avec son pourcentage.

Sous la barre d'outils, un tableau donne une ligne par dossier :

| Colonne | Ce qu'elle dit |
|---|---|
| **Status** | où en est le dossier : *To award*, *Contract to generate*, *Contract sent*, *Advance to pay*, *In mobility*, *Balance paid*, *Closed* |
| **Documents** | une pastille par pièce demandée — verte quand elle est validée, rouge quand elle manque — et le compte, « 4/6 » |
| **Student says** | ce que l'étudiant a répondu, et quand : *Applying*, ou *No answer yet* |
| **Next action** | **le geste qui vous revient**, et son retard : « Waiting for the signed contract — 4 days late », « Advance to pay », « To award — or set aside » |

C'est **Next action** qui porte l'écran : plus besoin de deviner quel dossier appelle un
geste, la colonne le dit, et le retard s'affiche en rouge. Le tri, les filtres et le choix
des colonnes se règlent comme sur vos autres listes, et cocher des lignes fait apparaître la
barre d'actions groupées.

![L'écran d'un programme de bourse](../assets/screenshots/bourse-programme.png)

*L'enveloppe en tête, puis chaque dossier avec ses pièces, ce que l'étudiant a répondu, et le geste qui reste à faire.*

**Cas d'usage.**
> En arrivant le matin, la gestionnaire trie sur **Next action** : deux contrats à envoyer,
> une avance à payer, et un relevé de notes en retard de sept jours. Sa journée est faite.

## Attribuer les bourses

**À quoi ça sert.** Créer les dossiers à partir des mobilités déjà enregistrées, et fixer
les montants sans calcul à la main.

**Pour qui.** <span class="al-audience">service bourse</span>

**Comment ça marche.**

- **Add students** propose les étudiants qui ont une affectation active vers un pays doté
  d'un barème — destination, période, type suggéré — ; ceux qui ont déjà une bourse sont
  grisés. **Add N** crée les dossiers.
- **New grant** crée un dossier à l'unité. À côté du montant, **Suggest** calcule une
  proposition et la détaille : séjour, voyage, compléments stage, inclusion et voyage
  durable, total, puis avance et solde.
- En vue **Table**, cocher des dossiers ouvre une barre de décision : un montant (ou le
  barème), puis **Award**, **Zero grant** ou **Hold** pour toute la sélection.
- **Import CSV** charge des bourses en lot, avec un aperçu qui signale chaque ligne en
  erreur ; une cellule de montant vide reçoit le montant suggéré.

**Les garde-fous du budget.** Créer une bourse, importer ou attribuer en lot refuse ce qui
dépasserait la dotation de l'année — « This grant would exceed the remaining allocation for
the year by X € » — ou l'enveloppe concernée. Sans dotation saisie, l'écran le dit au lieu
de laisser passer.

**Cas d'usage.**
> La responsable ajoute d'un coup les 48 étudiants placés pour l'année, coche ceux qui
> partent en Allemagne et clique sur **Award** avec le barème : 14 dossiers passent en
> « Contract to generate ».

## Le dossier d'une bourse

**À quoi ça sert.** Tout ce qui concerne la bourse d'un étudiant, de l'attribution au solde.

**Pour qui.** <span class="al-audience">service bourse</span>

**Comment ça marche.** La fenêtre suit l'ordre du parcours : la **mobilité** (type, dates
prévues, besoins particuliers, motif d'inclusion), puis le **montant** — **Suggest** le
calcule depuis le barème —, puis **l'avance et le solde côte à côte**.

Chacun de ces deux carrés est une **liste des pièces qui le débloquent** : une coche verte
quand la pièce est validée, une horloge quand elle attend votre contrôle, un rond vide
quand elle manque. Un clic sur une ligne descend jusqu'au document concerné. Le carré porte
l'état du versement : *Ready to pay*, *Waiting*, *In request*, *Paid*, et aussi
**RIB to check** ou **After the stay** quand c'est ce qui retient l'argent.

Une fois payé, le carré dit **qui a payé et quand**, donne le justificatif bancaire à
revoir ou télécharger, et affiche **la réponse de l'étudiant** : *Received, says the
student*, *NOT received, says the student*, ou *Student hasn't confirmed*.

Vous pouvez passer outre un blocage — **Pay anyway (override)** — en écrivant pourquoi. Le
manque reste affiché ensuite, avec votre nom et la date : rien ne disparaît.

Plus bas, **une seule liste de documents**, groupée par étape du parcours, chacun avec son
état et son déposant. Une pièce en attente se **valide ou se refuse depuis son aperçu** ; un
refus demande un motif, que l'étudiant lit avant de redéposer. Une pièce que vous recevez
par e-mail se dépose depuis le dossier, avec ses dates ; une ligne validée par le contrat
pédagogique en ligne le dit — *Validated via Online Learning Agreement*.

![Le dossier d'une bourse : la mobilité, le montant, puis l'avance et le solde côte à côte
avec les pièces qui les débloquent.](../assets/screenshots/bourse-dossier.png)

*L'avance et le solde face à face : chaque carré liste ses pièces, coche ce qui est validé, et affiche ce qui retient l'argent.*

Un dossier se **supprime** tant que rien n'a été versé ; ensuite, il s'**annule** (motif
obligatoire) et peut être **rouvert** : l'argent déjà versé reste aux comptes, le dossier
quitte le circuit de paiement. Son **historique** dit qui a changé quoi, et quand.

!!! tip "Le solde attend la fin du séjour"
    Les pièces de fin de mobilité peuvent arriver en avance, **pas le solde** : il n'est
    payable qu'une fois la date de fin prévue passée. D'ici là, le carré affiche
    **After the stay**. Côté étudiant, la même attente se lit en clair : *Your mobility
    ends — 14 Dec 2026*.

**Cas d'usage.**
> L'avance d'un étudiant reste bloquée : son carré indique que le contrat pédagogique n'est
> pas signé. Il l'est le lendemain, la coche passe au vert, et l'avance devient payable.

## Valider un RIB, et ce que ça commande

**À quoi ça sert.** Ne virer qu'à un compte vérifié, sans retaper un IBAN.

**Pour qui.** <span class="al-audience">service bourse · étudiant</span>

**Comment ça marche.** L'étudiant saisit lui-même son IBAN et dépose son RIB. Vous
comparez l'un à l'autre, puis vous validez : la ligne porte alors **Validated** avec sa
date et la mention « Entered by the student — checked against the RIB ». Tant qu'elle
attend, le dossier affiche **RIB to check**.

Ce n'est plus un réglage parmi d'autres : **aucun virement ne part sans RIB validé**. Là
où un versement est retenu pour cette raison, l'écran le dit — « RIB not validated » —
plutôt que de laisser chercher.

Une fois le RIB validé, **l'étudiant ne peut plus changer son numéro** sans déposer un
nouveau RIB : ce que vous avez vérifié ne bouge plus dans votre dos.

L'IBAN ne s'affiche jamais en clair : il reste masqué, et **Reveal** le dévoile à la
demande, pour une minute. Chaque fois que quelqu'un le révèle, **son nom et l'heure sont
enregistrés**. L'étudiant, de son côté, relit ses propres coordonnées masquées.

![Les coordonnées bancaires d'un dossier de bourse](../assets/screenshots/bourse-rib.png)

*Le RIB validé : l'IBAN masqué, le titulaire, et la mention que toute révélation est tracée.*

**Cas d'usage.**
> Une étudiante dépose son RIB le lundi ; la gestionnaire compare, valide, et l'avance
> devient payable le jour même — sans un seul chiffre retapé.

## Les barèmes et les règles

**À quoi ça sert.** Poser une fois pour toutes les règles de calcul et de versement du
programme.

**Pour qui.** <span class="al-audience">service bourse</span>

**Comment ça marche.** **Rates** ouvre les réglages du programme : budget et enveloppes,
durée financée, taux de séjour, barème de voyage, compléments, pourcentage d'avance,
documents demandés, blocages de versement — avec ce qui s'écarte du réglage par défaut de la
Commission —, relances (premier rappel après la fin de mobilité, puis tous les N jours) et
clôture du programme. Le RIB n'y figure plus : sa validation commande désormais tout
versement, sans réglage à poser.

Les règles qui valent pour toute l'école, elles, ont quitté le programme : elles vivent
dans **Paramètres ▸ Institution ▸ Grants**.

**Cas d'usage.**
> Pour sa bourse régionale, l'école fixe l'avance à 70 % et décide que le relevé de notes
> ne bloque rien.

## Payer : demandes, approbation, comptabilité

**À quoi ça sert.** Faire passer l'argent par trois mains distinctes : qui prépare, qui
approuve, qui vire.

**Pour qui.** <span class="al-audience">service bourse · approbateur · comptable</span>

**Comment ça marche.**

1. **Préparer.** **Payments ▸ New payment request** : avance ou solde, puis les dossiers à
   payer. Ceux qui ne peuvent pas l'être disent pourquoi (bloqué, déjà dans une demande,
   dossier annulé), et un **IBAN absent ou invalide** est signalé dès cette étape.
   **Submit for approval** envoie la demande.
2. **Approuver.** La personne qui porte la fonction **Payment approval** la voit dans
   **Awaiting your approval**, puis **Approve** ou **Send back** avec un motif. Ni la
   personne qui a préparé la demande ni celle qui l'a soumise ne peuvent l'approuver :
   il faut un deuxième regard.
3. **Virer.** Le comptable ouvre **Payments**, une rubrique à lui sous **Institution** :
   **une seule liste à plat**, une ligne par versement, avec l'étudiant et sa photo, le
   versement concerné (*Advance* ou *Balance*), le montant, l'IBAN masqué et le titulaire —
   tous deux copiables d'un clic — le RIB à télécharger, et le programme. Un virement
   n'est marqué payé **qu'avec son justificatif bancaire** ; une fois enregistré, sa date
   ou son justificatif se corrigent. Il ne voit aucun dossier d'étudiant, et la liste des
   virements reste fermée aux approbateurs.

| Statut d'une demande | |
|---|---|
| **In preparation** | en cours de constitution |
| **Submitted** | en attente d'approbation |
| **Returned for correction** | renvoyée avec un motif |
| **Approved** | à virer |
| **Paid** | virée |

![L'écran des virements](../assets/screenshots/bourse-virements.png)

*La liste des virements du comptable : l'étudiant, le versement, l'IBAN masqué, le titulaire et le RIB à télécharger.*

En tête de **Payments**, deux boîtes : **To approve**, pour qui porte la fonction
d'approbation, et **Reported by students** — les virements qu'un étudiant dit ne pas avoir
reçus. Neuf fois sur dix, ce sont les coordonnées bancaires.

L'étudiant est prévenu quand un versement est enregistré ; la personne qui a préparé
la demande et celle qui l'a approuvée le sont à chaque virement, avec un résumé quand
tout le lot est payé.

**Cas d'usage.**
> La gestionnaire prépare la demande des avances d'octobre, la directrice l'approuve, le
> comptable vire et marque payé : les 14 dossiers passent en « Advance paid ».

## Déclarer vos étudiants à l'Agence

**À quoi ça sert.** Produire le fichier du Beneficiary Module sans partir à la chasse aux
données manquantes.

**Pour qui.** <span class="al-audience">service bourse</span>

**Comment ça marche.** **Declare to the Agency**, depuis l'écran du programme, ouvre une
page construite autour d'un seul geste : **Download the Excel file**. À côté du bouton, le
compte est dit sans détour — combien d'étudiants partent dans le fichier, combien sont
**à compléter d'abord**, et combien **attendent AroundLink**.

Ce qui manque n'est plus une liste d'erreurs à déchiffrer : **chaque manque est une petite
tâche**, nommée et chiffrée — « Add birth date · 1 student », « Add nationality »,
« Add previous Erasmus+ months at this level », « Add means of transport » — avec, sous
chacune, les étudiants concernés et **le champ pour répondre sur place**. Vous ne quittez
pas la page.

Ce que vous ne pouvez pas remplir — les identifiants que seul le registre Erasmus attribue
aux établissements — est signalé à part : **« AroundLink completes this. Nothing to do on
your side. »** Et quand tous vos étudiants ont déjà leur numéro, une seule ligne verte le
dit.

Le fichier se télécharge après les départs, puis de nouveau après les retours : la seconde
fois met à jour les mêmes étudiants. Deux dossiers ne peuvent pas porter le même numéro de
Beneficiary Module dans un programme — l'export le refuse. **Check for changes made in the
Beneficiary Module** compare ce que l'Agence a enregistré avec vos dossiers, et
**Files already sent** garde l'historique.

![La page de déclaration à l'Agence](../assets/screenshots/bourse-beneficiary-module.png)

*Chaque donnée manquante devient une tâche, avec le champ pour y répondre sans quitter la page.*

**Cas d'usage.**
> Avant le rapport intermédiaire, la responsable ouvre la page : trois dates de naissance
> et deux moyens de transport à renseigner, qu'elle remplit en deux minutes dans les menus.
> Le fichier part complet du premier coup.

## Côté étudiant

L'onglet **Bourse** de sa mobilité tient sur un écran : en haut, les questions qui
conditionnent le calcul — mois Erasmus+ déjà faits à ce niveau, moyen de transport, autres
langues —, puis **le montant**, et en dessous **ses deux versements**, chacun avec la liste
des pièces qui le débloquent, cochées à mesure.

Quand un versement est enregistré, l'outil le lui demande franchement : *« Your balance of
€474.90 was paid on 18 December 2026 — did you receive it? »*, avec **Yes, I received it**
ou **No, something is wrong**. Sa réponse remonte dans votre colonne **Student says**.

![L'onglet Bourse d'un étudiant](../assets/screenshots/bourse-etudiant-versements.png)

*Ses deux versements, les pièces qui les débloquent, et la question posée après chaque virement.*

Voir l'[espace étudiant](../etudiant/decouverte-candidature.md).
