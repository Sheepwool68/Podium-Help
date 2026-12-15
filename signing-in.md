# Signing in, and getting back in

The account is how the server knows which boxes are yours, which events are yours, and whose money a
card payment goes to. One sign-in covers all three apps: the same user and password you type on the
website is what Podium PC and Podium Mobile use to reach the server.

## Where to sign in

`podium.rfidtiming.com`, which opens the sign-in page if you are not already in. Podium PC signs in
on its own `Scoring` tab, and Podium Mobile under its server settings — see
[podium-pc.md](podium-pc.md) and [podium-mobile.md](podium-mobile.md) for where those boxes are.

**It is a user name, not an email address.** The address is where a reset link is sent; the user name
is what you sign in with. They are often different, and on an account somebody else set up they
usually are.

## "It will not take my password"

**A wrong user name and a wrong password are refused identically**, and that is deliberate — a form
that answers "no such account" is a form that lists the clubs to anybody who tries names at it. The
refusal does not say which half is wrong, so checking the user name is as worthwhile as checking the
password.

**You are not locked out, and there is nothing to wait out.** There is no lockout and no attempt
counter. Every refusal pauses for half a second, which makes guessing over a network tedious and
costs a typo nothing; a tenth attempt is treated exactly like the first.

**Three things refuse a sign-in that look the same from the outside**, and only the first is about
what you typed:

1. The user name or the password is wrong.
2. **The club registered and has not paid.** See below — this is the common one for a new club.
3. The account has been switched off at this end, which only RFID Timing can do or undo.

## A new club that cannot get in at all

**Registering does not create a working login. Paying does.** A club that filled in the form, chose a
user name and a password, and has been refused ever since is almost always here.

Registering writes down what was typed and posts a link to the address. Following that link is what
creates the account, and the account **cannot sign in until the money arrives** — the licence
payment is the gate, and an account that worked before it would make the gate decorative. When the
invoice is paid the server lets the account in by itself, within seconds, with nothing to press.

**A free trial is the other way in**, and it works differently: a trial link activates the account on
the spot, so a club on a trial signs in straight away. Trials are screened by hand before a link is
sent, so asking for one is not the same as getting one.

**And an unpaid account cannot reset its password either.** The reset only finds accounts that are
switched on, so a club in this state gets "a link is on its way" and no mail, for ever, however many
times they ask. If a new club is stuck, the thing to check is the payment, not the password.

## Forgotten the password

On the sign-in page, follow the reset link, type **the address on the account**, and press
`Send me a link`.

**The page always says a link is on its way.** It says that whether or not there is an account at
that address, for the same reason the sign-in refusal is vague. It is not a lie — something has been
sent, if there was anywhere to send it — but it does mean **the page cannot confirm that your
address is the right one.** If no mail arrives, the likeliest answer is that the account is under a
different address.

The link in the mail:

- **lasts an hour** from when it was asked for, and
- **works once.** Following it twice, or after the hour, gives "That link has been used or has
  expired" and nothing more. Spent, expired and never-existed are one answer on purpose: telling
  them apart tells somebody holding a stolen link which ones are worth trying.

**Asking again kills the earlier link.** Only the newest mail works, which is what makes it safe to
ask again the moment you realise the first one went to an old address.

**Five asks an hour, then the rest are ignored** — silently, with the same "a link is on its way".
Somebody clicking twice is normal; somebody generating fifty is either confused or using the form to
post mail at a stranger, and the person on the other end of that is a customer.

The new password must be **at least ten characters.** That is not ceremony: this account can start
and stop readers and move your club's money.

## If the reset mail does not arrive

Check the spam folder, then read this in order.

1. **The address has to be the one on the account.** The page cannot tell you it is not.
2. **The account has to be switched on** — see the new-club section above.
3. **The server has to be able to send mail at all.** If this server's mail account is not set up, or
   its credentials are being refused, **nothing is sent and the page still says a link is on its
   way.** There is no way to tell that from the outside.

That third case is visible to RFID Timing and nowhere else: the server writes
`A password reset for <name> could NOT be sent. They are waiting for mail that is not coming.` into
its log, which is the line somebody can check while you are on the phone. So if you are confident
about the address and nothing has come, it is worth asking rather than asking for a fourth link. See
[ask-for-help.md](ask-for-help.md).

## Signing out

`Sign out` on the website. Podium PC and Podium Mobile hold their own sign-in separately, so signing
out of the website does not sign out the PC at the finish line, and it does not stop a box sending.

## Who has an account

**One login per club, not one per helper.** There is no second user, no role below the club's own,
and nothing a club can do to give somebody at the desk a login of their own. Everyone who signs in
signs in as the club.

That is why the ten-character floor matters, and why it is worth knowing that whoever reads the
address on the account can take the account.

**A helper does not need one to take times.** Podium Mobile has a `By hand` mode with a PIN that
hands the phone over without handing over anything else — see
[add-a-time-by-hand.md](add-a-time-by-hand.md).

## An entrant is not an account

Somebody who entered a race has no login and never gets one: they handed over their details to enter
a race, not to join anything. They find their own entry with their **reference and their surname** on
`/my-entry`, and nothing on this page applies to them. See [online-entry.md](online-entry.md).
