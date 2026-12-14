# The box is connected but nothing is coming through

**Check it is actually reading.** Connected means the link is up. It does not mean the reader is
running.

The box's row shows which. If it is not collecting, start it — `Start` in Podium PC with the row
selected, `START` in Podium Mobile. Podium asks the box roughly every two seconds whether it is
reading, so the row is what the box says about itself rather than what was last asked of it.

## It says it is reading and still nothing arrives

Work down this list in order. Each one is cheap to check and rules out the one below it.

1. **Is anything crossing it?** Walk a transponder over the mat and watch the reads screen. This is
   the only test that proves the whole chain in one go, and it takes ten seconds.
2. **Is the antenna connected?** A reader with nothing plugged in reads nothing and reports no
   fault. Check both ends of every lead, not just the box end.
3. **Is it the right kind of transponder for that box?** A box set up for one will not read the
   other. UHF stickers and low-frequency chips are different hardware, not different settings.
4. **Is the mat where it can see them?** A mat too far from the line, lying on wet ground or folded
   back on itself reads a fraction of the field, and an antenna aimed at a steel fence reads worse
   than one aimed at nothing. See [where-to-put-the-mat.md](where-to-put-the-mat.md).
5. **Is the chip where it can be seen?** A transponder in a pocket, under a timing belt pulled
   round to the back, or taped to a frame against the ground is a chip the mat has to work hard for.
   See [where-the-chip-goes.md](where-the-chip-goes.md).

## Reads are arriving but not appearing in the results

The reads screen is the truth about the mat. If reads are there and the sheet is still empty, the
mat is fine and something about the race's setup is not.

- **The point is not the one this race is scored on.** The race names a finish, and a read at any
  other point is not a finish. Case and stray spaces do not matter — `FINISH`, `finish ` and
  `Finish` are one point — but the spelling has to be the same word, so `Finish line` is a
  different point from `Finish`.
- **The reads are before the gun.** A crossing earlier than the start time is never counted. If the
  gun is set to the wrong day or the wrong hour, every read is "before the gun" and the whole race
  scores nothing.
- **The chips are not matched to anybody.** A read from a chip nobody was given belongs to no
  entrant. At a finish those are counted for you as unmatched reads, which is the usual sign that
  the chips went out without being recorded against the people holding them.
- **The point is not named at all.** A read that arrived with no point on it means nothing to the
  scorer. Read [nothing-scores-at-all.md](nothing-scores-at-all.md).

## It stopped rather than never started

Read [reads-stopped-during-a-race.md](reads-stopped-during-a-race.md).

## A reader runs until it is told to stop

**There is no time limit on a reader and nothing stops one part way through a race.** If you have
read otherwise in an older copy of this help, that limit was taken out in September 2026 and Podium
PC never had it.

That cuts both ways, and the other side of it matters on a long day:

- **A reader left running keeps transmitting.** A UHF reader transmits the whole time it is on,
  which costs battery and puts a transmitter on the air for no reason. Stop a box when the race
  through it is over.
- **Switching a box off stops its reader first.** Podium does that for you rather than leaving a
  reader transmitting into a box nobody is watching.
- **A box that stopped by itself is a fault.** Power, battery, or somebody pressing a button. Go
  looking for the reason rather than starting it again and hoping.
