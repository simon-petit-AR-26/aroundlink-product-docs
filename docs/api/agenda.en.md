# Calendar subscription

**What it's for.** Finding AroundLink's dates — nomination deadlines, campaigns,
semesters, events — in Outlook, Google Calendar or Apple Calendar, updating by
themselves.

**Who it's for.** <span class="al-audience">the whole mobility team, students, and the IT department that wants to know what goes through</span>

**How it works.** AroundLink publishes the agenda in iCalendar format (`.ics`), the
open format that every calendar reads. Your calendar reads a personal address
at regular intervals. **Nothing to authorise or configure on the IT side**: this is not a
Microsoft or Google integration. How it works for users is described in
[Agenda](../etablissement/agenda.md#finding-your-dates-in-outlook).

## Authenticating

The address **is** the authentication: it carries a personal token of 64 characters.

```text
https://api.aroundlink.com/calendar/<token>.ics
```

- Each person gets their own in **Settings ▸ Connectors ▸ Calendar**, or from the Agenda
  page with the filters displayed.
- It is shown only once. Requesting a new one **cuts off the old one**: nobody
  keeps two valid addresses.
- It also exists as `webcal://…`, which directly opens the subscription window
  of Outlook or Apple Calendar.

## Filtering the feed

Two optional parameters, which mirror the filters of the Agenda page. Several
values are separated by a comma.

| Parameter | Values |
|---|---|
| `family` | `nomination`, `application`, `semester`, `campaign`, `onboarding`, `event` |
| `audience` | `partners`, `incoming`, `outgoing`, `team` |

The same address can thus serve several subscriptions: `?family=nomination` in one
calendar, `?family=event` in another.

## Complete example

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

*Real response from the demonstration institution, shortened to one event; long lines, which the format folds, are unfolded here.*

## What the feed contains

- **Dates and their titles**, nothing else: no student names, no personal
  data.
- A coordinator receives their team's agenda; a student receives their own. Never that
  of another institution.
- The window covers **the last 3 months and the next 18**.
- The feed asks calendars to come back **every 2 hours**. Each calendar
  remains in charge of its own pace: Outlook and Google may space it out further.
- **Synchronisation only goes one way**: your calendar reads, it changes nothing.

## Errors

| Code | What it means | What to do |
|---|---|---|
| `404` | the token is unknown, or has been replaced by a new address | request the address again in AroundLink and re-subscribe the calendar |
| `400` | a value of `family` or `audience` does not exist; the message gives the list | correct the parameter |

An unknown token and a replaced token give the same answer, on purpose.

!!! warning "The address is personal"
    It gives access to its owner's agenda. Do not publish it or share
    it: everyone creates their own from their own account.
