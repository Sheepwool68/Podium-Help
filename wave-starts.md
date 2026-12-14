# Wave starts — the gun

**A wave is a gun.** Every entry in it is timed from that moment, and reads before it are ignored.

A race with two starts — men and women, or category by category — is two waves.

## Setting one

On the website: `Race setup`, the `Wave starts` card. Give the wave a name and the moment it
starts.

**The start is the local wall clock the readers are on.** Not UTC. It is the same clock a chip read
carries, and that is what makes the two comparable.

**Seconds count**, and they have a box of their own beside the time so they can actually be typed.
Times are measured from this moment, so a gun a minute out puts everybody in that wave a minute out.

**A gun outside its race window is refused.** The commonest way to get one wrong is not the time of
day but the date — typed into a picker whose date half nobody re-reads, leaving the gun right to the
second and days out. That failure is silent in both directions and ruinous in one: set late, nothing
scores at all and no page says why; set early, every elapsed time is quietly wrong. So the box goes
red while it is being typed, and a gun outside the race window will not save. If it is refused,
check the date before the time.

## Copying the guns from another event

`copy from a previous event`, at the top of the `Wave starts` card.

**Only a race here that shares a name with a race on the other event gets anything.** Each wave's
gun keeps its time of day and moves onto this event's own date, which is the whole point — the same
fixture next month starts at the same time of day. A wave already here with the same name is left
alone.

## Anybody in no wave

They are timed from the race window opening instead. That is almost never what you want, which is
why the count of people in no wave is shown rather than left for you to notice.

The count sits on the race in the `Races` card: `12 in no wave`, or `all in a wave` once there are
none. The same card carries `add wave start` on each race, which opens the box with that race's own
window already filled in — the quickest way to add one without typing a date.

## Putting people in a wave

A wave is a gun; the entries say which gun is theirs.

- **One at a time:** the `Races` column in the entrants list opens a box with `Race`, `Class` and
  `Wave` in it.
- **Changing somebody's race clears their wave**, deliberately: a gun from the old race would time
  them against a start they were never at. That is why the box offers the wave in the same visit
  rather than leaving you to notice it afterwards.
- **A whole group at once:** use the bulk tools under `Import a list, hand out numbers, place by
  age`.

## Staggered starts and handicaps

Two different things, and they are not interchangeable:

- **Released at staggered times**, where the winner is simply first over the line. Each group is its
  own wave with its own gun. Nothing comes off afterwards.
- **A handicap taken off afterwards**, where everybody starts together and each rider's own mark
  comes off their time. Tick `handicap` beside the results and the race is ranked on time less
  handicap, with the handicap layout chosen for the public page. Each entrant's mark is typed on
  their row — `h:mm:ss`, `m:ss` or plain seconds.

Swapping one for the other inverts the result, so decide which kind of race it is before the day.

## Recording the gun on the day

At the event, Podium PC and Podium Mobile can stamp the gun as it happens rather than typing it in
beforehand. A gun recorded that way goes onto the wave it belongs to.

- **Podium PC:** the `Scoring` tab, `Gun`, then press `Now` as the field goes. Then `Save`. No
  `Scoring` tab? Tick `Advanced settings` on `Settings`.
- **Podium Mobile:** the `By hand` screen has a `Wave start` key. Press it as the gun goes. It sits
  apart from the number keys on purpose, so a thumb aiming for a digit cannot hit it.

**Whoever presses it should be watching the gun, not the screen.** The press is the time.

## Nothing is timed without one

If Podium says **"No gun has been set for this race, so nothing can be timed"**, this is what is
missing. Every elapsed time is measured from the gun, so without one there is nothing to measure
from. See [nothing-scores-at-all.md](nothing-scores-at-all.md).

## Everybody in one wave is out by the same amount

The gun is wrong, not the boxes. Correct the wave start and score again — it is one number and it
moves everybody in that wave together.

**That is a different thing from a box clock being wrong.** If the people out by the same amount are
the ones who crossed one particular mat, rather than everybody in one wave, it is the box. See
[every-time-is-out-by-the-same.md](every-time-is-out-by-the-same.md).
