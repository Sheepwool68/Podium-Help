# Your club's own settings

The **`Club`** tab on the website. Everything here belongs to the club rather than to one event:
set it once and every event you run afterwards starts from it.

The tabs across the top are `RFID Boxes`, `Events`, `Web Results`, `Club` and `Support`. A
club login sees those; the rest belong to RFID Timing.

## This club

**`Name the public sees`** — what goes at the top of your results and on your own pages. Setting
it is also what mints your public addresses, so a club with no name has no season page.

**Your two public addresses** are shown under the name, and both are worth knowing because they
are different things to hand out:

- **`/c/your-club-name`** — your **season page**: the races ahead and the races behind. This is
  the link for your own website, a poster or a race number. [your-public-pages.md](your-public-pages.md)
  is what it looks like.
- **`/results?timer=your-club-name`** — the older address, from before the season page existed.
  Links already sent and finish-time texts still carry it, and it now opens the season page
  anyway. There is no reason to give it to anybody new.

**Both were set when the club was first named, and neither changes when the name does.** So
renaming the club does not break a printed address — and does not tidy one up either.

**`Contact email`** and **`Address`** — where entrants write to, and what goes on a tax invoice.

**`Time zone`** — what "local" means for this club. Every race window, gun and typed crossing is
local wall time, so this is what all of those are read against. A new event starts with this, and
an event somewhere else says so on itself.

**`Run stage races`** — see [stage-racing.md](stage-racing.md). Off until a club ticks it, and
with it off nothing anywhere mentions stages.

**`Show the live order on public results`** — while a race is still inside its window, the public
page shows who is where on the road: the point each competitor was last seen at, the gap to the
leader, the interval to the person in front. **It is provisional** — a mat that misses somebody
moves them until you close the gap. Turn it off and the public page waits for finishers; **your
own pages show the live order either way**, because the timer needs it most of all.

### What the entry form asks

Three of the entry form's questions are the club's to turn on, and all of them start off.

**`Ask about medical conditions`** — a yes/no and a box for the detail, under the emergency
contact. **Asking it makes it compulsory**: an entry that leaves it blank is refused, because a
list where some rows mean "nothing to know" and others mean "never answered" is no use to anybody
reading it at a first aid point. What they write is **never published, never texted and never in
a result**, and it is cleared with the rest of their contact details once this server's retention
window has passed.

**`Gender options on the entry form`** — a list you type, separated by commas, shown in the order
you type them. **Leave it empty for the usual male, female, other.** These are the only answers the
form will take, so narrowing it to `male, female` is how you say your races only have those
categories. **Emptying the box brings the default back rather than taking the question away** — a
gender question with no answers is a form nobody can submit. Changing it never alters a gender
already recorded against somebody.

**`Ask for a post code`** — optional for the entrant even when you ask, so a blank one still
enters. It lands on the entry list beside their other details, imports from a file the same way,
and comes out in the results download.

## Entry waiver

**What somebody has to agree to before your entry form will take their entry.** Leave it off and
the form asks for nothing.

- `Heading` and `Wording`, and then `Save`.
- `Upload a file…` takes a `.txt` or `.md` file instead of typing it.
- `Standard wording` fills the box with a starting point so nobody faces an empty one. **It is
  live only once you have saved it.**
- `Take off the form` stops entrants being asked.

**Shown to entrants exactly as written.** Blank lines between paragraphs and your own numbering
both survive. Plain text only — no formatting, no images, and no links somebody has to open to
find out what they agreed to.

**Every save is a new version, and each entrant stays recorded against the wording they were
actually shown.** That is the whole reason the feature is worth having: a waiver somebody agreed
to in March is not quietly replaced by the one you saved in June.

**The words are the club's and the record is ours.** The standard wording is a starting point,
**not legal advice** — have whoever advises your club read it, and use your governing body's
wording where they have one.

## Members

**The club's own membership list.** It outlives every event. Members are **marked as left, never
deleted**, so last season's results still name them.

One search box over four things, which is what somebody at a desk has in front of them: a name, a
race number, a chip code, or the club's own membership number. `Show members who have left` brings
back anybody marked as gone.

What the list is for:

- **An `entry scan` timing point enters these people in a race** when their chip goes over the box.
  See [timing-points.md](timing-points.md).
- **`copy your members list`** on an event's `Entrants` card puts them into a race in one press.
  This is the one to use for a weekly club series — see [entrants-and-numbers.md](entrants-and-numbers.md).
- **A race scored for members only** judges membership as at the race date, which is what the
  joined and expiry dates are for.
- **Championship points** use the same test.

**A membership that starts after the event, or expired before it, is left out** of those. A blank
joined or expiry date is no limit at that end, so a club that does not keep those dates loses
nobody.

A member carries a name, a date of birth, a gender, a membership number, a race number and a chip,
and all of them are edited from the one row of fields under the list. Rows are matched on the
membership number first, then on name and date of birth. **A member with
no date of birth cannot be entered in anything**, because an entrant cannot be made without one.

A membership can also be **sold through your entry form** — see
[prices-and-payment.md](prices-and-payment.md).

## Discount codes

**Something an entrant types on the entry form to pay less.** The box only appears on your form
once you have a code that could apply, so a club with none never shows one.

**For a price that changes on a date — half price from Boxing Day — you do not need a code at
all.** Add a second price to the race with a start date and it takes over on the day. Nothing to
type and nothing to send out.

A code is: what they type (no spaces, case does not matter), what it is called where the entrant
sees the money coming off, `% off` or `$ off` and the amount, optional dates it works between, how
many uses in all, and `one each`.

- **`one each`** limits somebody to a single use **across every event the code applies to**,
  matched on their name and date of birth. That is what a "first one free" promotion needs.
- **100% off is a free entry**, which is one way to handle life members.
- **To keep a code off something** — the season memberships, say — leave `any of my events` chosen
  and pick that event in the tall box beside it. **One code with events left out holds `one each`
  across the whole season; a copy of the code on each race does not**, because every copy counts
  its own uses.
- **A code never comes off merchandise.** It works on the entry or the membership only.

## Merchandise

**Things an entrant can add to their order on the entry form** — club kit, a race shirt, a spare
number belt. The price goes into the same total they pay for their entry, so there is nothing to
collect separately.

An item has a name, a price, options the buyer must choose from (`S, M, L` — leave it empty if
there is nothing to choose), one event or all of them, dates it is on sale between, and the order
it is shown in. A description is optional. **Photos are added with the `Photos` button once the
item exists, and the first one is the one the form shows.**

**Discount codes do not come off merchandise.** A life member with a 100% code who adds a cap pays
for the cap.

## Clients

**The people and organisations whose events you score.** Most events have no client at all — that
is a club timing its own races.

Entry fees are still charged on your own account; this is the record of whose money is whose.

**A client gets a season page of their own**, and an event attached to a client appears on that
client's page instead of yours. A timing business scoring for three clubs hands each of them their
own address; see [your-public-pages.md](your-public-pages.md).

## Taking payment

Whether this club can be paid, and the connection to the Stripe account the money lands in. See
[prices-and-payment.md](prices-and-payment.md).

## Things only RFID Timing can set

Some cards on this tab are ours rather than a club's: this server's own payment keys, how long
things are kept before they are deleted, the mail and text gateways. A club does not see them.

**We can now set two of a club's own settings for them** — the entry form's questions, and
discount codes — so "can you set that up for us" no longer needs your password or a hand-typed
change to the database. Ask on the `Support` tab; see [ask-for-help.md](ask-for-help.md).
