# Typing a time in

Two different jobs share this page. **Backup timing during a race** is a screen of its own on the
phone. **One time read off a watch afterwards** is a single entry, from the results screen.

**In the apps it fills a gap and nothing more.** Where the chip was read, the chip's time stands. The
box stamped that to the millisecond and a person did not, so a typed time never displaces one. It is
still kept and still visible — nothing you type is thrown away — it is simply not used while a read
exists at that point.

**On the website you can overrule a read.** That is a different job, done afterwards rather than at
the line, and it has its own section below.

## Backup timing, in Podium Mobile

This is for somebody standing at a line putting numbers in as they cross, usually with a stylus.
It is its own screen so whoever is doing it cannot reach the boxes by accident.

1. Press `By hand` on the bottom row.
2. Choose the race and the point they are crossing, and set a PIN.
3. Press `Start taking times`, then hand the phone over.

On the taking screen there is a clock showing the time of day to a tenth, a keypad, and a `TAKE`
key. Put in the number and press `TAKE`. **The moment you press `TAKE` is the time**, and the
screen clears itself ready for the next one.

The last five stay on screen. `Undo the last one` takes back the most recent, and any of the five
can be removed by name — a number misread off a vest is usually noticed one or two later.

**The way out is the PIN.** Back does nothing, and the phone is asked to stay on this screen. That
is deliberate: it is handed to somebody who has never opened this app before.

**If everybody forgets the PIN**, hold `Finish` down for ten seconds and it lets you out without
one. Nothing behind that lock is worth stranding somebody at a race for. Every time is saved the
moment it is taken, so a forgotten PIN, a flat battery or a closed app costs you the screen and
nothing else.

## One time afterwards, in Podium Mobile

Cycle to the `Result` screen, choose the race, then press `Hand times`. That lists everything taken
and offers `Add one`, where the time can be typed rather than taken from the press. This is the
watch-and-clipboard case, where the moment has long passed.

## In Podium PC

`By hand: missed times and clocks` in the scoring box. Same three things: the number, the point,
and the time.

## What it needs

- **A race chosen first.** A number is only unique inside one race. An event hands 101 to somebody
  in every race it runs.
- **The point name as it is on the point.** Case and spaces at either end do not matter — `FINISH`
  and `Finish` are one point — but the spelling does: `Finish line` is a different point and a time
  typed against it scores nobody. Renaming a point carries its typed times with it, so a rename is
  safe; a near-miss is not.
- **A time after the gun.** Anything before it is ignored.

## Getting one wrong

Remove it. On the taking screen: `Undo the last one`, or `Remove` beside any of the last five.
Afterwards: `Hand times` on the results screen. Podium PC: select it and press `Remove`. That
person goes back to whatever their chip said, which may be nothing.

## Where it goes

Onto the results, marked `by hand` on the line, and up to the timing server with everything else.
For somebody who ran without a chip it is the only record that they finished, so let it send before
you pack up.

## On the website, afterwards

The apps are for the line. The website is for the evening, and it can do one thing they cannot: say
that a read is wrong.

`Events > your event > Raw data > Splits`, then click the cell for that person at that point.

- **`Use this time`** means exactly that: this is the time at this point, whatever was read there and
  whether or not anything was. One verb, rather than making you work out whether the mats saw them.
- **`No crossing here`** says they were never at that point at all. That is how a wrong read comes
  off without touching the read itself.
- **`Undo`** puts it back.

The time is typed to the millisecond — the dialog has its own seconds and milliseconds boxes, because
a mat read is stamped that finely and this is the one place it can be corrected by hand.

A crossing that was typed shows a `hand` chip on the splits screen, and who did it and when is kept
with it.

**Why it lives on `Splits` rather than under `Results`:** chip times are cleared after a window — 30
days on the server RFID Timing runs — and from that day the splits are all there is. A correction
that named a read by its record number would have nothing left to name; these name the crossing. See
[raw-data.md](raw-data.md).

## Which one to reach for

- **During the race, at a line** — the phone's `By hand` screen. It is built for a stylus and a
  stranger.
- **Right after a race, from a watch** — `Hand times` on the phone, or the scoring box in Podium PC.
- **Afterwards, when a read is wrong rather than missing** — the website's `Splits`.
