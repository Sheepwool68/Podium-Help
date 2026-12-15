# Your pages on the public site

Five addresses, and it is worth knowing which is which before handing one out.

| Address | What it is |
|---|---|
| `/c/your-club-name` | **Your season page** — the races ahead and the races behind |
| `/event/123` | **One event's own page** — its programme, its entry form, its results |
| `/results` | Every published result on the server, narrowed by searching |
| `/enter` | Everything open for entry on the server, every club's |
| `/my-entry` | Where an entrant finds their own entry back, and corrects their own details |

**`/c/` is the one to print.** It goes on a website, a poster or a race number and stays right all
year without anybody editing it. `/event/123` is the one to send about one race.

**The bare address works too.** `podium.rfidtiming.com/your-club-name`, with no `/c/`, opens the
same season page — because that is what people type, and what somebody reading a club name off a
poster will try.

`/event` and `/results` and `/c/` are meant to be found by a search engine; a club putting an
address on a poster wants it findable by the name of the race. `/enter` and `/my-entry` are not
indexed, because they handle somebody's own details.

**`/my-entry` is the one that answers the desk's email.** An entrant gets in with their reference and
their surname, with no account and no password, and can see their number, their races, their result
and what you hold — and correct nine of their own details, their date of birth included. What it will
not let them touch is their number, their races, their chip or their payment. It is set out in full
in [online-entry.md](online-entry.md).

## Your season page

Coming up first, soonest at the top, then backwards through the past. **Those are two different
orders in one list and it is not an accident** — the next race is the thing somebody came for, and
last year's is the thing they look up.

**It links, it does not duplicate.** Each row goes to that event's own page, where the programme,
the entry form and the results already live. **A finished race goes straight to its results.**

Four kinds of thing are on it — a race happening now, one still to come, a shop that is open, and
the archive — and they are told apart by the edge of the tile **and by the one word on the right**,
never by colour alone.

**A timing business and a club get this differently.** Where an event is scored for a client, it is
on **that client's** page and not on yours. A timer scoring for three clubs hands each of them
their own address, and their own page lists only the events with no client on them. So **this link
thins out as events are attached to clients** — worth knowing before putting it on a website rather
than after.

Your address is minted when the club is first named, and **it does not change when the name does**.
Where a name is already taken, the new one is numbered from where that name has got to.

**A race moves out of `Coming up` when it ends**, not at midnight — the bands are worked out on the
clock, not on the date, so a race that finished at 11:00 is not still at the top of the page at
11:28.

**A membership or a shop is not an occasion**, and the page stops pretending it is: a season
membership whose "races" are its tiers keeps only the dates that are true of it. No date column on
the calendar, no start time beside each tier, and the card on the event's page is called
`What is on offer` rather than `The programme`.

## An event's own page

**The address a club gives entrants**, and it has to work in all three seasons of its life: before
entries open, while they are open, and for the years afterwards when the only thing anybody wants
is the results. A printed address cannot be changed after the fact, so the page is built around
whichever of those it is in.

**Each race takes a line of its own**, the full width, with its format readable, its distance where
the name has not already said it, and its finisher count at the end. Every race, however many
there are.

**`See the results` appears once the first gun has gone**, and not before. It used to appear on an
event set up ahead of time with its boxes already pointed at it, which was a button to an empty
sheet. **The first gun, not the event's own start** — a club setting Saturday 00:00 to 23:59
around a 10:00 race does not get the link at midnight.

## The results list

**The whole history is reachable.** It is paged, fifty events to a page, and every page costs the
same — the hundredth answers as fast as the first.

**The search covers the event's name, its venue, the club, the series and the names of its races.**
Every word has to match, so two words narrows rather than widens. Wildcards are escaped, so a race
called `100%` is found by typing the sign. There is a year to pick as well.

### The badge on each race

A race is badged `Triathlon`, `Duathlon`, `Aquathlon`, `Cycle`, `Run` or `Swim`, and nothing says
what it is directly — **it is read off what you typed**, in this order:

1. **The race's own name**, where it says a sport outright, and **a name that spells its legs out
   is the multi-sport they add up to**: "Enticer : 250m Swim - 7km Bike - 2km Run" is a triathlon,
   not a cycle race.
2. **The course** — its timing points. Swim, Bike and Run points make a triathlon however the race
   is named.
3. **The event's name**, last, because a typed name is weaker evidence than a course. A day called
   "Swim Bike Run" is a triathlon day.

**Whole words only.** "Industrial" is not a triathlon and "Runway Dash" is not a run.

**A race that matches none of it carries no badge at all**, and that is deliberate: "10k" is a run
nine times in ten and a time trial the tenth. **Nobody can correct a badge** — there is no field
for it — so a wrong one in public would be worse than none.

Only the words a **leg** is called count towards a multi-sport. A crit, a kermesse and a time
trial are whole races rather than legs, so "Crit and Kids Run" is a `Cycle` and not a duathlon.

## Your club's mark on all of it

Upload the logo on the event's `Race setup` tab, in the `Logo` box. It then sits at the top of:

- the entry form
- the event's own page
- your season page
- the results, both a race's own sheet and the list in the middle

**Upload it once, not to every race.** Where the event has no logo of its own, the page uses the
most recent of your events that has one. **So putting a new logo on the event you are working on
changes what every later page shows.**

**An event taken off the public site is not borrowed from.** Its logo comes off the public site
with it, so if the only event you uploaded to is hidden, there is no mark until you upload to one
that is on the site.

**The list at `/enter` carries no logo**, because it lists every club's open events at once and
there is no one club to put a mark on. Send entrants to your own event instead — from your season
page, or the link on `Public entry`.

## Taking an event off the public site

`Online entry` tab, the `Public site` card, **`Show this event on the public site`**. On by
default; untick it for a rehearsal or a test.

**One tick, one meaning.** Off, and the public gets the same answer they would for an event that
does not exist: no page at `/event`, nothing in the results or in the list of what is open, no
entry form even on a link somebody kept, and no logo.

**Nothing is deleted and nothing changes for you.** Scoring, the results editor and your own
screens carry on exactly as they are. **You cannot see it working from this screen** — nothing on
it changes either way. Open the public site to check.

This is the answer to a test event sitting in your public results for ever. Deleting it is not:
it is the club's own dry run, and the reads belong to it.

## Moving about the public pages

A race's results, a season's points table and a tour's overall are each **an address of their
own**. So the browser's Back button closes the one you opened and puts you back on the list, which
is what it looks as though it should do. A link to any of them can be sent to somebody and it
opens on the thing itself.
