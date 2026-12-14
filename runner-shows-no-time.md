# Somebody is on the sheet with no time

The word beside them says which problem it is. They are not the same and they have different fixes.

## `no chip`

**Nobody ever gave them a transponder.** No mat can read somebody who is not carrying one, so this
is a desk problem rather than a timing one.

Either assign them the chip they actually wore, or type their time in. See
[add-a-time-by-hand.md](add-a-time-by-hand.md).

This is one of the two things the website's `Not ready` card exists to catch before the gun —
`Race setup > Not ready` lists everybody with no chip and everybody with no number, and the tab
heading carries a red count while any remain. Clearing it takes a minute at the desk and saves an
hour afterwards.

## `no finish`

**They were seen somewhere and never at the finish.** They started. The finish mat did not read
them, or they did not finish.

**If several people are missing, stop and read this before typing anything.** Several at once is
the mat or its link, not the runners — and the box has probably still recorded them. Every box keeps
its own log, so pull the reads back first
([recover-missed-reads.md](recover-missed-reads.md)), then check the mat
([box-connected-but-no-reads.md](box-connected-but-no-reads.md)). Typing a dozen times from a video
and then recovering the real reads leaves you a dozen times to check.

For one or two people:

1. Ask whether they finished. Half of these are genuine.
2. If they did, the finish mat missed them. Type the time in:
   [add-a-time-by-hand.md](add-a-time-by-hand.md).

## `query`

**Somebody was seen at the line but not by a mat that makes crossings.** A timing point can listen
to more than one box: a box *at* the point makes a crossing, and a box *watching* it never does. At
a finish, somebody seen only by a watching box becomes a query rather than a DNF — because something
saw them there, and calling that a did-not-finish would be a worse answer than saying you are not
sure.

Settle it the usual way: look at the reads, decide, and record it. See
[settling-a-protest.md](settling-a-protest.md).

## They finished but their time is before the gun

Podium ignores any read taken before the gun, because a finish mat parked near the start line reads
everybody warming up. If their real crossing is being thrown away, the gun is set wrongly, not the
read. Read [every-time-is-out-by-the-same.md](every-time-is-out-by-the-same.md).

## Nobody ran with that chip, and somebody ran without one

Those two sentences are usually the same event. A chip handed over at the line without being
recorded leaves one person with no time and one read belonging to nobody.

On the website, `Raw data > Chip times` shows reads that resolved to nobody — they are invisible
everywhere else, and they are usually where a wrong result starts. A read at the finish from a chip
nobody was given is counted for you as an unmatched read. Match the chip to the person and score
again, rather than typing a time: the read is the real measurement and it is still there.

## Recording what actually happened

A missing time is not always a fault to fix. When somebody genuinely did not finish, say so, and the
sheet stops looking broken:

On the website, `Raw data > Splits`, click their result and choose from:

- **What the times say** — the default. Podium decides.
- **Finished**, **DNF**, **DNS**, **DQ**, **Query** — set by a person, and that is recorded as a
  different fact from the times saying the same thing.
- A **note** beside it, shown with the result.

**`DQ` and `Query` are both kept off the public results** and stay in full view on your own screens,
which is exactly what you want while something is being decided.
