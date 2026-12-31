---
questions:
  - Pourquoi ça ne marche pas ?
  - Pourquoi ce bouton est grisé ?
  - Mon étudiant ne voit pas sa campagne, pourquoi ?
  - Le virement ne part pas, pourquoi ?
---
# Quand quelque chose ne passe pas

Les situations qu'on rencontre vraiment, avec leur cause et ce qu'il faut faire. Elles ont
presque toutes la même origine : **une condition posée en amont n'est pas remplie**, et
l'écran refuse plutôt que de deviner.

## Côté étudiant

### « Je ne vois aucune campagne »

Trois causes possibles, dans cet ordre de fréquence.

**La campagne est encore en brouillon.** Un étudiant voit une campagne **Prête**, **Ouverte**
ou **Terminée** — jamais un **Brouillon**. Seule **Ouverte** accepte des vœux.

**L'étudiant ne fait pas partie du vivier.** Les critères de la campagne — niveau, année
scolaire, libellé de niveau, campus, tags, filtres — ne le retiennent pas, ou il a déjà une
affectation. Ouvrez la campagne, regardez la liste des participants : s'il n'y est pas,
ajoutez-le à la main.

**L'étudiant n'a pas de profil.** Sans dossier, il n'existe pour aucune campagne.

### « Je ne peux pas valider mes vœux »

Vous avez posé un **minimum de vœux** et il ne l'a pas atteint : sa liste ne s'enregistre
pas. Le minimum bloque autant que le maximum. Le message qu'il reçoit dit aussi ce qui
manque pour une destination — un score de langue, un document.

### « Je ne trouve aucune destination »

L'étudiant ne voit que les destinations où une place est **planifiée pour lui** : sa ligne
de la matrice — année, niveau, libellé de niveau, semestre. Vérifiez la matrice des places
avant de chercher ailleurs.

Restent écartés aussi : les partenaires masqués ou inactifs, son propre campus, et les
partenaires dont les **filtres étudiants** ne croisent pas les siens — quand l'étudiant et
le partenaire portent des filtres, ils doivent en partager au moins un.

### « Je ne vois plus mon classement »

C'est volontaire, si votre établissement a masqué le classement aux étudiants. Le réglage
est dans [Ce que vos étudiants voient](etablissement/parametres.md#ce-que-vos-etudiants-voient) — vous et votre équipe
continuez de le voir.

### « Une de mes étapes est repassée en rouge »

Le bureau l'a **renvoyée pour correction**. Elle remonte en tête de la liste, marquée **To
correct**, avec le motif écrit par le bureau dans un encadré rouge. Corrigez ce qui est
demandé et **redéposez au même endroit** : le motif disparaît. Les étapes qui dépendaient de
celle-là restent fermées jusqu'à sa validation, même si une version plus ancienne de la même
pièce avait déjà été acceptée.

### « Je n'ai pas reçu mes accès »

Un accès ouvert n'est pas un accès reçu. Regardez la colonne d'état de l'accès sur votre
liste d'étudiants : elle dit s'il est parti et quand. Et la colonne **Connected** dit s'il
s'est déjà connecté — ce sont deux questions différentes.

## Côté campagne

### « Le tour d'affectation refuse de démarrer »

Le compte rendu **nomme** les étudiants qui bloquent et la raison. Trois raisons empêchent
le départ :

| Message | Ce qu'il faut faire |
|---|---|
| **no student record** — pas de profil | Il n'a rien à placer. |
| **no level track** — pas de libellé de niveau | Rattachez-le à un libellé de niveau (*Custom level*). Si votre établissement n'en utilise pas, créez-en un par niveau. |
| **no imported class rank** — pas de classement | Importez le classement avant de relancer. Le tour ne le fabrique pas. |

Un **dossier incomplet** n'empêche pas le départ. Si la campagne est réglée sur **Block the
assignment until everything is in hand**, l'étudiant est mis de côté et nommé dans le compte
rendu ; avec **Show it, assign anyway (recommended)**, il est placé et signalé. Les
étudiants qui ont répondu « je ne souhaite pas partir » ne bloquent jamais.

!!! tip "Le tour n'est pas un geste unique"
    Corrigez ce qui bloque et relancez-le autant de fois que nécessaire.

### « Je ne peux pas supprimer cette campagne »

Seule une campagne en **brouillon** se supprime. Une campagne ouverte porte déjà des vœux.

### « Je ne peux pas rouvrir cette campagne »

Seule une campagne **terminée** se rouvre. Rouverte après son heure de fin, elle **reste
ouverte** jusqu'à ce que vous la clôturiez : la clôture automatique ne la referme pas.

### « Ma campagne s'est fermée toute seule »

Son heure de fin est passée : la campagne se clôt à la minute fixée, les vœux sont figés et
vous recevez le bilan. Rouvrez-la si c'était prématuré.

### « Mes compteurs de places ne disent pas la même chose que mon export »

Les compteurs de places portent sur les mobilités **sortantes** — celles que vous envoyez.
Les places que vos partenaires ouvrent chez eux ne gonflent pas vos totaux ; l'accord les
montre à part, dans une jauge des entrants.

## Côté partenaire

### « Je ne peux pas relancer ce partenaire »

Une relance par vingt-quatre heures. Le bouton se grise ensuite, et son infobulle donne la
date de la dernière relance.

### « Je ne peux pas nominer cet étudiant sur cet accord »

Deux causes. **Personne à qui l'envoyer chez ce partenaire** : « No contact for this
partner ». La nomination cherche, dans l'ordre, son contact principal, le signataire de
l'accord, le contact de l'accord, puis un coordinateur du partenaire déjà sur AroundLink ;
si aucun n'a d'adresse e-mail, rien ne part et l'étudiant reste affecté. Ajoutez un contact
sur sa fiche. **L'étudiant est déjà nominé** :
seule une affectation pas encore nominée se nomine. Pour recommencer, retirez la nomination,
puis réaffectez-le.

### « Ce partenaire n'apparaît pas dans ma campagne »

Le vivier de destinations ne le retient pas : vérifiez les types d'accord, les périodes, le
niveau, l'année scolaire, le type de mobilité et les filtres d'établissement de la campagne,
et que l'accord est actif. Vérifiez aussi qu'il n'est pas inactif ou masqué.

### « Je ne peux pas refuser cette nomination »

Un refus demande un motif. Il sera transmis à l'établissement qui vous a nommé l'étudiant.

## Côté accès et permissions

### « Cet écran est en lecture seule »

Votre rôle vous donne le niveau **Consulter** sur cette section. Un bandeau le dit en haut de
l'écran. Votre écran [Mes permissions](etablissement/parametres.md#mes-permissions) vous dit exactement ce
que vous pouvez faire et sur qui.

### « Cet étudiant est hors de mon périmètre »

Votre rôle est limité à un domaine métier, une direction, un campus ou des promotions qui ne
le couvrent pas. Ce n'est pas une panne : c'est le périmètre défini par votre administrateur.

### « Une partie de ma sélection n'a pas été traitée »

Votre action portait sur des lignes hors de votre périmètre. Elles sont écartées, et l'écran
indique combien.

### « Je ne peux pas me connecter avec mon compte de l'établissement »

L'authentification unique vérifie **qui vous êtes**, elle ne décide pas que vous avez le
droit d'entrer. Votre compte doit exister dans AroundLink au préalable. Voir
[Le cas courant : chacun relie son compte](plateforme/sso-microsoft.md#le-cas-courant-chacun-relie-son-compte).

## Côté documents

### « Je ne peux pas enregistrer ce score de langue »

Un score demande toujours une pièce justificative. Quand l'étudiant le saisit lui-même, la
date du test est aussi obligatoire.

### « On me demande un motif pour modifier le contrat pédagogique »

Tout composant ajouté ou retiré après validation demande une justification. C'est une
exigence du contrat, pas un réglage.

### « Je reçois un message d'une personne qui n'est pas dans mes contacts »

Le message n'est pas perdu : il attend, douze mois au plus. Deux façons de le rattacher.

Depuis votre messagerie, le **volet Outlook** crée le contact sans quitter le message :
prénom, nom, et l'établissement qu'il vous propose d'après le domaine de l'adresse. Depuis
l'outil, la page [Contacts](etablissement/contacts.md#les-personnes-qui-vous-ont-ecrit) les
liste toutes et vous les traitez d'un coup.

Dans les deux cas, les messages déjà échangés rejoignent la fiche dès sa création.

Si le volet refuse l'adresse, c'est qu'elle appartient à **un collègue de votre
établissement** : en faire un contact partenaire brouillerait l'historique de la relation.

### « La lettre d'acceptation de mon entrant ne part pas »

Elle **attend un champ vide**. Ouvrez sa fiche, onglet **Documents ▸ Issued** : le bandeau
nomme les champs qui la retiennent — souvent la date de naissance, la période ou les dates de
mobilité, que l'étudiant renseigne lui-même. Dès qu'ils sont remplis, **la lettre part
d'elle-même**, sans qu'on reclique. Une lettre avec des blancs ne servirait ni pour un visa
ni pour un logement, d'où l'attente. Un logo ou une signature manquants, eux, ne retiennent
jamais un document.

À noter : seules les nominations acceptées **à partir du 24 décembre 2026** sont concernées.
Une acceptation plus ancienne sans lettre est un établissement qui n'en émettait pas, pas une
lettre en attente.

### « Je ne peux pas ouvrir l'accès de cet étudiant entrant »

L'accès s'ouvre quand **la nomination est acceptée chez vous**. Une nomination encore en
attente de votre réponse n'en donne pas : acceptez-la d'abord. Vérifiez aussi que l'étudiant
est **dans votre périmètre** — un rôle limité à un campus n'ouvre que les accès de son
campus.

## Côté bourse

### « Le virement ne part pas »

Quatre causes, dans cet ordre, et l'écran dit toujours laquelle.

**Pas de RIB validé.** C'est la plus fréquente. L'étudiant a saisi son IBAN, mais personne
n'a encore comparé le numéro au document : le dossier affiche **RIB to check**, et la ligne
du virement, **RIB not validated**. Ouvrez le dossier, comparez l'IBAN au RIB déposé, et
validez.

**Pas d'IBAN du tout**, ou **un IBAN dont la clé est fausse** — *IBAN missing*, *IBAN
invalid*. L'étudiant doit le saisir, ou le corriger : vous ne le tapez pas à sa place.

**Une pièce manque.** Le carré du versement liste ce qui le débloque, avec un rond vide
devant ce qui n'est pas arrivé. Si vous voulez payer quand même, **Pay anyway (override)**
le permet contre un motif écrit — qui reste affiché ensuite, avec votre nom.

**Le séjour n'est pas fini.** Un solde n'est jamais payable avant la date de fin prévue de
la mobilité, même si toutes les pièces sont là : le carré affiche **After the stay**.

### « Je ne peux pas approuver cette demande de paiement »

Vous l'avez préparée, ou vous l'avez envoyée. Ni l'un ni l'autre ne peut l'approuver : il
faut un second regard. C'est voulu — c'est ce qui protège l'école autant que vous.

### « Je ne vois pas les coordonnées bancaires en entier »

L'IBAN reste masqué pour tout le monde ; **Reveal** le dévoile une minute, et la
consultation est enregistrée avec votre nom et l'heure. Si le bouton n'apparaît pas, c'est
que votre rôle ne porte pas la fonction **Bank details**.

### « Cet étudiant n'apparaît pas dans mon fichier pour l'Agence »

La page **Declare to the Agency** le dit, en haut : *à compléter d'abord*. Chaque donnée
manquante y est une tâche nommée — date de naissance, nationalité, mois Erasmus+ déjà
faits, moyen de transport — avec le champ pour répondre sur place.

Deux cas ne viennent pas de vous : un dossier **ni attribué ni annulé** n'entre jamais dans
le fichier, et les identifiants que seul le registre Erasmus attribue aux établissements
sont signalés **« AroundLink completes this. Nothing to do on your side. »**

### « Le montant de la bourse a changé tout seul »

Il a été **recalculé** : une date de départ ou de retour corrigée change la durée financée,
donc le montant. Le dossier le dit en tête, avec l'ancien montant, le nouveau et le détail
du barème. Si le nouveau montant est inférieur à ce qui a déjà été versé, l'écart s'affiche
comme **trop-perçu** — à récupérer auprès de l'étudiant, l'outil ne reprend rien tout seul.

### « L'étudiant dit qu'il n'a pas reçu son virement »

Après chaque versement enregistré, l'étudiant répond à la question dans son espace. Un
« non » remonte dans **Payments ▸ Reported by students** et dans la colonne **Student
says** de votre programme. Neuf fois sur dix, ce sont les coordonnées bancaires : rouvrez
le RIB avant de relancer la banque.
