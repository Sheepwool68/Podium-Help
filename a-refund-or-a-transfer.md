# Giving money back, and giving a place away

Somebody cannot race. They want their entry fee back, or they want to hand their place to a friend.
Those arrive in the same email and are not the same job, and Podium does one of them and not the
other.

## Podium never holds the money, so Podium cannot give it back

Entry fees are charged on **the club's own payment account**. The money lands in the club's own
balance; RFID Timing's cut comes off the top as the charge is made, and the rest is never ours to
hold or to pay out. There is no refund button anywhere in Podium, on any tab, and there is not going
to be one.

The `Club` tab says it in a line, once an account is connected:

> Cards are charged to your Stripe account. We never hold your money, so a refund and a chargeback
> are both yours to settle with the cardholder.

**The refund is made in the club's own Stripe account**, by signing in at Stripe with the login set
up when the account was connected. Podium does not link to it. `Finish on Stripe` on the `Club` tab
goes to the account's setup, not to its takings, and `Manage on Stripe` on the `Events` tab is the
club's licence to us — money going the other way entirely.

A club that cannot sign in to Stripe should ask Stripe, not us. We never had the password and cannot
reset it.

### Our fee does not come back on its own

The platform fee was taken from that charge when it was made. A refund the club issues from its own
dashboard returns the club's share. **If an entry is being refunded in full, tell RFID Timing**, and
the fee goes back with it. Nothing in the club's dashboard does that part.

## Podium is not told that a refund happened

This is the part that catches people, so it is worth being plain about.

Podium listens to the payment provider for exactly two things: **a payment succeeding, and a payment
failing.** A refund is neither. The message arrives, is acknowledged, and is acted on by nothing.

So after a refund:

- the entrant still reads **`paid`** in the entrants list, and always will
- the event's **taken** figure still includes the money
- **how many still owe** does not change
- nothing on any screen will ever say the money went back

There is no way to mark a paid entry unpaid. `paid` is a label, not a button — the button only
appears while somebody **owes**, and pressing it is how a payment is recorded, never undone.

**This is not a fault to work around.** It is why the two halves below have to be done on purpose
rather than assumed.

## Refunding, and taking them out of the race, are two separate acts

Doing one never does the other.

- **A refund in Stripe does not withdraw them.** They stay entered, stay on the start list, stay in
  `Not ready` if they have no chip, and will be scored if their chip crosses a mat.
- **Withdrawing them in Podium does not refund anything.** It stops them being scored and leaves the
  entry, the number, the chip history and the payment where they are, so the club can still answer
  what it took the money for.

Do both, in this order:

1. **Refund in the club's Stripe account.** Do this first: it is the half that can be refused, and
   finding out after the entry is already tidied up is worse.
2. **Decide in Podium whether they are still racing.** If they are not, open their name in the
   `Entrants` card and press `Withdraw from event`. If they are racing anyway and only the money
   went back, change nothing — a withdrawn entrant gets no result.

An entry somebody has paid for cannot be deleted at all, refunded or not. Withdraw is the way out.
See [prices-and-payment.md](prices-and-payment.md).

## Giving the place to somebody else

Podium has no transfer button either, and does not need one. **Change the person on the entry.**

Open their name in the `Entrants` card, put the new person's details in over the old ones, and
`Save`. The name, date of birth, gender, email, phone, club and both emergency fields can all be
changed, which is the whole person.

What stays behind is the useful part: **the entry itself, the race, the number, the chip and the
payment.** The new person takes the same number, the money is already against the right entry, and
the club has nothing to refund and nothing to charge.

Three things to know before you do it:

- **The category looks after itself.** A new date of birth or gender moves which category they are
  scored in, and the results are worked out again next time anybody reads them. You do not have to
  move them by hand. See [categories.md](categories.md).
- **The price does not.** If the two people fall under different prices — a junior's place going to a
  senior, a member's to a visitor — the entry is still paid at the old figure and nothing re-prices
  it. Settle any difference with them directly, or waive it.
- **It is recorded, on both sides.** Every one of those fields is written into the amendment trail
  with who changed it and when, and shows up under `Changes to entrant details` on `Race setup` with
  the login that made it. A whole-person swap looks exactly like what it is, which is the point. See
  [online-entry.md](online-entry.md).

### If the new person is to be a different entry

Sometimes a club would rather the original entry simply ended and a new one began — different race,
different distance, nothing in common. Then it is two jobs again: refund the first as above, withdraw
them, and enter the new person fresh. The old entry stays, withdrawn and paid, which is the honest
record of what happened.

### Moving somebody to another race in the same event

Not a transfer and much simpler. Open their name, press `remove` beside the race, then `Enter them`
into the other one. They keep their number, their chip and their payment.

The price is the same warning as above: the order was placed against the old race and nothing
re-prices it. A cheaper race does not generate a refund and a dearer one does not generate a debt.

## A chargeback is not a refund

A refund is the club choosing to give the money back. A **chargeback** is the cardholder going to
their bank instead, and it arrives with a deadline.

It is the club's to answer, in the club's own Stripe account, with the club's own evidence — which is
exactly why a connected club gets a real Stripe dashboard rather than a cut-down one. Liability
without visibility is the pairing to avoid: the club bears the loss, so the club must be able to see
the dispute and upload what answers it.

What Podium can give you for that evidence is on the `Entrants` card and the entrant's own history:
when they entered, what they entered, what they agreed to, which waiver version, what they were
charged, and every change made to the entry since. Download the registrations as a spreadsheet if
you want it all in one file.

Podium is not told about a chargeback either. The entry reads `paid` throughout.

## What a club should decide once, not per entrant

Podium has no refund policy setting because a refund policy is not software. Write yours into the
entry waiver, where every entrant has to tick it and every version is kept against the people who
agreed to it:

- whether entry fees are refundable at all, and until when
- whether a place can be transferred, and until when
- whether merchandise already ordered is treated differently

Then the answer to the email is a link, not a decision. See [your-club.md](your-club.md).

## The short version

| They ask | What you do |
|---|---|
| "Can I have my money back?" | Refund in the club's Stripe account. Podium has no refund button. |
| "I refunded them, why does it still say paid?" | It always will. Podium is only told about payments succeeding and failing. |
| "Does withdrawing them refund them?" | No. Two separate acts, in two places. |
| "Can my friend take my place?" | Yes — change the person on the entry. Number, chip and payment stay. |
| "Will their category be wrong?" | No, it follows the new date of birth and gender. |
| "Will the price be right?" | No. Nothing re-prices an entry. Settle it with them. |
| "The bank has taken the money back" | That is a chargeback, with a deadline, answered in the club's Stripe account. |
