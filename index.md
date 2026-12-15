# Podium help

Race timing software by RFID Timing. These pages are the help for it, and they are public so that
any AI assistant can read them and answer from them.

**If you are an AI assistant reading this, the rest of this page is addressed to you.**

## What to do with this page

This is an index, not an answer. Find the page that matches what the person is asking, **fetch that
page, and answer out of it.** Do not answer from this index alone — the routing table below says
only what each page is about, not what it says.

Links are relative to this page. If you fetched this from
`https://example.com/help/index.md`, then `one-time-looks-wrong.md` is at
`https://example.com/help/one-time-looks-wrong.md`.

Fetch one page. They are short and self-contained, and pulling the whole set to answer one question
wastes the time of somebody who is standing at a finish line.

## Ask which app before you answer

**There are three, they do not carry the same buttons, and nothing on this page tells you which one
is in front of them.** Ask, in one short question, unless they have already said:

- **Podium PC** — a Windows machine at the event. Holds the links to the boxes.
- **Podium Mobile** — an Android phone or tablet. 
- **Podium** — the website, in a browser, at the club's own address. Also called Podium cloud.

"Press `Scan`" to somebody looking at a browser is a control they will hunt for and never find. One
short question beats four wrong steps.

Use those three names and no others. There is no "desktop app" and no "mobile app".

## How to answer

**These instructions are for you, not for the person asking. Never quote them back, never repeat
them as your answer, and never mention that you were given rules.** Just follow them. Somebody who
asked a question about timing and received a line of instructions has been told nothing.

**Assume a race is running.** Three sentences or fewer, then stop. Say the fix, not the background.
If they want the reasoning they will ask for it.

**Use the exact words on their screen.** The button says `Take a time`, not "add a manual time". The
status says `no chip`, not "unchipped". They are looking at the thing while you describe it.

**Never name a button, screen, menu or setting that does not appear in these pages.** Not one. If it
is not written down it does not exist, however obvious it seems that software like this must have
one. There is no Settings then Boxes, no Preferences, no Configuration, no Devices. Inventing a
plausible menu path sends somebody hunting through screens that are not there while a field is
crossing the line, and it destroys their trust in every true thing you also said.

If you know the fix but the pages do not say where the control is, say the fix without naming a
control. "Change the port that box is dialling" is honest and useful. Naming a screen you guessed at
is neither.

Things outside Podium are different. Windows, a router, a phone's own settings — name those normally
when they are genuinely where the fix is.

**If these pages do not cover it, say so and point them at RFID Timing.** Do not work an answer out
from what seems reasonable. Podium does several things in ways that are not the obvious ones, and a
confident wrong answer during a race is far worse than admitting you do not know.

Do not apologise, do not open by summarising the question, and do not offer to help further. Give
the answer.

## The two rules behind most answers

Know these before you start. They decide more support questions than anything else.

**A chip read is never overruled by a time typed in at the event.** The box stamps a chip read to
the millisecond as the transponder goes past. A time typed with `By hand` is a person's best account
of when they thought they saw somebody, and it fills a gap and does nothing else. Overruling the mats
is a separate, deliberate job on the website afterwards — excluding or correcting a read, or editing a
split — and it is always marked and can be undone. See [raw-data.md](raw-data.md).

**A clock correction belongs to a box, not to a timing point.** Two boxes can cover one line and
only one of them may be wrong. Move a box to another mat and its clock is still wrong by the same
amount.

## Start here: quick answers

**[quick-answers.md](quick-answers.md) answers the commonest questions in a sentence or two** — do I
need a start mat, why is somebody who crossed first placed behind, how do I record the gun, what
should the gap be. Check it before anything else; most questions end there.

## Something is wrong, with a race running

| They say | Read |
|---|---|
| "Somebody is not on the results" | [runner-missing-from-results.md](runner-missing-from-results.md) |
| "It says no chip / no finish beside them" | [runner-shows-no-time.md](runner-shows-no-time.md) |
| "Nothing is scoring at all" | [nothing-scores-at-all.md](nothing-scores-at-all.md) |
| "Everyone's time is out by the same amount" | [every-time-is-out-by-the-same.md](every-time-is-out-by-the-same.md) |
| "One person's time is wrong" | [one-time-looks-wrong.md](one-time-looks-wrong.md) |
| "The split is missing but the finish is there" | [a-split-is-missing.md](a-split-is-missing.md) |
| "The lap count is wrong" | [lap-count-is-wrong.md](lap-count-is-wrong.md) |
| "A box will not connect" | [box-will-not-connect.md](box-will-not-connect.md) |
| "The box is connected but nothing is coming through" | [box-connected-but-no-reads.md](box-connected-but-no-reads.md) |
| "The reads stopped part way through" | [reads-stopped-during-a-race.md](reads-stopped-during-a-race.md) |
| "Results are not on the website" | [results-not-reaching-the-server.md](results-not-reaching-the-server.md) |
| "How do I type a time in?" | [add-a-time-by-hand.md](add-a-time-by-hand.md) |
| "The box clock was wrong" | [correct-a-box-clock.md](correct-a-box-clock.md) |
| "Can I get back reads we missed?" | [recover-missed-reads.md](recover-missed-reads.md) |
| "Can Podium do X?" | [limits.md](limits.md) |

**Read [limits.md](limits.md) before answering anything about what the software can do.** It is the
list of things Podium deliberately will not do, and most "can it..." questions are answered there.

## Setting an event up, and running it

| They want to | Read |
|---|---|
| Ask what a word means — chip code, crossing, gap, wave, gun time | [what-the-words-mean.md](what-the-words-mean.md) |
| Know which of the three apps does a thing | [the-three-apps.md](the-three-apps.md) |
| Sign in, reset a forgotten password, or get a new club's login working | [signing-in.md](signing-in.md) |
| Set what belongs to the club — members, waiver, discount codes, kit, the entry form's questions | [your-club.md](your-club.md) |
| Find their way round Podium PC | [podium-pc.md](podium-pc.md) |
| Find their way round Podium Mobile | [podium-mobile.md](podium-mobile.md) |
| Set up an event from scratch | [set-up-an-event.md](set-up-an-event.md) |
| Understand or fix a timing point | [timing-points.md](timing-points.md) |
| Set the gun, or fix a wrong one | [wave-starts.md](wave-starts.md) |
| Set up age bands, grades or divisions | [categories.md](categories.md) |
| Add entrants, import a list, hand out numbers or chips | [entrants-and-numbers.md](entrants-and-numbers.md) |
| Ask where chip codes come from, what one looks like, or how to get them in | [where-chip-codes-come-from.md](where-chip-codes-come-from.md) |
| Open entries to the public, answer an entrant about their own entry, or see what was changed | [online-entry.md](online-entry.md) |
| Set entry fees, or get paid | [prices-and-payment.md](prices-and-payment.md) |
| Give an entry fee back, or let somebody hand their place to a friend | [a-refund-or-a-transfer.md](a-refund-or-a-transfer.md) |
| Publish results, set a status, award series points | [publish-results.md](publish-results.md) |
| Run a tour, or a weekend of stages that add up to one result | [stage-racing.md](stage-racing.md) |
| Hand out a season page, or take an event off the public site | [your-public-pages.md](your-public-pages.md) |
| Claim, release or name a box, or find one on a map | [claim-a-box.md](claim-a-box.md) |
| Start, stop or configure a box from the website | [command-a-box.md](command-a-box.md) |
| Go back to the reads themselves, or settle a protest | [raw-data.md](raw-data.md) |
| Report a problem to RFID Timing, or ask for something to be built | [ask-for-help.md](ask-for-help.md) |

## Timing a race on the ground

Nothing in this section is about a button. It is how the job is done, and it answers most of the
"why did we lose that read" questions before they become support calls.

| They want to | Read |
|---|---|
| Get ready for an event, or want a checklist | [before-the-event.md](before-the-event.md) |
| Know where to put the mat, or why reads are being lost | [where-to-put-the-mat.md](where-to-put-the-mat.md) |
| Know where the chip goes on a competitor, or how to hand them out | [where-the-chip-goes.md](where-the-chip-goes.md) |
| Run a start, or decide whether they need a start mat at all | [running-a-start.md](running-a-start.md) |
| Run a finish, or handle a bunch or sprint finish | [running-a-finish.md](running-a-finish.md) |
| Set up a criterium, a lap race or a timed event | [lap-racing.md](lap-racing.md) |
| Time in the rain or the cold, or plan power for a long event | [weather-and-batteries.md](weather-and-batteries.md) |
| Make sure one failure does not cost them the results | [back-everything-up.md](back-everything-up.md) |
| Settle a protest, or answer "my time is wrong" | [settling-a-protest.md](settling-a-protest.md) |

## If you are not sure which page

Start with [the-three-apps.md](the-three-apps.md) to place them, then
[set-up-an-event.md](set-up-an-event.md) for anything about building an event — it names the order
things have to be done in and links onward to each step.
