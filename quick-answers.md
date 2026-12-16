# Quick answers

The questions people actually ask, in the words they ask them, with the short answer first. Each one
names the page with the rest.

**Do I need a start mat?**
No. A wave start needs a gun, not a mat — everybody in the wave is timed from the gun. A start mat
only buys you chip time, each person timed from when they crossed, which matters in a big field and
not in a small one. See [running-a-start.md](running-a-start.md).

**Somebody crossed the line first but is placed behind someone. Why?**
A standard race is ranked on chip time by default — each person from their own start crossing, not
from the gun. Somebody who started further back can finish behind you on the road and still beat
your time. To rank by who crossed first, set the race's `Ranked on` to `Order across the line`, or
to `Gun time` to time everyone from the gun. See [publish-results.md](publish-results.md).

**How do I publish results / make them public?**
You do not need to — a race is public from the start. To hide one, untick `public` on the event's
`Results` tab and press `Save`. An event with every race hidden does not appear on the public site
at all. See [publish-results.md](publish-results.md).

**We run the same event every week. Do I have to build it again each time?**
No. `Copy this event` on `Race setup`: a name, a date, press `Copy it`. The new event comes with the
races, waves, categories, timing points, splits, prices, points table, the whole entrant list and
their chip numbers, and every start keeps its time of day. Nobody is put in a race unless you tick
`who is in which race and wave` — without it, use `Enter everybody who is in no race` on each race
once you have sorted them. Tick boxes let you leave any of it behind.
See [set-up-an-event.md](set-up-an-event.md).

**When I copy an event, the race and wave each entrant is in does not come. Can it?**
Yes. Tick `who is in which race and wave` before pressing `Copy it`, and everybody lands in the same
race, wave and class they are in here, with their handicap. It is the one box that starts unticked,
because the club the copy was first built for wants the roster to arrive unassigned every round. Use
it when you have several races off one roster and `Enter everybody who is in no race` — which puts
them all in ONE race — cannot sort them for you. See [set-up-an-event.md](set-up-an-event.md).

**Can I copy an event without the registrations?**
Yes. Untick `registrations` before pressing `Copy it` and you get the setup with nobody on it.
Everything is ticked by default except `who is in which race and wave`. Three of them depend on
another: prices need the races, chip numbers need the registrations, and who is in which race needs
both the races and the registrations. See [set-up-an-event.md](set-up-an-event.md).

**Two races at my event pass different splits. How do I stop one being scored against the other's mat?**
Make a split set: `advanced: new split set` on the `Timing points` card, name it, and tick the races
that count it. Points left in no set stay the event's own and every race counts them, which is what
you want for the shared finish. See [timing-points.md](timing-points.md).

**How do I tell Podium which box is the finish?**
Two steps. Give the box a timing point name where it stands, then say which point is the finish.
In Podium PC: name it in the reader grid on `Readers`, then choose it as `Finish` on the `Scoring`
tab and press `Save`. On the website: `Race setup`, the `Timing points` card. See
[timing-points.md](timing-points.md).

**Podium PC has no Scoring tab.**
Tick `Advanced settings` on the `Settings` tab. The `Scoring` tab only shows with it ticked. See
[podium-pc.md](podium-pc.md).

**What should the gap be set to?**
Leave it at the two-minute default unless you have a reason. It must be longer than anybody stands
on or near the mat, and shorter than the fastest lap. A triathlon transition mat that people come
back over within a minute needs it lower, around thirty seconds. See
[timing-points.md](timing-points.md).

**How do I record the gun on the day?**
Podium PC: the `Scoring` tab, `Gun`, then `Now` as the field goes. Podium Mobile: the `By hand`
screen, `Wave start`. Or set it on the website beforehand under `Race setup`, `Wave starts`. See
[wave-starts.md](wave-starts.md).

**Half the field has no finish time.**
That is the mat, not the runners. Every box keeps its own log, so pull the reads back before typing
anything in — typed times are for the handful still missing after that. See
[recover-missed-reads.md](recover-missed-reads.md).

**Can I import my entry list from Excel?**
Yes — save it from Excel as CSV first (`File`, `Save As`, choose CSV), then import that. See
[entrants-and-numbers.md](entrants-and-numbers.md).

**Can I get the results out into Excel?**
Yes — `Results` tab, pick the race, `Download`. It is the whole race as a CSV with the entrants'
own details beside their times: name, race number, gender, category, club, Member ID, email and
post code. **Open it with Excel's `Data`, `From Text/CSV` rather than a double click**, or Excel
eats the leading zero on a post code like `0800`. See [publish-results.md](publish-results.md).

**How do I enter handicaps?**
Per person: click their name in the `Entrants` card and fill the `handicap` box beside the race.
Or for everybody at once, a `handicap` column in the file you import. Then tick `handicap` on the
race's results. Written as `h:mm:ss`, `m:ss` or seconds. See
[publish-results.md](publish-results.md).

**One rider has an extra lap.**
Look at that rider's reads and which points they are on. A second mat that should only watch, or a
lap mat covering the start line, is fixed in the setup and the laps recalculate. If they really went
over the mat an extra time, `exclude` that one read on the website's `Raw data` tab — it stays on
record and `put back` undoes it. See [lap-count-is-wrong.md](lap-count-is-wrong.md).

**A read is plainly wrong. Can I take it out or change it?**
Yes, on the website afterwards: `Raw data`, `Chip times`, find the read, then `exclude` or `correct…`.
Or put the right time straight into `Splits`. Each asks why, is marked, and can be undone. A time typed
with `By hand` at the event is different — it only fills a gap. See [raw-data.md](raw-data.md).

**Does Podium work with no internet at the venue?**
Timing does. Boxes keep their own logs and the apps store every read on the device, and results
catch up to the website when there is signal. But the field — races, entrants, guns — comes down
from the timing server, so fetch it before you lose signal. See
[results-not-reaching-the-server.md](results-not-reaching-the-server.md).

**Can I start and stop a 4G box from the website?**
Yes — and only from the website. `RFID Boxes`, click the box's card, `Start reading` or
`Stop reading`. Podium PC and Podium Mobile cannot, because they hold no link to it. The box acts
when it next reports, so check the command list to see it confirmed. See
[command-a-box.md](command-a-box.md).

**How many devices can connect to one box?**
Three at once over the network, and one over Bluetooth. See [limits.md](limits.md).

**What are gun time and chip time?**
Gun time runs from the wave start. Chip time runs from that person's own start crossing. See
[what-the-words-mean.md](what-the-words-mean.md).

**I copied the entrants from another event and only a couple came across.**
Only people who are entered in a race travel. Anybody sitting on the other event's list with no race
against them is not copied at all. Look at that event's `Entrants` card: if most rows show no race,
use `Enter everybody who is in no race` there, then copy again. See
[entrants-and-numbers.md](entrants-and-numbers.md).

**How do I take somebody out of the event completely?**
Click their name in the `Entrants` card and press `Withdraw from event`. It keeps their entries,
number and chip history, so anything already read against them is still answerable, and stops them
being scored. Taking them out of one race is a different thing. See
[entrants-and-numbers.md](entrants-and-numbers.md).

**It will not let me delete somebody.**
They have paid. Nothing a payment points at is deleted — not an entry, not an event, and an import
undo leaves them alone too. Withdraw them instead. See [prices-and-payment.md](prices-and-payment.md).

**Can I set this event up from last month's one?**
Yes, in three pieces. `copy from a previous event` sits on the `Timing points`, `Wave starts` and
`Entrants` cards and each copies its own part. Do the points first — they bring the gates with them.
See [set-up-an-event.md](set-up-an-event.md).

**It says my gun will not save / the gun box has gone red.**
The gun is outside the race window, and it is nearly always the date rather than the time of day.
Check the date first. See [wave-starts.md](wave-starts.md).

**Can I delete an event?**
Yes — `Delete this event` at the bottom of `Race setup`, with the password you sign in with. There
is no undo, but **the raw reads stay**, so an event set up again over the same window and the same
boxes scores from them again. An event somebody has paid to enter cannot be deleted. See
[set-up-an-event.md](set-up-an-event.md).

**How do I report a problem, or ask for a feature?**
The `Support` tab on the website: `Report a problem` or `Can you build me that?`. It comes from your
account, so the club, its boxes and its events are already known. Replies land in the thread and in
the club's email. See [ask-for-help.md](ask-for-help.md).

**Was that chip ever seen by that mat at all?**
Open the box on `RFID Boxes` and filter its own read list by `Chip`. The `Read at` window is on the
box's own clock, not yours. This answers it before anything about entries or timing points comes
into it. See [raw-data.md](raw-data.md).

**Can I run a tour, where a weekend of races adds up to one result?**
Yes. One event, a race per stage, and `Add this event's stages up to one result` on the
`Stage race` card. **First tick `Run stage races` on the `Club` tab** — until somebody does,
nothing about stages appears anywhere. The added-up result is published as `Overall`. See
[stage-racing.md](stage-racing.md).

**There is a level crossing / a ferry / a marshal holding the field. Can that time come off?**
Yes. Put an ordinary `split` where they stop and a **`dead zone`** point on the mat where the clock
starts again. The time between the two comes off every elapsed time below it, each person getting
their own wait back. It does not come off the clock at the line, so it cannot be used with
`Order across the line`. See [timing-points.md](timing-points.md).

**What link do I put on our website?**
`/c/your-club-name` — your season page. It lists what is coming up and what has been, and stays
right all year without anybody editing it. The bare address without `/c/` works too. See
[your-public-pages.md](your-public-pages.md).

**We timed a test event and it is on the public results. How do I get rid of it?**
Do not delete it — untick `Show this event on the public site` on its `Online entry` tab. The page,
the results, the entry form and the logo go together, nothing is deleted, and your own screens are
unchanged. See [your-public-pages.md](your-public-pages.md).

**Can entrants be made to agree to a waiver?**
Yes. `Club` tab, `Entry waiver`: a heading and the wording, or `Standard wording` as a starting
point. The form then refuses an entry from anybody who has not ticked the box, and each entrant is
recorded against the version they were shown. It is a starting point, not legal advice. See
[your-club.md](your-club.md).

**Can I give somebody a free entry, or a discount code?**
Yes. `Club` tab, `Discount codes`. 100% off is a free entry, which is one way to handle life
members, and `one each` holds somebody to a single use across the whole season. **For a price that
changes on a date you want a price row, not a code.** See [prices-and-payment.md](prices-and-payment.md).

**Can we sell memberships, or club kit, on the entry form?**
Yes to both. A membership is a race with `Entries to this are membership sales` ticked — paying
puts the buyer on your members list. Kit is `Merchandise` on the `Club` tab, and it goes into the
same total as the entry. A discount code never comes off kit. See
[prices-and-payment.md](prices-and-payment.md).

**Our entry form asks for a gender we do not use.**
`Gender options on the entry form`, on the `Club` tab: type the ones you want, separated by commas.
Emptying the box puts the usual three back rather than removing the question. It never changes a
gender already recorded against somebody. See [your-club.md](your-club.md).

**Can people sign themselves in at the desk with their chips?**
Yes, where they are on your members list: a timing point of the kind `entry scan` enters whoever is
read at it. After the race the same box answers them with their own place and time. See
[entrants-and-numbers.md](entrants-and-numbers.md).

**Why does our triathlon say `Cycle` on the results list?**
It should not any more. The badge is read off the race's name, then its course, then the event's
name, and a name that spells its legs out — "250m Swim - 7km Bike - 2km Run" — is now read as the
multi-sport those legs add up to rather than the first sport mentioned. Nobody can set a badge by
hand; a race it cannot read carries none. See [your-public-pages.md](your-public-pages.md).

**Our results list used to stop after a hundred events. Where is the rest?**
It is all there now, fifty to a page, with a search over the event, venue, club, series and race
names and a year to pick. Every page costs the same, so the hundredth answers as fast as the first.
See [your-public-pages.md](your-public-pages.md).

**Can RFID Timing change a setting for us?**
Two of them, yes: the entry form's questions and your discount codes. Ask on the `Support` tab. We
will never ask for your password, and nothing we can save there is anything the club could not have
saved itself. See [ask-for-help.md](ask-for-help.md).

**We have forgotten our password.**
Use the reset link on the sign-in page and put in **the address on the account**. The link lasts an
hour and works once, and asking again kills the earlier one, so only the newest mail works. The page
says a link is on its way whether or not there is an account at that address — it cannot confirm you
have the right address. See [signing-in.md](signing-in.md).

**We registered and it will not let us sign in.**
**Payment is the gate.** Registering writes down what you typed and posts a link; following it makes
the account, and the account cannot sign in until the licence is paid. When the invoice is paid the
server lets you in by itself, within seconds. A refusal from this looks exactly like a wrong
password, and in this state a password reset sends nothing either. See
[signing-in.md](signing-in.md).

**Can I give a helper their own login?**
No. There is one login per club, no second user and no role below the club's own. To hand the phone
to a helper for times, use `By hand` on Podium Mobile, which has its own PIN. See
[add-a-time-by-hand.md](add-a-time-by-hand.md).

**Where are my boxes? Can I see them on a map?**
`Map`, in the bar above the grid on `RFID Boxes`. Green is heard from now, red is the last place it
said it was, and clicking a dot gives both ages — when it was last heard from, and when it last knew
where it was. A box with no dot has either never sent a position or been dark longer than seven days.
See [claim-a-box.md](claim-a-box.md).

**Does an entrant get their time by text?**
Where they ticked the box on the entry form, paid, and gave a mobile: once, within about five seconds
of the result settling, free to you and to them. Anybody imported from a spreadsheet or entered at
the desk was never asked and gets nothing. A landline is refused rather than tried. See
[online-entry.md](online-entry.md).

**An entrant wants to fix their own date of birth.**
They can, themselves, on `/my-entry` with their reference and their surname — along with their name,
gender, email, phone, club and emergency contact. Their number, races, chip and payment still go
through you, and it closes once the event starts. See [online-entry.md](online-entry.md).

**Can I see what was changed about an entrant?**
Yes. `Race setup` > `Changes to entrant details`, the panel just below the entrant list: one line
per correction, with what the detail was as well as what it became, and the ones that can move a
category marked. Corrections entrants made themselves and ones you made for them both appear. It is
not there at all until something has been corrected. See [online-entry.md](online-entry.md).

**How long are the raw chip reads kept?**
**30 days from the read, on podium.rfidtiming.com.** After that the race is scored from the splits
already worked out and stored, and editing a split is the only way left to change a result — the
results themselves are kept. **Settle a protest inside the 30 days.** A club on its own timing
server may have a different window or none; `Chip times` on the `Raw data` tab says which applies.
See [raw-data.md](raw-data.md).

**Our Stripe account is on the wrong login. Can we move the club to another one?**
Yes. Inside the event, `Online entry` tab, the `Public entry` card: `Unlink this account`, beside
`Finish on Stripe`. Nothing already paid for changes.
Two things to know before pressing it: connecting again makes a **new** Stripe account, because
Podium cannot be pointed at one you have set up yourself — so do it signed out of the old Stripe
login and with the club's own email address — and leave the old account open, since a refund or a
dispute on a payment it took can only be answered inside it.
See [prices-and-payment.md](prices-and-payment.md).

**Somebody wants their entry fee back. Where is the refund button?**
There isn't one, and there won't be. Entry fees are charged on the club's own Stripe account and
never pass through us, so the refund is made by signing in at Stripe. Podium is told only about
payments succeeding and failing, so the entrant will still read `paid` afterwards, for ever.
See [a-refund-or-a-transfer.md](a-refund-or-a-transfer.md).

**I refunded somebody. Do I need to do anything in Podium?**
Yes, if they are not racing: open their name in the `Entrants` card and press `Withdraw from event`.
A refund does not withdraw anybody, and withdrawing anybody does not refund them. The entry stays
reading `paid` either way, which is why both halves have to be done deliberately.
See [a-refund-or-a-transfer.md](a-refund-or-a-transfer.md).

**Can somebody give their place to a friend?**
Yes — change the person on the entry rather than refunding and re-entering. Open their name, put the
new details in over the old, `Save`. The race, number, chip and payment stay, so there is nothing to
refund and nothing to charge; the category follows the new date of birth on its own, but nothing
re-prices the entry if the two fall under different prices. Every field changed is recorded under
`Changes to entrant details`. See [a-refund-or-a-transfer.md](a-refund-or-a-transfer.md).
