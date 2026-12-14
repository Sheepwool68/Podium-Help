# Categories

**A category is any class an entry is scored in** — an age band, a grade, a division.

On the website: `Race setup`, the `Categories` card.

## Two kinds

- **By age** — worked out from the date of birth. Give it a youngest and an oldest age.
- **Assigned** — somebody puts people in it. Use this for anything that is not age: grades,
  divisions, members and visitors.

The category box asks for a name, which of those two it is, and — for an age band — the youngest and
oldest age. It also shows how many entries are in it as it stands, which is the quickest check that
a band's ages are what you meant.

## Age is measured on the day the event says

That was set when the event was created: `age on race day` or `age at 31 December`. It is a property
of the event, so all its races agree.

A band is inclusive at both ends: `40` to `49` holds everybody who is 40 and everybody who is 49.

## Gender sits inside a category, not beside it

Results within a category are split by gender. **A category is not a gender** — do not make
"Male 40-49" and "Female 40-49" as two categories. Make the age band, and the split happens.

A category with nobody's gender recorded keeps the band on its own rather than inventing one, so a
race where the field came in without genders still has its bands and simply does not split them.

## Assign

Adding an age band does not backfill the people already entered. An entry taken from now on goes
into its band as it is entered; **`Assign` on a band brings the entries already in into line with
it.**

Run it after you import a start list, and after you change a band's ages.

## Putting a lot of people in one at once

Under `Import a list, hand out numbers, place by age` there is `Category, in bulk`. Choose the race,
optionally narrow to one gender, choose the category, and press `Count` before `Go` — it tells you
how many it will move before it moves them.

Withdrawn entrants are never swept in. Leaving the category empty takes a group out of their
category instead.

## Somebody is in the wrong category

Open the entrant. A name, date of birth or gender can move which category they are scored in, and
the results are worked out again next time they are read.

An entry's category can also be set directly from the entrants list: the `Races` column opens a box
with `Race`, `Class` and `Wave` in it, so the desk can answer all three in one visit.

## What a category also does

A category is not only a heading on the results. Three other things read it:

- **Prices.** A price belongs to a race and may narrow to one category — juniors at half price,
  members cheaper than visitors. A row with no category is the price for everybody else, and a
  category price beats it. See [prices-and-payment.md](prices-and-payment.md).
- **Places within the class.** Every finisher gets a place in their class as well as overall, worked
  out from the overall order, so a class winner is simply the first of their class to cross.
- **The published layout.** Several of the result layouts group by category, so the bands you set
  here are what a spectator sees on the public page. See [your-public-pages.md](your-public-pages.md).

## Copying an event

Copying an event can bring its categories or leave them. If you leave them behind, **prices set for a
particular category stay behind too** — there is nothing left for them to narrow to — and Podium says
so before it copies rather than afterwards. See [set-up-an-event.md](set-up-an-event.md).
