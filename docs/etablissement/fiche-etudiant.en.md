---
questions:
  - Where do I see a student's whole file?
  - A student leaves twice in one year — how do I handle it?
  - How do I add a new school year to a file?
---
# A student's record

Outgoing or incoming, every student has a fiche gathering their whole file: identity,
documents, learning agreement, transcript, mobility tracking. You reach it from the list of
[outgoing](etudiants.md) or [incoming](etudiants-entrants.md) students.

## A student's file

**What it's for.** Bringing together everything about one student: their identity,
their documents, their learning agreement, their transcript, their grant and their
reviews.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** Click a row to open the file. Tabs separate the main parts of the
record. The *Overview* tab gathers their identity, contact details, academic
information, their GPA and their cohort ranking where those have been imported.

![Student file, Overview tab](../assets/screenshots/etudiant-vue-ensemble.png)

*A student's overview: identification, identity, contacts and academic information.*

**Use case.**
> Before confirming a nomination, the coordinator opens the file to check the
> student's language level and GPA.

### One file, one school year at a time

**What it's for.** Following a student over several years — a gap year, a repeated
year, two mobilities two years apart — without duplicating their file or mixing
the years.

**How it works.** Under the tabs, the **School year** selector says which year you
are reading; the most recent is marked *latest*. The whole screen follows the chosen
year: level, cohort, mobilities, documents, learning agreement, transcript.
**Add school year** opens a new year: it starts from the latest level and cohort,
which you then adjust — past years stay as they are.

From two years on, the overview shows the **School years** table: each row carries
the year, the level and that year's mobilities, with a link to switch. In the
students list, the **Year** column filters on several years; while that filter is
set, opening a row opens the file on the row's year.

![A student file's school year selector](../assets/screenshots/etudiant-annees.png)

*The School years table of a file over two years: the year being read is marked "Viewing", the other carries its mobility and is one click away.*

**Use case.**
> A student who left for one semester during her bachelor leaves again in her
> master. The office adds the current year in one click: the bachelor mobility
> stays readable in its year, and the new application starts on a clean profile.

### Several mobilities in the same year

**What it's for.** A student leaving in autumn to one partner and in spring to
another keeps **one single file** — each mobility has its dates, its learning
agreement, its transcript and its documents.

**How it works.** As soon as a student has two accepted mobilities in the same
year, a **Mobility** row appears under the tabs: each button carries the host
institution and the period. The choice follows from page to page. The documents
tied to the stay — certificates, transcript, housing, travel, insurance, visa —
belong to the selected mobility; everything else in the file is shared. On the
student side, the same selector follows them across their space: their learning
agreement, their transcript and the host university's deadlines follow the
displayed mobility.

To create the second mobility, the **Nominate** window offers a **Period**
field: keep "Student's usual period", or pick the other semester.

![A student file's mobility selector](../assets/screenshots/etudiant-multi-mobilite.png)

*Two mobilities in the same year: the Mobility row switches the file from one to the other, documents included.*

**Use case.**
> A student spends his autumn in Riga and his spring in Seville. Two learning
> agreements, two transcripts, two sets of documents — and still one file, one
> identity, one history.

### The Mobility tab

**What it's for.** Answering, when you open a file, the question you actually ask:
**where does this student stand, and do I have anything to do?**

**How it works.** The Mobility tab carries **one block per mobility** — a student who
left twice has two files, each with its dates and its progress. You read the phase, the
tasks sorted by phase, and the dated timeline of the stay. It is the same screen as
[mobility tracking](suivi-mobilites.md), seen at the scale of one student.

### Email exchanges

**What it's for.** Reading, on the fiche, what has been written to the student, without
leaving their file.

**How it works.** An **Emails** tab matches filed messages to the student's addresses —
the school one and the personal one. The list is **read-only**: a message is managed from
the fiche of the contact that carries it. See [Emails & connectors](emails.md).

In the grids, a **Last contact** column gives the date of the latest exchange, and a
student's name always leads to their fiche.

### Removing a language test

**How it works.** A **cross** lets the coordinator remove a language test from a student's
fiche — a document uploaded by mistake, an expired certificate. It is one of the actions
the coordinator can take **on the student's behalf** when they cannot manage.

## Student profile completion

**What it's for.** Seeing at a glance which students have not finished filling in their
profile, and reminding them without keeping a list.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** Completion is measured on the **nine pieces of information only the
student can give about themselves**: date, place and country of birth, nationality, gender,
personal email, phone number, emergency number and profile photo.

What you fill in yourself — first name, last name, student number, institutional email,
level — does not count: a student should not be measured on someone else's work.

You find this measure in the **Profile** column of your student list, which sorts and
filters like the others. The student sees a gauge on their profile and a window offering to
complete what is missing, field by field.

Once the list is filtered on incomplete profiles, the reminder goes out from the selection
bar, like any other reminder.

**Use case.**
> Three weeks before departures, the coordinator sorts their list on the Profile column,
> selects the twenty-two students below 100%, and sends a reminder. Each one receives the
> list of their own missing fields.

!!! note "Gender left unanswered"
    "Not answered" is the record's default value, not an answer: the gauge does not count
    it. A student who would rather not answer picks "Prefer not to say", which does count as
    an answer — otherwise they would stay below 100% forever.

## A student's documents

**What it's for.** Seeing at a glance what the student has provided, what is still
missing, and acting on each item.

**Who it's for.** <span class="al-audience">IRO manager / coordinator</span>

**How it works.** The *Documents* tab lists every item your institution asks for,
grouped by family — identity and administrative, academic, financial. Each card
shows whether the item is provided, validated or still expected, and whether it is
required or optional.

Students upload their own documents; you view them, download them, then approve or
refuse them. You can also upload an item on their behalf — a score received
directly from the test centre, for instance — in which case it is recorded as
validated, and the file keeps track of who uploaded it.

![Student file, Documents tab](../assets/screenshots/etudiant-documents.png)

*A student's documents, by family, with their status and the language scores recorded.*

**Use case.**
> The coordinator receives a student's language certificate by post, uploads it to
> her file themselves, and the item immediately shows as validated.

!!! note "Approving in batches"
    To handle everything your students have submitted in one place, go through
    [validations](validations.md) rather than file by file.

## Learning Agreement (OLA)

**What it's for.** The learning agreement describes the programme of courses a student
will follow abroad. It is a **three-party** document: it is signed by the student, by the
sending institution and by the receiving one — and each of the three can read it.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** The agreement moves from one signature to the next, and its status says
where it stands:

| Status | What has happened |
|---|---|
| **Draft** | the student is putting their programme together |
| **Selected by student** | the student has chosen their courses and signed |
| **Pending sending school validation** | waiting for the sending institution's signature |
| **Pending receiving school validation** | waiting for the receiving institution's |
| **Validated** | all three have signed: the agreement is binding |

The receiving institution can also **refuse** it. You can ask for a change — the agreement
goes back to the student with your comment —, or make it yourself: see below. For an EWP
agreement, validation follows the European network's circuit.

**Use case.**
> The coordinator reviews Marie's learning agreement (3 courses, 18 ECTS), asks her to swap
> one course, then signs on behalf of the sending institution; as soon as the partner signs
> in turn, the agreement becomes "Validated".

### The coordinator corrects, instead of only judging

**What it does.** A contract refused over a comma meant a full round trip: comment, wait,
new submission, new review. When the correction is obvious, it may as well be made.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** A **pencil** on the OLA tab opens the correction. The coordinator can:

- correct the contract's **period** and **language**;
- **correct the course list**, drawing from the partner's catalogue;
- **add a free course**, when the course is not in the catalogue.

The OLA tab now opens the contract directly, instead of asking for one more click.

!!! warning "A student who had signed is told"
    If the contract already carried their signature, they are told they must
    **resubmit**: a signature only covers the text signed. The contract does not become
    validated behind their back.

!!! info "On an EWP agreement, the amendment stays closed"
    For a contract travelling on the European network, correction by the coordinator is not
    open: the network imposes its own amendment circuit, and two paths for the same change
    would produce two versions of the contract.

### The documents of an incoming student hosted on a campus

**How it works.** When you host a student on one of your campuses, their documents —
learning agreement and transcript — carry **"School — Campus"** rather than the
institution's name alone. The student and their home school therefore know where the stay
actually took place.

## PDF generation: OLA & transcript of records

**What it does.** Produces the official PDF of the learning agreement or the transcript
of records from the institution's document template (letterhead, layout), with the
student's course table inserted automatically. The office gets a document ready to file,
in the institution's colours.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** From the OLA list, the coordinator downloads the PDF of the learning
agreement or the transcript of records. The agreement can be downloaded at any time — as a
draft until all three signatures are in — once a template is configured; the transcript once
the transcript itself is validated. The system fills the
template with the courses (and the grades, for the transcript).

**Use case.**
> Once all three signatures are in, the coordinator downloads the Learning Agreement as a PDF, on
> the institution's letterhead, for the student's file.

## Transcript of Records (ToR)

**What it does.** Manages the incoming student's transcript that the host institution
The host institution validates nothing in AroundLink: the student enters their grades and
uploads the host's official transcript; you review, then validate or request corrections.

**Who it's for.** <span class="al-audience">RI manager / coordinator (validation) ; student (entry)</span>

**How it works.** The student enters each grade according to the chosen grading system
and uploads the official transcript. The coordinator opens the transcript in a window
showing the history and the uploaded document, then validates — the transcript becomes
downloadable — or sends the file back to the student for correction.

**Use case.**
> An incoming student uploads their official transcript and enters their grades; the
> coordinator checks, validates, and the transcript of records is ready to be sent to
> the home university.
