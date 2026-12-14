# Before the event

**Almost everything that ruins a race day was decided before it.** This is the list, in the order
the mistakes actually happen.

## Weeks out: the event itself

**Check the time zone on the event.** Every time in Podium is the local wall clock the readers are
on, never UTC, and an event judged in the wrong zone is wrong by hours with nothing on the page to
show it. It is the cheapest thing to get right now and among the most annoying later.

**Pick the age basis** — age on race day, or age at 31 December. It belongs to the event and it
decides how every age category is worked out.

**Build in order: event, races, waves, categories, timing points, entrants.** Each needs the one
above it to exist, and the commonest import failure is a list arriving before the races and
categories it refers to. See [set-up-an-event.md](set-up-an-event.md).

**Leave the race window generous.** It is the span the race can be timed in, not the gun, and a
finisher arriving after it closes is discarded as though the box never reported.

## The week before: entries and chips

- **Import the list and look at the column mapping** before anything is written. Nothing commits
  until you say so, and an import can be undone.
- **Get the chips against people.** A chip has to be against the person before they start. See
  [where-chip-codes-come-from.md](where-chip-codes-come-from.md).
- **Clear the "Not ready" list.** It is the two ways somebody silently gets no result — no chip and
  no number. A number can be given later; a chip really cannot.
- **Print the registration list twice** — by surname for the desk, by number for the line.

## Signing people in at the desk, with their chips

For a club run where the same people turn up every week, the desk can be a mat. **A member holds
their chip over a box on the registration table and is in today's race** — no keyboard, no list to
find themselves on. Two hundred of them in twenty minutes is the case it was built for.

Set it up as a timing point of kind `entry scan` on the box at the table
([timing-points.md](timing-points.md)), or tick **`registers members`** on a point that is already
timing: that box then takes entries until its own gun, times the race as it always did, and answers
finishers afterwards. A desk on a box of its own goes on taking entries all day.

**It works off your members list, not off the entry list** ([your-club.md](your-club.md)). Only a
chip held by a live member of your club enters anybody. Anything else becomes a row for somebody at
the desk to deal with, never a guess.

### Watch the Entry scans card

`Events > your event > Race setup > Entry scans` appears once a desk exists. It shows every chip
seen and what became of it, one row per chip — a mat at a table reads the same chip over and over
while somebody fills a form in, and that is one person signing in, not forty. The latest scan is
shown large enough to read standing up, and clears after two minutes so the next person does not
read the last one's name as their own.

The count beside the heading is **the number of scans that did not go through and are waiting for
somebody**. That is the number to watch, and these are the answers it gives:

| It says | What happened |
| --- | --- |
| `entered` | In the race, by that scan. Nothing to do. |
| `already` | They were in it already. Also what a member standing on the mat for ten seconds looks like, and what a results enquiry after the race looks like. |
| `unknown-chip` | No live member of yours holds that chip. **This is the desk's queue** — a visitor, a new member, or a chip nobody recorded. |
| `no-race` | The event has no race this point could mean. |
| `many-races` | More than one, and nothing says which. Give the point a split set naming the one it means. |
| `event-closed` | The event is closed, or the read is later than its window. |
| `no-dob` | That member has no date of birth, so they cannot be made an entrant. Fill it in on the members list. |

**Late arrivals are allowed.** People turn up late to a club run, and a late entrant with no entry
has no result at all, so a scan after the gun still enters them. Handing out a race number in bulk
is the thing that stops at the gun, because a number nobody is wearing yet is a different kind of
wrong.

**Everything the desk writes is marked as having come from the desk**, so a session can be found and
taken back out if the wrong box was used.

**And it can never cost you a read.** The entry happens inside the same step that stores the chip
read, and that step is the one thing on the server that must not fail — so if the entry cannot be
made, the read is still stored and a warning is raised. An entrant who was not entered is visible at
the desk as an absence. A read that was dropped is invisible for ever.

## The night before: charge everything

**Everything with a battery, including the ones nobody thinks of.**

- The boxes.
- The phone or laptop that will run all day. A phone holding radio links to boxes for six hours is
  working hard.
- Active tags are battery powered. If yours have been in a box since last season, test them, do not
  assume them.

Pack spares of the things that end a day when they fail: the dongle, a cable, a handful of tags,
and paper.

## On site: prove the line before the field arrives

**Walk a chip across every line and watch the reads come up.** It is the only test that proves the
whole chain at once — tag, antenna, box, clock, link and app.

- Do it at the **edges** of the line, not up the middle. The middle always works.
- Do it with a tag of **each kind** you are using. A box set for one kind does not read the other.
- Do it **again** after anything moves — a barrier, a vehicle, a gantry.

See [where-to-put-the-mat.md](where-to-put-the-mat.md).

**Stop the readers again after you have tested them.** Nothing stops one for you — a reader runs until
it is told to stop — and a UHF reader transmits the whole time it is on, which is battery you want at
four o'clock. Start them again when the racing is about to begin.

An older copy of this help said a reader stops itself after two and a half minutes. It does not, and
has not since September 2026, so a box that goes quiet between the test and the gun has a reason.

## The last ten minutes

Four things, and a race that has all four cannot silently score nothing:

1. **The gun is set** for the wave that is about to go.
2. **The finish is named**, and named as the point is named. Case and stray spaces do not matter;
   the spelling does. `Finish line` is a different point from `Finish`, and a race whose finish does
   not match any point scores nobody at all.
3. **The "Not ready" list is clear.**
4. **The box clocks are right**, or their corrections are entered. Read the box's clock against a
   clock you trust — see [correct-a-box-clock.md](correct-a-box-clock.md).

**Podium does the last one for you, and one more besides.** Above the results it names any box whose
clock is more than two minutes off the server, and any box whose `Gap` is longer than the quickest
return a chip has made to it — which on a course where people come back over a mat is the setting
that turns a whole field into DNFs. Both lines carry the number to set. Glance at them while the
field is gathering.

## And know your link's limits

Three connections at once over the network, one over Bluetooth. If somebody else is already on a
box, you are not getting on it. Decide before the day which device is timing.
