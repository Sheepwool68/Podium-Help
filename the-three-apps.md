# Which app does what

There are three. They share the same races and the same boxes, and they do not share buttons. Work
out which one somebody is on before you answer anything.

## Podium PC — a Windows machine at the event

**This is the one that holds the boxes.** It reaches them over a USB dongle, over Bluetooth, or
over the venue network, and it is the only one of the three with a dongle.

Three tabs: `Readers`, `Scoring`, `Settings`. The reader grid on `Readers` is where boxes are
connected and given their timing point. `Scoring` is where the gun and the finish are set.

**`Scoring` only shows when `Advanced settings` is ticked** on the `Settings` tab. A club that only
connects readers never sees it; anybody scoring at the venue needs it ticked.

It is also the only one that can serve the race out to phones and tablets on the venue network to
watch — for scoring with no internet.

## Podium Mobile — an Android phone or tablet

**Everything Podium PC does at the boxes, without the machine.** It reaches boxes over the phone's
own Bluetooth or over the network. It has no dongle and cannot use one.

Its screens are `Boxes`, `Reads`, `Result` and `By hand`. Races and entries come down from the
timing server rather than being built here.

## Podium — the website

**Where an event is built and where results are published.** It does not hold a link to a box at
the venue, so it cannot start a mat that a machine at the event is holding.

**It is also called Podium cloud**, and that is the name you will see where a licence does not
include it: a relay licence carries boxes and their reads, and "events, entries, scoring and
results are Podium cloud" is how the app says what is not part of it.

Top tabs: `RFID Boxes`, `Events`, `Web Results`, `Club` and `Support`. Inside an event:
`Race setup`, `Online entry`, `Results` and `Raw data`.

- `Web Results` is not a tab but a link — it opens the public site in another browser tab, so the
  desk can see what everybody else is seeing without losing what it had open.
- `Club` is everything that belongs to the club rather than to one event: its public name and
  address, its members, its waiver, its discount codes and its kit.
  See [your-club.md](your-club.md).
- `Support` is how to reach RFID Timing. See [ask-for-help.md](ask-for-help.md).

This is the only place that does entries, prices, online entry, categories and publishing. It is
also the only place that holds **your public pages** — your season page, each event's own page and
the results. See [your-public-pages.md](your-public-pages.md).

## Which one do I need?

| Job | Where |
|---|---|
| Build an event, races, waves, categories | Podium |
| Take entries, set prices, open online entry | Podium |
| Publish results to the public | Podium |
| Connect to a box and start it reading | Podium PC or Podium Mobile |
| Name a timing point at the event | Podium PC or Podium Mobile |
| Set the gun, score the race on the day | Podium PC or Podium Mobile |
| Type in a time that was missed | Any of the three |
| Pull a box's own log back (rewind) | Podium PC or Podium Mobile |
| Correct a box's clock | Podium PC or Podium Mobile |
| See which box's clock is wrong | Podium — above the results |

## Boxes that report over 4G are different

**Those reach the timing server themselves.** No machine at the event holds them, so Podium PC and
Podium Mobile cannot start or stop them. Their reads simply arrive.

**The website can.** Start, stop and resend for a 4G box are on `RFID Boxes`, on the box's card —
see [command-a-box.md](command-a-box.md) and [limits.md](limits.md).

**Rewinding one is the exception.** Podium PC can ask a 4G box for a window, and can tell it to stop
rewinding, by going through the timing server rather than through a link of its own. It is queued
rather than instant — see [recover-missed-reads.md](recover-missed-reads.md). Podium Mobile cannot:
it does not talk to the server about boxes.

## One thing each of them alone can do

Worth knowing, because it decides which screen somebody should be sitting at:

- **Only the website can overrule a chip read.** `Raw data` can exclude a read, correct one, or put a
  crossing where the mats saw nothing — the apps' typed times only ever fill a gap. See
  [raw-data.md](raw-data.md).
- **Only the apps can correct a box's clock.** The website measures the drift and names the box, and
  the correction itself is entered at the event. See [correct-a-box-clock.md](correct-a-box-clock.md).
- **Only the apps hold a box.** Starting, stopping and rewinding a box on a link belongs to the
  machine holding it — except for 4G boxes, which belong to the website.
