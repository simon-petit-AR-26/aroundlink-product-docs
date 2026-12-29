# Abonnement d'agenda

**À quoi ça sert.** Retrouver les dates d'AroundLink — échéances de nomination, campagnes,
semestres, événements — dans Outlook, Google Agenda ou Apple Calendrier, mises à jour toutes
seules.

**Pour qui.** <span class="al-audience">toute l'équipe mobilité, les étudiants, et la DSI qui veut savoir ce qui transite</span>

**Comment ça marche.** AroundLink publie l'agenda au format iCalendar (`.ics`), le format
ouvert que lisent tous les calendriers. Votre calendrier vient lire une adresse personnelle
à intervalle régulier. **Rien à autoriser ni à configurer côté DSI** : ce n'est pas une
intégration Microsoft ni Google. Le fonctionnement côté utilisateur est décrit dans
[Agenda](../etablissement/agenda.md#retrouver-vos-dates-dans-outlook).

## S'authentifier

L'adresse **est** l'authentification : elle porte un jeton personnel de 64 caractères.

```text
https://api.aroundlink.com/calendar/<token>.ics
```

- Chacun obtient la sienne dans **Paramètres ▸ Connectors ▸ Calendar**, ou depuis la page
  Agenda avec les filtres affichés.
- Elle n'est montrée qu'une fois. En demander une nouvelle **coupe l'ancienne** : personne
  ne garde deux adresses valides.
- Elle existe aussi en `webcal://…`, qui ouvre directement la fenêtre d'abonnement
  d'Outlook ou d'Apple Calendrier.

## Filtrer le flux

Deux paramètres facultatifs, qui reprennent les filtres de la page Agenda. Plusieurs
valeurs se séparent par une virgule.

| Paramètre | Valeurs |
|---|---|
| `family` | `nomination`, `application`, `semester`, `campaign`, `onboarding`, `event` |
| `audience` | `partners`, `incoming`, `outgoing`, `team` |

Une même adresse peut ainsi servir plusieurs abonnements : `?family=nomination` dans un
calendrier, `?family=event` dans un autre.

## Exemple complet

```bash
curl "https://api.aroundlink.com/calendar/<token>.ics?family=nomination"
```

```text
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//AroundLink//Agenda//EN
CALSCALE:GREGORIAN
METHOD:PUBLISH
X-WR-CALNAME:AroundLink — EAIE International University
X-WR-TIMEZONE:Europe/Paris
REFRESH-INTERVAL;VALUE=DURATION:PT2H
X-PUBLISHED-TTL:PT2H
BEGIN:VEVENT
UID:nomination_spring-01a14a88-448e-7199-8d99-a7fb640e3e59-opens@api.aroundlink.com
DTSTAMP:20261229T165247Z
DTSTART;VALUE=DATE:20260901
DTEND;VALUE=DATE:20260902
SUMMARY:Utrecht International University — Nomination deadline — Spring
TRANSP:TRANSPARENT
DESCRIPTION:2026/2027
END:VEVENT
END:VCALENDAR
```

*Réponse réelle de l'établissement de démonstration, abrégée à un événement ; les lignes longues, que le format replie, sont ici dépliées.*

## Ce que le flux contient

- **Des dates et leur intitulé**, rien d'autre : aucun nom d'étudiant, aucune donnée
  personnelle.
- Un coordinateur reçoit l'agenda de son équipe ; un étudiant reçoit le sien. Jamais celui
  d'un autre établissement.
- La fenêtre couvre **les 3 derniers mois et les 18 prochains**.
- Le flux demande aux calendriers de revenir **toutes les 2 heures**. Chaque calendrier
  reste maître de son rythme : Outlook et Google peuvent espacer davantage.
- **La synchronisation ne va que dans un sens** : votre calendrier lit, il ne modifie rien.

## Les erreurs

| Code | Ce que ça veut dire | Quoi faire |
|---|---|---|
| `404` | le jeton est inconnu, ou a été remplacé par une nouvelle adresse | redemander l'adresse dans AroundLink et réabonner le calendrier |
| `400` | une valeur de `family` ou d'`audience` n'existe pas ; le message donne la liste | corriger le paramètre |

Un jeton inconnu et un jeton remplacé répondent la même chose, volontairement.

!!! warning "L'adresse est personnelle"
    Elle donne accès à l'agenda de son propriétaire. Ne la publiez pas et ne la partagez
    pas : chacun crée la sienne depuis son propre compte.
