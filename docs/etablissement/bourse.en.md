---
questions:
  - How do I award a grant to a student?
  - Why won't the transfer go out?
  - Who validates a student's RIB?
  - How do I pay an advance?
  - How do I declare my students to the Beneficiary Module?
  - Why is the balance held when everything is uploaded?
  - How do I correct a transfer already recorded?
---
# Mobility grants

Mobility grants handle the Erasmus+ financial side — and that of your other funding: your
grant programmes, awarding students, the documents each payment depends on, the payment
circuit through to the accountant, and the file the Commission's Beneficiary Module expects.

## Grant programmes

**What it's for.** Keep each source of funding apart: this year's Erasmus+ agreement, a
regional grant, a campus scheme. Each has its own budget, rates and files.

**Who it's for.** <span class="al-audience">grants office / IRO coordinator</span>

**How it works.** **Bourse** opens the list of your programmes; **New program** creates
one: name, academic year, type (**Erasmus+ KA131** or **Other (regional, campus…)**), grant
agreement number, start and end dates, and status:

| Status | What it allows |
|---|---|
| **Draft** | the programme is being set up |
| **Open** | it accepts grants |
| **Closed** | no new grants |

A student has at most one grant per programme. The year belongs to the programme: it is not
picked on the screen.

**Use case.**
> The grants office creates "Erasmus+ KA131 2026-2027" with its agreement number, leaves it
> in Draft while entering its rates, then opens it.

## A programme's screen

**What it's for.** Seeing where the money stands, and above all **what is left to do**,
file by file.

**Who it's for.** <span class="al-audience">grants office / IRO coordinator</span>

**How it works.** At the top, the envelope and what became of it: **Allocation**, then
**Awarded**, **Engaged (signed)** (committed by a signed agreement), **Paid** and **Left to
award**, each with its percentage.

Under the toolbar, a table gives one row per file:

| Column | What it says |
|---|---|
| **Status** | where the file stands: *To award*, *Contract to generate*, *Contract sent*, *Advance to pay*, *In mobility*, *Balance paid*, *Closed* |
| **Documents** | one dot per required piece — green once validated, red while missing — and the count, "4/6" |
| **Student says** | what the student answered, and when: *Applying*, or *No answer yet* |
| **Next action** | **the move that is yours**, and how late it is: "Waiting for the signed contract — 4 days late", "Advance to pay", "To award — or set aside" |

**Next action** carries the screen: no more guessing which file needs a move, the column
says it, and lateness shows in red. Sorting, filters and the choice of columns work as on
your other lists, and ticking rows brings up the bulk-action bar.

![A grant programme's screen](../assets/screenshots/bourse-programme.png)

*The envelope at the top, then each file with its pieces, what the student answered, and the move left to make.*

**Use case.**
> Arriving in the morning, the officer sorts on **Next action**: two contracts to send, one
> advance to pay, and a transcript seven days late. Her day is set.

## Awarding grants

**What it's for.** Create files from the mobilities already recorded, and set amounts
without working them out by hand.

**Who it's for.** <span class="al-audience">grants office</span>

**How it works.**

- **Add students** offers students with an active assignment to a country that has a rate
  — destination, period, suggested type —; those who already have a grant are greyed out.
  **Add N** creates the files.
- **New grant** creates a single file. Next to the amount, **Suggest** works out a proposal
  and breaks it down: stay, travel, traineeship, inclusion and green-travel top-ups, total,
  then advance and balance.
- In **Table** view, ticking files opens a decision bar: an amount (or the scale), then
  **Award**, **Zero grant** or **Hold** for the whole selection.
- **Import CSV** loads grants in bulk, with a preview flagging each row in error; an empty
  amount cell gets the suggested amount.

**Budget safeguards.** Creating a grant, importing or awarding in bulk refuses anything that
would exceed the year's allocation — "This grant would exceed the remaining allocation for
the year by X €" — or the pocket concerned. With no allocation entered, the screen says so
instead of letting it through.

**Use case.**
> The head of office adds the 48 students placed this year in one go, ticks those going to
> Germany and clicks **Award** with the scale: 14 files move to "Contract to generate".

## A grant file

**What it's for.** Everything about a student's grant, from award to balance.

**Who it's for.** <span class="al-audience">grants office</span>

**How it works.** The window follows the journey: the **mobility** (type, planned dates,
special needs, inclusion reason), then the **amount** — **Suggest** works it out from the
scale — then **the advance and the balance side by side**.

Each of those two tiles is a **list of the pieces that release it**: a green tick once a
piece is validated, a clock while it awaits your check, an empty circle while it is
missing. Clicking a line scrolls down to the document itself. The tile carries the
instalment's state: *Ready to pay*, *Waiting*, *In request*, *Paid*, and also **RIB to
check** or **After the stay** when that is what holds the money.

Once paid, the tile says **who paid and when**, offers the bank receipt to view or
download, and shows **the student's answer**: *Received, says the student*, *NOT received,
says the student*, or *Student hasn't confirmed*.

You can release a held payment — **Pay anyway (override)** — by writing why. The missing
piece stays on screen afterwards, with your name and the date: nothing disappears.

Below, **one single list of documents**, grouped by step of the journey, each with its state
and who uploaded it. A pending piece is **validated or refused from its preview**; a refusal
asks for a reason, which the student reads before uploading again. A piece you receive by
email is uploaded from the file, with its dates; a line validated by the online learning
agreement says so — *Validated via Online Learning Agreement*.

![A grant file: the mobility, the amount, then the advance and the balance side by side
with the pieces that unlock them.](../assets/screenshots/bourse-dossier.png)

*The advance and the balance face to face: each box lists its pieces, ticks off what is validated, and shows what is holding the money back.*

A file can be **deleted** as long as nothing has been paid; after that it is **cancelled**
(reason required) and can be **reopened**: money already paid stays in the accounts, the
file leaves the payment circuit. Its **history** says who changed what, and when.

!!! tip "The balance waits for the stay to be over"
    End-of-mobility pieces may arrive early, **the balance may not**: it is payable only
    once the planned end date has gone by. Until then the tile reads **After the stay**. On
    the student's side the same wait is plain: *Your mobility ends — 14 Dec 2026*.

**Use case.**
> A student's advance stays blocked: its tile shows the learning agreement is not signed. It
> is signed the next day, the tick turns green, and the advance becomes payable.

## Validating a RIB, and what it commands

**What it's for.** Transferring only to a checked account, without retyping an IBAN.

**Who it's for.** <span class="al-audience">grants office · student</span>

**How it works.** The student types their own IBAN and uploads their RIB. You compare one
with the other, then validate: the line then reads **Validated** with its date and the note
"Entered by the student — checked against the RIB". While it waits, the file shows **RIB to
check**.

This is no longer one setting among others: **no transfer goes out without a validated
RIB**. Wherever a payment is held for that reason, the screen says so — "RIB not validated"
— instead of leaving you to look for it.

Once the RIB is validated, **the student can no longer change their number** without
uploading a new RIB: what you checked does not move behind your back.

The IBAN never shows in full: it stays masked, and **Reveal** uncovers it on demand, for a
minute. Each time someone reveals it, **their name and the time are recorded**. The student,
for their part, reads back their own details masked.

![A grant file's bank details](../assets/screenshots/bourse-rib.png)

*The validated RIB: the masked IBAN, the account holder, and the note that every reveal is traced.*

**Use case.**
> A student uploads her RIB on Monday; the officer compares, validates, and the advance
> becomes payable the same day — without a single digit retyped.

## Rates and rules

**What it's for.** Set the programme's calculation and payment rules once and for all.

**Who it's for.** <span class="al-audience">grants office</span>

**How it works.** **Rates** opens the programme's settings: budget and pockets, funded
duration, stay rate, travel scale, top-ups, advance percentage, required documents, payment
blocks — with what differs from the Commission's default —, reminders (first reminder after
the end of mobility, then every N days) and closing the programme. The RIB is no longer among them: its validation
now commands every payment, with no setting to make.

The rules that hold for the whole school have left the programme: they live in
**Settings ▸ Institution ▸ Grants**.

**Use case.**
> For its regional grant, the school sets the advance at 70% and decides the transcript
> blocks nothing.

## Paying: requests, approval, accounting

**What it's for.** Move money through three separate hands: who prepares, who approves,
who transfers.

**Who it's for.** <span class="al-audience">grants office · approver · accountant</span>

**How it works.**

1. **Prepare.** **Payments ▸ New payment request**: advance or balance, then the files to
   pay. Those that cannot be paid say why (blocked, already in a request, file cancelled),
   and a **missing or invalid IBAN** is flagged at this very step. **Submit for
   approval** sends the request.
2. **Approve.** Whoever holds the **Payment approval** function sees it under **Awaiting
   your approval**, then **Approve** or **Send back** with a reason. Neither the person
   who prepared the request nor the one who submitted it can approve it: a second pair
   of eyes is required.
3. **Transfer.** The accountant opens **Payments**, a section of their own under
   **Institution**: **one single flat list**, one row per transfer, with the student and
   their photo, the instalment (*Advance* or *Balance*), the amount, the masked IBAN and
   the account holder — both copiable in one click — the RIB to download, and the
   programme. A transfer is marked paid **only with its bank receipt**; once recorded, its
   date or its receipt can be corrected. They see no student file, and the transfer list
   stays closed to approvers.

| Request status | |
|---|---|
| **In preparation** | being put together |
| **Submitted** | awaiting approval |
| **Returned for correction** | sent back with a reason |
| **Approved** | to transfer |
| **Paid** | transferred |

![The transfers screen](../assets/screenshots/bourse-virements.png)

*The accountant's transfer list: the student, the instalment, the masked IBAN, the account holder and the RIB to download.*

At the top of **Payments**, two boxes: **To approve**, for whoever holds the approval
function, and **Reported by students** — the transfers a student says never arrived. Nine
times out of ten, it is the bank details.

The student is told when a payment is recorded; the person who prepared the request
and the one who approved it are told at each transfer, with a summary once the whole
batch is paid.

**Use case.**
> The officer prepares October's advances request, the director approves it, the accountant
> transfers and marks it paid: the 14 files move to "Advance paid".

## Declaring your students to the Agency

**What it's for.** Producing the Beneficiary Module file without hunting for missing data.

**Who it's for.** <span class="al-audience">grants office</span>

**How it works.** **Declare to the Agency**, from the programme screen, opens a page built
around a single move: **Download the Excel file**. Next to the button, the count is plain —
how many students go in the file, how many are **to complete first**, and how many are
**waiting for AroundLink**.

What is missing is no longer a list of errors to decipher: **each gap is a small task**,
named and counted — "Add birth date · 1 student", "Add nationality", "Add previous Erasmus+
months at this level", "Add means of transport" — with, underneath, the students concerned
and **the field to answer right there**. You never leave the page.

What you cannot fill in — the identifiers only the Erasmus registry assigns to institutions
— is set apart: **"AroundLink completes this. Nothing to do on your side."** And when every
student already has their number, one green line says so.

The file is downloaded after departures, then again after returns: the second time updates
the same students. Two files cannot carry the same Beneficiary Module ID within a
programme — the export refuses it. **Check for changes made in the Beneficiary Module**
compares what the Agency recorded with your files, and **Files already sent** keeps the
history.

![The declare-to-the-Agency page](../assets/screenshots/bourse-beneficiary-module.png)

*Each missing detail becomes a task, with the field to answer it without leaving the page.*

**Use case.**
> Before the interim report, the head of office opens the page: three birth dates and two
> means of transport to fill in, done in two minutes from the dropdowns. The file goes out
> complete the first time.

## On the student side

The **Bourse** tab of their mobility fits on one screen: at the top, the questions that
drive the calculation — Erasmus+ months already done at this level, means of travel, other
languages — then **the amount**, and below **their two instalments**, each with the list of
pieces that release it, ticked as they come in.

When a payment is recorded, the tool asks them plainly: *"Your balance of €474.90 was paid
on 18 December 2026 — did you receive it?"*, with **Yes, I received it** or **No, something
is wrong**. Their answer comes back in your **Student says** column.

![A student's Bourse tab](../assets/screenshots/bourse-etudiant-versements.png)

*Their two instalments, the pieces that release them, and the question asked after each transfer.*

See the [student space](../etudiant/decouverte-candidature.md).
