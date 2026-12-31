---
questions:
  - How do I add a partner?
  - How do I create an agreement?
  - How do I enter an agreement's places?
  - How do I import my students?
  - How do I open a student's access?
  - How do I create a campaign?
  - How do I open my campaign to students?
  - How do I run the allocation?
  - How do I add a colleague?
  - How do I customise my dashboard?
  - How do I pull the Erasmus+ report?
  - How do I send a document back to be corrected?
  - Where do I click to do this?
---

# How to do it

The moves people ask for most, each with its path and its steps. The labels in quotes are
the ones on screen.

!!! tip "Creation buttons are a « + »"
    On every list — partners, agreements, students, campaigns, workflows, team — creating
    goes through a **discreet « + » in the table's toolbar**, right above the rows it fills.
    Its name shows on hover.

## Partners and agreements

### Add a partner

**Where.** International ▸ Institutions ▸ the **« + »** (*Add institution*).

1. Type the institution's **domain**, or its ROR identifier — it is the only required
   field, and it is what prevents duplicates. The check runs as you type.
2. The tool shows what it already knows: if that is your partner, you attach it (**Add to
   my partners**); if it is already yours, it opens it.
3. None of them matches? **None of these is my partner**, describe it, and the request
   reaches us — we complete the shared registry.
4. The next two steps (website and accreditations, contacts) are optional. Finish with
   **Create institution**.

!!! note "What you no longer type"
    Name, country, city, ROR identifier and Erasmus code come from AroundLink and are the
    same for every client: they show, they are not typed.

### Create an agreement

**Where.** The partner's record ▸ **Agreements** tab ▸ the **« + »** (*New agreement*).
From the general agreements list, the « + » asks for the partner first.

1. Choose the kind: **IIA** (Erasmus+), **Bilateral**, **Double Degree** or **Paying
   mobility**.
2. An **IIA** asks for nothing but an optional internal note: **Create agreement**.
3. A **bilateral** agreement is built in four steps — *Validity*, *Conditions*, *Contacts*,
   *Review*: the start year and each condition's mobility type are required. The review
   announces how many rows will be created before you confirm.

!!! warning "An agreement without a condition carries nothing"
    A freshly created IIA can hold no places, no school years and no languages until it has
    at least one **mobility spec**: add it from the **Cooperation Conditions** tab, right
    after creating it.

### Enter an agreement's places

Two levels, often confused.

**The annual commitment** — how many mobilities the agreement plans per year — is declared
in the condition: **Cooperation Conditions** tab, field *Mobilities per year*.

**The distribution** — who is entitled to those places — is entered on the **Place
Distribution** tab (**Places** for an IIA): one grid per subject area and per direction,
levels as rows, years and periods as columns. Type the numbers, then **Save changes**.

!!! note "Two traps"
    **Save changes replaces the whole distribution**: a box left at zero is removed. And the
    partner's incoming boxes are greyed out — they allocate their own outgoing places.

### Hide or deactivate a partner

These are **two different moves**, both in the **« … »** menu of the record.

- **Hide from students** takes it out of your students' search, of campaigns and of wishes.
  It stays fully active on the mobility side: this is not deactivating.
- **Deactivate** turns it **Inactive**: it stays in your list with all its history, but your
  students no longer see it anywhere. If it still carries agreements or students, the screen
  tells you before confirming.

Both are undone at any time, and both work in bulk from the list.

### Merge two duplicate records

**Where.** The record **you keep** ▸ **« … »** menu ▸ **Merge duplicate**.

Search for the duplicate, select it, **Merge**. Its contacts, internal code and tags move to
the surviving record; it then leaves your list.

!!! warning "What does not follow"
    **Agreements and mobilities are not moved.** Check them before merging.

## Students

### Add a contact at a partner

1. open the partner's fiche, **Contacts** tab;
2. the **+** in the toolbar;
3. first name, last name and email address are enough;
4. name the **main contact** if they are the one who should receive your nominations and your
   calls for nomination.

Nothing reaches them on creation: opening an access is a separate step. From your mailbox, the
Outlook add-in also creates a contact without leaving the message — see
[Emails](../etablissement/emails.md#filing-your-emails-without-leaving-outlook).

### Make a table bigger

1. the **last button** in the table bar;
2. the menu, the breadcrumb and the header disappear, and the window goes full screen;
3. **Esc** returns to the normal view.

Columns that used to overflow become readable without dragging the table sideways. See
[Your lists](../etablissement/listes.md#viewing-a-table-full-screen).

### Validate a student's RIB

1. open the student's grant file;
2. the **Bank details** panel;
3. compare the IBAN entered with the **RIB on file**;
4. **Validate**.

Until this is done, no transfer goes out for that student: the screen reads
"RIB not validated". See [Grants](../etablissement/bourse.md#validating-a-rib-and-what-it-commands).

### Import students

**Where.** Settings ▸ **Imports** ▸ **New import** — or the **Import / Export** button on
the outgoing list, which opens the same screen already set.

1. Choose what to import, then **Download a template**: keep the template's column names, a
   renamed column is read as a missing one.
2. Drop your file, then match your columns to the fields. Fields marked **Required** block
   until they are matched.
3. On **Review before importing**, decide what happens to duplicates: **Fill empty only**
   fills only the empty fields of the existing record; **Replace** overwrites what is
   already there. Either way, an empty cell erases nothing.
4. **Import N rows**. Past 500 rows, the import carries on in the background.

!!! note "An import never opens access"
    Imported students join your list, with no account and no email. Access is a separate
    move.

### Open a student's access

**Where.** Their record ▸ **« … »** menu ▸ **Send access**. In bulk: tick rows, then
**Access** in the selection bar.

The student receives their credentials by email. Sending goes through a queue: the
**Access** column follows the state — *Not sent*, *Sending*, *Invited*, *Connected* — and
**Access history** keeps the trace. A student already connected is skipped by a bulk send.

### Add a student by hand

**Where.** Students ▸ **Outgoing** ▸ the **« + »** (*Add a student*). First name, last name
and login email are enough; the rest can wait.

!!! note "On the incoming side, this does not exist"
    An incoming student is born from a **nomination attached to an agreement** — through a
    call for nominations, or the incoming import. There is no creation form.

### Pull the Erasmus+ mobility report

**Where.** Students ▸ Outgoing (or Incoming) ▸ **Import / Export** ▸ *Erasmus+ mobility report*.

1. Filter on the **school year** you want first — without a filter, every year goes out.
2. Tick rows if you only want some of them; otherwise everything your filters leave visible
   goes out.
3. **Erasmus+ mobility report**: the workbook downloads, one row per accepted mobility.

### Send a document back to the student for correction

**Where.** Validations ▸ the document ▸ **Refuse**.

1. Choose **Refuse** and **write the reason**: that is what the student will read, word for
   word.
2. The step goes back to **To correct** at the top of their to-do list, with your reason.
3. The student corrects it and uploads it again in the same place; the reason then
   disappears from their screen.

The steps that depended on that one stay closed until it is validated.

## Campaigns

### Create a campaign

**Where.** International ▸ Campaigns ▸ the **« + »** (*New campaign*).

1. **Settings** tab: the name, the opening and closing dates, the number of wishes, who
   confirms the destination, the required documents, the mobility workflow.
2. **Populations** tab: school year, levels, agreement types and periods — all required —
   then your filters. The preview on the right lists, live, the students and destinations
   retained.
3. **Create campaign**. It is born a **draft**: you can open it right away or keep preparing
   it.

### Open a campaign to students

A campaign goes through three states, from the **« … »** menu of its screen:

| From | The move | What it changes |
|---|---|---|
| **Draft** | **Mark as ready** | the scope is frozen, the campaign becomes visible |
| **Ready** | **Open to students** | students can compose and submit their wishes |
| **Opened** | **Finish campaign** | the campaign closes; **Reopen campaign** opens it again |

Only **Opened** accepts wishes. Each entry only appears in the state that allows it.

### Run the allocation round

**Where.** The campaign ▸ **Wishes** tab ▸ the **sparkles** icon in the toolbar (*Run the
allocation algorithm*).

1. The tool ranks students by their class rank and serves wish #1 if a place remains,
   otherwise it cascades down.
2. The result is announced plainly: how many assigned, how many left without a place, how
   many set aside and why.
3. Nothing leaves until you click **Send proposals**: students can then accept or refuse.
4. The **broom** icon releases every place — except proposals already sent.

!!! warning "If the algorithm refuses to start"
    It never guesses: students missing a track or a class rank are named on screen.
    Complete them, or assign them by hand.

## Settings

### Set the documents asked of students

**Where.** Settings ▸ **Documents** ▸ **Document Types**: one switch per type. Turning one
off removes it from your students' profile — without deleting documents already uploaded.

!!! note "The catalogue is fixed"
    You **cannot add** a document type from the interface: the catalogue is shared by every
    client. What you create here are the **PDF templates** (*Document Templates* tab, button
    **New template**). And it is the campaign, a workflow step or a reminder that decides
    which document is *required*.

### Create a mobility workflow

**Where.** Settings ▸ **Workflows** ▸ **My workflows** ▸ the **« + »**.

Give it a name, an internal note if needed, a note the student and the partner can see, then
chain the steps: a text to accept, profile fields to check, a document to hand over,
accepted language tests. **Save**.

Faster: select an existing workflow and **Duplicate** — the copy is born inactive.

### Set the mobility periods

**Where.** Settings ▸ **Institution** ▸ **Mobility Periods** ▸ **Add period**.

First say **where the period sits in the academic year** — that is what lets it be
translated for your partners and for the EWP Dashboard — then give it **your** name, and say
whether it serves your outgoing students or shows on your fact sheet for incoming ones.

!!! warning "Periods to classify"
    As long as a period is not placed in the year, a banner says so: your nominations do not
    reach the EWP Dashboard without it.

### Add a colleague and give them a role

**Where.** Settings ▸ **Team** ▸ the **« + »** (*Add a member*).

1. First name, last name, email and **role** are required: the role decides what the person
   sees and can do.
2. **Create account** warns nobody: the account is born **Pending**.
3. When you are ready, **Open access** on their row sends the invitation.

Roles themselves are composed in Settings ▸ **Roles**: for each area, three levels — **View**
(consult), **Prepare** (create and edit, nothing leaves the tool) and **Decide** (validate,
send, delete, export).

### Customise your dashboard

**Where.** The dashboard ▸ **Customize**, top right.

1. **Add widget** opens the catalogue: look for the card, click it, and it lands at the
   bottom.
2. **Drag it** into place: the others move aside on their own.
3. The **cross** at the top of a card removes it.
4. **Done** closes the mode. Everything is already saved — there is no *Save* button, and
   no undo. **Reset** brings back the original layout.

Card sizes cannot be adjusted, and the layout is kept **in this browser**, not on your
account.
