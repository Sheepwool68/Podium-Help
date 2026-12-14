# Setting an event up

All of this is on the website, under `Events`. An event is the occasion as a whole; its races go
inside it, and entries go into those.

**Do it in this order.** Each step needs the one above it to exist.

1. The event
2. Its races
3. Wave starts — the guns
4. Categories
5. Timing points — which box is standing where
6. Entrants

## 1. The event

`Events`, then `New event`. It wants a name, and optionally a venue. The two date boxes are when the
event opens and closes.

**Every time in Podium is the local wall clock the readers are on, never UTC.** That is what a chip
read carries, so that is what everything is judged against. The zone is on the event header and it
is worth checking before anything else — an event judged in the wrong zone is wrong by hours with
nothing on the page to show it.

**Pick the age basis now.** `age on race day` or `age at 31 December`. It decides how age categories
are worked out and it is a property of the event.

Press `Create`.

## 2. Races

On `Race setup`, the `Races` card. Name it, optionally give it a distance in metres, and set the
window it runs in.

**The race window is not the gun.** It is the span the race could possibly be timed in. Only reads
inside it are scored, and a finisher arriving after it closes is discarded as though the box never
reported. Leave it generous.

Click a race to open it and choose how it is scored:

- **Standard** — first over the finish. This is most races.
- **Laps to a count** — first to complete a set number of laps.
- **Laps in a time** — most laps inside a set period. A twelve hour event is `12:00`.

`Ranked on` decides what the placings are worked out on — gun time, chip time, adjusted time for a
handicap, order across the line, or points. Leave it on `Default for the format` unless you want
something specific.

**A criterium is Standard.** Laps there are counted so you can see who was lapped, but the placings
are still finish times.

**Deleting a race.** `Delete race` is in the race's own dialog, and it is only there **while nobody
is entered in it** — an entry has no race to go to. Where somebody is entered the dialog says so
rather than showing no button, which was previously indistinguishable from the product having no
delete at all. Deleting takes the race off your entry form, with any price set on it.

Two ticks on a race are about what the race **is** rather than how it is scored, and they sit above
the scoring heading for that reason:

- **`Entries to this are membership sales`** — see [prices-and-payment.md](prices-and-payment.md).
- **`This race is one of the stages`** — only where the club runs stage races; see
  [stage-racing.md](stage-racing.md).

## 3. Wave starts

See [wave-starts.md](wave-starts.md). **Nothing is timed until a race has a gun.**

## 4. Categories

See [categories.md](categories.md).

## 5. Timing points

See [timing-points.md](timing-points.md). **Until a box is standing somewhere, every read it takes
is just a chip that went past something.**

## 6. Entrants

See [entrants-and-numbers.md](entrants-and-numbers.md).

## Running the same fixture again

There are two ways round this, and they go in opposite directions. **`Copy this event` makes a
whole new event out of this one. The three `copy from a previous event` buttons pull pieces into an
event you have already made.** A club running a series every week wants the first one.

### Copy this event

On `Race setup`. Give it a name and a date, tick what should come, and press `Copy it`. You land on
the new event.

These are ticked to start with, so a weekly fixture is one press:

- **races and waves** — every race, with its distance, its format, its scoring and its gun times.
- **categories**
- **timing points and splits** — the box, the kind, the gate and the distance for every point, the
  extra boxes standing at any of them, and any split sets with the races they apply to.
- **prices**
- **points table**
- **registrations** — everybody on the entrant list.
- **their chip numbers** — each person arrives holding the same chip they had.

And one that starts **unticked**:

- **who is in which race and wave** — each person lands in the same race and wave they are in here,
  in the same class, with the same handicap.

**Nobody is put in a race unless you tick that last box.** Leaving it off is deliberate, and it is
what the club the copy was built for asked for: their roster is the same people every round, and who
is in which race is this round's business. Without it, sort them and then use
`Enter everybody who is in no race` on each race — one press per race.
See [entrants-and-numbers.md](entrants-and-numbers.md).

**Tick it when one roster feeds several races.** `Enter everybody who is in no race` puts everybody
into ONE race, so a meeting with six races cannot be sorted by it: that is a hundred people
re-assigned by hand every round, and the tick is there instead.

**Every time of day travels; only the date moves.** A 7 am start on the old event is a 7 am start on
the new one, and so is every wave gun, without anybody retyping them.

**What never comes:** crossings, results, times typed in by hand, points awarded by hand, payments,
and anybody who had withdrawn — their entries stay behind with them. A copy is a fresh meeting set up
like the last one, not a copy of what happened at it. Even with who is in which race ticked, nothing
on an entry that is a result or a payment travels: no `did not start` set by hand, no price, nothing
paid.

Three ticks depend on another one, and the page will not let you ask for the impossible: **prices
cannot come without the races** (a price belongs to a race), **chip numbers cannot come without the
registrations** (a chip is assigned to a person), and **who is in which race cannot come without
both** (an entry is a person in a race). Untick a parent and the child greys out and says why; tick
it back and it returns.

Three more are worth knowing before you untick them:

- Leave out the **categories** and a price set for one particular category stays behind, because it
  would otherwise arrive as the price for everybody. The race's own price still comes. The copy
  tells you how many stayed.
- Leave out the **races** and a points row belonging to one race stays behind, for the same reason —
  the event's own rows still come — and any split set arrives applying to no race until you tick its
  races in.
- Leave out the **categories** while bringing who is in which race, and everybody still lands in
  their race and wave, but the class they were put in by hand does not come with them. The copy
  tells you how many.

### Copying pieces into an event that already exists

Three cards on `Race setup` each carry a `copy from a previous event` button:

1. **Timing points** — every point that is not already here by name.
2. **Wave starts** — only into a race here that shares a name with a race there. Each gun keeps its
   time of day and moves onto this event's own date.
3. **Entrants** — everybody on the other event's list. Numbers, waves and chips do not come with
   them.

Each leaves alone anything already here with the same name, so running one twice does no harm. Note
that waves only land where a race of the same name already exists, which is why building the races
is the first job on a hand-made repeat — and why `Copy this event` exists at all. See
[timing-points.md](timing-points.md), [wave-starts.md](wave-starts.md) and
[entrants-and-numbers.md](entrants-and-numbers.md).

## Deleting an event

`Delete this event`, at the bottom of `Race setup`. **There is no undo.**

Everything set up in the event goes with it: races, waves, categories, entrants, entries,
crossings, saved views and the results.

**The raw reads stay.** They belong to the boxes, not to the event, so an event set up again over
the same window with the same boxes scores from them as though nothing had happened. That is the
safety net, and it is the reason deleting an event is survivable at all.

**An event somebody has paid to enter cannot be deleted.** Close that one instead — the money has to
stay answerable to something.

You are asked for the password you sign in with, typed, in a box that is not filled in for you. A
session left open on a club laptop must not be able to delete a season of work with two clicks.

## Before the gun

The `Not ready` card on `Race setup` is the check that matters. It lists the two ways somebody
silently gets no result at all: **no chip, and no number.** Clear both before the start.

A number can be given at any time and the race scored again. A chip belongs on the person before
they start.

## "I made an event and cannot find it on the public site"

Look at the state beside it in the event list. `no races` means there is nothing in it. `not public`
means it has races but every one has had `public` unticked — races are public from the start, so
that was done on purpose. An event with no public race is deliberately absent from the public
results rather than listed and empty. See [publish-results.md](publish-results.md).

**It may simply be switched off.** `Online entry` tab, the `Public site` card: with
`Show this event on the public site` unticked, the public gets the same answer they would for an
event that does not exist — and nothing on your own screens changes to tell you. See
[your-public-pages.md](your-public-pages.md).
