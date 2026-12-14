# Entrants, numbers and chips

All on the website: `Race setup`, the `Entrants` card.

## One at a time

Fill the row at the bottom of the card — first name, surname, date of birth, gender, club — pick the
race and category, then `Add entrant`.

**Date of birth is what puts somebody in an age category.** Without it they can only be assigned by
hand.

## Importing a start list

Open `Import a list, hand out numbers, place by age`, choose the file and press `Import CSV`. When a
file is chosen, Podium shows you which column it thinks is which so you can correct it before
anything is written.

**From Excel, save it as CSV first.** The import reads CSV, not an Excel workbook. In Excel: `File`,
`Save As`, and choose `CSV` as the type. Import that file.

**Check the chip column survived Excel.** Excel quietly turns `015` into `15`, which is a different
chip code. Format that column as text before you type or paste codes into it. See
[where-chip-codes-come-from.md](where-chip-codes-come-from.md).

Headings are matched the way clubs actually write them — `first name`, `firstname` and `given` are
all the same column. Case and surrounding spaces do not matter. These are the spellings it knows:

| What it is | Headings it accepts |
| --- | --- |
| Given name | `given name`, `givenname`, `given`, `first name`, `firstname`, `first` |
| Family name | `family name`, `familyname`, `surname`, `last name`, `lastname`, `last` |
| Both in one column | `name`, `full name`, `fullname`, `athlete`, `entrant` |
| Date of birth | `date of birth`, `dateofbirth`, `dob`, `birth date`, `birthdate`, `born` |
| Gender | `gender`, `sex`, `category gender` |
| Email | `email`, `e-mail`, `email address` |
| Phone | `phone`, `mobile`, `telephone`, `contact number` |
| Club | `club`, `team`, `affiliation` |
| Emergency contact | `emergency contact`, `emergency name`, `next of kin` |
| Their number | `emergency phone`, `emergency number`, `emergency contact phone` |
| Race | `race`, `event`, `distance`, `race name` |
| Category | `category`, `class`, `grade`, `division`, `age group` |
| Wave | `wave`, `start`, `start wave` |
| Race number | `race number`, `racenumber`, `number`, `bib`, `bib number`, `no` |
| Chip | `chip`, `chip code`, `chipcode`, `tag`, `transponder` |
| Handicap | `handicap`, `handicap time`, `handicap mark`, `hcap`, `h/cap` |
| Membership number | `membership number`, `member number`, `member no`, `membership`, `member id`, `mid` |
| Post code | `post code`, `postcode`, `postal code`, `postalcode`, `zip`, `zip code`, `zipcode` |

**A heading it does not know costs you a dropdown, not the column.** The preview lets you point any
column at any field before anything is written, so an unusual heading is a moment's work rather than
a reason to edit the file.

**Dates are read in any of these:** `2026-03-14`, `14/03/2026`, `14-03-2026`, `14/03/26`,
`2026/03/14`, `14 Mar 2026` and `14 March 2026`, with or without leading zeros. Day comes before
month — `03/04/2026` is the third of April. **A date it cannot read does not fail the import**: that
person comes in without one, is reported by line number, and can only be placed in an age category
by hand until it is fixed. A hundred good entries are not held up by one date somebody typed as
`n/a`.

**The file can carry the chips too.** A column headed `chip`, `chip code`, `chipcode`, `tag` or
`transponder` is read as the chip that person already holds, which saves allocating them at all. A
code it cannot read is reported by line number and that person is entered without a chip rather than
with a wrong one. See [where-chip-codes-come-from.md](where-chip-codes-come-from.md).

**Races and categories are matched by name against what you have already set up, and are never
invented from a typo.** So build the races and the categories first. A line that cannot be read is
reported rather than dropped.

An import can be undone. The list of what was imported, and the way back out, is under the same
section.

## "The import worked but nobody is in a race"

A file with no race column produces entrants with no entry, and **an entrant with no entry can hold
no category and no wave and will never appear in a result.**

Use `Enter everybody who is in no race`: pick the race, `Count` to see how many, then `Enter them`.
It only touches people who are in no race at all.

## Copying the entrants from another event

`copy from a previous event`, at the top of the `Entrants` card. Pick the event to copy from and
press `Copy`. Useful where the same club runs the same fixture again, or keeps a membership list on
one event and draws each race from it.

**Everybody on the other event's list comes across, whether or not they were in a race there.**
Somebody registered but never placed into a race lands here as a person with no race, ready to be
put in one. (Until late September 2026 those people were skipped, which is why an older copy could
bring two people instead of two hundred.)

**They are matched into a race here by name.** A race called `Short` on the other event lands in the
race called `Short` here. A race whose name does not exist here gets nobody, so build the races
first, spelled the same way.

**Numbers, waves and chips are not carried over.** Those belong to the event they were set on. Hand
out numbers and waves here as usual; for chips there is a separate route that does carry them, below.

**If you want the whole meeting rather than the people, use `Copy this event` instead** — it makes a
new event with the races, the points, the prices and the roster in one press, and it does bring the
chip numbers and the race numbers. Tick `who is in which race and wave` there and the waves come as
well, which makes it the one route that carries all three. See [set-up-an-event.md](set-up-an-event.md).

It is an import like any other, so it can be undone the same way, under `Import a list, hand out
numbers, place by age`.

**If what you want is the members rather than last week's entrants, use the next section instead.**

## Copying your members list into a race

`copy your members list`, beside `copy from a previous event` on the `Entrants` card. Pick the race
they go into and press `Copy`. **This is the one to use for a weekly club series**: copying last
week's entrants brings last week's casual entrants with them, and the only way to be rid of one is
to withdraw them, one at a time, every week.

**Everybody on your members list whose membership covers the day of this event comes across.** A
membership that starts after the event or expired before it is left out and counted — the same test
championship points use. A blank joined or expiry date is no limit at that end, so a club that does
not keep those dates loses nobody.

**Their own race number and chip do come with them**, unlike the copy from an event. A roster is
where a club keeps the tag it gave somebody for the season, and the chip's kind comes with it. A
number or a chip somebody at this event already holds is reported and left alone rather than taken
off them.

**Anybody already at this event is left exactly as they are**, matched on name and date of birth, so
pressing this twice does not enter your club twice. Somebody who withdrew from this event is left
alone too: a withdrawal is not undone by a copy.

**A member with no date of birth cannot be copied**, because an entrant cannot be made without one.
The copy says how many, and they are the ones to fix on the `Club` tab or add by hand.

Pick `No race` instead of a race and they arrive registered and in nothing, ready to be placed by
hand. That is rarely what you want: a person with no entry holds no category and no wave and never
appears in a result.

The list itself is kept on the `Club` tab — by import, from your own past events, or by a membership
sold through the entry form. This copy only reads it.

It is an import like any other, so it can be undone the same way, under `Import a list, hand out
numbers, place by age`.

## Entering people at the desk, with their chips

A timing point of the kind **`entry scan`** is a registration table. **A member holding their chip
over that box is entered in a race** — no typing, no list to find them on.

Set the point up like any other: `Race setup`, `Timing points`, kind `entry scan`, and the box on
the table. Where the event has races the desk could enter people into more than one of, the split
set on the point is what says which. See [timing-points.md](timing-points.md).

**A point that times can register members as well.** Its row carries a `timing only` /
`registers members` switch: with it on, members scanning there before the gun are entered in the
race, and after the gun it is the point it always was.

### The `Entry scans` card

It appears on `Race setup` once the event has a desk, and it is the record of every chip seen
there — **one row per chip**, because a mat at a registration table reads the same chip over and
over while somebody fills in a form, and that is one person signing in.

The big panel at the top is the answer to read standing up. **It clears after two minutes** so the
next person does not read the last one's name as their own.

`Only the ones that did not go through` leaves the queue for somebody at the desk:

- a chip nobody on your members list holds
- a member with no date of birth, who cannot be made an entrant
- nothing for them to enter, or more than one race and no way to choose
- entries closed

### The same box, afterwards

**After the race the same chip over the same box comes back as `already`, carrying their place and
their time.** So a club can leave the desk box on the table and let people check their own result
on the way out, with nothing to set up for it.

## Race numbers

`Allocate numbers` hands them out from a starting number. Tick `in category order` to group them.

**Numbers already issued are never moved** — those bibs are printed.

## Chips

A chip has to be against the person before they start. Allocating one afterwards is allowed and is
warned about, because it is usually a mistake rather than a swap.

Four ways: in the entry list you import, one at a time on the entrant, in a sequence from the race
numbers, or carried over from another event. Where the codes themselves come from, and what a code
looks like on the tag, is [where-chip-codes-come-from.md](where-chip-codes-come-from.md).

## A sequence of chip codes, from the race numbers

**Use this when the tags were encoded in race-number order**, which is how they usually arrive. The
number then decides the chip, so you state the rule once instead of typing several hundred codes.

On the website: `Race setup`, the `Entrants` card, open `Import a list, hand out numbers, place by
age`, then `Chips from the numbers`.

1. **Choose the kind** — `Active tags` or `UHF tags`. They are described differently because they
   are numbered differently.
2. **For active tags**, give the **prefix** — the letters in front of the number — and **how many
   digits** follow it. The race number fills those digits, right-aligned. RFID Timing's active tags
   are three letters and three numbers, so for those the prefix is the three letters off the tag and
   the digits are `3`.
3. **For UHF tags**, give the **offset**. It is added to the race number, so with an offset of 5000
   race number 1 is code 5001.
4. **Tick `replace chips already out`** only if you mean it. Left unticked, anybody who already has
   a chip keeps it.
5. **Press `Check` first.** It shows you the plan without writing anything — what each person would
   get, and what it could not work out.
6. **Read the exceptions.** That is the part worth looking at; the rest is arithmetic. Then
   `Assign`.

**Nothing is written until you press `Assign`.**

If you do not know how your tags are numbered, take one and compare what is printed on it with the
race number it belongs to. If they do not follow a pattern, this is not the route — assign them one
at a time, or ask RFID Timing.

## Chips carried over from another event

For clubs that give a racer their tag for the season, or for good. Everybody here who was at the
other event — the same name and date of birth — gets the chip they had there, and their race number
too unless you untick it.

Nobody's existing chip or number is overwritten, and two people with the same name and birthday are
left for you to do by hand. `Check` first, then `Carry over`.

## Somebody is not racing after all

Click their name in the `Entrants` card. Three different things, and they are not
interchangeable:

- **`Withdraw from event`** — they are out of the whole event. Their entries, their number and their
  chip history stay, so anything already read against them is still answerable; they simply stop
  being scored, and the list shows them as `withdrawn`. This is the one to use when somebody does
  not turn up. It cannot be undone from that dialog.
- **Taking them out of one race** — leave them in the event and remove that entry. Use this when
  they are moving down from the long course to the short one, not when they are going home.
- **Changing the race they are in** — pick the other race on their sheet. **The wave empties when
  the race changes**, because a wave belongs to a race; choose the new wave before you save.

**Nobody who has paid is deleted.** An entry somebody has paid for cannot be removed, and an import
undo leaves anybody who has paid where they are. The money has to stay answerable to something.
Withdraw them instead — it records that they are not racing and keeps the entry, the number and the
payment together. See [prices-and-payment.md](prices-and-payment.md).

## Before the gun, check "Not ready"

It lists the two ways somebody silently gets no result: **no chip, and no number.** Clear both.

## A printable list for the desk

`print registrations` at the top of the `Entrants` card. By surname for the desk, by number for the
line.
