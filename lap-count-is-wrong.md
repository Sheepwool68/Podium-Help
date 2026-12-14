# The lap count is wrong

**Laps are counted as visits, not as reads.** A mat reads a chip six times a lap. Podium collapses
anything arriving close together into one visit, so six reads a second apart are one lap.

The setting that decides "close together" is the point's **`Gap`** — the number of seconds a chip
must be away before coming back counts as another crossing. It is 120 seconds unless somebody
changed it. On the website it is a column on `Race setup > Timing points` and a field in the point's
own dialog. See [timing-points.md](timing-points.md).

## The website checks this for you

Above the results on `Events > your event > Results`, Podium looks at every box and compares its gap
against the shortest time a chip has actually taken to come back to it. If the gap is too long it
says so, with the number to set:

> `0025A1` carries 3 points (Lap, Finish, Split 1) and is set to collapse crossings within 120s —
> but a chip has come back to it after 74s. Those two crossings count as one, so the later points get
> nothing and the finish can go missing entirely. Set its gap below 74s.

**Read that one first if it is showing.** Of the things that go wrong on this line it is the only
one that destroys a result rather than skewing it: two crossings merged into one means the finish
never appears, everybody scores as a DNF, and the race drops out of the published list altogether.

## Everybody has far too many laps

The gap is shorter than the time somebody spends near the mat, so one pass is being counted several
times. Raise it.

## Everybody has too few laps

The gap is longer than a real lap, so two laps are being swallowed into one. Lower it.

**It must stay shorter than your fastest lap.** That is the whole rule. A gap long enough to
swallow a lap will also drag the first lap into the start, which moves that rider's start time to
when they came back round.

A criterium where the leaders lap in 70 seconds needs a gap under 70, not the default 120. Set it
from the fastest lap anybody will ride, not the average.

## How a lap is actually counted

Worth knowing, because it explains results that look inconsistent:

- **The gap is measured against the previous read, not the previous counted lap.** A steady stream
  of reads arriving just inside the gap is therefore one long visit rather than every second read
  becoming a lap.
- **A lap point takes the first read of each visit.** A finish or a split takes the first read of
  the visit; a start takes the last.
- **In a race run for a set time**, reads after the gun plus that time do not count. The last lap
  is the last one completed inside the hour, not the one they were on when it ended.
- **In a race run to a lap count**, counting stops at the target. Somebody who kept riding past it
  did not finish twice, and their time is the lap that got them there.
- **One mat can be both lap and finish.** That is an ordinary criterium layout and it is handled: a
  point that is the lap and the finish does both jobs.

See [lap-racing.md](lap-racing.md) for setting a race up this way.

## One rider has an extra lap

**Look at the reads for that number first**, and which points they are on
([raw-data.md](raw-data.md)). It is nearly always one of three things, and they have different fixes:

1. **Two mats close enough that both caught them.** If the second box is only there to watch, set it
   on the timing point as `Watching it — never a crossing`. Its reads stop counting and the laps
   recalculate. See [timing-points.md](timing-points.md).
2. **A lap mat that also covers the start line.** The start is being counted as a lap. Name the
   start and the lap as separate points, in the order the race meets them.
3. **They really did go over the mat an extra time** — rode back round, or crossed to warm down. The
   reads are right about what happened.

**For the third case, `exclude` the extra read** on the website: `Raw data`, `Chip times`, filter `Who`
to their race number, and `exclude` the read that should not count. You are asked why, the read stays
on record marked `excluded`, and `put back` undoes it. The lap count recalculates. See
[raw-data.md](raw-data.md).

If it is still being decided, mark the rider `Query` in the meantime — that keeps the result off the
public page.

## One rider is a lap short

Usually the opposite of the above: the mat missed one pass. The reads screen settles it in a few
seconds — if there is no read for that lap, nothing has been miscounted and a crossing can be typed
in at the lap point. See [add-a-time-by-hand.md](add-a-time-by-hand.md).

If several riders are a lap short at the same point in the race, that is the mat or its link, not
the counting. See [recover-missed-reads.md](recover-missed-reads.md).
