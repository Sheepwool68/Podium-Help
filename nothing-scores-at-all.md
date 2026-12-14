# Nothing is scoring at all

Podium says why. In Podium PC and Podium Mobile there are only two reasons it refuses to score a
whole race, and it prints the one that applies.

## "No gun has been set for this race, so nothing can be timed."

**Set the start time.** Every elapsed time is measured from it, so without one there is nothing to
measure from.

- **Podium PC:** the scoring box, then `Save`.
- **Podium Mobile:** the gun comes down with the field from the timing server. If the event has a
  wave start it is already there.
- **On the website:** the gun is the wave's. `Events > your event > Race setup > Wave starts`, then
  `add wave start` on the race.

## "No finish has been named, so nothing can be scored."

**Tell Podium which mat is the finish.** It will not guess, because guessing wrongly gives everyone
the time they reached a drinks station.

- **Podium PC:** the scoring box, then `Save`.
- **Podium Mobile:** it asks the first time you pick a race, and only offers points that have
  actually taken reads.
- **On the website:** the point's `Kind` on `Race setup > Timing points` is what makes it a finish.

## About the name matching

The finish has to be the same point as the one on the reads, but it is matched the way a person
would read it rather than byte for byte:

- **Case does not matter.** `FINISH`, `Finish` and `finish` are one point.
- **Spaces at either end do not matter.** A name pasted in with a trailing space still matches.
- **The spelling does matter.** `Finish line` is a different point from `Finish`, and a race whose
  finish is named one of those while the box sends the other scores nobody at all. It looks exactly
  like a mat that did not work.

This is the same rule everywhere — the apps and the server agree on it — so a name that works in one
works in the others.

## The website does not refuse in the same way

A race on the website is scored on the server, and it is more forgiving about a missing gun than the
apps are: a race with nobody in a wave is **timed from the race window instead of a gun**. The
`Races` card says so on the race, with `N in no wave` beside it.

So on the website "nothing scores" is more often one of these:

- **The race window is wrong.** If the race's own start and end do not cover the day it was run, its
  reads fall outside the window and none of them count.
- **Nobody has a chip or a number.** The `Not ready` card on `Race setup` lists exactly those two
  cases, and the tab heading carries a red `N not ready to start` while any remain. Somebody with no
  chip cannot be read, and somebody with no number cannot be matched to a typed time.
- **The results are held.** A race can be scored and simply not shown. See
  [publish-results.md](publish-results.md).

## Everybody says `no finish` and there is no message

The race is scoring. The finish mat is not delivering. Read
[box-connected-but-no-reads.md](box-connected-but-no-reads.md).

## Everything scores but every time is wrong by the same amount

That is a clock, not the setup. Read [every-time-is-out-by-the-same.md](every-time-is-out-by-the-same.md).

## Seeing which read was used, and which was thrown away

On the website every crossing on the results table is clickable — they are underlined with a dotted
line — and clicking one opens the raw reads behind that crossing, marked:

- `used` — the crossing the time was taken from.
- `pre-gun` — before the gun, so discarded.
- a visit number, so repeat reads at one point are visible as the one visit they are.

That list answers "why has this person got that time" faster than any amount of staring at the
sheet, and it is also what settles an argument about somebody else's. See
[settling-a-protest.md](settling-a-protest.md).

## The field is empty rather than unscored

Nobody is listed at all, with no message. You have not pulled a field for this race yet, or you have
the wrong race selected. Use `Choose race` and check the name. See
[runner-missing-from-results.md](runner-missing-from-results.md).
