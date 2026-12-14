# The finish is there but the split is not

**A missing split does not stop somebody being scored.** They keep their position and their finish
time. Only the split column is blank.

## Check

Open the reads screen and look for that number at the split point. On the website that is the
event's `Raw data` tab, `Chip times`, where you can filter on the point, the box, a race number or
a chip code; in Podium PC it is the reads list; on the phone it is `Reads`.

What you find tells you which of two different problems this is:

- **No read at that point at all.** The mat missed them, or they went round it. Type the split in.
- **A read is there but no split on the sheet.** The read exists and is not being counted. The
  reasons for that are below, and typing a time in will not cure the cause.

## A read is there and still no split

- **The point is not the one the race is scored on.** A race names one split point, and a read at
  `Split 2` does nothing for a race whose split is `Split 1`. Case and stray spaces do not matter —
  `FINISH` and `finish ` are the same point as `Finish` — but the spelling has to be the same word.
- **It happened before the gun.** A crossing earlier than the start time is never counted, at any
  point. Chips are read while people mill about on the line, and a read from then would otherwise
  become somebody's split or, worse, their finish.
- **The chip was not theirs at that moment.** Chips are matched to a person as at the instant of
  the read, so a chip handed on after the race, or issued to somebody else later in the day, gives
  a read that belongs to whoever held it then.
- **It is a UHF code whose base was never recorded.** Those are refused rather than guessed at,
  because a guess puts another person's time on the line. See
  [where-chip-codes-come-from.md](where-chip-codes-come-from.md).

## Fix

Type the split in. It is the same as any other crossing: the number, the point name, and the time.
See [add-a-time-by-hand.md](add-a-time-by-hand.md).

Two things are worth knowing before you do:

- **A typed time never overrules a chip read.** Where both exist the chip wins, every time: it is
  stamped by the box at the moment the transponder went past, with nobody's reaction time in it.
  The typed one stays on file and stays visible, so nothing you enter is thrown away — but if the
  split is wrong because the READ is wrong, typing over it changes nothing. Throw the read out
  instead. See [one-time-looks-wrong.md](one-time-looks-wrong.md).
- **The number has to be in this race.** A time typed against 101 lands on the 101 in the race you
  typed it into, and is ignored for the 101 in the other one. An event that hands the same numbers
  out twice depends on this.

## The first crossing is the one that counts

A mat reads a chip several times as somebody runs over it, and again while they stand behind the
line getting their breath back. The split is the **first** of those, not the last, so a crowd of
reads at one point is normal and only the earliest is used.

Repeat crossings are gated by the point's `Gap`, which is 120 seconds unless somebody changed it:
inside that window a chip is still the same visit. On a lap mat the gap is what separates one lap
from the next, so a short lap and a long gap lose laps. See [lap-racing.md](lap-racing.md).

**A start point is the exception.** It takes the LAST read of the visit, not the first, because
people stand on the start mat waiting and the moment that matters is the one they left it. Finish,
split and lap points all take the first.

On the website you can see this for yourself: every crossing on the results table is underlined with
a dotted line, and clicking one shows the raw reads behind it — which read was `used`, which were
before the gun, and which visit each belongs to.

## If the split is missing for everybody

The mat is the problem. Read [box-connected-but-no-reads.md](box-connected-but-no-reads.md).

If the reads are on the box but never reached you, nothing is lost — pull them off afterwards and
the splits fill in. See [recover-missed-reads.md](recover-missed-reads.md).

## If the split is later than the finish

That box's clock is wrong, not the runner. Read [every-time-is-out-by-the-same.md](every-time-is-out-by-the-same.md).

## If the split opens a dead zone

Where the course has a stretch that is not raced, the split at the near side is what the deduction
is measured from. Somebody the near mat missed has nothing to measure from, so **no time comes off
them at all** and they keep their whole elapsed time. Typing the near-side split in is what fixes
that, and it has to be typed at that point by name. See [timing-points.md](timing-points.md).
