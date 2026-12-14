# What the words mean

The vocabulary Podium uses, and what each thing actually is.

## The kit

**Chip** — what the competitor carries. Also called a **transponder** or a **tag**. It is the thing
a box reads, and it is what ties a time to a person.

Two kinds, and **a box set up for one will not read the other**:

- **Active tags** — battery powered, and they announce themselves.
- **UHF tags** — no battery, powered by the reader as they pass.

**Chip code** — the identity on the chip. It is what the box actually reports, and what Podium
matches against an entrant to turn a read into somebody's time. Think of it as the chip's serial
number: the competitor has a race number, and the chip has a chip code, and part of setting an event
up is saying which belongs to whom.

**An active tag from RFID Timing is three letters and three numbers** — `RFI015`. The zeros are part
of the code. See [where-chip-codes-come-from.md](where-chip-codes-come-from.md).

Chip codes can be written in decimal or in **HEX**, which is the same code written a different way —
`27522009` and `1A3F3D9` are one tag. It changes the writing, not the chip, and it applies to UHF
codes only: an active code like `RFI015` is unaffected. There is a setting for it in Podium PC, for
every box or for one, and in Podium Mobile. **It matters because a results file keeps the writing**,
so the box and the package at the other end have to agree. See **Decimal and hex** below.

**Podium will not guess a chip's format.** A code whose format was never recorded is refused rather
than read the wrong way, because guessing puts somebody else's time on the line.

**Box** — the timing unit at the side of the track, sometimes called a reader. It has the antenna or
mat, it reads chips, it stamps each one with its own clock, and it keeps its own log.

**The kinds of box RFID Timing makes**, because the help talks about them by name:

- **EchoActive** — reads active tags. Some also read UHF; the ones that do have an `Active`/`UHF`
  toggle on their own screen, and the ones that do not have no toggle at all.
- **EchoActive Nano** — a small active-only box with no screen and no sockets but a USB-C lead and
  a mobile connection. It reads from the tags' own broadcasts, keeps everything in its own memory,
  and sends over 4G. See **The Nano** in [podium-pc.md](podium-pc.md).
- **Ultra** and **Joey** — older boxes, UHF only, with no touchscreen. Their settings are set from
  Podium PC rather than on the box.

**Dongle** — a small USB stick that gives a PC or phone a Bluetooth link to a box, for when there is
no network. **A dongle link is not a relay** — see the Relay entry below.

**Relay** — several EchoActive boxes covering one timing point, where one of them carries the others'
reads back to you. It is box to box. The Bluetooth link from a PC to a dongle is a different thing
and is never called a relay.

## What a box produces

**Read** — one sighting of one chip by one box, with the time on that box's clock. A mat takes
several reads of the same chip as somebody crosses it.

**Crossing** — the read that counts. Out of all the reads of one person at one point, one of them is
their crossing: **the first read for a finish, the last read for a start.**

**Gap** (the website control; also called the **gate**, and the **lap gap** in Podium PC) — how long
a chip must be away from a point before coming back counts as a fresh crossing rather than more of
the same one. 120 seconds unless somebody changed it. It must be longer than anybody stands near the
mat and shorter than the quickest genuine return, and when it is not, Podium says so above the
results with the number to set. See [timing-points.md](timing-points.md).

**Visit** — one approach to a point, however many reads it took. The reads of one visit collapse into
one crossing; which read is taken depends on the kind of point — a start takes the last, everything
else the first.

**Unmatched read** — a read at a finish from a chip nobody in the event was given. It is invisible on
the results, it is counted for you, and it is usually where a wrong result starts: a chip handed over
at the line without being recorded. See [raw-data.md](raw-data.md).

**Excluded** — a read marked as not counting, with a reason, without being deleted. `put back` undoes
it. The reads themselves are never rewritten.

**Rewind** — asking a box for reads out of its own log, after the event or after a link dropped.
See [recover-missed-reads.md](recover-missed-reads.md).

**Backlog** — how many reads are still waiting to reach the server. Wait for it to reach zero before
packing up.

**RSSI** — how strong a chip's signal was, as the box reported it, and it is the strongest moment of
the crossing rather than an average. **It is a relative number, not a measurement to compare between
sites**: use it to tell a solid crossing from a marginal one while you are setting a mat up, on the
kit in front of you. A read counts the same whatever its RSSI, and nothing is scored differently
because of it. Podium PC shows it as a column in the reads list.

**Pings** — on a Nano, how many separate sightings of the tag made up one crossing. A healthy
crossing is several; one is a tag that was only just seen, and worth knowing about when you are
placing the box.

### Decimal and hex — the same code written two ways

**A UHF chip's code is a number**, and decimal and hex are two ways of writing that one number. The
tag that reads `27522009` in decimal reads `1A3F3D9` in hex. It is the same tag, the same chip and
the same read — only the writing differs, the way twelve and a dozen are the same count.

**An EchoActive transponder code is not a number at all.** It is six characters, like `RFI015` or
`NCC001`, so there is nothing to convert and it comes out the same whichever way the setting is
left. If your event reads only active chips, this whole business does not touch you.

**Why it matters: a file keeps the writing, not the number.** Hand a scoring package `27522009` when
it has `1A3F3D9` on its start list and it matches nobody — not a wrong result, no result, and the
runner simply is not there. So the box, the export and the package at the other end all have to
agree, and it does not matter much which they agree on.

**And you cannot always tell by looking**, which is the trap. `27522009` is a perfectly good hex
number as well as a decimal one, so a column of all-digit codes could be either and nothing in the
file says which. That is why Podium PC asks you — `Write chip codes as` on the export — instead of
guessing. A code with a letter `A` to `F` in it can only be hex, and is read that way whatever the
setting says, because that much is arithmetic rather than a guess.

**One reader can produce both over its life**, so a code is remembered along with which way it was
written when it arrived. Where that was never recorded, the export falls back on what you tell it.

To change which way a box sends them, see `Output chip code in HEX` under Podium PC's settings, or
`Chip code output` for one box on its own.

## How a race is described

**Event** — everything run at one venue on one occasion, over one day or several. Everything else
lives inside one.

**Race** — one race within the event. It has a window, which is the span it can be timed in.

**Wave** — a gun. Everybody in it is timed from that moment. A race with two starts is two waves.
See [wave-starts.md](wave-starts.md).

**Category** — any class an entry is scored in: an age band, a grade, a division. Results within a
category are split by gender. See [categories.md](categories.md).

**Timing point** — a box and what it is for. `start`, `finish`, `split`, `lap`, `spotter`, `entry scan` or `dead zone`. Until a
box is standing somewhere, its reads are just chips that went past something. See
[timing-points.md](timing-points.md).

**Split** — a time on the way round. **Lap** — counts laps. **Spotter** — out on the course for the
commentator, and it never gives anybody a time.

**Entry scan** — a point at the registration desk. The chip going over it enters that person
rather than timing them, and afterwards answers them with their own result. See
[entrants-and-numbers.md](entrants-and-numbers.md).

**Dead zone** — a stretch that was not raced: a level crossing, a ferry, a marshal holding the
field. It is **one point**, standing where the clock starts again, and the waiting comes off every
elapsed time below it. See [timing-points.md](timing-points.md).

**Stage** — one race of an event whose races add up to a single result. **Tour** is the event
those stages belong to, and the added-up result is the **classification**, shown as **Overall**.
See [stage-racing.md](stage-racing.md).

**Multi-sport** — a triathlon, duathlon or aquathlon. Podium has no field for the sport: it is read
off the race's name, then its course, then the event's name. See
[your-public-pages.md](your-public-pages.md).

## Your club, and the people in it

**Podium cloud** — the website: events, entries, scoring and results. The name matters mostly where
a licence does not include it.

**Club** (the `Club` tab) — the account that owns the events and the boxes. What is set there
applies to every event it runs. See [your-club.md](your-club.md).

**Client** — somebody a timing business scores **for**. A club timing its own races has no clients;
it is not its own customer. An event attached to a client appears on that client's season page
instead of the timer's own.

**Season page** — the club's or client's own public page of what is coming up and what has been, at
`/c/their-name`. **Not** the results list, which is what has already been published. See
[your-public-pages.md](your-public-pages.md).

**Member** — somebody on the club's own membership list, which outlives every event. A
**membership** has a joined date and an expiry, and both are judged as at the race date wherever
membership matters.

**Waiver** — the wording an entrant must agree to before the form will take their entry. Every
save is a new version, and each entrant stays recorded against the one they were shown.

**Discount code** — what one person types on the entry form to pay less, as against a **price**,
which is what everybody pays. See [prices-and-payment.md](prices-and-payment.md).

## Kinds of time

**Gun time** — from the wave start to their finish.

**Chip time** — from their own start to their finish.

**Adjusted time** — their time less their handicap.

**Handicap** — either kind, and they are not interchangeable. **Released at staggered times**, where
the winner is first over the line and each group is its own wave; or **taken off afterwards**, where
everybody starts together and each rider's mark comes off their time. Swapping one for the other
inverts the result. See [wave-starts.md](wave-starts.md).

## On a result

**`no chip`** — no chip is against that person, so nothing read can be theirs.

**`no finish`** — they have a chip but nothing was read at the finish.

**`by hand`** — the time was typed in rather than read from a chip. See
[add-a-time-by-hand.md](add-a-time-by-hand.md).

**DNF, DNS, DQ, Query** — did not finish, did not start, disqualified, not sure yet. DQ and Query
are kept off the public results. See [publish-results.md](publish-results.md).

A status somebody sets outright is a different fact from the times saying the same thing, and the
result says which it is. A `query` also appears on its own where somebody was seen at the finish only
by a box that is watching the point rather than at it.

**Not ready** — the website's name for the two ways somebody silently gets no result: no chip, and no
number. Its card on `Race setup` lists them, and the tab carries a count while any remain.

**`Racing`** — on the course, in a race that is still running. Not a fault: it is the ordinary
state of everybody in a race that has not finished.

**`Out`** and **`Awaiting`** — on a tour's overall only. `Out` means a stage is missing from their
total, so there is no total to show; `Awaiting` means a stage they were in has not been settled
yet. Neither is a verdict on any race they rode. See [stage-racing.md](stage-racing.md).
