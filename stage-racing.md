# Stage races and tours

A tour, a weekend of stages, two races on one afternoon whose times add up to one result. Podium
calls the added-up result the **overall**, or the **classification**.

**It is one event, however many days it runs.** Each stage is an ordinary race of that event with
its own window. Put the stages of a multi-day tour on their own days and set the event's own
window to cover the lot.

## You will not see any of this until the club turns it on

The `Club` tab, the `This club` card, `Run stage races`. **Off for every club until somebody ticks
it**, and with it off nothing anywhere mentions stages: no event offers a classification, no race
offers a stage box, and the public results say nothing about them.

Ticking it reveals the controls and **changes no result by itself** — an event still has to say it
is a stage race.

Turning it off again only hides the controls. It does not undo a classification: an event that is
a stage race stays one.

**So if somebody cannot find any of what follows, that tick is the first thing to check.**

## Setting one up

1. The `Club` tab, `This club` card, tick `Run stage races`.
2. Make the event, with a window covering every day of it.
3. Add the stages as races, each with its own window on its own day.
4. On the event's `Race setup`, the `Stage race` card, tick **`Add this event's stages up to one
   result`**.
5. Say what happens to somebody who misses a stage, and press `Save`.
6. Press **`Enter everybody in every stage`**.

### Which races count as stages

Ticked on the race itself: open the race and tick **`This race is one of the stages`**.

**Tick none and every timed race of the event counts**, which is usually what you want. Tick the
stages only where something is running alongside the tour that has to stay out of it — a kids'
dash, a come-and-try race.

**A race scored on laps or points is never a stage.** Neither produces a time that can be added
up, so it is left out whatever is ticked.

### A stage somebody did not finish

You cannot add up a time somebody did not ride, so one of two things has to happen, and the event
says which:

- **`Takes them out of the overall result`** — the road-racing convention. It invents no time.
- **`Gives them a set time in its place`** — then fill in `Time for a missed stage`, as
  `hours:minutes:seconds` or as plain seconds. Keeps people in a weekend they have paid for; use
  it where finishing the tour matters more than the margins.

**Make that time longer than the slowest finisher of the hardest stage.** A short one rewards
missing the stage, and whoever skipped it leads the tour.

**A disqualification takes somebody out either way.** A set time is for a mechanical, not for a
decision.

### Enter everybody in every stage

**A rider is in the tour, not in one Saturday of it.** Somebody entered only in stage 1 counts as
having missed the rest, which — under the first rule above — takes them out of the overall result
altogether.

`Enter everybody in every stage` puts everybody racing into every stage they are not already in,
with the class they already hold. **Safe to press again after late entries**, and worth pressing
again on the morning of each day.

**Waves belong to a stage**, so set the gun on each stage as usual. This button does not do that.

### What the tour costs

`What the tour costs`, at the foot of the `Stage race` card. **One price for entering every stage,
which takes over from the stages' own prices** — because a tour is entered once: "$120 for the
weekend", not "$40 a stage, tick four boxes".

**An entry covering anything less than every stage is still priced stage by stage.** That is how
you sell a single Saturday beside the tour.

Where two rows could both apply: a category beats a price for everybody, then the lowest order,
then the cheaper of the two. See [prices-and-payment.md](prices-and-payment.md).

## What the public sees

The classification is **`Overall`**, beside the stages on the event's results.

Its heading says what the total is of — **`Overall · 2 of 4 stages added up`** mid-tour, and
`all 4 stages added up` at the end — and then the missed-stage rule in words, either "a missed
stage leaves somebody out of the classification" or "a missed stage carries 1:30:00". Under it
are the stages counted so far by name, and the ones still to come.

The columns are place, race number, name, club, category, gender, **`Stages`**, **`Total`** and
**`Gap`**. A category or a gender column is dropped where the event does not use one, and both can
be followed on their own from the pickers above the table.

**Read the `Stages` column before the `Total`.** It is how many stages that person has ridden, and
the heading above the table says how many have been counted so far. **Two stages at a lower total
is not ahead of three** — a table read on the total alone says the opposite.

**The name opens the stages behind the total.** It folds out under the row: the stage number, the
stage's name, their place in it and their time. The numbers come from the event's stage order and
the names from the races, which is why both are shown.

### Two words that are not verdicts

- **`Out`** — there is a stage missing from their total, so there is no total to show. It is
  arithmetic, not a judgement on any race.
- **`Awaiting`** — a stage they were in has not been settled yet by whoever is timing it.

Neither is `DNF`, which would name a race they may well have finished. Everybody who started the
tour is on the table, including these two and anybody disqualified, because "am I still in it" is
exactly what a rider looks for.

**This is the one public table that shows a disqualification.** On a race's own results a DQ or a
query never reaches the public page at all; on a tour's overall, "am I still in it" cannot be
answered by leaving somebody out.

**Before the first stage finishes** the page says so: nobody has a classification yet, and it
fills in as each stage finishes.

## Questions this raises

**Can I run a tour whose stages are on different days?** Yes, and that is the ordinary case. One
event, one race per day, each with its own window, and the event's window covering all of them.

**Can one afternoon's two races add up?** Yes. Two races, both ticked as stages, and nothing else
is different.

**Somebody is leading the tour on two stages of three.** Look at the `Stages` column: they are
`2 of 3`, and with the "takes them out" rule they will be `Out` once the third is counted.

**A rider missed a stage and we want them to stay in.** Change the rule to a set time and press
`Save`. The classification is worked out again when it is next read; there is nothing to re-run.

**Nothing on the public page mentions stages.** Either the club has not ticked `Run stage races`,
or the event has not ticked `Add this event's stages up to one result`.
