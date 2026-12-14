# Commanding a box from the website

On the website: `RFID Boxes`, click the box card.

**This only works for boxes that reach the server themselves.** A box held by a machine at the
event is commanded from that machine — Podium PC or Podium Mobile — not from here.

## What you can send

- **`Start reading` / `Stop reading`** — the reader, not the link. A connected box is not
  necessarily a reading box.
- **`Beeper on` / `Beeper off`**.
- **`Forward on` / `Forward off`** — whether the box sends its reads on. A box showing
  `not forwarding` is reading and keeping them to itself.
- **`Resend`** — ask the box to send a range of its stored records again.

Those four are the ones current firmware acts on. Everything under `Reader configuration` is a
different matter — see below.

## A command is a request, not a result

It is queued and the box acts on it when it next talks to the server. **Watch the command list on
the card to see whether it was confirmed.** Each row carries a state:

- **`queued`** — waiting for the box to make contact.
- **`sent`** — written to the box, not yet confirmed back.
- **`confirmed`** — the box has reported a state that matches. This is the one you want.
- **`superseded`** — a later command replaced it before the box acted.

The list also says who asked and when, so a box doing something unexpected can be traced to the
person who asked for it rather than guessed at.

## The Commands page

`Commands` in the navigation is the same thing across your whole fleet: every command that was sent
and never confirmed, longest waiting first, with a count in the heading.

Its own note says what an unconfirmed command means, and it is worth reading once: the command was
encoded correctly and written to the box, and the box has since reported a state that does not
match it. **On a legacy Ultra that is a fault worth chasing. On a current ActiveRFID box it is
expected for everything except the beeper, forwarding, start and stop** — that firmware parses the
rest and discards it.

So a long list of unconfirmed antenna and power commands is not a broken fleet. It is newer firmware
being asked for things only the older generation ever did.

## Advanced reader settings

Behind `Reader configuration` there are eight more: the antenna state per reader and antenna, reader
power, reader mode, the gating mode and interval, the channel, and antenna 4 backup.

**They are applied by a legacy Ultra and discarded by current ActiveRFID firmware**, which parses
them and throws them away. Podium sends them either way rather than deciding for you, and the page
says so where you are standing.

Do not change these during a race, and check the command list afterwards to see whether the box
acted.

## A reader runs until it is told to stop

There is no timer and nothing stops a reader part way through a race. An older copy of this help
said a box stops itself after two and a half minutes; that was taken out of Podium Mobile in
September 2026 and Podium PC never had it.

The useful half of that rule still stands: **a UHF reader transmits the whole time it is on**, so
stop a box when the racing through it is finished rather than leaving it running all afternoon.

## Boxes over 4G

**These are exactly the boxes this page is for.** A box reporting over 4G can be started, stopped
and asked to resend from here, on the website. Podium PC and Podium Mobile hold no link to it, so
they cannot start or stop it. See [limits.md](limits.md).

**Rewinding one can also be done from Podium PC**, which asks the timing server rather than the box
— the same thing `Resend` does here. See [recover-missed-reads.md](recover-missed-reads.md).

The command still waits for the box's next report, so a box out of signal acts on it when the signal
comes back, not before.

## What the box tells you back

The same card carries what the box says about itself — whether it is reading, whether it is
forwarding, its battery, its clock, how many reads it has taken since power-up, and the last record
number the server acknowledged. Read that rather than assuming a command worked. See
[claim-a-box.md](claim-a-box.md).
