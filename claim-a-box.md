# Claiming a box

A box has to belong to your account before the server will accept anything from it.

On the website: `RFID Boxes`, then `Enrolment`.

## Claiming

Type the six-character identity printed on the box, optionally name it, and press `Claim`.

**It does not have to be switched on.** Claim it now and it will be accepted the moment it connects.

## "A box registered to somebody else is refused"

That is deliberate — a box linked to an account cannot be taken from it. If you have bought a box
second hand, the previous owner has to release it first. They can do that themselves, and it can
then be claimed by anyone.

## Releasing one

`Release` beside it in your list. `Re-claim` puts it back.

## A box that connected but was refused

Nothing it sent is lost. **A refused box is never acknowledged, so it holds its records and sends
them the moment it is claimed.**

## Naming boxes

`name it` on the box card, or the name field when you claim. Worth doing — the identity alone is six
characters and tells you nothing about which mat it is.

**The name is not the timing point.** Naming a box calls it something; a timing point says where it
is standing and what it is for. See [timing-points.md](timing-points.md).

## What the box card tells you

Click a box in `RFID Boxes` and the card is a full account of what that box is doing. It is worth
knowing what each line means, because between them they answer most "is it working?" questions
without anybody walking out to the mat:

- **Last heard** — how long since the box said anything at all. This is the link.
- **Last read** — when it last saw a chip, or `never`. A box heard from recently with no reads for
  an hour is connected and not seeing anybody.
- **Position** — where it says it is.
- **IP address** — on a box with an Ethernet side. A 4G-only box has none and never will.
- **Battery** — a percentage where the box reports one, otherwise the raw figure.
- **Reading** — yes or no. This is the reader, and it is not the same question as Last heard.
- **Forwarding** — whether it is sending its reads on. A box that is reading and not forwarding is
  filling its own log and telling nobody.
- **Beeper** — off, soft or loud.
- **Channel / timer id** and **Ultra id** — UHF fleet settings. Not shown for hardware that has no
  UHF side.
- **Clock** — see below. This is the line to read before a race.
- **Time zone** — what the box was told it is on. It is not checked against anything, and across the
  fleet boxes have been seen reporting 8 while sitting on European time. Believe the Clock line
  instead.
- **Gating** — the box's own mode and interval.
- **Reader power and antennas** — what the reader is set to, labelled for the hardware it is.

## The Clock line, and why it is the one to read

Podium measures each box's clock against the time where that box is, rather than trusting what the
box says about itself. The line says one of:

- **"agrees with the time where it is"** — nothing to do.
- **"4s behind the time where it is, which is well inside anything that could affect a result"** — a
  small difference, named so you are not left wondering.
- **"5m 12s ahead of the time where it is — every time it records is out by that much"** — a wrong
  clock. See [correct-a-box-clock.md](correct-a-box-clock.md).
- **"changed by 1h since it last read a chip — read one through it and check before it works a
  race"** — the clock moved between races. Worth the thirty seconds it takes to check.
- **"not measured yet — nothing has been heard from this box"**.
- **"not checked — this account has no time zone set, so there is nothing to measure it against"**.
  Set the club's `Time zone` on the `Club` tab and every box you own is checked from then on. It is
  one setting and it is worth doing today: it is also what `local` means for every race window, gun
  and typed crossing.

## What kind of box it is

The box card says so, once the box has reported it: `Ultra/Joey` or `EchoBase`. An older Ultra and a
Joey report the same thing and nothing else in what they send tells them apart, so the card names
both rather than guessing at one.

**Podium PC can tell them apart, and the card cannot.** Press `Discover` there with the box on the
same network and it answers with its own name and firmware version — `Ultra v1.59`, `JOEY v1.12` —
which is what its `Type` column then shows. That is a question only asked on a network, so it is not
something the card can ever answer about a box reporting from a distance.

It matters because the two generations do not take the same set of commands. See
[command-a-box.md](command-a-box.md).

Firmware newer than the page has met shows as itself rather than being hidden, so an unfamiliar
description there means "something newer is out in the field", not a fault.

## Boxes that reach the server by themselves

A 4G box is claimed exactly like any other, and once claimed it appears and reports with no app
anywhere near it. Those are the boxes the website can command directly; everything else is commanded
from the machine holding the link. See [command-a-box.md](command-a-box.md).
