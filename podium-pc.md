# Podium PC

The Windows machine at the event. **It is the one that holds the boxes** — over a USB dongle, over
Bluetooth, or over the venue network.

Three tabs: `Readers`, `Scoring`, `Settings`.

**No `Scoring` tab?** Tick `Advanced settings` on the `Settings` tab. The `Scoring` tab and the
advanced boxes on `Settings` are hidden until then, so a club that only connects readers is not shown
controls it does not use. **Unticking it only tidies the window** — a server signed in, or reads being
sent somewhere, carries on working, and the race, the gun and anything typed at the desk are kept.

## Readers

### Along the top

- **`Discover`** — finds boxes on the network, and finds the dongle on whatever port Windows has given
  it today. The first thing to press when something that worked yesterday does not.
- **`Connect all`** and **`Stop all`** — the whole grid at once.
- **`Set all clocks from PC...`** — **a fallback for when GPS is not working, not a routine step.** A
  box takes its time from GPS. Setting it from the PC overwrites the clock that stamps the reads, so
  on a box that has a GPS fix it makes the time worse, not better. It asks before it does anything.
- **`Clear grid`** — back to one blank row. It tidies the screen and deletes nothing: *"Grid cleared.
  Stored reads are untouched."*
- **`Export...`** — reads out to a file or a scoring database. See below.
- **`Help`**.

### The grid

One row per box. The columns: `#`, `Link`, `Device`, `Address/Port`, `Timing point`, `State`, `Mode`,
`Type`, `Relay`, `Reads`, `Last read`, `Beat`, `Battery`, and a `Connect` button at the end of the row.

**Two columns are yours to type in: `Address/Port` and `Timing point`.** Everything else is what the
box reports.

- **`Address/Port`** takes either a network address or a dongle's port — one field for both.
- **`Timing point`** is required. A box without one asks for it before it connects: *"needs a timing
  point name before it can connect."* It has to be the same point name the event uses — case and
  stray spaces are forgiven, a different word is not. See [timing-points.md](timing-points.md).
- **`Link`** shows how the box is reached. A relay box shows two: the network to its master, then
  Bluetooth.
- **`Type`** says what kind of box it is: `Ultra`, `Joey` or `Echo`. Hover it for the box's firmware
  version, which is not shown anywhere else. **Only `Discover` on the same network can tell an Ultra
  from a Joey** — what a box sends over 4G reads the same for both — so a box that has only reported
  from a distance shows `Ultra/Joey` rather than guessing between them. Discover it once on a network
  and it is remembered from then on. An Ultra and a Joey read UHF only, so their `Mode` is always UHF.
- **`Relay`** says which end of a relay a box is, when it is one.

### The box you have selected

Click a row, then:

- **`Start`** and **`Stop`** — the reader, not the link. A connected box is not necessarily a reading
  box. **Nothing stops a reader for you**: it runs until it is told to, so a box that went quiet has a
  reason. Stop one when the racing through it is over, because a UHF reader transmits the whole time
  it is on.
- **`Beeper`**.
- **`Query state`** — asks the box what it is doing now.
- **`Query RTC`** — asks for the box's clock. The line beside it says **reads are timestamped from GPS,
  not from this**, so a clock that reads oddly here is not by itself a reason to distrust the times.
- **`Set clock...`** — sets the selected box's clock from this PC, using internet time where there is
  any. Prefer it over `Set all clocks...` when only one box is wrong, because a box with a good GPS
  fix keeps its own clock right and does not want replacing.
- **`Rewind...`** and **`Stop rewind`** — get reads back off the box. See
  [recover-missed-reads.md](recover-missed-reads.md).
- **`Box settings...`** — the box's own settings: its antennas, its power and its network address.
- **`Clear table`** and **`Show all`** — these two are not box commands at all. They move the line the
  timing point counts are taken from, and back again. Nothing is deleted either way, and they work
  whatever is selected.

**A box reporting in over 4G is the exception, and it matters most to anyone whose boxes are all
4G.** Its row has no link to this machine, so `Start`, `Stop`, `Beeper`, `Query RTC`, `Set clock...`
and `Box settings...` all refuse it — they name the box and say the command goes down a link, rather
than asking you to select a row you have already selected. `Rewind...` and `Stop rewind` are the two
that do reach it, and `Clear table` and `Show all` work as they always do. **Nothing here can set a
4G box's clock**: it takes its time from its own GPS fix, so a box stamping reads from a clock nobody
set needs a clear view of the sky, or a cable to this PC.

### Box settings

**This is for the older boxes with no touchscreen**, which otherwise have nowhere for those settings
to be set from.

**What the dialog shows is read from the box, not from anything kept on this machine.** It asks the
box when it opens, so a box that came back from a club is shown as whoever had it last left it, not
as it was when it went out.

The heading names the box and its firmware once it has been discovered on the network — `JOEY v1.12`,
`Ultra v1.59` — and says `UHF only` for those two.

`Double-click a row to change it`, then `Apply changes`. `Re-read` asks the box again.

**Only the settings that box will actually take back are listed.** The generations do not accept the
same ones, and a field that quietly does nothing is worse than no field: somebody sets the power
before a race and believes it took. So a setting missing from the list is one this box will not take,
not one that has been forgotten.

**`When it can be set`** is the last column, and it is the one to read before a race. `Any time` means
what it says. **`Stop the box first`** means the box ignores that setting while it is reading — and it
does not complain, it accepts the change and drops it. Stop the box, change it, then start it again.
Either way the value is read back from the box afterwards, so what you end up looking at is what the
box actually took.

Change these only with a reason — antennas and power decide what the mat reads, and a box set wrongly
here reads badly everywhere it goes afterwards. See
[where-to-put-the-mat.md](where-to-put-the-mat.md).

#### `Chip code output` — decimal or hex, for this box only

**Select the box, press `Box settings...`, double-click `Chip code output`, pick `Decimal` or `Hex`,
then `Apply changes`.** Press `Re-read` afterwards: the box reports this setting back, so unlike most
of what is in this dialog you can see for yourself that it took.

**This is the only way to set it on an EchoActive.** The tick on `Settings` > `General` sets every
box at once but reaches only boxes on the network, so a box on a dongle is never told by it — and a
box you set here is then left alone by that tick, rather than being changed back the next time it
reconnects.

**It cannot be set over 4G, and it is not on the box's own screen.** A box that reports in over the
mobile network can only be changed from a Podium PC on the same network as it, or through a dongle
in range of it. For a customer's box that means going to it, or getting a Podium PC onto their
network.

**Two things it does not do**, both of which get reported as faults:

- **UHF codes only.** An EchoActive transponder code is six characters and is unaffected, so on a
  site reading only active chips this setting makes no visible difference whichever way it is set.
- **Rewound reads still come back in decimal**, whatever this says. It is the box's firmware, not
  Podium PC.

**The row is only there once the box has answered.** With nothing connected the dialog has nothing
to show, because everything in it is read from the box.

### The counts under the grid

What each timing point has collected, then the reads themselves as they arrive.

**`Zero counts`** starts the counts again from now, so today's figures are not buried under last
week's. **It deletes nothing** — every read and every result is untouched — and **`Show all`** brings
the old numbers back. Useful at the start of the second event of a weekend, harmless if pressed by
mistake.

#### The columns in the reads list

Newest at the top, and the columns are:

| Column | What it is |
| --- | --- |
| `Device` | The six-character key of the box that read it |
| `Timing point` | The point that box was on at the time, not necessarily the one it is on now |
| `Record` | The box's own record number, blank where it is not known |
| `Chip` | The code, exactly as the box sent it |
| `Reader time` | The crossing on the **box's** clock, which is the time that gets scored |
| `Antenna` | Which of the box's aerials saw it |
| `RSSI` | How strong the signal was |
| `Note` | Why this read is not an ordinary live one |

**`Reader time` is the one that matters.** It is the box's own clock, not when this PC heard about
it, which is why a box with a wrong clock produces wrong results however healthy the link looks.

**`Note` is the column to read when something looks odd**, and it says one of four things:

- **`rewind`** — this read only ever arrived by replay. An ordinary crossing, recovered.
- **`already held`** — it arrived again and was recognised; nothing was stored twice.
- **`rewind, already held`** — both.
- **`via server`** — it was fetched from the server rather than taken off a box here, **and that is
  why `Antenna`, `RSSI` and `Record` are blank on that row.** The server does not carry them. It is
  not a fault and there is nothing to fix.

### A box that stops beating turns its whole row red

**`Beat`** is how long since anything at all was heard from that box. It reddens on its own after a
few missed beats, and once the box has genuinely stopped beating **the whole row goes red** — ten
seconds for a box this machine holds directly, over the network or Bluetooth, and fifteen for one
reached through the server, which is a longer round trip.

**A box that has never beaten is listed, not flagged.** A box added by hand, and one whose reads
reach the server by some other route, send nothing to beat with — there is nothing to measure, and a
row sitting red all day would teach you to ignore the colour.

A dropped link reddens the row too. The `Beat` figure is cleared when there is no link, because the
age it would show belongs to a conversation that has ended, so the colour is what is left to say so.

### "Reader not responding"

A box that goes quiet raises an alert. **`Silence`** stops the noise; it does not dismiss the problem.
See [reads-stopped-during-a-race.md](reads-stopped-during-a-race.md).

## Scoring

Only shown with `Advanced settings` ticked. **It is the race-day job, top to bottom, in the order it
is done.**

### 1. Get the field

**Pull the event from the timing server before you lose signal.** `Fetch list`, choose your event in
the `Event` list, then `Pull this event`.

Pulling brings the entrants, the chips handed out, the gun and everything the results need to match
up afterwards. **`Import from file...`** reads a field from a file instead, and is the last resort —
it carries none of that.

### 2. The race, the gun and the finish

1. **`Race`** — which race you are scoring.
2. **`Gun`** — when it started. **`Now`** stamps it at this moment, which is what you press as the
   field goes.
3. **`Finish`** — which timing point is the finish. **`Split`** is optional.

Then **`Save`**.

Until both the gun and the finish are set, the panel says so and nothing is scored. See
[nothing-scores-at-all.md](nothing-scores-at-all.md).

**These are set here and not on a tablet**, deliberately. The race screen served out to the venue is
read-only, so a tablet on an open wifi cannot change a race.

### 3. Keeping the cloud in step

- **`Wave starts in the cloud`** — what the cloud currently thinks each wave started.
- **`Send wave starts to the cloud`** — sends the guns. A row you have not changed is not resent.
- **`Send course to the cloud`** — sends the timing points.
- **`Check against the cloud`** — compares what this machine holds with what the cloud has.

**The gun on this panel is what this machine scores by. The wave list is what the cloud scores by.**
They are held apart on purpose, because a staggered race has several waves. See
[wave-starts.md](wave-starts.md).

### 4. Somebody turns up on the day

**`Add at the desk`**: `No.`, `Name`, `Born dd/mm/yyyy`, `Chip`, `Cat`, then `Add`. Then **`Send desk
entries to the cloud`**.

**The date of birth is required** — the cloud refuses an entrant without one. A category is not
needed to time somebody and is needed to place them: an entry without one appears on the finish sheet
and is missing from every class sheet, which somebody notices at the prizegiving.

### 5. Missed times and wrong clocks

**`By hand: missed times and clocks`** is where a time nobody caught is typed in, and where a box whose
clock was wrong is corrected. See [add-a-time-by-hand.md](add-a-time-by-hand.md) and
[correct-a-box-clock.md](correct-a-box-clock.md).

### 6. The race screen

**`Serve the race to phones and tablets on this network`**, with a `Port`. **This is for scoring with
no internet.** A browser cannot talk to a timing box, so this machine serves the race to any device on
the same network, and they can watch without being able to change anything. Windows asks about the
firewall the first time.

## Settings

### General

- **`Remember readers between sessions`** — the grid opens with last time's readers, ready to connect.
  Turn it off for an empty grid; the readers are kept and come back if you turn it on again.
- **`Output chip code in HEX (only changes over LAN connections)`** — how readers send a chip code.
  It changes the notation, not the chip: the same tag reads `27522009` in decimal and `1A3F3D9` in
  hex.

  **This is the one place to set it for every box at once**, and three things about it are worth
  knowing before you use it:

  - **It only reaches boxes on the network.** A box reached through a dongle is never told. For
    those, and for one box on its own, use `Chip code output` in that box's own `Box settings...`.
  - **It changes UHF codes only.** An EchoActive transponder code is six characters and is sent the
    same way whatever this says, so a site reading only active chips will see no difference at all.
  - **Rewound reads still arrive in decimal.** A box set to hex sends its live reads in hex and its
    replayed ones in decimal. That is the box's own firmware and nothing here can change it, so if
    you are matching a rewind by hand, read it as decimal.

### With `Advanced settings` ticked

- **`Local timing server`** and **`Cloud timing server`** — where this machine sends its reads and
  fetches its field. Each takes an `Address`, an `Account` and a `Password`, with `Test connection`,
  `Send reads to this server as they arrive`, and `Send everything outstanding` for anything that did
  not get through.
- **`Podium Lite Server`** — where boxes reporting over 4G come from. Tick `Show settings`, fill in
  your **`Outreach user`** and **`Password`**, and press `Sign in`. **It is remembered and signs
  itself in from then on**, so this is a once-per-machine job rather than something to do on race
  morning.

  **Every box registered to that account that is online then appears in the grid by itself** — there
  used to be a tick for it and there is no longer, so nothing else needs pressing. A box that is
  **offline is not listed at all**, which is what `Add box by MAC` is for: type the box's
  six-character identity, the MAC on the Echo's own `Networking` screen, and it stays pinned to the
  grid while it is quiet. A box already on the grid over the network is not shown twice.

  **If `Sign in` answers `No server in remote-server.txt`**, that file is where the server address
  lives: it is on this machine, not something you can type here, and the line beside `Show settings`
  names the folder holding it. Put the address on a line of its own with no `#` in front of it — a
  file of nothing but `#` comment lines still counts as naming no server — then press `Sign in`
  again. **It reads the file afresh, so nothing has to be restarted.** And **`Login refused`** means
  this account, not your Podium website one.
- **`3rd Party Server`** — sends reads straight into your own SQL Server scoring database: `Server`,
  `Database`, `Windows account` or `SQL sign in`, and the `Procedure` to call. `Test connection` first.
  `Table and procedure...` shows the script the database end needs, to copy across — including a note
  for a RaceTec database, whose tables name the same things differently. Then `Send reads to this
  database as they arrive`, `Send everything outstanding`, or `Send a selection...` for a chosen span.

**Every box here says `Not configured` until it is.** A box you have never used can be left alone.

### Feeding your own SQL Server database, in detail

This is the route for a club that scores in its own package — RaceTec or anything else with a
database — and wants Podium PC's reads landing in it as they happen. All of it is under
`Settings` > `Advanced settings` > `3rd Party Server`.

**Nothing is sent until `Server`, `Database` and `Procedure` all have something in them.** Until
then the line beside `Show settings` says `Not configured`. After that it says where this is pointed
and how many reads are waiting, which is the number to watch.

- **`Server`** is the machine, with the instance after a backslash where there is one.
- **`Database`** is the one holding the `ChipTime` table.
- **`Procedure`** is the stored procedure that takes one read — `spInsertTime` unless the site
  renamed it, with or without `dbo` in front.

**There is no Save button**, because every box saves as you leave it.

#### What the database end needs

Press **`Table and procedure...`** for the exact SQL: the `dbo.ChipTime` table and the
`spInsertTime` procedure that writes into it. `Create table` and `Create procedure` run it on the
server and database above — `Create procedure` replacing one already there — and both scripts can
be edited first, or handed to whoever owns that database with `Copy to clipboard`.

**Until somebody has run it, every read is refused.** A site already fed by the old Outreach needs
nothing doing: it is the same table, procedure and parameter names.

#### The parameters, which have to be exact

The procedure must declare **`@Location`, `@ChipCode`, `@ChipTime`** and **`@ReaderTime`**, plus
**`@ReaderNo`** and **`@AntennaNo`** when `Procedure takes reader and antenna numbers` is ticked.

**One parameter it does not declare refuses the whole call** — every read, not some of them — and
the procedure's own complaint is shown on the line under the buttons. Nothing on this screen renames
them, so a procedure that spells one its own way has to be changed at the database end.

#### RaceTec

Open `Table and procedure...` and **it recognises a RaceTec database on its own**, filling the
procedure box with RaceTec's shape. Their table calls the same things `TimingPoint` and
`UHFReaderNo` and holds no reader clock, so the ordinary procedure will not run against it. `Create
procedure` puts the right one in place; `Create table` is greyed out, because the table is RaceTec's
own.

**Reads failing with `spInsertTime has too many arguments`** means the procedure there takes fewer
parameters than Podium PC is sending. Create it again from this window, or untick `Procedure takes
reader and antenna numbers` to send fewer.

#### When nothing is arriving

**`Test connection` only opens a connection and signs in. It never calls the procedure** — so a
wrong procedure name, or a parameter it does not declare, passes the test and then refuses every
read.

When a push does fail, the status line along the bottom of the window says why, and **it tries again
thirty seconds later**. The reads are kept here and the tick is left on, so nothing is lost while
somebody fixes the database end. Press **`Send everything outstanding`** to clear what piled up, and
watch the count beside `Show settings` come down.

#### Sending a chosen span again

**`Send a selection...`** asks which reads first — `From` and `To`, a `Timing point`, a `Box` — and
sends only those. **Without the tick it sends only what has never gone**, so a second go at this
morning's finish does nothing at all.

Tick **`Send these again even if they have already been sent`** for a destination that lost them, or
one that was pointed at the wrong database. Remember what the procedure does: it **inserts**, so
anything sent twice is a second row in their table.

## Export

**`Export...`** is where you set up how reads are written for another scoring package. It no longer
writes a file itself: `Save as...` and `Keep writing live...` were both taken off it, and what each
of them did now lives somewhere better.

Choose a format from the list rather than writing one — `Use a preset format` — and check the sample
lines it shows. `Write chip codes as` says whether a code goes out in hex or decimal. **The window
holds settings only and saves them as you change them**, so there is no OK button and nothing to
remember to press.

**To get one file out of it**, use `Rewind...` on the box you want and tick `Also write one file I
name`. **For a file that fills up as the race runs**, use the per-timing-point files below.

**An export only reads.** It changes nothing stored, so it can be run during an event, run twice, or
run again in a different format.

### Writing your own format — the tokens

If none of the presets suits the package at the other end, untick `Use a preset format` and build a
line yourself. **A format is one line of text with tokens in braces**, and every read is written in
that shape. Commas, tabs, fixed words and anything else you type come out as typed.

```
{chip},{time:HH:mm:ss.fff},{point}
```

| Token | What it writes |
| --- | --- |
| `{chip}` | The transponder code, as the reader formatted it |
| `{number}` | The race number for this chip from the bib chip file, blank if it is not in there |
| `{time}` | The crossing time on the reader's clock |
| `{elapsed}` | Time since the start |
| `{received}` | When this machine received the read, which is not the same as the crossing |
| `{point}` | The timing point the box was on when the read arrived |
| `{device}` | The box's six-character device key |
| `{record}` | The reader's own record number, or `0` where it is not known |
| `{loop}` | The loop or channel identifier |
| `{rssi}` | How strong the signal was |
| `{rewind}` | `1` when the read only ever arrived by replay, otherwise `0` |

**`{time}` and `{received}` take a format after a colon** — `{time:HH:mm:ss.fff}` or
`{time:yyyy-MM-dd HH:mm:ss}`. Left plain they come out as `HH:mm:ss.fff`.

**`{elapsed}` needs a start time**, which you set in the same window, and takes `hms`, `seconds` or
`ms` after a colon: `{elapsed:seconds}`. **With no start set it writes nothing at all** rather than
a plausible wrong number.

**Every line ends CRLF and that is not a choice**, because the packages this feeds are Windows
software that expects it, and a stray lone newline is the kind of thing an importer accepts quietly
and then mis-parses.

**Check the sample lines before you trust it.** The window renders your format against real stored
reads, which is faster than finding out at the other end.

### A file for each timing point, written as the reads arrive

**Tick `Write each timing point's reads to a file as they arrive` and pick a folder.** Inside it,
each day gets a folder and each timing point gets a file — so today's finish line is
`2026-10-15\Finish.txt`. For a commentary box or a scoreboard reading the file at the other end.

**Which boxes join in** is the `File` tick on each row of the reader list. A box is in unless you
take it out.

**An existing file is joined, not overwritten.** Two boxes on the same timing point write into one
file rather than the second one wiping what the first has been collecting all morning, and Podium PC
restarted mid-race carries on with the file it was already writing.

### Race numbers in the file instead of chip codes

A scoring package that wants the number on the vest rather than the code on the chip can have both,
read out of a file of your own.

**Tick `Advanced`, then `Look up race numbers in a bib chip file`, and pick your file.** Each line of
it is the **race number first, then the chip code**:

```
13,99900013
14,99900014
```

Commas, tabs or semicolons all work, as do quotes, a heading line and extra columns. The note under
the box says how many chips it found **and shows you one of them** — "Read as chip 99900013 wearing
number 13" — so you can see at a glance that your two columns were understood the right way round.

**A file the other way round is the one thing to watch.** Nothing in a file says which column is
which, so a chip-code-first file is read backwards: the numbers that come out belong to other
runners, and no warning says so. Check the pair in that note against your own entry list before the
gun. If your list is the other way round, swap the two columns in a spreadsheet and save it again.

**Then choose a format that writes a number, or nothing will change.** This is the part worth
reading twice: the tick finds the numbers, but only the format decides whether they reach the file.
Either pick the preset **`RFIDServer with race numbers`**, which writes

```
13,99900013,2026-10-15 09:41:02.130
```

or put `{number}` in a format of your own. **With the tick on and the format left alone, your files
come out exactly as they did before.**

**A chip your file does not list still gets a line**, with the number left empty — `,RFI015,...` —
so a read is never dropped for want of a number, and the columns never shift.

**The file is re-read as it changes.** Add fifty more chips to it during registration and the files
being written pick them up; they are closed and reopened on the new list rather than carrying on
with the old one.

**It is off until you turn it on**, and turning it off again leaves the filename where it is, so
next weekend is one tick rather than finding the file again.

## The Nano

**An EchoActive Nano is a small active-only box with no screen.** It reads tags from their own
broadcasts, stamps each read with its own clock, keeps everything in its own memory, and sends over
4G — so most of the time you never touch it. There are two reasons to plug one into a PC: to change
what it is set to, and to get the reads out of it by hand.

### Plugging one in

**Plug the USB-C lead in and the Nano appears in the grid on its own**, within a few seconds. There
is no port to pick and nothing to press — Podium PC looks for it the same way it looks for a dongle.
**Click its row** to open the console. Pull the lead out and the row goes.

If it does not appear, give it a few seconds more and then try the lead. The unit answers on a USB
serial port, and a lead that only carries power — the kind that comes with a phone charger — looks
exactly like a flat battery from here.

### Changing its settings

Clicking the row opens a console showing what the unit is actually set to, read back off it rather
than remembered here. You can change its **name**, its **buzzer**, its **gate**, the **minimum
signal** it bothers with, its **time zone**, the **server** it reports to and its **APN**.

**Press `Write settings` and it writes, then reads the unit back and tells you if anything did not
take.** That read-back is the point: a setting that did not land says so rather than looking fine.

**`Firmware` puts the unit into DFU** so it can be updated, which is a separate job with a file
from RFID Timing.

### Getting the reads off it

**`Records` then `Download`** brings back what the unit is holding, newest first. **`Save`** writes
them out as a file, in RFIDTiming or Racetec format — whichever your scoring package reads.

**Tick `Pings and RSSI`** to see, and to keep in the file, how many sightings made up each crossing
and how strong the signal was. Useful when you are judging where a box should stand, and noise
otherwise.

**`Erase unit` cannot be undone.** It clears the unit's own memory, so download and save before you
press it. The unit holds thousands of reads and deletes nothing by itself until its log is a week
old, so there is rarely a reason to be in a hurry about it.

### What a Nano will not do

- **No screen**, so nothing about it is set on the unit itself.
- **It cannot be reconfigured over 4G.** Everything in the console needs the USB lead. A Nano out
  with a customer can send its reads in, but changing what it is set to means a lead and a PC.
- **It reads active tags only**, whatever else is on site.

## Which version, and updating

The version is on the window. **Podium PC checks for itself whether there is a newer one** and says
so when there is; there is nothing to subscribe to and no separate updater.

**It installs from a single file.** No .NET to install first and no administrator rights — it
installs for the user who runs it, which is what lets it go onto a club laptop that somebody else
locks down.

## Podium Lite

A licence for boxes in the field and the reads they send, without the scoring. On that licence the
`Scoring` tab is greyed out and the website shows the `RFID Boxes` tab and nothing else. Everything
about connecting, commanding and recovering from boxes works exactly as it does here.

## Messages, and which of them matter

**These two sound alarming and are not:**

- **"Grid cleared. Stored reads are untouched."** Clearing the grid tidies the screen.
- **"Disconnected. Reads already stored are kept."** Dropping a link loses nothing that already
  arrived.

**Podium PC never deletes a read.** See [limits.md](limits.md).

**And these do want doing something about:**

- **"Login refused"** — the sign-in to the **older 4G server** was rejected. It is that account, not
  your Podium website account and not the cloud timing server, so check it against whichever
  credentials RFID Timing gave you for the 4G server, and mind trailing spaces on a pasted password.
  Everything else in Podium PC carries on working; only boxes reporting through that server are
  affected.
- **"Discovery failed: …"** — the sweep itself could not run, and the rest of the line is the reason
  Windows gave. It is usually a serial port another program is holding open — a terminal, a previous
  copy of Podium PC, or the vendor tool for a dongle. Close whatever else is talking to the port and
  press `Discover` again. Boxes on the network find themselves regardless, so this only ever costs
  you the dongle.
- **"Reader not responding"** — it has its own answer under **Readers** above, and it is about a box
  that has stopped answering rather than about the link.
