---
questions:
  - How do I import my students?
  - How do I add a colleague and give them a role?
  - Where do I set the mobility periods?
  - Where do I set the nomination reminder delay?
---
# Settings & team

**Settings** bring together your institution's administrative configuration: its
structure (campuses, organizational units, academic levels), team and permissions
management, the user directory, personalised working views, and the connection to
external systems. It is the control centre of the international relations office.

**Finding your way around.** The main families — Account, Institution, Documents,
Workflows, Integrations, Imports, Connectors, EWP, History — form the tab bar at the
top. Inside a family, sub-sections are picked in a **left side pane** that stays
visible while you work; the breadcrumb always says where you are, and every screen's
address can be shared as is.

## Campuses

**What it's for.** Declare your institution's campuses (name, city, country, one
main campus), to attach students to a campus and reflect your real structure.

**Who it's for.** <span class="al-audience">RI manager / admin</span>

**How it works.** A management screen (Settings ▸ Institution) lists the campuses
with the number of students attached to each. Deletion is blocked while students
are still attached, to prevent any loss of link.

**Each campus carries its own postal address and email.** The same form is used
everywhere — here, in My Institution and on a partner's page: name, address, city,
country, email, main campus. A campus with no address or email of its own shows the main
campus's, greyed. An institution's address and email are therefore kept on its main campus.

Three columns count each campus's students: **Total students**, **Incoming** and **Outgoing**.
While some of your students have no campus, a panel lists them: tick them and pick the campus
to attach them to (**Attach to**). Nothing is attached automatically; the panel disappears once
everyone has a campus.

![The campuses screen](../assets/screenshots/parametres-campus.png)

*Your physical sites, with the number of students attached to each.*

**Use case.**
> A multi-site school declares its Paris and Lyon campuses, then assigns students
> to each.


## Organizational units (OUnits)

**What it's for.** Maintain your institution's EWP organizational units (faculties,
departments), so Erasmus (EWP) data exchange references the correct
sub-structures.

**Who it's for.** <span class="al-audience">RI manager / admin</span>

**How it works.** A management screen lists the units, each with a name, an
optional description and an identifier. It works like the campuses screen.

**Use case.**
> The office declares the "Faculty of Engineering" as a unit with its EWP
> identifier.


## Custom academic levels

**What it's for.** Name your academic levels with your own vocabulary (for example
"Aéro 4", "M1 Ingé") while keeping a standard mapping (EQF) behind the scenes — so
dropdowns are familiar to your team and EWP exchange stays standards-compliant.

**Who it's for.** <span class="al-audience">RI manager / admin</span>

**How it works.** A management screen (Settings ▸ Institution) lets you create,
edit and delete your level labels, each mapped to an EQF level. Each row shows how
many places or agreements use that level. Duplicate labels are rejected.

![Custom academic levels](../assets/screenshots/parametres-niveaux.png)

*Your own level labels, each mapped to a European level and carrying its direction, with how many students, institutions and places depend on them.*

**Use case.**
> An engineering school defines "Aéro 4" mapped to EQF 7, to filter campaigns and
> agreements by its real level names.


## Mobility paths

**What it's for.** Building, under **Settings ▸ Workflows**, the list of what a student
has to do during a mobility — for the students you send as well as the ones you host.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** This is the workshop: you build a path here, duplicate it, archive it.
Plugging it in happens elsewhere — on a campaign or on a welcome session. Everything is
detailed on the [Mobility paths](parcours.md) page, and a **guide** sits next to the
workshop in the tool.

The **student follow-up** of a path is no longer read here: it lives where you track
mobilities — a campaign's **Mobility** tab for outgoing students, **Incoming ▸ Mobility**
for incoming ones. On those boards, the path's name leads back to its editor; an old
follow-up link opens the path's editor directly.

## Connectors: email, calendar, API

**What it's for.** Bringing together in one place the three ways of linking AroundLink to
what you already use.

**Who it's for.** <span class="al-audience">the whole mobility team, and your IT for the API</span>

**How it works.** **Settings ▸ Connectors** carries three sections:

| Connection | What it does |
|---|---|
| **Email** | the Outlook add-in files your exchanges on the contact's fiche — see [Emails & connectors](emails.md) |
| **Calendar** | your [agenda](agenda.md) read from Outlook, Google Calendar or Apple Calendar, read-only |
| **API** | your own systems read and write AroundLink data |

The **API** section offers two kinds of keys:

| Key | Who owns it | Its rights |
|---|---|---|
| **Integration key** | the institution; it has a name ("Student information system") and survives the departure of whoever created it | those of the role chosen when it is created, nothing more |
| **Personal key** | you alone; regenerating it leaves a colleague's working | all of yours |

For a system that runs on its own, use an **integration key** and give its role just what
the integration needs. A key is shown only once: copy it straight away. The date of last
use, on each row, tells you whether the integration is still running.

The technical detail for your IT department — authentication, examples, errors, limits — is in [API & integrations (IT)](../api/index.md).

!!! warning "A key is a sensitive credential"
    Never share it publicly. If it may have been exposed, replace it: the old one stops
    working at once.

**Use case.**
> The school's IT team creates a "Student information system" integration key with a role
> limited to outgoing students. When the developer who set it up leaves the institution,
> their account is deleted: the integration keeps running.


## Importing a file

**What it's for.** Loading your data from a spreadsheet, seeing what will happen before
anything is written.

**Who it's for.** <span class="al-audience">RI manager / admin</span>

**How it works.** **Settings ▸ Imports**, or a list's **Import / Export** button. Four steps:

1. **File** — what you are importing (students, ranking, grant beneficiaries, institutions,
   contacts, the four agreement families, student content, FAQ, links, courses, campuses),
   then your file: xlsx, xls or csv, 10,000 rows at most. **Download a template** gives the
   template. A row whose key already exists updates the record; otherwise it creates it.
2. **Match your columns** — each column of your file against the AroundLink field; required
   fields are marked.
3. **Review before importing** — each row: ready, in error or to decide. Cells can be fixed
   on the spot. An unknown value is **never created without your say-so**. For a duplicate,
   you choose to fill empty fields only, to replace, or to create a new record. When the
   faulty value names something of yours — a partner, a campus, a level, a period, a tag —
   the screen offers to **pick the right record from your own list**, with a search; if the
   same value appears on several rows, one checkbox fixes them all at once, and you can
   always type another value instead.
4. **Import N rows**. Above 500 rows, the import runs in the background: a notification and
   an email tell you when it ends.

![The first step of an import](../assets/screenshots/parametres-import.png)

*Settings ▸ Imports: pick what you import, drop the file, and the four steps follow at the top.*

The **History** tab lists your imports. **Undo import** removes what an import created and
restores what it changed — except what someone has changed since, and unless it touched
students already engaged in a mobility.

The former import pages of **Settings ▸ Integrations** remain available.

**Use case.**
> The office loads 2,000 students. The preview flags 12 unknown cohorts: it creates them in
> one click, fixes three emails, starts the import and closes the tab; the closing email
> arrives ten minutes later.


## Protected deletions

**What it's for.** Stop you from deleting a setting still in use somewhere, and
tell you exactly where it is used.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** Your campuses, periods, study levels, document types and tags
each show a usage counter. As long as it is not at zero, deletion is refused and
the detail tells you what depends on it — an agreement, a campaign, a student
file.

You remain free to rename an item at any time: the change carries everywhere it
appears, breaking nothing.

**Use case.**
> The coordinator wants to delete a period that is no longer needed; the counter
> shows it is still used by three agreements, which they adjust before retrying.

## Tags

**What it's for.** Create your own labels to organise your students and partner
institutions by your own criteria — a cohort, a programme, a group of
destinations, a point to watch.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** Each tag carries a name and a colour, and applies to one of
three scopes:

- **General** — offered on both students and partners
- **Student** — offered on students only
- **Institution** — offered on partners only, and usable as a campaign filter

Once your tags exist, you apply them from the student or partner lists. Select
several rows to add or remove tags across the whole selection at once.

![The tags screen](../assets/screenshots/parametres-tags.png)

*Your tags, their scope and colour, with how many institutions and students each is applied to.*

**Use case.**
> The coordinator creates a "Double degree exchange" tag scoped to Institution,
> applies it to the twelve partners concerned, then uses it to narrow the
> destinations of a campaign.

!!! warning "Scope and campaign filters"
    A tag whose scope changes after it has been used in a campaign stops being
    taken into account there. Check your running campaigns before changing the
    scope of an existing tag.

## Student filters

**What it's for.** Describe your students with your own criteria — and, when you
choose to, make those criteria visible to your students as they search for a
destination.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** A student filter carries a name and a colour, and applies to
students or to institutions. You set it from a student's record, right beside
their tags, and you find it again as a column in your lists: it sorts and filters
like its neighbours.

The difference with a tag fits in one sentence: **a tag stays with you, a student
filter shows**. Tick "Visible to students" and the value appears in "Find your
exchange", where your students pick it like a country or a language. "Match my
profile" then pre-selects the values a student already carries.

![Student filters](../assets/screenshots/parametres-filtres-etudiants.png)

*Your filters, their colour, and how many institutions and students each is applied to.*

**Use case.**
> The coordinator creates the "Double degree" filter, applies it to the students
> concerned and makes it visible. A student carrying it opens their destination
> search: the filter is already ticked, and they only see the destinations that
> concern them.

### Tag or student filter?

The two objects look alike — a name, a colour, applied to records — and that is exactly why
they get confused. Yet they answer opposite questions.

| | Tag | Student filter |
|---|---|---|
| **Who sees the value** | Your institution, and nobody else | Your students too, as soon as you tick "Visible to students" |
| **What it is for** | Organising your work | Helping the student recognise themselves and choose |
| **Where it appears** | Your lists, your campaign filters | Your lists **and** the student's destination search |
| **"Match my profile"** | No effect | Pre-selects the values the student carries |
| **Possible scopes** | General, Student, Institution | Students, Institutions |

![Applying student filters to a selection](../assets/screenshots/partenaires-filtres-etudiants.png)

*Student filters applied to a selection of institutions — these are what your students will find in their search.*

![Applying tags to the same selection](../assets/screenshots/partenaires-tags.png)

*Tags, in the same place and on the same selection — but these never leave your institution.*

The deciding question is a single one: **who needs to see this value?**

An internal point to watch, a note for the team, an administrative follow-up, something that
belongs to you alone: that is a **tag**. A characteristic the student recognises as their own
and will pick a destination on: that is a **student filter**.

!!! note "The word \"tag\" never appears on this screen"
    That is deliberate. Mixing the two vocabularies is exactly what leads to putting internal
    information where students will read it.

## Saved views

**What it's for.** Getting back a table layout — columns, filters, sort — in one click,
without rebuilding it.

**How it works.** See [Your lists](listes.md#saving-a-view): views are shared with your team,
and the bookmark says whether the screen still matches the view.


## Team & invitations

**What it's for.** Manage your office's members: prepare their accounts ahead of
time, then open access at the right moment. Ideal for a grouped start on launch
day.

**Who it's for.** <span class="al-audience">admin</span>

**How it works.** You create the team's accounts in a "pending" state, with no
email sent. When ready, you open access individually or for all pending accounts
at once: each member then receives their invitation. Sends are error-tolerant — a
single failure does not interrupt the whole batch.

**Use case.**
> During setup, the admin prepares 8 accounts (pending), then clicks "Send all
> access" on launch day.


## What your students see

**What it's for.** Setting two sensitive pieces of information your students see — or do
not — without changing anything for your team.

**Who it's for.** <span class="al-audience">admin</span>

**How it works.** Two switches, independent of each other.

**Ranking.** By default a student sees their rank within their promotion on their own
profile. You can hide it from them: you and your team still see it, they do not.

**Number of places.** By default your students see how many places you open on each partner
and period. You can show only that a place is available, without the number.

![Student view settings](../assets/screenshots/parametres-vue-etudiante.png)

*The two switches, each with the sentence saying what the student will see.*

**Use case.**
> The institution would rather the ranking did not circulate among students before the
> committee meets. The admin hides it for the duration of the campaign and restores it
> afterwards — the coordinators saw it throughout.

## Roles & permissions

**What it's for.** Defining who can do what, and **to whom** — fitting access to your
organisation rather than to an imposed split.

**Who it's for.** <span class="al-audience">admin</span>

**How it works.** A role is built in two steps.

**First its perimeter**, meaning what it covers. Four questions, in this order: the
**business domains** concerned, the **direction** (outgoing only, incoming only, or both),
the **campuses**, the **promotions**. The lists offered are your own settings, never a
generic list. Ticking nothing on campuses or promotions means "all of them".

The domain comes first because it prunes what follows: setting rights and then finding half
of them gone would be work thrown away.

**Then its rights**, line by line, with four levels:

| Level | What it allows |
|---|---|
| **None** | Nothing. Set on a category, it closes everything inside it. |
| **View** | Consult and search. No change leaves the tool. |
| **Prepare** | Create, edit, upload — the file moves forward, inside. |
| **Decide** | Validate, refuse, send, delete, export — it leaves the tool. |

The useful boundary is this one: **"Prepare" moves a file forward inside your walls,
"Decide" sends it out**. The four levels sit side by side on each line, with no dropdown:
seeing the neighbouring value is part of the information.

![The level picker](../assets/screenshots/parametres-role-niveaux.png)

*One line of rights: the four levels aligned, the one in force in colour, and the arrow that hands the line back to what it inherits.*

![A role's perimeter](../assets/screenshots/parametres-role-perimetre.png)

*The perimeter step: business domains, direction, campuses and promotions. Ticking nothing on campuses or promotions covers them all.*

![The rights tree](../assets/screenshots/parametres-roles.png)

*The full tree: each section of the application, and under it the actions a role can carry.*

**Comparing two roles.** A button shows the same tree with one column per role. That is how
you answer "who can actually approve a grant?" without opening roles one by one — and how
you find out in time that nobody can, because everyone assumed someone else did.

![Comparing roles](../assets/screenshots/parametres-roles-comparaison.png)

*The same tree, one column per role: you read at a glance who decides, who prepares and who sees nothing.*

**What the perimeter covers.** A role limited to campuses, cohorts, a direction or business
domains only sees its students **everywhere**: lists, files, learning agreements, documents,
campaigns and nominations, incoming welcome, reminders, communications, grants, exports. It
can only act on them; a direct link to a student outside the perimeter is refused. A student
with no campus is not visible to a role limited to certain campuses.

**Every level counts.** **View** allows no change, **Prepare** does not allow deciding or
deleting: every action checks the role's level.

**A safety net.** You cannot remove your institution's last administrator, and every team
account has a role: an invitation without a role is refused.

**What others see.** When a right is missing, the screen says so instead of pretending: a
banner announces read-only mode, and a note explains that a student is outside your
perimeter.

**Use case.**
> The manager creates an "Incoming officer" role: perimeter limited to incoming students and
> the Lyon campus, "Decide" on documents, "View" on agreements, "None" on grants.

## My permissions

**What it's for.** Seeing for yourself what you are allowed to do, and to whom.

**Who it's for.** <span class="al-audience">any team member</span>

**How it works.** The screen states your rights in plain words and recalls your perimeter.

It is behind no permission of its own, and that is deliberate: the more restricted a role,
the more the person needs to understand why a screen is closed to them. Without it, every
restriction looks like a breakdown, and someone else has to go and read their configuration
for them.

![My permissions](../assets/screenshots/parametres-mes-permissions.png)

*Your rights stated as sentences — whose files you see, and what you can do in each section.*

## A contact's record

**What it's for.** Bringing together on one screen everything you know about a contact,
whether they are a person in your directory, a member of your team, or both.

**Who it's for.** <span class="al-audience">RI manager / coordinator</span>

**How it works.** A directory contact and a login account used to be two separate records
with no link between them. It is now **one contact, one page**: your contact grids and your
team list lead to the same place, and you see both their details and the state of their
access.

## User directory

**What it's for.** A read-only overview of all the users linked to your institution
— students, team members and invited partner users — filterable by type, status
and free-text search.

**Who it's for.** <span class="al-audience">RI manager / admin</span>

**How it works.** A page gathers all the organisation's users and lets you filter
them by category, status or name/email.

**Use case.**
> The admin searches a user by email to check their status and category.

