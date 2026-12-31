---
questions:
  - How do I create a campaign?
  - How do I open my campaign to students?
  - How do I run the allocation?
  - Why does a student see no destination?
  - How do I nominate my students to a partner?
---
# Mobility campaigns

The Campaigns module structures application rounds: eligible students rank their
wishes among the catalogue's offers, and the IRO drives the whole thing — from opening
to final placement — without rebuilding the list by hand.

## Mobility campaigns

**What it's for.** Lets an international relations office run a framed application round,
where students rank their exchange wishes, within the limit you set, within a given window. The campaign
automatically determines which students and which partner offers belong to it, avoiding
hand-picking each participant.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** The coordinator creates a campaign by choosing the academic year, the
number of allowed wishes, the target academic levels, the mobility periods, the eligible
agreement types and an optional partner-tag filter. On save, the system builds the pool of
participating students and the pool of eligible offers from those criteria. The campaign
moves from Draft to Ready (opening it to students), then Opened and Finished. Its settings
stay editable afterwards — the screen then says what the change affects —, except the start
date, free only in draft, and the mobility refusal, which cannot be removed once a student
has used it.

**The closing time closes the campaign on its own.** At the minute you set, the
campaign moves to Finished with nobody clicking: wishes still in draft become wishes, your
students are notified and you receive the summary — exactly what the "Finish" button does.

If that closing feels premature, the "Reopen" button gives your students back the right to
change their wishes. Reopened after its closing time, it stays open until you close it: the
automatic closing does not close it again.

![Campaign list, showing how many campaigns are draft, open and finished](../assets/screenshots/campagnes-liste.png)

*Your campaigns, whatever their status. The four counters at the top give you the state of play at a glance. Click the image to enlarge it.*

**Use case.**
> The IRO opens a "2026/2027 – Semester 1 – Master" campaign, 5 wishes allowed, restricted
> to Erasmus+ partners tagged "Engineering"; every Master student with a Semester 1 period
> is enrolled automatically.


## Setting up a campaign, setting by setting

**What it's for.** Understanding what each setting changes before you turn it on — several
of them cannot be undone once your students have started answering.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

### Identity

**Name**, **school year**, **opening** and **closing**. The end cannot precede the start,
and it is not decorative.

**You choose the hour, not only the day.** A campaign opens and closes **to the minute**:
close at 18:00 and a wish submitted at 18:01 is refused. That is what lets you align a
closing with a committee meeting rather than with an arbitrary midnight.

Screens show **your institution's** hour and name its timezone — yours and your students',
not a server's.

!!! tip "Your gesture wins over the hour"
    If you reopen a campaign after its closing time, it **stays open**: the tool will not
    close it again a minute later. Push the closing back and it will close at the new time.
    In other words, automatic closing only fires at the moment the hour is crossed — never
    afterwards against your decision.

### The student pool

Who takes part. Combine as many criteria as you need:

- **Academic level** and **level label** — the name you gave your cohorts
  ("Aero 4", "MSc 26-27");
- **Campus** — or all of them;
- **General tags** and **student filters**;
- **manual additions**, student by student, for the odd case.

### The destination pool

Where they can go:

- **Agreement types** — exchange, double degree, paying mobility, traineeship;
- **Mobility type** — including staff mobility, teaching and training;
- **Periods**;
- **Partners** — all of them, or narrowed by your institution tags and filters.

Here too you can add or remove an agreement by hand.

### Wishes

**Minimum** and **maximum**, both optional. The minimum blocks just as the maximum does: a
student who has not reached the required number cannot submit their list.

### The student's file

You choose the **required documents**, then what happens when one is missing:

- **Show it and assign anyway** *(recommended)* — the gap is flagged, the decision stays
  yours;
- **Block the assignment** until everything is in hand.

### Can a student say they are not going?

- **No** — an empty wish list simply means "no answer yet";
- **Yes** — they can declare they do not wish to go. They answer once, **no reason is
  asked**, and they immediately stop appearing in your reminders and in the matching. Their
  answer stays reversible while the campaign is open.

!!! warning "This setting cannot be caught up mid-course"
    A campaign that never asked the question does not start asking on its own. And once
    answers have come in, there is no going back — otherwise decisions your students already
    made would become unreadable.

### Who confirms the destination

- **The student accepts or declines** the proposal;
- **The coordinator assigns directly** — the acceptance step disappears, your decision
  creates the placement.

### The mobility path

The **Mobility workflow** field plugs into the campaign the [path](parcours.md) its students
will follow, from the partner's yes to their return. Only **outgoing** paths are offered.

It is **optional**: you can plug it in later from the campaign's **Mobility** tab. Without a
path the campaign works — it simply gives its students no task after assignment.

### The note to students

Free text, optional, shown to everyone taking part.

### The preview before saving

Before you confirm your changes, a summary tells you what the save will **add, keep and
remove** — destinations as well as students. Removing a partner takes all of its agreements
out of the campaign, along with the wishes already placed on them: the preview says so
beforehand, not after.

!!! note "A student only sees what is genuinely open to them"
    A destination appears in their list, and can be wished for, only if **their row of the
    matrix** — their year, their level, their level label, their semester — declares places. A
    destination that is declared but **full** can still be wished for; one never opened to
    their promotion cannot.

    You, the coordinator, keep all your freedom: adding a wish, pre-assigning, nominating —
    nothing changes on your side.

## What matching requires

**What it's for.** Knowing what must be ready for a matching round to run — and why it
sometimes refuses to start.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** The engine seats each student on the cell of **their own level label** — "Aero
4" is not "Aero 5" — and it never guesses. Three conditions are therefore required of every
participant:

| Condition | Why |
|---|---|
| **A profile** | With no file, there is nothing to place. |
| **A level label** | It is what designates the cell. With no label, no cell matches them. |
| **An imported ranking** | The round is an **order**: it serves the first-ranked, and what is left goes to the next. With no rank, a student has no position in that order. |

If a participant is missing any of the three, **the round refuses to start** and names the
students concerned, with the reason. It never runs in silence.

!!! warning "A level label is required even if you do not use them"
    If your institution does not distinguish cohorts, give yourself one label per level you
    use — "Bachelor", "Master". A single mechanism then carries every case, and nothing is
    ever inferred on your behalf.

!!! info "Rankings are imported beforehand, never during"
    The round does not produce a ranking. Import it first; otherwise unranked students would
    be served last, which would be a decision nobody took.

**These three conditions apply to the automatic round only.** By hand, you remain free to
place whoever you want, wherever you want, ranked or not. Only two limits: a student already
nominated cannot be reassigned, and if the campaign is set to **Block the assignment until
everything is in hand**, the complete file is required by hand too.

A round can be re-run as often as needed — it is not a one-shot.

## Wishes, proposals and placements

**What it's for.** Turns each student's ranked wish list into a confirmed placement,
respecting real place availability and student rank. Automates the "who goes where"
allocation offices otherwise run on spreadsheets, while letting the coordinator adjust and
the student accept or refuse.

**Who it's for.** <span class="al-audience">coordinator / student</span>

**How it works.** Students submit an ordered wish list. The coordinator launches automatic
allocation, which processes students by rank (GPA) and offers each the first wish that
still has a place for their period; those who can't be placed are flagged. The coordinator
can then pre-assign (override), refuse or cancel a proposal — each action recalculates the
rest — then send proposals to students, who accept (creating a nomination to the partner)
or refuse (which cancels their other wishes and frees the place). When a proposal is sent
or a student is placed, they can be notified — by email and/or in the app; these
notifications are configurable and can be turned off by the institution.

![Placement screen: students and their wishes on the left, destinations and their places on the right](../assets/screenshots/campagne-suivi-affectation.png)

*A campaign's tracking: at the top, what it holds, what is placed and how wishes were met; below, your students in ranking order, with their wishes as they ranked them.*

**Use case.**
> Two students rank Berlin as wish #1: the higher-ranked one (GPA) gets the proposal, the
> other automatically rolls to their wish #2. The coordinator then pre-assigns a special
> case, and the system redistributes the freed place.


## What the matching round did

**What it's for.** Knowing exactly what a matching round placed, what it could not place,
and **who** it left aside.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** At the end of the round, a report tells you how many students were served
and which ones were left out. Skipped students are **named**, with the reason — a bare total
would send you through the whole cohort to find them.

A missing profile, level label or ranking prevents the round from starting (see above).
During the round, a student is set aside when **their file is incomplete** and the campaign
is set to **Block the assignment until everything is in hand**: the engine then moves to
their next wish, or leaves them without a place.

A round that places nobody now says so plainly, instead of reporting itself as completed.

**Use case.**
> The coordinator runs the round and reads the report: forty-two students placed, three left
> out for want of a ranking. It names them; they import the ranks and run the round again.

## Tracking, results and exports

**What it's for.** Gives the coordinator an operational dashboard of the running campaign
(who submitted, who's placed, dossier completeness), results and accepted views, plus CSV
exports for downstream processing. A campaign becomes a traceable, usable process.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** The tracking page aggregates participants, their wishes by rank, proposals
and placements, with charts and a completed-dossier counter. Wishes are also grouped by
**geographic zone** — Europe, North America, Latin America, Asia-Oceania, Africa, Middle
East — so you can read at a glance where demand is going. Dedicated pages present results
and accepted students, and two exports produce the all-wishes list and the final-assignments
list.

**Counter accuracy.** Destination and institution counts only include what is genuinely open
to students: hidden or inactive partners are excluded, as are destinations with no place
available. The figures shown match what the student will see.

**Use case.**
> Mid-round, the coordinator sees 60% of students have submitted their wishes and 12 are
> placed; after closing, they export the final assignments for the mobility team.

## The Mobility tab: after the assignment

**What it's for.** Tracking stopped at the assignment. The **Mobility** tab takes over: it
shows what placed students are doing, from the partner's answer to their return.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** The tab opens like the three others and carries
[mobility tracking](suivi-mobilites.md): table or kanban, the three phases, the search that
suggests filters, the export of what is on screen.

If no path is plugged in, the tab **says what is missing and where to set it** — and lets you
plug it in without leaving the screen. Changing the path of a campaign in service asks for
confirmation: students under way switch to the new one.

!!! tip "Removing a wish, even one the student added"
    The coordinator can remove any wish, including those the student added themselves.
    Removing a student-added wish asks for an explicit confirmation.

## Nominating to your partners

**What it's for.** Officially telling the host institution you are sending them a student,
then recording their answer.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** Each row is a student assigned to a destination. You nominate them, and
the partner is informed. When they reply, you record their decision, stating how it reached
you: the platform, the EWP network, an email or a phone call. A refusal comes with its
reason.

The tab appears as soon as a place is held in the campaign. You can nominate a whole
selection in one go: the batch is processed in slices, its progress stays visible, and an
interrupted batch resumes where it stopped instead of starting over.

On a large campaign, the tab filters like your other lists: **destination, period, level,
tags, state, and who confirmed**. Enough to handle one partner at a time, or to look only at
what has not answered yet.

![The Destination column filter, open on the list of host universities in the
campaign.](../assets/screenshots/campagne-nominations-filtres.png)

If the partner asked for your nominations through a [call](etudiants.md#answering-your-partners-calls),
the window offers to answer it — or to nominate outside any call: your send lands in the
right folder on their side.

**What the partner receives.** A message **in your colours** — your logo, your name, the
signature of the person following the file — listing the nominated students with their
level, and nothing else. A nomination of eight students goes out as **one message**, not
eight. The recipient receives an **access to their own space**, created without a separate
invitation: they find there the files you send them and your fiche, never the rest of your
space.

![The campaign actions menu](../assets/screenshots/campagne-actions-ewp.png)

*The campaign menu: *EWP Dashboard file* for nominations, *EWP Dashboard OLA file* for the learning agreements of accepted nominations.*

!!! warning "With no reachable contact, the nomination does not go out"
    The message goes to the partner's **main contact**; failing that, to the agreement's
    signatory, then to the agreement's contact. If none of the three is filled in, the
    student stays pending and the screen points you to the partner's Contacts tab.

While the partner has not replied, two actions save you leaving the tool:

- **Remind** — a reminder goes to the partner without going through your mailbox. One
  reminder per twenty-four hours: the button greys out afterwards.
- **Withdraw** — you cancel the nomination and say why. The partner is told no decision is
  expected any more, and the student becomes available for another destination.

!!! tip "The automatic reminder"
    A nomination left unanswered beyond the delay you set — **six days by default**,
    adjustable from 1 to 60 — is reminded **once, automatically**. It has its own counter:
    it does not consume your manual reminder, so you can still remind by hand the same day.
    An accepted, refused or withdrawn nomination is never reminded. The delay is set in
    **Settings ▸ Institution ▸ Nominations**.

![Setting the automatic reminder delay](../assets/screenshots/parametres-nominations.png)

*Settings ▸ Institution ▸ Nominations: the number of days after which an unanswered nomination is reminded, once, with a new access link.*

![Campaign nominations screen, showing each nomination's state and confirmation channel](../assets/screenshots/campagne-nominations.png)

*Each nomination's state and, for confirmed ones, how the answer came in.*

**Use case.**
> The coordinator nominates twelve students; eight confirmations come back through the
> platform or EWP, two by phone which they record by hand, and one destination refuses for
> lack of a place in the requested specialisation.

!!! note "Document reminders"
    Automatic reminders to students with an incomplete dossier are covered by
    [document reminders](communications.md).

### Exporting nominations for the EWP Dashboard

**What it's for.** Avoiding double entry. Fifty students nominated in AroundLink, and fifty
entries typed by hand into the Dashboard: the export produces the file in the expected
format.

**How it works.** The **Export** button on the tracking page gathers every export and then
asks which one. The nominations export opens a **preview before download**, which says:

- how many rows will go;
- **who stays behind, and why** — a student left out is named, never lost in silence;
- how many already went in a previous file — they do not go twice;
- and if the export is empty, the reason: students hold a place but are not nominated yet.

!!! info "What goes, and what does not"
    The export only takes nominations **awaiting an answer**: a nomination already confirmed
    has no business in the Dashboard. Traineeships stay out, and subject areas are checked
    before the file is written.

#### What this export does not do

Four limits, worth knowing before the first send. The **?** button in the export window
recalls them and points here.

1. **The file creates nominations, it cancels none.** A nomination sent by mistake is
   withdrawn in the Dashboard, by hand.
2. **It does not update a nomination already sent.** A date or a level corrected in
   AroundLink does not propagate: the correction is made on both sides.
3. **The partner's answers do not come back into AroundLink.** What they accept or refuse in
   the Dashboard, you record here yourself, stating the channel.
4. **The same student sent twice is nominated twice.** The Dashboard does not recognise a
   duplicate. That is why the preview leaves out rows that have already gone.

**The order to keep**: nominate in AroundLink first, then send, **once only**.

### Exporting learning agreements for the EWP Dashboard

**What it's for.** Creating in the EWP Dashboard the learning agreements of your nominated
students, without retyping them one by one.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** In the wish management tab, **Campaign actions ▸ EWP Dashboard OLA file**.
As for nominations, a **preview** opens before the download: the number of agreements that
will go, those already sent that stay out, and **the list by name of those left behind, with
the reason** — unknown mobility dates, missing student email, missing Erasmus code for the
host institution, or one of the agreement's four contacts not filled in. **Download the
file** produces the file.

On the Dashboard, it is uploaded under **Mobilities (OLA 3.0) ▸ Upload**.

!!! info "What this file carries, and what it does not"
    The file **creates the agreement** and names its contacts: the student, their dates, your
    institution, the host institution, and the four people listed on the agreement — contact
    and signatory on each side. **It carries no courses**: table A is filled in afterwards, in
    the Dashboard or in AroundLink.

    Only the agreements of nominations **accepted by the partner** go out, on
    **inter-institutional agreements** — traineeships stay out. As for nominations,
    **nothing comes back**: what the partner decides on the Dashboard does not come up
    here.

!!! warning "An agreement already sent does not go again"
    The preview leaves out agreements that went in a previous file, and the download marks
    them as sent. A checkbox makes it possible to **include them again** — it only appears
    after a first send, and only serves to **catch up a send that failed**: the Dashboard only
    knows how to create, and a student sent twice has two agreements.

## A campaign's statistics

**What it's for.** Knowing where a campaign stands, why some students are not placed, and
producing a report you can take to a committee.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** Statistics have their **own address**: a tab in their own right, at the
same level as wish management and nominations. You can send the link to a colleague, and
they will land on the same figures.

Everything shown comes from **the same source as the placement screen**. Tables and charts
cannot contradict each other.

**The headline figures.** The placement rate, the average wish obtained, and the breakdown of
those still waiting: awaiting a decision, all wishes refused, mobility declined, cancelled.
Each line is a different thing to do — reminding a student who is waiting is not the same
gesture as handling one whose every wish was refused.

**The breakdowns.** By agreement type, by country, by zone, by period.

**Demand and tension per destination**: where the crowd is, and where room is left.

!!! note "Two rules that stop the figures from flattering"
    The **average wish obtained** is computed on **placed students only**. Saying "80% got
    their first choice" while counting everyone would flatter a campaign that placed nobody.

    A **breakdown of fewer than five students is not shown**. On a small cohort, a percentage
    is one person: it reads as a trend when it is an anecdote.

![A campaign's statistics](../assets/screenshots/campagne-statistiques.png)

*The four headline figures, the wish obtained by rank, "why they are not placed", then the breakdowns by country, zone, agreement type and period — and tension destination by destination.*

**The report prints.** The header recalls the campaign's settings — school year, opening
dates, mobility type, number of wishes allowed, who confirms the destination, whether an
incomplete file blocks — and repeats at the top of every page, with your logo and the date.
Charts survive printing, and a block that does not fit moves to the next page instead of
being cut.

![The printed statistics report](../assets/screenshots/campagne-statistiques-rapport.png)

*Both pages of the report as it comes out: the campaign's settings at the top, the four figures, the rank of wish obtained and the reasons for not being placed; then tension destination by destination.*

[:material-file-pdf-box: **Download a sample report**](../assets/exemples/aroundlink-statistiques-campagne.pdf){ .md-button } — PDF, 2 pages, demonstration data.

**The data export.** Alongside the report, a three-sheet workbook:

| Sheet | What it holds |
|---|---|
| **Students** | One row per student: class rank, identity, level, track, year, language scores, then **each wish** with its code, university, city, country, place type and period |
| **By university** | The same campaign seen by destination |
| **Final assignments** | The placements retained |

[:material-microsoft-excel: **Download a sample workbook**](../assets/exemples/aroundlink-statistiques-campagne.xlsx){ .md-button } — Excel, 3 sheets, identities replaced with sample values.

The report is for showing, the workbook for working on: one goes to the committee, the other
into a spreadsheet.

**Use case.**
> Before the committee meets, the coordinator opens the statistics, prints the report to PDF
> and attaches it to the invitation. Members arrive having seen the same figures she has, and
> the discussion is about the twelve unplaced students rather than about reading tables.
