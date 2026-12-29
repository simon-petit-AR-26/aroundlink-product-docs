---
questions:
  - Why doesn't it work?
  - Why is this button greyed out?
  - My student can't see their campaign — why?
  - The transfer won't go out — why?
---
# When something will not go through

The situations you actually meet, with their cause and what to do. Almost all of them have
the same origin: **a condition set upstream is not met**, and the screen refuses rather than
guesses.

## On the student's side

### "I see no campaign"

Three possible causes, in order of frequency.

**The campaign is still a draft.** A student sees a **Ready**, **Opened** or **Finished**
campaign — never a **Draft**. Only **Opened** accepts wishes.

**The student is not in the pool.** The campaign's criteria — level, school year, level
label, campus, tags, filters — do not retain them, or they already have a placement. Open
the campaign and look at the list of participants: if they are not there, add them by hand.

**The student has no profile.** With no file, they exist for no campaign.

### "I cannot submit my wishes"

You set a **minimum number of wishes** and they have not reached it: their list does not
save. The minimum blocks just as the maximum does. The message they get also says what is
missing for a destination — a language score, a document.

### "I find no destination"

The student only sees destinations where a place is **planned for them**: their row of the
matrix — year, level, level label, term. Check the place matrix before looking elsewhere.

Also left out: hidden or inactive partners, their own campus, and partners whose **student
filters** do not meet theirs — when both the student and the partner carry filters, they
must share at least one.

### "I no longer see my ranking"

That is deliberate, if your institution hid the ranking from students. The setting is in
[What your students see](etablissement/parametres.md#what-your-students-see) — you and your team still see it.

### "One of my steps has turned red again"

The office **sent it back for correction**. It moves back to the top of the list, marked
**To correct**, with the reason the office wrote in a red box. Correct what is asked and
**upload it again in the same place**: the reason disappears. The steps that depended on
that one stay closed until it is validated, even if an older version of the same piece had
already been accepted.

### "I did not get my access"

An access opened is not an access received. Look at the access state column on your student
list: it says whether it left and when. And the **Connected** column says whether they have
signed in — these are two different questions.

## On the campaign side

### "The matching round refuses to start"

The report **names** the students standing in the way, and why. Three reasons prevent the
start:

| Message | What to do |
|---|---|
| **no student record** | There is nothing to place. |
| **no level track** | Attach them to a level label (*Custom level*). If your institution uses none, create one per level. |
| **no imported class rank** | Import the ranking before re-running. The round does not produce one. |

An **incomplete file** does not prevent the start. If the campaign is set to **Block the
assignment until everything is in hand**, the student is set aside and named in the report;
with **Show it, assign anyway (recommended)**, they are placed and flagged. Students who
answered "I do not wish to go" never block.

!!! tip "The round is not a one-shot"
    Fix what blocks and run it again, as often as needed.

### "I cannot delete this campaign"

Only a **draft** campaign can be deleted. An open campaign already carries wishes.

### "I cannot reopen this campaign"

Only a **finished** campaign can be reopened. Reopened after its closing time, it **stays
open** until you close it: the automatic closing does not close it again.

### "My campaign closed by itself"

Its closing time has passed: the campaign closes at the minute you set, wishes are frozen and
you receive the summary. Reopen it if that was premature.

### "My place counters disagree with my export"

Place counters cover **outgoing** mobilities — the ones you send. Places your partners open
at home do not inflate your totals; the agreement shows them separately, in an incoming
gauge.

## On the partner side

### "I cannot remind this partner"

One reminder per twenty-four hours. The button greys out afterwards, and its tooltip gives
the date of the last reminder.

### "I cannot nominate this student on this agreement"

Two causes. **Nobody to send it to at this partner**: "No contact for this partner". The
nomination looks, in order, for its main contact, the agreement's signatory, the agreement's
contact, then a coordinator of the partner already on AroundLink; if none has an email
address, nothing is sent and the student stays placed. Add a contact on their record. **The student is already nominated**: only
a placement not yet nominated can be nominated. To start again, withdraw the nomination, then
place them again.

### "This partner does not appear in my campaign"

The destination pool does not retain it: check the campaign's agreement types, periods,
level, school year, mobility type and institution filters, and that the agreement is
active. Check too that it is not inactive or hidden.

### "I cannot refuse this nomination"

A refusal asks for a reason. It will be passed on to the institution that nominated the
student to you.

## On access and permissions

### "This screen is read-only"

Your role gives you the **View** level on this section. A banner says so at the top of the
screen. Your [My permissions](etablissement/parametres.md#my-permissions) screen tells you exactly what you
can do, and to whom.

### "This student is outside my perimeter"

Your role is limited to a business domain, a direction, a campus or cohorts that do not cover
them. This is not a breakdown: it is the perimeter your administrator defined.

### "Part of my selection was not processed"

Your action covered rows outside your perimeter. They are set aside, and the screen says how
many.

### "I cannot sign in with my institution account"

Single sign-on verifies **who you are**; it does not decide that you are allowed in. Your
account must already exist in AroundLink. See
[The common case: everyone links their own account](plateforme/sso-microsoft.md#the-common-case-everyone-links-their-own-account).

## On documents

### "I cannot save this language score"

A score always needs supporting evidence. When the student enters it themselves, the test
date is required too.

### "I am asked for a reason to change the learning agreement"

Any component added or removed after validation asks for a justification. That is a
requirement of the agreement, not a setting.

### "I get a message from someone who is not in my contacts"

The message is not lost: it waits, for twelve months at most. There are two ways to attach it.

From your mailbox, the **Outlook pane** creates the contact without leaving the message:
first name, last name, and the institution it suggests from the address domain. From the
tool, the [Contacts](etablissement/contacts.md#the-people-who-wrote-to-you) page lists them
all and you handle them in one go.

Either way, the messages already exchanged join the file as soon as it exists.

If the pane refuses the address, it belongs to **a colleague at your own institution**:
making them a partner contact would blur the history of the relationship.

### "My incoming student's acceptance letter won't go out"

It is **waiting for an empty field**. Open their record, **Documents ▸ Issued** tab: the
banner names the fields holding it back — often the date of birth, the period or the
mobility dates, which the student fills in themselves. As soon as they are filled in, **the
letter leaves on its own**, with nobody clicking again. A letter with blanks would be no use
for a visa or for housing, hence the wait. A missing logo or signature, on the other hand,
never holds a document back.

Worth noting: only nominations accepted **from 24 December 2026 onwards** are concerned. An
older acceptance with no letter means an institution that did not issue them, not a letter
on hold.

### "I cannot open this incoming student's access"

The access opens once **the nomination is accepted at your institution**. A nomination still
waiting for your answer does not give one: accept it first. Check too that the student is
**within your perimeter** — a role limited to one campus only opens accesses for its own
campus.

## On the grant side

### "The transfer won't go out"

Four causes, in this order, and the screen always says which one.

**No validated RIB.** The most frequent one. The student typed their IBAN, but nobody has
compared the number with the document yet: the file reads **RIB to check**, and the
transfer row, **RIB not validated**. Open the file, compare the IBAN with the uploaded RIB,
and validate.

**No IBAN at all**, or **an IBAN whose check digits fail** — *IBAN missing*, *IBAN
invalid*. The student must type it, or correct it: you do not type it for them.

**A piece is missing.** The instalment's tile lists what releases it, with an empty circle
in front of whatever has not arrived. If you want to pay anyway, **Pay anyway (override)**
allows it against a written reason — which stays on screen afterwards, with your name.

**The stay is not over.** A balance is never payable before the mobility's planned end
date, even with every piece in: the tile reads **After the stay**.

### "I cannot approve this payment request"

You either prepared it or sent it. Neither can approve it: a second pair of eyes is
required. That is deliberate — it protects the school as much as it protects you.

### "I cannot see the bank details in full"

The IBAN stays masked for everyone; **Reveal** uncovers it for a minute, and the viewing is
recorded with your name and the time. If the button does not appear, your role does not
carry the **Bank details** function.

### "This student is not in my file for the Agency"

The **Declare to the Agency** page says so, at the top: *to complete first*. Each missing
detail there is a named task — birth date, nationality, Erasmus+ months already done, means
of transport — with the field to answer it right there.

Two cases are not yours: a file **neither awarded nor cancelled** never goes in, and the
identifiers only the Erasmus registry assigns to institutions are flagged **"AroundLink
completes this. Nothing to do on your side."**

### "The grant amount changed on its own"

It was **recalculated**: a corrected departure or return date changes the funded duration,
so the amount. The file says so at the top, with the old amount, the new one and the scale
detail. If the new amount falls below what was already paid, the gap shows as an
**overpayment** — to recover from the student; the tool takes nothing back on its own.

### "The student says they never received the transfer"

After each recorded payment, the student answers the question in their space. A "no" comes
back in **Payments ▸ Reported by students** and in your programme's **Student says**
column. Nine times out of ten it is the bank details: reopen the RIB before calling the
bank.
