# Results and publishing

On the website: inside the event, the `Results` tab.

## Scoring a race

Pick the race. Podium works the result out from the reads and the setup — it is not a button you
press to "run" scoring, and it recomputes when something it depends on changes.

If nothing scores at all, Podium says why. See
[nothing-scores-at-all.md](nothing-scores-at-all.md).

## Layouts

The second dropdown on the `Results` card, beside the one that picks the race, chooses how the
result is laid out. There are eight, and they are the whole set — a club does not build its own:

- **`Overall`** — the ordinary placings.
- **`Net and gun`** — each person's own time and their time from the gun, side by side. For a race
  with a big field starting in one go, where both numbers matter.
- **`By category`** — placings within each age band.
- **`Splits`** — a column per point on the course. **A race can be shown this way before anybody has
  run**, which is when somebody usually wants to see the legs laid out.
- **`Handicap`** — the time less the handicap.
- **`Lap race`** — the lap columns beside the placings. A criterium is scored as a normal race, and
  this is how you see who was lapped.
- **`Leaderboard`** — the running order of a race that is happening now: where each person has
  reached, the leg they have just done, and their best of the day.
- **`Points`** — what each finisher earned.

**`Save` sets the layout the public sees**, along with the `public` tick beside it. There is no
separate button for it any more.

**The choice belongs to the race it was made on.** Pick `Splits` on the long course and switch to
the short course, and the short course opens on whatever was saved against it, not on `Splits`.
Switch back and the long course still has its own.

## Downloading the results as a spreadsheet

`Download`, beside `Print` on the `Results` card. You get a CSV file, which Excel, Numbers and
Google Sheets all open, named for the event and the race.

**It is the whole race, not the page or the layout on screen.** `Print` sends what you are looking
at, because that is a sheet for the fence. `Download` is the data behind it: every entrant, every
split as its own column, and the things no layout shows —

- first and last name, race number, gender, category and club
- **Member ID, email address and post code**, where the entry or your membership list carried them
- status, and the note behind a DQ or a query
- place overall, in category and by gender
- the time, the gun time and the chip time, plus the handicap, lap and points columns where the
  race uses them

Only a signed-in organiser can download their own event. The public results page has never carried
an email address or a post code and still does not.

**Open it in Excel with `Data`, `From Text/CSV` — not a double click.** Double-clicked, Excel
decides for itself what each column is and eats the leading zero on a post code: `0800` becomes
`800`, and a member number of `0042` becomes `42`. Importing lets you set those two columns to
`Text` and keeps them as they were. It is the same trap as the chip column on the way in.

**One file per race.** Running four races on the day gives four files; they have the same columns
in the same order and the race's name is a column in each, so they paste under one another into one
sheet.

**Nothing to download yet?** A race that has never been scored is worked out when you ask for it.
If another part of the system is scoring it that second, Podium says so rather than handing you an
empty file — press it again in a moment.

**Blank email and post code on an old event.** Those are cleared a set number of days after an
event ends, where your server is configured to clear them. The names, numbers and times are never
touched.

## What the public page looks like

The `Web Results` link in the tab strip opens it — one click from the desk to what everybody else is
seeing.

A live race **opens on the running order** rather than on the entry order, so the page is useful
before anybody has finished.

The event's own logo sits at the top of its results, with the headings in the logo's red, so a sheet
belongs to the club whose event it is. The same picture is at the top of the entry form — see
[online-entry.md](online-entry.md).

**Gender is a coloured letter** on the layouts that show it — `F` in pink, `M` in dark blue — with
the word itself on hover, because colour alone is no use to every reader and a sheet printed in
black and white would otherwise say only a letter. Anything else the entry says keeps its own first
letter in ordinary ink.

**Where to find a race on the public site**, what the badge on each race means, and how the list is
searched: [your-public-pages.md](your-public-pages.md).

## The live order, while a race is running

While a race is inside its window the page can show **who is where on the road**: the point each
competitor was last seen at, the gap to the leader and the interval to the person in front.

**Your own pages always show it.** Whether the public sees it is one tick for the whole club —
`Show the live order on public results`, on the `Club` tab — and not a question asked again on
every race.

**It is provisional.** A mat that misses somebody moves them until you close the gap. A club that
would rather the public waited for finishers turns the tick off.

## An event's overall, where the stages add up

A stage race carries an extra sheet beside its races: **`Overall`**, every stage's time added
together, lowest total first. The heading says how many stages it is of, and a name on it opens
the stages behind that total.

See [stage-racing.md](stage-racing.md).

## A dead zone has no column

Where the course holds a dead zone — a stretch that was not raced — **that point gets no column in
the table**, because it is not a leg of the race. The split at the near end keeps its own column,
leg and placing, and the waiting appears in full on the entrant's own card, opened by their name.

See [timing-points.md](timing-points.md).

## Publishing — making results public

**A race's results are public from the start.** On the `Results` tab, pick the race: the `public`
tick is already on. There is nothing to press to publish.

**To hide a race**, untick `public` and press `Save`. Tick it and `Save` again to put it back. The
tick does nothing until `Save` is pressed.

**An event with no public race is deliberately absent from the public site** rather than listed and
empty. So an event that "is not showing" has had every race unticked, or has no races, or nobody has
finished yet.

**To take the whole event off the public site** — a rehearsal, a test event — there is one tick for
that instead: `Show this event on the public site`, on the `Online entry` tab. It takes the page,
the results, the entry form and the logo down together. See
[your-public-pages.md](your-public-pages.md).

## The order of the placings — chip time, gun time, or across the line

**A standard race is ranked on chip time unless you say otherwise** — each person timed from their
own start crossing. So somebody who crossed the finish first can be placed behind somebody who
started further back and ran faster. That is correct, and it is the commonest "the result is wrong"
complaint there is.

Click the race on `Race setup` to open it, and set `Ranked on`:

- `Chip time` — their own start to their finish. The default for a standard race.
- `Gun time` — the wave start to their finish, whoever crossed the start mat when.
- `Order across the line` — first over the line wins. What a handicap race with staggered starts
  wants.
- `Adjusted time` — their time less their handicap.
- `Laps, then the last one completed` — the default for a lap race.
- `Points`.

`Default for the format` chooses for you, and gets every ordinary race right.

`Print` produces a sheet for the fence.

## Giving somebody a result the times cannot give

Some results are not a time. Set it against the entry:

- **Finished**
- **DNF** — did not finish
- **DNS** — did not start
- **DQ** — disqualified
- **Query** — not sure yet

**DQ and Query are both kept off the public results.** They stay in full view to you.

Leaving it on `What the times say` puts the engine's own answer back, so a status can be taken off
again with nothing lost. Setting one leaves every crossing alone.

## Handicaps

**First decide which kind of handicap race it is**, because getting it the wrong way round turns the
result upside down.

- **Everybody goes together, handicap comes off afterwards.** Tick `handicap` on the `Results` tab.
  The race is ranked on each rider's time less their handicap.
- **Riders go off at staggered times.** The start *was* the handicap, so nothing comes off
  afterwards and the first over the line wins. Set the race's `Ranked on` to `Order across the
  line`, and do not tick `handicap` as well. If each rider's own time should be right too, give each
  group that goes off together its own wave start.

### Entering the handicaps

- **One person:** click their name in the `Entrants` card and fill the `handicap` box beside the race.
- **Everybody at once:** a column in the file you import, headed `handicap`, `handicap time`,
  `handicap mark`, `hcap` or `h/cap`.

Written as `h:mm:ss`, `m:ss` or plain seconds — `1:05:00`, `5:30` or `330`. A handicap the import
cannot read is reported by line number, and that person is entered without one.

## Points for a series

**Tick `points` on the results pane.** Nothing about points is shown until you do, so a club that
does not score a season sees one tickbox and no choices to make.

Then say how a place is turned into points. There are three ways, under `worked out`:

**1. By a step down from first.** `first gets` the top number, `less per place` is how many fewer
each place after first earns, and `never below` is the fewest anybody takes. 50, 2 and 10 gives
50, 48, 46 and so on, and nobody drops under 10.

**2. By a ladder you type in.** `from first place`, as a list: `10, 5, 3, 2, 1` is first place 10
down to fifth 1, read in the order you type them. A championship scoring 10-5-3-2-1 is not a step
down from anything, which is what this is for. Write `8=4` to give one place its own number out of
sequence, and leave a place out to make it worth nothing. **`every race here`** stores the ladder
for the whole meeting instead of the one race.

**3. By hand, below, only.** No place scores at all, so the awards below are the whole of it — for
a club that gives points for turning up and marshalling but does not place on them.

### Who somebody is placed against

**`placed`** decides the group a finisher is ranked inside: overall, in their category, in their
gender, or in their category and gender. It applies to the ladder as much as to the step down, so
*in their gender* on a `10, 5, 3, 2, 1` ladder pays the first man and the first woman ten each.

**`members only`** scores a place only for people on your members list **on the day of that race**.
Everybody else is left out of the points order entirely, so the first member home takes first
place's points rather than third place's. Membership is judged at the race date, which is what the
joined and expiry dates on the list are for ([your-club.md](your-club.md)).

### Points the finishing order cannot describe

Below the modes is a line for giving points by hand: **`give number`**, how many **`points`**, and
**`for`** a reason in your own words — marshalling, a prime, laps led, turning up at all. Half
points are allowed and **a negative number takes points away**.

A hand-given point is **added** to whatever the place was worth, whichever way the race works its
places out. The reason is kept with it, because somebody asking about a standing months later is
shown it.

### What the points add up over

**Finishers only**, in every mode.

**Points add up over every event in the same series, matched by name and date of birth** — so a name
or a date of birth typed differently at one event in the season is a competitor who splits into two
standings. Put the event in a series on the event header.

## Somebody protests a result

Go to the raw reads rather than arguing about the sheet. See [raw-data.md](raw-data.md). Every read
the box took is kept exactly as it recorded it, and that is what settles it.
