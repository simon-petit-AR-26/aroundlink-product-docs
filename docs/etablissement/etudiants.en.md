---
questions:
  - How do I open a student's access?
  - How do I answer a partner's call?
  - How do I message a selection of students?
---
# Outgoing students

The students you send on mobility. The ones you host have [their own list](etudiants-entrants.md),
and each of them has [their file](fiche-etudiant.md).

## Outgoing students

**What it's for.** Finding all of your institution's students going on mobility,
following where each one stands, and acting on several of them at once.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** Each row is a student. The list sorts and filters on every column
— level, campus, year, campaigns, tags, access status. Almost every filter takes
**several values at once** — two nationalities, three cohorts, two nomination states —
and offers an "empty" value to find what is not filled in. Two columns say where their
account stands: **Access** — has the invitation gone out — and **Connected** — have
they used it.

Select several students and you can open their access, apply or remove tags, send
an email, an internal message or a reminder — all in one operation. **Select all N**
extends the selection to everything the filters keep, beyond the page on screen. The
list can be imported from and exported to a spreadsheet.

**Mobility status** shows **one chip per campaign**, newest first: campaign, status, period,
destination, agreement type — each part as soon as it is known. A mobility outside any
campaign has its "No campaign" chip; a greyed chip is a mobility that will not happen (wish
refused, withdrawal, nomination refused). A click opens the mobility in the student's file.

The column's filter combines **Status**, **Campaign**, **Period**, **Destination** and
**Agreement type**, and every criterion must hold **on the same chip**: "campaign A +
Accepted" does not find a student accepted in another campaign.

![Outgoing student list with the bulk action bar](../assets/screenshots/etudiants-sortants.png)

*Your outgoing students. The top bar appears as soon as you make a selection and gathers the actions that apply to the whole batch. Click the image to enlarge it.*

**Use case.**
> The coordinator filters on the Master cohort, selects the 40 students concerned
> and opens their platform access in one go.

!!! note "Nominating a student"
    Nominating to a partner does not start from this list: it happens from the
    [campaign](campagnes.md), once the student has been assigned to a destination.

## Pulling the Erasmus+ mobility report

**What it's for.** Producing, in one move, the table the Agency expects on your mobilities:
one row per mobility, with the codes and the durations, instead of rebuilding it by hand.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** In **Import / Export**, the **Erasmus+ mobility report** entry gives a
workbook with **one row per accepted mobility** — a student who left twice counts as two
rows. The columns are fixed, in the expected order: direction, surname, first name, partner
institution and its country, the partner's **Erasmus code**, agreement type, mobility type
(studies or traineeship), **EQF level**, **ISCED code**, start and end dates, and the
**duration in months** calculated on thirty-day months.

The export follows your screen: **the rows you ticked** if you ticked any, otherwise **every
student your filters leave visible**. The **Year** filter therefore acts as the year
selection; without it, every year goes out.

The same entry exists on the [incoming students](etudiants-entrants.md) list: the direction
column tells the two apart.

![The Import / Export menu open on *Erasmus+ mobility report*](../assets/screenshots/etudiants-export-erasmus.png)

*The **Import / Export** menu open on *Erasmus+ mobility report*: the description under the entry recalls what the workbook holds.*

!!! note "A missing date stays an empty cell"
    Dates come first from **certified** arrivals and departures, then from the learning
    agreement's dates, then from the period's reference window. If none of that exists, the
    cell stays **empty**: never an invented date, which would distort the duration and the
    report.

**Use case.**
> For the end-of-year report, the manager filters on the school year, pulls the workbook,
> and only has to check the few rows whose dates are missing.

## Answering your partners' calls

**What it is for.** When a partner asks for your nominations through a call, everything
happens on one page — no more student lists sent by email.

**Who it is for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** **Outgoing ▸ Calls** lists the calls you received; a badge counts those
still waiting for your answer. A call's page recalls its periods, its deadline and the
agreement involved, then you build your list in **Students you nominate**: drag your
students in, add them one by one with **Add a student**, or drop a file with **Import a
list**. **Send N nominations** sends everything to the partner.

Your list changes after sending? Fix it and click **Update your nominations**: the partner
sees exactly what you see. And if you are sending nobody this year, **No nomination this
year** tells them cleanly — their reminders stop.

When you nominate from a [campaign](campagnes.md), the window offers to answer an open
call or to nominate **outside any call**: the nomination then lands in the right folder on
the partner's side.

![The answer page of a call for nominations](../assets/screenshots/appels-repondre.png)

*A partner's call: what they expect on the left, your list of students to nominate, and the one-click send.*

**Use case.**
> A Spanish partner asks for its autumn nominations. The coordinator drags in her four
> assigned students, adds a fifth by hand, and sends — the partner is notified within the
> minute.
