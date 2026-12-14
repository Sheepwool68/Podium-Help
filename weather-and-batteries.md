# Weather and batteries

**The two things that end a race day are a flat battery and water in the wrong place.** Neither
announces itself, and both are entirely preventable the night before.

## Water is the enemy of a read

A UHF tag has no battery. The reader has to power it and then hear a very quiet answer back, and
**water absorbs exactly the signal doing both jobs.**

So rain does not break the equipment. It quietly costs you reads:

- **A soaked shirt over a bib tag** is a tag with water between it and the antenna.
- **Standing water on the line**, or saturated ground, changes what the antenna is working against.
- **A wet body** screens a tag better than a dry one, so a bunch finish in the rain is harder than
  the same finish in the dry.

**Test in the conditions you will run in.** A dry-morning test proves the dry morning. If the
forecast is wet, the useful test is a wet one — and if you cannot get one, plan the backup instead
([back-everything-up.md](back-everything-up.md)).

An active tag carries its own battery and announces itself, so it forgives weather far better. If
you have a choice of tag for a wet event, that is the consideration.

## Keeping the kit alive

- **The box goes out of the weather.** It is the thing that must survive the day. Under cover, off
  the ground, out of standing water.
- **Cables are where water gets in**, and a connector sitting in a puddle is the one that fails at
  hour four. Bring them in from above where you can, and tape them down where people walk
  ([where-to-put-the-mat.md](where-to-put-the-mat.md)).
- **Condensation is real.** Kit brought from a cold vehicle into a warm marquee, or the reverse,
  gets wet on the inside. Give it time.

## Batteries

**Cold flattens a battery faster than the same day would warm.** A winter cross-country or a long
night section takes more out of everything than the number on the spec sheet suggests.

Charge everything the night before, including the ones nobody thinks of:

- **The boxes.**
- **The phone or laptop doing the timing.** Holding radio links to boxes all day is hard work for a
  phone, and it is the device you cannot do without.
- **The active tags.** They are battery powered. Tags that have been in a crate since last season
  get tested, not assumed.

**Watch the battery figure rather than remembering to think about it.** Both apps show each box's
battery, the website shows it on the box card, and a box that is going flat tells you so long before
it goes quiet. A box that has already gone quiet looks identical to a box out of range or switched
off ([box-will-not-connect.md](box-will-not-connect.md)).

### What the figure means

**Low is 20%**, and that one number is shared by the grid, the phone and the spoken warnings, so
they cannot disagree about what low means.

- **It is said once, not every two seconds.** A box reports its battery every couple of seconds, so
  a warning that repeated at every reading would be muted by lunchtime. It is announced when it
  falls, and it has to climb back above 25% — which in practice means somebody put it on charge —
  before it can warn again.
- **A box already low when you open the app is announced straight away.** This is the opposite of
  the rule for a reader that is already stopped, which says nothing: a reader that was stopped
  before you arrived has not necessarily gone wrong, but a box sitting at 15% when you get to a race
  is the most useful thing the app can tell you.
- **A box that drops off the grid and comes back is judged afresh.**

### Why a percentage at all

**Boxes do not agree about what they are reporting.** The newer packs — an EchoActive, a Joey —
send a percentage. The older ones send **volts** in the same field, and an Ultra sends volts
whatever else is true. Read as a percentage, a healthy Ultra on a full 27 volt pack would show as
27%, which looks like a box about to die.

So Podium converts, and it knows which quantity it has from the box's own config record rather than
guessing from the size of the number — a genuine 24% would otherwise be read as 24 volts. The scale
for a volts box is a straight line: **23 V is 0% and 29 V is 100%**, clamped at both ends. It is not
a discharge curve and does not pretend to be. It is a figure you can glance at and act on, and a
pack that reads low on a straight line reads low on a curve too.

**Nothing at all in the battery figure means the box has not measured**, not that it is empty. A
live box cannot be at zero volts, because it is running.

## Long events

For a twelve or twenty-four hour race, treat power as part of the plan rather than a check:

1. **Know the runtime**, and know it for the conditions — a cold night is not a mild afternoon.
2. **Have the changeover worked out before you need it**, including who does it and what happens to
   the reads while it happens. The box keeps its own log, so a box that is off the link is not
   losing anything ([recover-missed-reads.md](recover-missed-reads.md)).
3. **Check in through the event**, not at the end. See [lap-racing.md](lap-racing.md).

## If a box goes quiet anyway

**The reads are not lost.** Every box keeps its own log, so a box that timed a whole race flat on
its link still has everything on it. Deal with the link, then pull the reads off
([reads-stopped-during-a-race.md](reads-stopped-during-a-race.md)).

What you cannot recover is a read the box never took. That is why the backup matters and why the
tag placement matters — a flat box is fixable, a tag nobody could read is not.
