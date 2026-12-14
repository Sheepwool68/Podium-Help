# The box clock was wrong

**Correct the box, not the times.** Every read keeps exactly what the box recorded. The correction
is applied when the results are worked out, so it can be changed or removed and everything
recalculates.

## How you usually find out

Three ways, in the order they tend to happen:

1. **Something impossible on the sheet** — a runner reaching halfway after they finished.
2. **The check above the results on the website**, which compares every box against the server's
   clock and names any that is more than two minutes out. See
   [every-time-is-out-by-the-same.md](every-time-is-out-by-the-same.md).
3. **The box itself**, if you look at it on the `Boxes` screen while you know the real time.

## Work out the number

Read the wrong clock, then a right one. The difference is what you enter.

**Plus if the box was slow.** A box reading 09:58 when the time was 10:00 gets `2:00`.

**Minus if the box was fast.** A box reading 10:02 at 10:00 gets `-2:00`. The website's clock check
reports a fast box as *ahead of this server*, so a box reported 5 minutes ahead gets `-5:00`.

Either `h:mm:ss` or a plain number of seconds. Blank or zero removes it.

## Enter it

- **Podium Mobile:** on the `Boxes` screen, tap the point name on **the box's own row** — not the
  slot's row above it, which names the timing point instead.
- **Podium PC:** `By hand: missed times and clocks` on the `Scoring` tab.

**Do not reach for `Set all clocks from PC...` instead.** That is for a box with no GPS. A box takes its
time from GPS, and setting it from the PC overwrites that, so on a box with a fix it makes things
worse. Correcting the box here changes nothing on the box at all.

## What the correction is, exactly

- **One per box.** Setting a new one replaces the old one rather than adding to it, so you can keep
  adjusting until the sheet looks right without having to work out what is already applied.
- **A day either way at most.** Anything larger is refused: a clock wrong by more than a day is a
  date typed wrong, and the fix for that is not a correction.
- **It carries a note.** Say why — "no GPS fix all morning", "set by hand, an hour out" — and who
  applied it and when is kept with it. The next person to look at the race can see what was done to
  it and decide whether they agree.
- **It applies to every read that box took**, in every race of the event, which is what you want: a
  clock that was wrong was wrong for all of them.

## It belongs to the box

Not to the timing point. Two boxes can cover one line and only one of them may be wrong, and a box
moved to another mat is still wrong by the same amount. The clock belongs to the hardware.

So if you move a box between races, the correction follows it — and if you swap in a different box
part way through, that one needs its own.

## Check it worked

Score again. The corrected mat's times should now sit sensibly against your other mats. If a runner
still reaches halfway after they finished, you have corrected the wrong box or the wrong way round.

## It reaches the website too

The correction is sent to the timing server, so the published results are worked out the same way.
Let it send before you pack up, or the site will publish times you know are wrong. See
[results-not-reaching-the-server.md](results-not-reaching-the-server.md).

## Stop it happening again

A box gets its clock from GPS, so the fix is almost always about the sky rather than about Podium:

- Switch a box on outside, not inside a shed or a car boot, and give it a minute before the race.
- A box that lives in a flight case between events comes out with no recent fix. The first one of
  the day is the one to watch.
- If a box never gets a fix at all, it is a hardware problem to deal with between events. Note the
  correction, time the race, and raise it afterwards. See [ask-for-help.md](ask-for-help.md).
