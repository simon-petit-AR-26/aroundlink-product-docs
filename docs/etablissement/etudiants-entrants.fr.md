---
questions:
  - Comment je demande leurs nominations à mes partenaires ?
  - Comment j'importe une liste d'étudiants entrants ?
  - Comment je sais qui a répondu à mon appel ?
  - Un partenaire ne nomine personne cette année, comment il me le dit ?
---
# Étudiants entrants

Les étudiants que vous accueillez, y compris ceux que vos partenaires vous nomment. Ceux que
vous envoyez ont [leur propre liste](etudiants.md), et chacun a [son dossier](fiche-etudiant.md).

## Étudiants entrants

**À quoi ça sert.** Suivre les étudiants que vos partenaires vous envoient, depuis
la nomination jusqu'à la fin de leur séjour.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Deux onglets séparent ce qui vous est proposé de ce que vous
avez accepté : *Nominations* pour les propositions en attente de votre décision,
*Mes étudiants* pour ceux que vous accueillez effectivement. Un étudiant entrant
apparaît dès la nomination, avant même d'avoir un compte.

Une fois la nomination acceptée, vous lui ouvrez son accès : il reçoit ses
identifiants et peut compléter son dossier. La liste se trie, se filtre et se
tague exactement comme celle des sortants.

![Liste des étudiants entrants](../assets/screenshots/etudiants-entrants.png)

*Vos étudiants entrants, avec leur niveau, leur année et l'état de leur connexion à la plateforme.*

**Cas d'usage.**
> Une université partenaire nomine douze étudiants ; le coordinateur en accepte
> onze, en refuse un, puis ouvre les accès aux onze retenus.

## Les appels à nomination (Calls)

**À quoi ça sert.** Demander officiellement à vos partenaires de nominer les étudiants
qu'ils vous envoient, sans relancer par e-mail — l'outil s'en charge, et vous voyez qui a
répondu.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** **Incoming ▸ Calls**, bouton **Ask nomination**. La fenêtre *Ask for
their nominations* se remplit en deux étapes :

- **Settings** — le titre, l'année scolaire, les périodes demandées, les informations
  exigées pour chaque étudiant (période de mobilité, niveau, domaine d'études, nationalité,
  date de naissance, GPA, niveau de langue), et un message personnel facultatif. Deux
  interrupteurs : **Blocking deadline** (passée la date, le partenaire ne peut plus envoyer
  d'étudiants) et **Partner may exceed the planned places**. Vous pouvez rattacher les
  étudiants reçus à un parcours d'accueil, ou choisir **No workflow for now**.
- **Recipients** — les établissements destinataires, chacun avec son adresse, son accord et
  ses places prévues ; **Plan places** se règle sans quitter la fenêtre.

**Ask N** envoie tout. Chaque partenaire reçoit **un e-mail à son contact principal** avec
un bouton qui le mène droit à la page de réponse — **Nominate my students** s'il a déjà un
compte, sinon un accès gratuit est créé au passage — plus une notification dans sa cloche
s'il utilise déjà l'outil.

!!! tip "Les relances sont automatiques"
    Un rappel part **7 jours** après l'envoi si le partenaire n'a encore nominé personne,
    puis **48 heures avant chaque date limite**. Vous n'avez rien à faire, et un partenaire
    qui a répondu « pas de nomination cette année » n'est plus relancé.

Le tableau des appels suit le reste : l'état de chaque appel (**Open**, **Closed**, **Always
open**), combien d'établissements ont répondu, combien d'étudiants restent à décider, et le
détail par partenaire — *Answered*, *No nomination this year* ou *No answer yet*. Une ligne
à part regroupe les nominations envoyées **hors de tout appel**. À chaque réponse, une
notification vous prévient.

Un appel déjà envoyé se modifie : **Edit call** rouvre la fenêtre préremplie, les nouveaux
destinataires sont invités, et un établissement retiré est prévenu qu'on n'attend plus rien
de lui.

![Le tableau des appels à nomination](../assets/screenshots/appels-suivi.png)

*Chaque appel avec son échéance, les établissements qui ont répondu et les étudiants restant à décider.*

**Cas d'usage.**
> En février, la coordinatrice envoie un appel « Fall 2027 » à ses trente partenaires
> européens. Vingt répondent dans la semaine ; les dix autres sont relancés automatiquement,
> sans qu'elle écrive un seul e-mail.

## Importer des entrants dans une session d'accueil

**À quoi ça sert.** Faire entrer d'un coup une liste d'étudiants entrants — reçue par
e-mail ou extraite d'un autre outil — directement dans un parcours d'accueil.

**Pour qui.** <span class="al-audience">gestionnaire RI / coordinateur</span>

**Comment ça marche.** Sur la liste des entrants, **Import / Export ▸ Import** ouvre
l'import *Incoming students*. Le fichier porte l'e-mail de l'étudiant, son prénom et son
nom, son établissement d'origine (code, domaine ou identifiant du registre mondial), son
niveau, et la **session d'accueil** qui le reçoit.

Chaque ligne fait exactement ce que ferait **Accept** : la nomination est approuvée sur
l'accord avec l'établissement d'origine, et l'étudiant entre dans le parcours de la
session. **Aucun accès n'est envoyé** : vous ouvrez les comptes quand vous le décidez.
L'e-mail sert de clé : réimporter le même fichier met à jour au lieu de dupliquer, et
l'écran de contrôle annonce ces lignes comme des mises à jour.

Une ligne est refusée — et dit pourquoi — quand aucun accord ne vous lie à l'établissement
d'origine, quand l'e-mail appartient à un étudiant d'un autre établissement, ou quand le
parcours de la session est vide ou archivé.

**Cas d'usage.**
> Une université partenaire envoie sa liste de quatorze étudiants en pièce jointe. Le
> coordinateur la dépose telle quelle : quatorze entrants rejoignent la session « Spring
> intake », déjà rattachés au bon accord.
