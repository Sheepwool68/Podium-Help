# Somebody is not on the results at all

**If they are missing entirely, they are not in the field.** Podium only lists people it was given.
Somebody who crossed the line but was never entered has nothing to be listed as.

Not on the sheet at all and on the sheet without a time are different problems. If you can see
their name with `no chip` or `no finish` beside it, read [runner-shows-no-time.md](runner-shows-no-time.md) instead.

## Check

1. Open the results and search for their number.
2. If the name is not there, they are not entered for this race.
3. If the name is there under another race, that is the real answer — see below.

## Fix

Add them, then score again.

- **On the website:** `Events > your event > Race setup > Entrants`, then add the entry. A name, a
  race and a number is enough to score somebody; a chip as well and they are timed like everybody
  else.
- **Podium Mobile:** entries come from the timing server, so add them on the website first. Then on
  the phone, `Choose race`, `Fetch another`, and pick the event again to bring the new entry down.
- **Podium PC:** use `Add at the desk` on the `Scoring` tab. A number, a name and the chip they were
  handed is enough to score somebody here — but the date of birth is needed too before
  `Send desk entries to the cloud` will accept them.

If they ran without a chip, add them and then read [add-a-time-by-hand.md](add-a-time-by-hand.md).

## They are entered, in the wrong race

Commoner than being missing altogether, and it looks identical from the results of the race you are
looking at. Someone entered the 10k and ran the 5k, or the desk picked the wrong race from the list.

Move them rather than entering them twice: two entries means two numbers, two chips to reconcile and
a duplicate in your club's own records.

On the website it is one press from the entrants list. The `Races` column shows every race somebody
is in; click the race they are wrongly in and the same box opens on that entry, with `Race`, `Class`
and `Wave` together. Changing the race clears the wave — a gun from the old race would time them
against a start they were never at — which is why the wave is offered in the same box rather than
left for you to notice later. Somebody in no race at all has a `no race` button in the same column,
which enters them.

A number means nothing across races, so the same 101 can exist in every race of the event — which is
why a time typed against 101 only ever lands on the 101 in the race you typed it into.

## The whole field is missing

Nobody is listed, not just one person.

- **In the apps:** you have not pulled a field for this race yet, or you have the wrong race
  selected. Use `Choose race` and check the name.
- **On the website:** check the race picker above the results, and that entries exist at all on
  `Race setup > Entrants`. A race with no finishers is not listed on the public page either, which
  can look like a missing field when the field is simply still out on the course.

## They are in the field and still not on the sheet

If the name is in `Entrants` but not in the results at all, the race has probably not been scored
since they were added.

On the website the results pane refreshes itself every few seconds while a race is live and stops
once the race is over, so a sheet from this morning is not being re-asked for. Anything you do to it
— changing the race, turning a page, saving something — draws it in full, and `Refresh` beside the
race picker asks the server for the race again on the spot. In the apps, score the race again.

## They were withdrawn

A withdrawn entrant is out of the whole event: not scored, and not on the sheet. Their entries, their
number and their chip history all stay on record.

**Withdrawing is the one thing on the entrant box that cannot be taken back**, and it is placed away
from `Save` for that reason. Somebody withdrawn who is still in a race can have that entry moved like
anybody else's; somebody withdrawn and in no race cannot be entered again, and Podium says so rather
than pretending — "No such entrant and race at one event".

So use it for somebody genuinely out of the event, and take somebody out of a single race by changing
that entry instead. See [entrants-and-numbers.md](entrants-and-numbers.md).
