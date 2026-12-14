# Prices and getting paid

On the website: inside the event, the `Online entry` tab, the `Prices` card.

## How a price works

**A price belongs to a race**, and it may narrow to one category — juniors at half price, members
cheaper than visitors.

**A row with no category is what everybody else pays.**

## Early bird is not a setting

It is **a price that closes and another that opens.** Give the early price an end date and the
standard price a start date. That is the whole mechanism, and it means you can have as many stages
as you like.

## When two rows both apply

They are settled in this order, so an entrant never loses a coin toss:

1. The row naming a category wins over the row that names none.
2. Then the lowest order.
3. Then the cheaper of the two.

## A discount code, where a price cannot do it

A price is what everybody pays and lives on the race. **A discount code is what one person types to
pay less**, and it lives on the `Club` tab because it is a promise across a season rather than a
property of one race.

**For half price from Boxing Day you want a price, not a code** — a second price row with a start
date, which takes over on the day with nothing to type and nothing to send out.

Reach for a code for: a first-one-free promotion (`one each`, matched on name and date of birth),
a life member (100% off is a free entry), or anything you hand to one person. The full set of
settings is in [your-club.md](your-club.md).

**A code never comes off merchandise** — the entry or the membership only.

## Selling a membership

**Tick `Entries to this are membership sales` on a race.** It is then a membership rather than a
race: whoever pays joins your members list, matched on their name and date of birth, with their
membership running to the end of that event.

- Somebody already on the list **keeps their joined date and has their expiry moved on**.
- **Nobody's chip or race number is touched.**
- It is per race and not per event, so the same event carries the membership tiers, the day passes
  and the merchandise sold alongside them.

**Leave the tick off for an actual race.**

Where a club sells tiers as the races of one event, `Let one entry name more than one race` on the
`Online entry` tab is what lets somebody buy two at once. See [online-entry.md](online-entry.md).

## Selling club kit

`Merchandise`, on the `Club` tab. **The price goes into the same total as the entry**, so there is
nothing to collect separately. See [your-club.md](your-club.md).

## What a whole tour costs

Where an event's stages add up to one result, the tour is entered once and priced once: **one price
in place of the stages' own**, set under `What the tour costs` on the `Stage race` card.

**An entry covering anything less than every stage is still priced stage by stage**, which is how
you sell a single Saturday beside the tour. See [stage-racing.md](stage-racing.md).

## Taking the money

Fees are collected through **the club's own payment account**. Nothing touching a card number passes
through Podium.

The `Club` tab shows the state:

- **connected** — fees are being collected.
- **connected, not yet taking payments** — the account exists but charges are not enabled on it,
  usually details the payment provider still wants. Finish their setup.
- **not connected** — online entry still works, there is simply nothing to collect a fee with. Ask
  RFID Timing to set it up.

## What the event is owed

Above the entrants list, when anything is priced: **how many still owe, and how much.** Hidden
entirely when nothing is priced, so a free race is never shown a debt of nothing.

Only settled payments count. An attempt that never completed is not money anybody is owed.

## Taking a payment at the desk

Somebody who entered online without paying, or who is entering on the day, can be marked as paid
against their entry.

## Nothing somebody has paid for is deleted

Money has to stay answerable to something, so Podium refuses to delete anything a payment points at:

- **An entry somebody has paid for cannot be removed** from its race.
- **An event somebody has paid to enter cannot be deleted.** Close it instead.
- **An import undo leaves anybody who has paid** where they are, even though it takes the rest of
  that import back out.

**Withdraw them instead.** It records that they are not racing and keeps the entry, the number and
the payment together, so the club can still answer what it took the money for. See
[entrants-and-numbers.md](entrants-and-numbers.md).
