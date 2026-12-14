# One person's time is wrong

**Podium takes the first read of a crossing, not the last.** A mat reads a chip several times as
somebody runs over it, and again while they stand behind the line getting their breath back. The
moment they crossed is the first of those.

So a time that is a few seconds late is usually not this. Work through the list below.

## Look at the reads behind the time first

On the website, every crossing on the results table is underlined with a dotted line. Click it and
you get the raw reads behind that one crossing, each marked:

- `used` — the read the time was taken from.
- `pre-gun` — before the gun, so discarded.
- a visit number, so a burst of reads at one mat is visible as the single visit it is.

That answers "why has this person got that time" in one look, and it is the thing to have open
before you change anything.

## Their time is minutes too slow

They were read at another mat that is named as the finish, or they walked back over the finish mat
and the first crossing was missed. Check the reads screen for that number and see where the reads
actually are.

## Their time is faster than they ran

Something read them before they finished. Two mats close together, or a finish mat that also covers
the start line. Look at which points have reads for that number.

## Their time belongs to somebody else

**A chip is matched to whoever held it at the moment of the read**, not to whoever holds it now. So
a chip handed to a second rider in the afternoon gives the morning's reads to the morning's rider
and the afternoon's to the afternoon's — correctly — but a chip that was swapped at the line and
never recorded gives both to the person on the paperwork.

Check who the chip was issued to, and when, before deciding the time is wrong. See
[where-chip-codes-come-from.md](where-chip-codes-come-from.md).

## The start is wrong, not the finish

**A start is the last read of that visit, deliberately.** They roll onto the mat and wait for the
gun, so the first read is them arriving and the last is them leaving. If somebody's start looks
late, check they did not come back past the start mat on a lap.

## You know the right time

Type it in. Which app you are in changes what that does, and it matters:

- **In Podium PC and Podium Mobile** a typed time fills a gap and nothing more. If the chip gave a
  time at that point, the chip keeps it — the typed one is stored and visible but not used. The chip
  is the measurement: stamped by the box to the millisecond with nobody's reaction time in it.
- **On the website** you can overrule a read. `Raw data > Splits`, find their row, and click the
  cell for that point. `Use this time` means exactly that — this is the time at this point, whatever
  was read there and whether or not anything was. `No crossing here` says they were never at that
  point at all, which is how a wrong read is taken off without touching the read itself.

See [add-a-time-by-hand.md](add-a-time-by-hand.md).

A time edited by hand is marked `hand` on the splits screen, keeps who did it and when, and `Undo`
puts it back. Nothing you do here is one-way.

## If the chip read itself is genuinely wrong

Fixed on the website afterwards, not mid race. On `Raw data > Chip times`, find the read and
`exclude` it or `correct…` it.

The two screens are deliberately different things, and knowing which you are on saves an argument:

- **`Chip times` is what the mats actually saw.** The reads themselves are never rewritten. An
  exclusion or a correction is a mark laid over the read, with a reason, and `put back` undoes it.
- **`Splits` is what the scoring made of them**, and that is editable in the way described above.

Chip times are cleared after a window — 30 days on the server RFID Timing runs — so from that day
`Splits` is all there is. That is why the editor lives there. See [raw-data.md](raw-data.md).

## It is wrong for everybody, not just them

Stop and read [every-time-is-out-by-the-same.md](every-time-is-out-by-the-same.md) before editing
anything. A box clock or a gun fixes a whole race in one change; editing fifty crossings by hand
fixes nothing and loses the trail.

## While it is still being decided

Mark them `Query` and their result stays off the public page until you settle it. See
[settling-a-protest.md](settling-a-protest.md).
