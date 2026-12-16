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

## Moving to a different payment account

**`Unlink this account`** sits beside `Finish on Stripe`, where the account is connected in the
first place: inside the event, the `Online entry` tab, the `Public entry` card. The `Club` tab only
reports the state.

The usual reason is the same one every time: the account was set up while the treasurer was signed
in to a Stripe login of their own, usually a work one, and Stripe ties one email address to
everything under a login — so the club's statements arrive at an employer's address and changing the
email changes it for every entity under that login. The only fix is a separate login, which means
starting again here.

**Nothing already paid for changes.** Payments are recorded against the entry and against Stripe's
own reference for the charge, never against the account, so every paid entry, every figure and every
receipt stays exactly as it was.

**Connecting again makes a NEW Stripe account.** Podium cannot be pointed at an account somebody has
already created themselves. `Connect a payment account` starts Stripe's setup from the beginning —
so do it signed out of the old Stripe login and using the club's own email address.

**Do not close the old account at Stripe yet.** A refund or a bank dispute on a payment already taken
can only be answered inside the account that took it, however long ago the club moved.

Between the two, online entry carries on and nothing can be charged: a priced entry cannot be paid
for online until an account is connected again.

If somebody is in the middle of paying, the unlink waits rather than happening — a payment started
within the last hour and not finished would still charge the account being removed. Try it again
shortly.

## What the event is owed

Above the entrants list, when anything is priced: **how many still owe, and how much.** Hidden
entirely when nothing is priced, so a free race is never shown a debt of nothing.

Only settled payments count. An attempt that never completed is not money anybody is owed.

## Taking a payment at the desk

Somebody who entered online without paying, or who is entering on the day, can be marked as paid
against their entry.

## Your club's own licence

Everything above is about money coming **in**. This is the one going out: the annual licence for
using Podium at all. It is at the top of the `Events` tab, as **`Your licence`**.

**It is shown, never enforced.** Nothing about the licence switches anything off. A club with no
licence keeps timing races and keeps taking entries exactly as before, and a card refused on a
renewal does not take the software away on the morning it happens. The card states where you stand
and offers the one button that fixes it.

**Two prices, both on the screen before anybody buys.** One annual figure up to a number of entrants
— the card names it — and twice that above. Most clubs are a long way under.

**Say up front which one you are, because it is cheaper.** Go over the smaller licence's number of
entrants and the difference is charged straight away, whenever in the year that happens.

The card also shows:

- **Where you stand**, in a word: `paid`, `carried` (nothing to pay, sometimes until a date),
  `payment failing` (the card was refused and Stripe is retrying — nothing stops working while that
  goes on, but it is worth fixing before the period ends), or none at all.
- **A cancelled licence**, which says so and says it will not renew after the date it is paid to.
- **How many entrants you have used this licence year**, against what one licence covers, and how
  many are due if you are over.
- **Every invoice**, with a **`Tax invoice`** link on each that opens in its own tab.

**`Subscribe` and `Manage on Stripe` open a new tab**, because paying means a card and probably a
phone, and nobody should lose their place in a half-set-up event to do it.

GST applies to Australian customers and is itemised on the invoice.

## Nothing somebody has paid for is deleted

Money has to stay answerable to something, so Podium refuses to delete anything a payment points at:

- **An entry somebody has paid for cannot be removed** from its race.
- **An event somebody has paid to enter cannot be deleted.** Close it instead.
- **An import undo leaves anybody who has paid** where they are, even though it takes the rest of
  that import back out.

**Withdraw them instead.** It records that they are not racing and keeps the entry, the number and
the payment together, so the club can still answer what it took the money for. See
[entrants-and-numbers.md](entrants-and-numbers.md).

## Somebody wants their money back

There is no refund button in Podium and there is not going to be one, because the money was never
ours: it was charged on the club's own payment account and landed in the club's own balance.
**Refunds are made by signing in at Stripe.**

Podium is not told when one happens. It listens for a payment succeeding and a payment failing, and
a refund is neither — so the entrant goes on reading `paid`, the taken figure goes on including the
money, and nothing will ever say otherwise. Refunding and withdrawing are two separate acts in two
different places, and doing one never does the other.

The same page covers handing a place to a friend, which Podium does do: change the person on the
entry and the race, number, chip and payment all stay put.
See [a-refund-or-a-transfer.md](a-refund-or-a-transfer.md).
