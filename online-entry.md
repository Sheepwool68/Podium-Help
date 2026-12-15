# Online entry

On the website: inside the event, the `Online entry` tab.

**It is off until you turn it on.** While it is on, anybody with the link can enter without signing
in.

## Turning it on

The `Public entry` card. Set when entry opens and when it closes, optionally a cap on how many the
form will take, then `Save`.

There is a box for a note, shown on the form **between the races and the name fields** — where
somebody has chosen what they are entering and has not yet started typing. Optional.

## What an entrant can see

This event, its races and its categories. **Never who else is entered.**

**The price is shown under the selection**, including where the event has only one priced race — the
itemised list used to appear only where there were several, which is exactly when it was least
needed.

## One entry, or more than one race

**`Let one entry name more than one race`**, on the same card. Off on every event until you tick
it.

Off, the races are a one-of choice: picking a second replaces the first, and an entrant who wants
both enters twice. Tick it where one person really does do two of the races — and they are then
priced a line each.

**Changing this takes nobody out of a race they are already in.**

## What the form asks for

The obvious — name, date of birth, gender, emergency contact — and then whatever the club has
turned on: a medical question, a post code, the gender options you listed, and a waiver to agree
to. All of those live on the `Club` tab and belong to the club rather than to this event. See
[your-club.md](your-club.md).

Those three questions are worth knowing exactly, because two of them change what an entry is allowed
to leave blank:

- **`Ask about medical conditions`** is off until a club turns it on. On, the form carries a yes/no
  and a box for the detail, under the emergency contact — and **asking it makes it compulsory**: an
  entry that leaves it blank is refused. A list where some rows mean "nothing to know" and others
  mean "never answered" is no use at all, which is why there is no middle setting.
- **`Gender options on the entry form`** is a comma-separated list, shown in the order you type it,
  and those are the only answers the form will take. Narrowing it to `male, female` is how a club
  says its races only have those categories. **Leaving it empty brings back the usual male, female,
  other** rather than removing the question — a gender question with no answers is a form nobody can
  submit. Changing the list never alters a gender already recorded against somebody: their answer
  stays as they gave it, on the entry list and in the results.
- **`Ask for a post code`** is off until a club turns it on, and stays **optional for the entrant
  even when asked**, so a blank one still enters. It lands on the entry list beside their other
  details, and imports from a file the same way.

Every club on this server shares one entry form, so these are the club's own decisions rather than
something that can appear on it overnight.

## A discount code, and things to buy

**The discount box only appears once you have a code that could apply to this event**, so a club
with none never shows one. The entrant types it and sees what comes off, under the name you gave
the code.

**Merchandise is added to the same order** as the entry, so there is nothing to collect
separately. A code never comes off it.

Both are set up on the `Club` tab — see [your-club.md](your-club.md) — because club kit is club
kit and a code is a promise across a season rather than a property of one race.

## Selling a membership on the form

A race can be a membership rather than a race: tick **`Entries to this are membership sales`** on
it. Whoever pays joins your members list, matched on name and date of birth, with their membership
running to the end of that event. See [prices-and-payment.md](prices-and-payment.md).

## A finish time by text

An entrant can tick a box on the form to be **texted their finish time once, when it settles**. It
comes out of the platform fee, so neither the club nor the entrant pays for it, and there is nothing
on your invoice for it.

What arrives reads like this:

> Congratulations Sam on finishing the Twilight 5km today in 21:43. Your results are
> https://podium.rfidtiming.com/results?event=412

**The time is in the message itself, not only behind the link**, because that is the thing somebody
wants in the first two seconds. A text they have to open a browser to get any value from is a worse
text.

**One text, 160 characters, and what gives way if it is too long.** The 161st character costs as much
as the first, so a long event name is shortened with an ellipsis before anything else goes. The name,
the time and the link survive that: between them they are the message.

**"today" only when it was today**, judged by the wall clock at the venue rather than the server's.
A result texted the following morning says "on finishing the Twilight 5km in 21:43" and claims no
date at all.

### Who gets one, and who does not

Every one of these has to be true. They are the commonest reasons a club is asked why somebody got
nothing.

| | |
|---|---|
| **They ticked the box** | It is on the entry form, ticked by default, and they can untick it |
| **The entry was paid for** | A card payment that reached `paid` |
| **There is a mobile number on the entry** | And it has to be a mobile — see below |
| **They are not withdrawn** | |
| **They have a finished result with a time** | A DNF, DNS, DQ or query is never texted |

**Anybody not entered through the public form gets nothing, and nobody has to remember that.** An
entrant from a spreadsheet import, a legacy import or the desk was never asked the question, so the
answer is recorded as no rather than assumed. The only way it becomes yes is somebody leaving a
ticked box ticked on the form.

**A free entry is not texted** — there is no fee to take it from. The exception is worth knowing:
somebody whose entry is free on a 100% discount code **but who bought a shirt on the same order** has
a paid order, so their entries do become owed a text. Nobody decided that deliberately; it is what
selling kit alongside entries does.

**One text per person per race.** Somebody in two races at one meeting gets two, because each has its
own finish. The database refuses the second send for the same race, so a race being rescored every
few seconds while it is on cannot text the field again.

### Landlines, and numbers typed any way at all

The phone field is free text and holds every spelling there is — `0412 345 678`, `+61 412 345 678`,
`61412345678`, and `412345678` from a spreadsheet that ate the leading zero. All of them are
understood.

**A landline is refused rather than tried.** A text to an Australian fixed line is accepted by the
gateway, billed, and delivered nowhere, so it is not attempted at all. It costs the entrant nothing —
they still have the website.

**An overseas mobile is passed through**, because a New Zealander at an Australian event happens at
every race near enough to fly to. It costs more to send than a local one.

### When it goes, and what happens if it fails

**Within about five seconds of the result settling.** It is a background job, not part of scoring: if
it never ran, every result would be identical and nobody's phone would ring. A thousand-entrant
finish clears steadily over a couple of minutes rather than all at once.

**Three attempts.** A message the gateway refuses is tried again two minutes later. One handed over
with no answer at all waits fifteen minutes before anything touches it, because that is the only case
that could text somebody twice.

**A number corrected after the fact is tried again.** If a text was skipped because the number was
not dialable and somebody then fixes it on the entry, the text is owed again.

### It is a server setting, not a club one

The gateway, the key and the sender name belong to RFID Timing and are set once for the whole server.
**A club cannot turn texts on or off for an event** — the tick box on the entry form is the only
control, and it belongs to the entrant.

Worth knowing if you are asked why a whole weekend got none: where no gateway is named, nothing is
sent **and nobody is marked as sent either**, so naming one afterwards texts every finisher still
owed. That is a thing to know before it happens rather than after.

## Your club's logo on the form

The logo you upload on the `Race setup` tab, in the `Logo` box, sits at the top of the entry form as
well as at the top of the results, the event's own page and your season page.

**Upload it once, not to every race.** Where the event somebody is entering has no logo of its own,
the form uses the most recent of your events that has one. Putting a new logo on the event you are
working on changes what every later form shows.

**An event taken off the public site is not borrowed from.** Its logo comes off the public site
with it, so if the only event you uploaded to is hidden, the form carries no logo until you upload
to one that is on the site.

**The list at `/enter` carries no logo**, because it lists every club's open events at once and
there is no one club to put a mark on. Send entrants straight to your own event — from your
season page, or the link on `Public entry` — and they land on the form with your logo at the top
of it.

## Closing it

`Close entry`, or let the closing date pass.

**Clearing the opening date shuts it completely** — the form then cannot read this event at all,
rather than reading it and declining to list it.

## What it costs is set somewhere else

Under `Prices`, per race. This panel only decides when the form is open and how many it will take.
See [prices-and-payment.md](prices-and-payment.md).

**A club that opens entries for a priced race with no way to be paid has a form that takes entries
nobody can pay for**, and finds out from an entrant. Check both before you publish the link.

## The entrant's own page

`/my-entry` is where somebody finds their own entry back, and it takes a good deal of the desk's
work away before race day. **No account and no password**: they handed over their details to enter a
race, not to join anything.

**They are identified by their reference and their surname, and neither is enough alone.** The
reference is on the confirmation email. Fifteen wrong guesses from one place in a quarter of an hour
and it stops answering that place at all.

**It shows one person their own entry and nothing around them** — no other competitor, no field size,
no list.

### What they see

- Their **race number**, big, and the races they are in
- Their **results**, once published, with their splits
- **What you hold**: reference, date of birth, gender, email, phone, emergency contact
- Whether the **entry fee is paid**
- Anything still outstanding, and **a notice if the entry has been withdrawn**

### What they can correct themselves

`Correct these details` opens nine fields:

| | | |
|---|---|---|
| First name | Surname | Date of birth |
| Gender | Email | Phone |
| Club or team | Emergency contact | Their phone |

**Date of birth is the one worth having them check**, and the page says so — it is what decides the
age category they are scored in.

**Everything else goes through you.** Their number, their races, their chip and their payment are not
on that list, by design: a code on a confirmation email should not be able to move somebody into
another race.

**A surname is still proved with the old one.** Somebody correcting a misspelt surname is looked up
under the surname on file, so changing it does not lock them out of their own entry mid-edit.

**Nothing may be blanked.** A surname and a date of birth are refused if emptied; a gender has to be
one of the options your club offers, which is why the list on that page is your list and not a fixed
one.

**It closes when the event starts.** After that they get "This event has started, so details cannot
be changed here any more" and have to speak to you.

### What you see of it

**Every change is recorded with what it was before**, which is the point of letting them do it at all
— a date of birth that moved somebody out of their category is not a silent edit.

**It is on `Race setup`, under `Changes to entrant details`.** Open the event and scroll past the
entrant list: the panel sits directly below it. One line per correction, newest first, with what the
detail was, what it became, and who made it.

**It covers both doors.** A correction an entrant made on their own page and one you made for them
on yours are both in the list, and the `By` column says which: `the entrant`, with the address they
came from, or `the club`, with the login that typed it. Until December 2026 only the entrant's side
was recorded, which was the wrong way round — their page reaches nine details on one entry, and
yours reaches every entry you have.

**The ones marked `category` are the ones to look at.** A date of birth, a gender or a name can move
which group somebody is scored in. A phone number cannot. The mark is on the row, so a list of twenty
is still one glance.

**The panel is not there at all until somebody has changed something**, which on most events is
never. If you go looking for it and cannot find it, that is the answer: nobody has corrected
anything.

**The list stands still while you read it.** It is drawn when you open the event rather than redrawn
under you every few seconds; `check again`, beside the heading, asks for anything since.

**Nothing on that list is a number, a race, a chip or a payment.** Their page cannot reach any of
those, and a change you make to one is not recorded either — the list is corrections to a
person's own details and nothing else.

### Entering another race from it

`Enter another race` is on the same page, and it saves somebody typing it all out again. **It goes
through the ordinary entry form underneath**, so the entry window, the cap, the duplicate check and
the fee all apply exactly as they would to somebody entering from scratch. Nothing is cheaper or
looser for being entered this way.

### Memberships and kit

**Where what they bought was a membership or kit rather than a race, the page says so** — it offers
to find their purchase, not their entry. It is the same page either way, looked up by the email the
order went to.

### What they cannot do from it

They cannot cancel, cannot ask for a refund, and cannot hand their place to anybody. Those reach
the club as an email, and what the club does about them is on
[a-refund-or-a-transfer.md](a-refund-or-a-transfer.md).

### It is not indexed

`/my-entry` is kept out of search engines, as `/enter` is, because it handles somebody's own details.
Hand the address out; do not expect it to be found.

## Entries taken at the desk

Online entry and desk entry are not exclusive. Add people directly on `Race setup` at any time. See
[entrants-and-numbers.md](entrants-and-numbers.md).
