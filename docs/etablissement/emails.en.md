# Emails &amp; connectors

Exchanges with your partners live in your mail client, and the student's file lives in
AroundLink. **Filed emails** bring the two together: a message exchanged with a contact ends
up on their fiche, with nobody retyping anything.

!!! info "Where it happens"
    **Settings ▸ Connectors** brings the three connections together: **Email**, **Calendar**
    and **API**. Filed messages are then read on the fiches — partner, contact, student.

## Filing your emails without leaving Outlook

**What it is for.** Finding, six months later, what was said to a partner — without digging
through the mailbox of a colleague who is on holiday.

**Who it is for.** <span class="al-audience">the whole mobility team</span>

**How it works.** An **Outlook add-in** files the emails you exchange with your contacts on
the right fiche, from your mail client. A message is filed only when it is **authenticated**
and involves a **contact in AroundLink**. The pane now tells you **which files** the message
was filed on, by name — the person and their institution — rather than a plain "filed".

A message exchanged with someone not in your contacts yet **no longer makes you leave your
mailbox**: the pane offers to **create the contact on the spot**. You give the first and last
name; the add-in recognises the institution from the address domain and suggests it, and you
can look for another. The contact is created at that partner, and the messages already
exchanged with that address join their file.

Two safeguards. If the address is already among your contacts, the add-in **shows you the
existing file** instead of creating a second one. And an address belonging to a **colleague at
your own institution** is refused: making them a partner contact would reflect nothing real,
and would blur the history of the relationship.

If you would rather handle these people in one go, the
[Contacts](contacts.md#the-people-who-wrote-to-you) page still lists them — a waiting message
sits there for twelve months at most.

Installation takes six steps, given directly on the page — Microsoft only allows an add-in to
be added from a buried page of its own site, and the second half of the guide (where to click
in Outlook once the add-in is in place) appears in no Microsoft documentation. Every delicate
step carries its screenshot.

1. download the add-in file — a single file, to keep until step 3;
2. open your Outlook add-ins, left column, **My add-ins**;
3. under **Custom add-ins**, **Add a custom add-in**, then **Add from file**;
4. open an email, then the **Apps** button in the message toolbar;
5. pick **AroundLink for Outlook** from the list;
6. pin the pane, so it stays open from one message to the next.

!!! tip "Without the add-in: the address in Cc"
    If the add-in is not an option, put your **institution's address** in Cc when you write to
    a contact: the message lands on their fiche. One button copies it from the Connectors
    page. It is a fallback, not the solution: you have to remember it on every message, which
    is the whole reason the add-in exists.

## Reading exchanges on a fiche

**What it is for.** Seeing the history of a relationship where you actually work.

**How it works.** Filed messages appear **identically on three screens**: a partner's fiche,
under **Relationship ▸ All emails** (the aggregate of its contacts' emails), a contact's
fiche, and a student's fiche, under **Emails**.

- **one card per message**, only one open at a time;
- the direction of the exchange is marked — received or sent;
- **names are links** when the person is on file with you; an unknown address stays plain
  text, which is the truth;
- attachments download from the card;
- **Reply** and **Forward** open your mail client with the message quoted.

On a student's fiche, emails are matched to their addresses — the school one and the personal
one. The list there is **read-only**: a message is managed from the fiche of the contact that
carries it.

In contact grids, a **Last contact** column gives the date of the latest exchange.

!!! warning "Nothing is deleted there"
    The email screens carry no destructive gesture. A message filed by mistake is handled on
    the administration side, not from a fiche — a relationship history that one click could
    empty would not be a history.

## The calendar and the API

**How it works.** The two other connections live in the same place.

- **Calendar** — read your AroundLink [agenda](agenda.md) from Outlook, Google Calendar or
  Apple Calendar. The link copied here carries your whole agenda (the one on the Agenda page can keep your filters) and reads **one way only**: your calendar
  comes to read, it changes nothing.
- **API** — let your own systems read and write AroundLink data. This connection is meant for
  your institution's IT team: an **integration key** belongs to the institution and only has
  its role's rights, a **personal key** acts with all of yours — see
  [Settings](parametres.md#connectors-email-calendar-api).

**Use case.**
> The head of office writes to her counterpart in Bologna to settle the semester dates. The
> AroundLink pane is pinned in her Outlook: the message is filed on the contact's fiche. Three
> months later, her colleague opens the partner's fiche, reads the exchange, and replies from
> the card without searching her own mailbox.
