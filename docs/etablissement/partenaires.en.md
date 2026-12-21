---
questions:
  - How do I add a partner?
  - How do I hide a partner from my students?
  - How do I merge two duplicate records?
  - Where do I see whether exchanges are balanced with a partner?
---
# Institutions

**International ▸ Institutions** gathers the institutions your office works with. The screen has
three tabs, and this documentation follows them:

| Tab | What is there |
|---|---|
| **Institutions** | your partners, and each one's file — this page |
| **Agreements** | all your agreements, across partners — [Agreements & places](accords.md) |
| **Contacts** | your contacts at your partners — [Contacts](contacts.md) |

Each partner has a full file, which your team and your students consult all year round.

## Partner directory

**What it's for.** One table of all your partners, and the way into each file.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** One row per partner: internal code, country, region, city, date of last
contact, accreditations, and many more columns to show or hide — tags, languages, levels,
places… Every column sorts and filters; the search covers the whole row. The table's
footer counts what you see: rows, countries, cities.

The toolbar, to the right of the search:

- **+** creates a partner;
- the export takes what you see — your filters, your columns, your selection;
- the **columns** chooser, and saved **views**, shared with your team;
- the "…" menu opens the **Trash**.

Three columns say where each partner stands: **Agreement** (at least one running agreement,
or not), **Status** (**Active** / **Inactive**, with its switch) and **Student visibility**,
which now carries **its own switch** too: one click on the row shows or hides a partner
from your students. The switch greys out while the partner is inactive — *Inactive — your
students never see this partner, whatever this setting says* — without losing your setting
for the day it goes active again. The table's footer counts them: how many partners in your base,
how many active, how many visible to your students.

Ticking rows brings up a bulk-action bar: **Tags**, **Student filters**, **Activate**,
**Deactivate**, **Show to your students**, **Hide for your students**, **Delete**.

![Partners as cards](../assets/screenshots/partenaires-cartes.png)

*The same list as cards: internal code, accreditations, tags, and the Active / Inactive switch on each card.*

![List of partner institutions](../assets/screenshots/partenaires-liste.png)

*Your partners, two of them ticked: the bottom bar holds what applies to the whole selection.*

**Use case.**
> A coordinator filters the region on "Asia & Oceania", ticks the eight partners it holds and
> tags them "Asia 2027" in one go.


## Create a partner institution

**What it's for.** Register a new partner not yet on the platform, capturing its
identity, location, official identifiers and at least one main contact. The
partner immediately becomes visible in the directory and available for agreements.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** **The form starts with the institution's domain** — the one its
professional email addresses use. That is what identifies an institution reliably,
where two similar names often mean the same school.

Before creating anything, the platform checks that domain and shows you the
records it already knows. Three outcomes:

- **That's the one** — you attach the existing record to your directory. No
  duplicate is created, and you inherit what is already filled in.
- **None of these is my partner** — your request goes to our team, who complete
  the shared reference.
- **It is unknown** — you create it, with at least one main contact.

On save, the partner is attached to your institution and its contacts are linked
to any matching existing accounts. You are then redirected to the full file to
keep editing.

Beyond the domain, only the **name** is required: the rest is filled in as you
learn it.

**Use case.**
> The office signs a new partner in Portugal; the coordinator adds it with its
> Erasmus code and the receiving coordinator as main contact.


## Institution file (Information)

**What it's for.** The editable identity card of a partner: description,
accreditations, links, private tags, internal code, logo and photo. Everything the
office wants to remember about a partner is centralised here.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** One page combines the information form, logo and photo uploads,
and the expected language-scores block. Descriptive fields are editable; the
official technical identifiers stay read-only. Saving only affects your own tags
and your internal code for that partner; other institutions' data on a shared
partner is never modified.

![A partner's file, Information tab](../assets/screenshots/partenaire-informations.png)

*A partner's fiche: on the left their identity card, which stays on screen — including your tags and student filters; in the middle the index of sections with what is left to fill in; on the right what you keep to yourself. At the bottom, their agenda and the button that asks them for their dates.*

**Use case.**
> The coordinator tags Bologna as "Priority" and records the office's internal
> reference for that institution.


### Partner tags

**What it's for.** Define your own colour-coded labels (for example "Priority",
"Double degree", "Watch") and apply them to partners for grouping and filtering.
Tags are private to the institution that creates them.

**Who it's for.** <span class="al-audience">RI manager / admin</span>

**How it works.** A management screen (Settings ▸ Institution) lets you create,
edit and delete tags, each with a name and a colour. Tags are applied from the
partner file and appear as badges and filters in the directory.

**Use case.**
> The office creates a red "Suspended" tag and applies it to two partners whose
> agreements have expired.


### Partner internal code

**What it's for.** Record your own internal identifier for each partner, distinct
from the official code, to map partners onto your existing spreadsheets or
management tools.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** It's not a separate screen: just a field on the partner file.
Left blank, it clears the code; filled in, it creates or updates a reference
private to your institution. It appears as a column in the directory.

**Use case.**
> The coordinator records the internal reference "IT-BOL-01" for Bologna.


### Expected language scores

**What it's for.** Record the language-test thresholds a partner expects from
incoming students (for example IELTS 6.5, TOEFL 90, B2), on the same scale
students declare — so the two can be compared directly during selection.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** A management block (add, edit, delete via a dialog) on the
partner file. Each entry reuses the student-score structure: test type, overall
score, the four sub-scores and an optional CEFR level. The test reference now
states **which language each test measures**, so a requirement and a certificate
can be matched without interpretation.

**Requiring two languages.** A requirement is no longer a flat list of alternatives.
The screen stacks **numbered requirements**, each carrying its language, and **you join
two of them with one click** on the word that separates them:

| The separator says | What the student must do |
|---|---|
| **and** | satisfy both — "English **and** German" |
| **or** | satisfy either one |

Inside a requirement, the tests listed are always **alternatives**: the header says so —
*any one of these is enough* when there are several, *this proof is required* when there
is only one.

This is what finally expresses what a university really asks when it requires a second
language on top of English: before, the student stayed eligible as soon as English was
satisfied.

The **grade point average** holds its own requirement apart — the screen marks it *Not a
language*: it is a prerequisite, not a language.

**Where a requirement comes from.** The same fiche can carry two origins, and the
difference matters — one applies to everyone, the other to you alone. A note at the
top of the block says which:

| Note | What it means |
|---|---|
| **Published by this partner** | the partner publishes its own requirement from its own fiche; it applies to all its clients |
| **Provided by this partner** | the fiche is kept by the partner: you view, you do not change |
| **Only your institution sees this** | this is **your** record for this partner — ring-fenced, nobody else sees it |

**You decide what counts for your students.** Each line — yours, or the one the partner
published — carries a **switch**. Off, it stays visible, dimmed, in its requirement, but no
longer applies to your students. The partner and its other clients see nothing: your choice
only holds for you.

The **and** / **or** word between two requirements is always clickable, including between
two requirements the partner published: "English **or** Portuguese" becomes "English **and**
Portuguese" for your students, without touching what the partner publishes.

A **source** column gives the same information row by row, and the fiche says who
filled it in.

!!! info "What your institution publishes"
    The counterpart, seen from your side: the scores **you** require of your incoming
    students are entered under [My institution](mon-etablissement.md), and your partners
    read them on your fiche.

**Use case.**
> The coordinator records "Lund: IELTS 6.5 / B2"; a student at IELTS 6.0 is then
> flagged below the threshold. Six months later Lund publishes its own requirement at
> 7.0: it takes over, and the coordinator's line stays visible but marked as no longer
> applying.

### A partner's cities

**What it's for.** Many partners have several sites — Berlin, Düsseldorf, Frankfurt.
Those cities only lived in a free-text field: you could not send a student there, nor
put places on them.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** You **declare a partner's cities yourself** from its fiche: a name, a
country. They appear under its name, collapsible, and the **institution itself counts
among its places** — at the top, labelled **Main**.

A switch on each city **turns it on as a destination**: it then becomes a full campaign
destination that a student can wish for, and the student sees it like any other
destination.

!!! warning "These cities are ring-fenced"
    The cities you declare for a partner **belong to you alone**. Another institution
    working with the same partner does not see them. The padlock on the list says so.

!!! note "A partner who keeps its own fiche keeps control"
    If the partner manages its own campuses, those are the ones that count: you view
    them, you do not add on top. Two sets of cities for a single institution would make
    no sense. And a city does not contain cities — the screen does not offer it.

**Places follow the place.** A place belongs to its agreement and carries **the location
it is meant for**: the cities' matrices stack up in the places page, each announcing what
it already carries. Three campuses therefore do not add three agreements.

!!! warning "Switch off before deleting"
    A city turned on as a destination cannot be deleted: students may already have chosen
    it, and its places would go with it. Switch it off first — the screen says so and
    refuses clearly. The deletion is then confirmed, and it is definitive.

## The exchange balance with a partner

**What it's for.** Answering, figures in hand, the question that opens every
agreement review: *are we balanced with this partner?*

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** On a partner's file, the **Agreements** tab carries a side pane:
the list of its agreements, then **Balance** and **Students**.

**Balance** draws one column per school year: one bar for your outgoing students, one
for your incoming ones, each separating what the partner has **accepted** from what
**awaits their decision**, with the number of planned places as a marker and the
year's balance as a chip — "+2" when you send more than you receive. A menu narrows
the reading to a single agreement.

Three buttons — **All**, **Studies**, **Internships** — separate study exchanges from
internships: each view keeps only the students of that mobility form and hides empty
years; the planned-places marker only shows on **All**.

![A partner's exchange balance](../assets/screenshots/partenaire-balance.png)

*One column per year: outgoing and incoming face to face, the planned-places line, and each year's balance as a chip.*

**Students** lists the mobilities carried out with this partner, in both directions:
the student, the direction, the year, the period, the agreement, the status. The list
filters, sorts and exports, and each name opens the student's file.

**Use case.**
> Before renewing an agreement, the coordinator opens Balance: three years in a row
> at "+3". She reaches the negotiation table asking for more incoming places, the
> printed Students list in hand.

## Institution lookup (autocomplete)

**What it's for.** Speed up data entry by suggesting known institutions as you
type, to attach partners and agreements to the right, correctly-named institution.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** A field suggests the institutions matching your input;
autocomplete is built into the relevant forms.

**Use case.**
> Typing "sorbon" suggests "Sorbonne Université" with its identifiers.


## Partner student content

**What it's for.** Compose the practical information students see about a partner
(description and content blocks grouped by category), to give consistent guidance
approved by the office.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** An editor with a description field and the add, edit or delete of
content blocks grouped by sub-category. A bulk import can also load this content
from a file.

**Use case.**
> The office fills in the "Housing" and "Visa" blocks of a partner so they appear
> on its student page.


## Partner document library

**What it's for.** Finding, on a partner's file, the documents that concern it.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** Two cases:

- **The partner keeps its own library on AroundLink**: you read it, organised in its folders,
  without changing it. You only see what it addresses to its partners and their students; the
  eye shows a document without downloading it.
- **Otherwise**, you upload named documents there yourself — a name is used only once per
  partner — for your students.

**Use case.**
> Before nominating students, a coordinator opens a partner's library and finds its welcome
> guide, filed in the "Incoming" folder.


## Partner course catalogue

**What it's for.** Maintain the list of courses available at a partner for the
exchange, so students and the office know what can be studied there.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** You add courses via a form and delete them per partner; they are
listed by code.

Each course now declares **where and when it is taught**, and **to whom**:

- the **campuses** it is taught on — a campus page only shows its own;
- the **incoming periods** it is open to;
- the **incoming promotions** that can take it.

Two columns summarise this in the list: **Open to** — the promotions — and
**Available in** — the periods. The catalogue can then be filtered by period.

!!! warning "A label is incoming OR outgoing, never both"
    Your mobility periods and your custom academic levels now carry a **direction**.
    Everything that existed was switched to **outgoing**. A consequence worth knowing:
    **levels and periods only appear on your pages once your incoming labels are
    declared**. If a page looks empty on that side, that is where to look.

![A partner's course catalogue](../assets/screenshots/partenaire-cours.png)

*The course catalogue — here your own institution's. Each course says which campuses it is taught on and in which term. The "Open to" and "Available in" columns appear as well once you have declared your incoming labels.*

### Importing a catalogue instead of typing it

**What it's for.** A catalogue is typed course by course when it is new. But when you start
from learning agreements signed years ago, typing is not viable — and that is precisely
where the material most useful to your students sits.

**How it works.** **Settings ▸ Imports** (see [Importing a file](parametres.md#importing-a-file)), or the former page **Settings ▸ Integrations ▸ Import Courses**, in three steps: you
download the template, you upload your file to **preview every row** and fix errors inline,
then you confirm — only valid rows are written. Excel or CSV.

Each row needs the **course name** and **one way to name the partner**: your own internal
code, its domain, or its ROR id — checked in that order.

![The course import screen](../assets/screenshots/import-cours.png)

*The screen states what it requires before you even open the file: the mandatory columns, the eight columns it accepts, and the formats.*

!!! info "The template is deliberately tolerant"
    **Credits** and the **ISCED code** are **optional**: an agreement signed five years ago
    almost never carries them. Refusing those rows would mean throwing away most of the file
    for a value nobody will ever recover.

    However, **a row must carry at least one of the three identifiers** — otherwise it is
    refused: we would not know which partner it is about.

    A column the template does not list is simply ignored: you can keep your own notes in
    the file. But a **renamed** column is read as a missing one.

!!! tip "Re-importing updates, it does not duplicate"
    The same file passed a second time **updates** the courses instead of creating doubles.
    You can therefore fix your file and pass it again without any cleaning up.

!!! warning "A course without credits is not a zero-credit course"
    The screen shows a **dash**, not a zero, and the value stays empty rather than wrong.
    Such a course still travels through the learning agreement, the transcript and the
    totals — it blocks nothing there, it simply counts no credits.

**Use case.**
> The office records the 12 English-taught master's courses a partner offers to
> incoming students. For the 270 agreements of previous years, it imports the file: courses
> with no ISCED go through, rows with no identifier at all are flagged.


## Partner FAQ

**What it's for.** Gathering the questions your students always ask about a destination,
and their answers.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** What you see depends on the nature of the partner, on the same principle
as its factsheet, course catalogue and library:

- **The partner is itself an AroundLink client** — it publishes its own FAQ, which you read
  as written, marked "Provided by this partner". It updates when they change it; you have
  nothing to maintain.
- **The partner is not a client** — it broadcasts nothing, so the FAQ is yours. You write it
  about them, for your students, and **your institution alone sees it**.

Each question carries its category and the audience it addresses.

**Use case.**
> The same three questions came up every year about housing in Lisbon. The coordinator
> writes them once in the record's FAQ; their students now find them before writing in.

## Partner web & social links

**What it's for.** Record a partner's website and social networks, so students and
staff can reach its official channels.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** A form edits the website, Instagram, LinkedIn, Twitter and
Facebook, with a save confirmation and a clear flag when something is wrong.

**Use case.**
> The coordinator adds a partner's Instagram so it appears on the student page.


## Student-feedback moderation

**What it's for.** Review, accept (and publish) or refuse the feedback your students
leave about their host institution, controlling what future students see while
keeping a record of each decision.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** A view by status (pending / accepted / refused) with counters.
Accepting can publish the review (visible to students) or keep it hidden; refusing
hides it and records a reason. Each decision writes a history entry with the author.
Reviews appear in two places: on the partner's page, and in a dedicated tab on the
profile of the student who wrote them.

**What you see.** Only the reviews written by **your** students. A review written by
another institution's student — even about a partner you also track — is never shown
to you, whatever its status.

**Use case.**
> A coordinator reads a pending review, publishes the positive ones and refuses an
> inappropriate one with a reason.

## Preview as student

**What it's for.** See exactly what an outgoing student sees of a partner — places,
requirements, links, documents, gallery, map, reviews — to check the page before they rely
on it.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** On the partner's page, the **Partner actions** menu ("…") offers
**Preview as student**. A read-only panel opens with the page as the student reads it —
without the favourite heart. Place counts only appear if you have chosen to show them to
your students.

Your own public page can be previewed the same way from **My Institution**.

**Use case.**
> Before a campaign opens, the coordinator previews a partner to confirm how places and
> requirements are shown.


## Activate, deactivate, hide or merge a partner

**What it's for.** Setting aside a partner you no longer work with, hiding it from your
students, or merging two records that designate the same institution — without losing the
history of past mobilities.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**Active or inactive.** Each partner has a status:

- **Active** — a partner you work with;
- **Inactive** — it stays in your list, you open it, edit it and write to it as before, but
  **your students no longer see it**: it leaves **Find your exchange**, campaigns and wishes.
  Its agreements stay on record and read *Inactive (partner inactive)*; nothing is deleted.

The status partly sets itself:

- an institution added **without an agreement** arrives **Inactive** — through creation,
  import or the Atlas;
- **creating an agreement** with it makes it **Active**, and a notification tells you.

An agreement that ends does not deactivate the partner: that is your call. Deactivating a
partner that still has running agreements or students on mobility shows a warning
(**Deactivate anyway**), without blocking.

**The actions**, from the record's **Partner actions** menu or in bulk on the list:

| Action | What it does |
|---|---|
| **Hide from students** | the partner leaves **Find your exchange** and wishes, but stays active. **Make visible** undoes it. No effect on an inactive partner, which your students never see anyway |
| **Deactivate** | it becomes **Inactive**: see above. An inactive partner carries an **Activate** button next to the menu |
| **Merge duplicate** | its contacts, internal code and tags move to the record you keep. **Agreements and mobilities are not moved**: the duplicate is deleted if it has none, deactivated otherwise, and the message says so |
| **Delete** | for a partner added by mistake: only a partner **with no agreement and no mobility** can be deleted. It goes to the **Trash** of the Institutions page, where it can be restored. Otherwise, the screen offers **Deactivate instead** |

Your students' favourites follow the same rule: an inactive or hidden partner leaves their
list, and comes back if you make it visible again.

Your own campus can be neither hidden, deactivated, merged nor deleted.

**Use case.**
> A partner was created twice. The coordinator opens the right record, chooses **Merge
> duplicate** and picks the duplicate: its two contacts move to the right record, and the
> duplicate, with no agreement, is deleted.


## Import partner institutions

**What it's for.** Load or refresh your partners in bulk from a file, without retyping what
AroundLink already knows about them.

**Who it's for.** <span class="al-audience">IRO manager / admin</span>

**How it works.** **Settings ▸ Imports** (see [Importing a file](parametres.md#importing-a-file)), or the former page **Settings ▸ Integrations ▸ Import Institution**, in three steps:

1. **Download template**, then fill it in. Only the **SCHAC** column (the institution's
   domain) is required: it identifies the institution. Name, country, city and identifiers
   come from the ROR world registry. Optional columns: postal address, email, website,
   accreditations, internal code, tags, student filters.
2. **Upload a file** — .xlsx, .xls or .csv, at most 5 MB and 20,000 rows on this page (10,000 rows through Settings ▸ Imports). A preview shows
   each row — new, or an update of an existing partner — with its errors, which you fix in
   the preview itself.
3. **Import N valid rows**. A row in error does not hold up the others.

An empty cell never clears existing data. Personal mail domains (gmail…) are refused, as is
an unknown tag or accreditation. Running the import again is safe.

**Use case.**
> The office loads 300 partners with only their domain and internal code: the preview
> announces 280 new and 20 updates, two rows to fix, then the import runs.


