# Everybody's time is out by the same amount

Two different faults look identical on the sheet. Which one it is depends on whether the times from
your other mats agree.

## The website tells you before you work it out

Open `Events > your event > Results`. Above the table, Podium compares every box in the event
against the server's own clock and says what it finds:

- **"`0025A1` (Finish) is 5m 12s ahead of this server. Every time it contributed is out by that
  much."** — a box whose clock is wrong by more than two minutes. The figure is how far out it
  is; a box that is AHEAD of the server needs its correction the other way round.
- **"`0025A1` (Split 1) has taken no reads in this event's window."** — a box that is standing on a
  point and delivering nothing. That is a different page:
  [box-connected-but-no-reads.md](box-connected-but-no-reads.md).
- **"Every timing box agrees with this server's clock."** — nothing to do.
- **"No timing points yet"** — no box is standing anywhere, so nothing can be scored at all.

This sits beside the results rather than somewhere out of the way, because a box an hour out
produces times that are wrong by an hour and look entirely reasonable on the page.

## Every mat is out by the same amount

**The gun is wrong.** Correct the start time and score again. Nothing else needs touching, and no
reads are affected.

On the website the gun is the wave's: `Race setup > Wave starts`, then the wave's own time. In
Podium PC it is the scoring box, then `Save`.

A gun out by an hour or more is nearly always a wave time typed for the wrong day or the wrong hour.
Check the date as well as the time.

## One mat is out and the others are right

**That box's clock was wrong.** A box takes its time from GPS. One that never saw the sky, or that
somebody set by hand, stamps everything the same amount out.

You will usually spot it as something impossible: a runner reaching halfway after they finished.

Correct the box, not the point. See [correct-a-box-clock.md](correct-a-box-clock.md).

## How to tell them apart in thirty seconds

Pick one person who has times at several mats and read their crossings across the row:

- **Every point out, in step** — the gun.
- **One point out, the rest sensible** — that box.
- **One point out for one person only** — not a clock at all. Read
  [one-time-looks-wrong.md](one-time-looks-wrong.md).

## Everybody is a few seconds fast

**Check what your start point is doing.** If a mat at the start is named as a start point, Podium
times each person from when they crossed it rather than from the gun, which is what you want in a
big field. If it is not, everyone is timed from the gun and the people at the back look slower than
they ran.

That is a setup choice, not a fault. Leave it alone mid race.

## Everybody in one wave is out, the rest are right

That wave's gun. Waves each carry their own, which is the point of them: fix the one and the others
are untouched. See [wave-starts.md](wave-starts.md).

## Do not fix this by editing times

There is no need and it will cost you the audit trail. Both corrections above are applied when the
results are worked out. The reads keep exactly what the box recorded, so a correction can be
changed or removed and everything recalculates.

Editing a hundred crossings by hand also throws away the one thing that makes the next race right:
the box is still wrong, and the next race through it will be wrong too.
