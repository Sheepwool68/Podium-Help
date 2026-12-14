# The reads stopped part way through

**Nothing is lost yet.** The box holds every read it has ever taken in its own log. Anything that
did not reach you is still on it and can be pulled off afterwards.

Deal with the link first and the missing reads second.

## First, which of the two has happened

They look the same on a screen that has gone quiet, and they are not the same problem:

- **The link dropped.** The box is still reading and still writing to its own log; you simply are
  not seeing it. Nothing is being lost.
- **The reader stopped.** The box is there, the link is up, and it is not collecting.

The box's row says which. In Podium PC it is the box list on the `Boxes` tab; in Podium Mobile it
is the slot's line. The row carries whether it is collecting and when its last read arrived, and
Podium asks the box roughly every two seconds, so the row is current rather than remembered.

## Nothing stops a reader on a timer

**A reader runs until it is told to stop.** There is no time limit, no countdown and nothing that
stops a box part way through a field.

Podium Mobile used to stop one after two and a half minutes and that was removed in September 2026
for exactly the reason you are reading this page — a race is longer than that, and a reader that
stopped itself mid-field lost the reads it was put there to take. Podium PC never did it at all.

So a box that was reading and is now not reading **stopped for a reason**: it lost power, somebody
pressed stop, or it was switched off. Treat it as a fault to find, not as normal behaviour.

## Get it back

1. **Wait a few seconds.** Both apps keep looking on their own, so a box that dropped is picked up
   again and reconnects without anybody pressing anything.
2. **Look at the box itself.** Power and battery first: a flat battery is the commonest cause of a
   box that was fine and then was not. See [weather-and-batteries.md](weather-and-batteries.md).
3. If the link will not come back, read [box-will-not-connect.md](box-will-not-connect.md).
4. If the box stopped reading rather than the link dropping, start it again — `Start` in Podium PC
   with the row selected, `START` in Podium Mobile.

## A start or a stop that looks ignored

**Starting and stopping are requests, not switches.** The box accepts a stop only while it is
actually reading, so a stop pressed a second after a start can be ignored by the box and the row
will still say it is collecting. This is not the app failing to send it: Podium keeps asking, and
keeps asking while chip reads are still arriving, until the box says it has stopped.

Give a press a few seconds and watch the row rather than pressing again.

## Then fill the gap

Once it is back, pull the reads it took while it was away. See [recover-missed-reads.md](recover-missed-reads.md).

Do this before you publish anything. Reads recovered afterwards will change positions, and anybody
who already saw the results will have seen the wrong ones.

## What a dropped link does not do

It is worth knowing what you do **not** have to worry about while you sort it out:

- It does not stop the box reading.
- It does not lose reads. The log on the box is the record, and the copy you see is a copy.
- It does not touch the box's clock, so the times recovered afterwards are as accurate as the ones
  that arrived live.
- It does not affect any other box. The others carry on.

## If it keeps dropping

Move the phone closer, or put the box on the network instead of the radio if there is a router on
site. A box on the network is a far steadier link and it does not lose records.

Do not spend a race fighting it. Leave the box reading into its own log, time the race, and
recover the whole thing at the end.
