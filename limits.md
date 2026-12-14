# What Podium will not do

Read this before answering any question that starts "can Podium...". If a thing is not described in
these help pages, assume it does not exist and say so.

## It will not guess

- **It will not pick your finish.** No finish named, nothing scored, and it says so.
- **It will not invent a start.** No gun set, nothing timed, and it says so.
- **It will not guess a chip format.** A code whose format was never recorded is refused rather
  than read the wrong way, because guessing puts somebody else's time on the line.
- **It will not match a point name that does not match.** No fuzzy matching. `Finish` and
  `finish line` are different points.

## A time typed at the event will not overrule a chip

A time typed in at the event — `By hand` in Podium PC or Podium Mobile — fills a gap. Where the chip
was read, the chip's time stands. There is no setting for this.

**Overruling the mats is a separate, deliberate job, done on the website afterwards**: `exclude` or
`correct…` a single read, or put a time straight into `Splits`. Each is marked, keeps its reason, and
can be undone. See [raw-data.md](raw-data.md).

## It will not change a read

Every correction — a clock, an excluded read, a corrected read, a hand-edited split — is applied when
results are worked out. The stored read always says what the box actually recorded, and that is
deliberate: it is what settles an argument about a result.

## It will not delete a read — unless the server is set to

Podium PC, Podium Mobile and the website never delete a read.

**The one exception is a retention window on the timing server.**

**On podium.rfidtiming.com, the server RFID Timing runs, chip times are kept for 30 days from the
read.** Past that the race is scored from the splits already worked out and stored, and those splits
are the only thing left to correct. **If a protest might come in late, settle it inside the 30
days.**

The window belongs to the server, not to the software: a club running its own timing server may have
a different number or none at all, and off is what every installation does until somebody sets it.
**`Chip times` on the `Raw data` tab says which applies**, so check there rather than assuming the 30
days. See [raw-data.md](raw-data.md).

## Some things are deliberately not offered

- **It will not guess what sport a race is.** The badge on the public results list is read off the
  race's name, then its course, then the event's name, and a race it cannot read from those carries
  no badge. **There is no field for it and nobody can set one** — a wrong badge in public would be
  worse than none. See [your-public-pages.md](your-public-pages.md).
- **A dead zone cannot be used with `Order across the line`.** The waiting comes off every elapsed
  time, and it does not come off the clock at the line, so the two orders are not the same once the
  field has been held in batches. See [timing-points.md](timing-points.md).
- **Stage racing is not on anybody's screen until the club turns it on**, and turning it off again
  does not undo a classification. See [stage-racing.md](stage-racing.md).
- **A discount code never comes off merchandise** — the entry or the membership only. See
  [prices-and-payment.md](prices-and-payment.md).
- **A waiver takes plain text and nothing else.** No formatting, no images, and no links somebody
  would have to open to find out what they agreed to. See [your-club.md](your-club.md).
- **Taking an event off the public site cannot be seen from the club's own screens.** Nothing there
  changes either way — open the public site to check. See [your-public-pages.md](your-public-pages.md).

## Boxes

- **A reader runs until it is told to stop.** There is no time limit on one. A UHF reader transmits
  the whole time it is on, so stop a box when the racing through it is over — but nothing will stop it
  for you, and a box that stopped by itself is a fault rather than a limit.
- **Three connections at once over the network, one over Bluetooth.**
- **Podium PC and Podium Mobile cannot start or stop a box that reports over 4G.** Those boxes hold
  no link to the machine at the event, so there is nothing there to start or stop them with. The
  website can: see [command-a-box.md](command-a-box.md). **Rewinding is the exception** — Podium PC
  can rewind a 4G box, and stop it rewinding, through the timing server. Podium Mobile cannot. See
  [recover-missed-reads.md](recover-missed-reads.md).

## If you are asked something not covered here

Say you do not know and point them at RFID Timing. A confident wrong answer during a race is worse
than no answer.
