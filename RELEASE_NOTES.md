# DIALWALL release notes

> Global Graffiti: a brick wall every caller can spray a line on
>
> First written by Richard Iglar for DialSoft (versions 1.0 to 2.6, 1995 to
> 2000). Version 3 by Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALWALL\DIALWALL.RLN.

## v3.0.3 (2026-12-26) The whole wall is back after a restart

> After a restart of the BBS only the oldest spray was on the wall. Now all of them are.

Fixed
- When the BBS started, DIALWALL read only **one** spray from its file. The
  wall looked almost empty, and the counts of new sprays were too low. 3.0.1
  and 3.0.2 have this fault.
- **The sprays were not lost.** They stayed in `DIALWALL\DIALWALL.DAT`, and come
  back the first time the BBS starts with 3.0.3. Two things are really gone:
  sprays that were deleted, and a wall that was cleaned as a whole.
- Your limits for the number and age of sprays apply to the ones that come back
  too, so the oldest may be washed off soon after the start.

For the curious: the file was read with `dfaAcqNX()`, which stops at the first
record with a different key (v10 Server Developer's Guide, "Database Acquire
Routines"). Every spray has a key of its own. The tests now stop there as well.

Tested on a simulated BBS. Not run on a real board yet.

Nothing else has changed. Your settings and data stay as they are.

## v3.0.2 (2026-12-26) NEXT and BACK no longer lock the settings pages

> Turning from one settings page to the next no longer locks up the line

Fixed
- Choosing **NEXT** or **BACK** in the Exit field of a settings page locked up
  the Sysop's line until it was hung up. 3.0.1 has this
  fault. The page now closes the way SAVE does, is saved, and the other page
  opens.
- If the line drops while a settings page is open, nothing on that page is
  saved. Before, a page that was only half filled in could be.

Nothing else has changed. Your settings and data stay as they are.

## v3.0.1 (2026-12-25) Global Graffiti is back, for MBBS v10

> The wall callers have sprayed on since 1995, rebuilt for The Major BBS v10. No activation code any more.

For callers
- Pick one of **eight cans of paint** for each spray, or let the wall surprise you.
- Sprays can be up to 120 characters long (140 if the sysop allows it) and go on over several rows of bricks.
- **RIP callers get a drawn wall**, with buttons to click. Callers without ANSI get the wall in plain text.
- Scrub off your own last spray.
- `WALL` works from anywhere on the BBS, as before: `WALL NEW`, `WALL ALL`, `WALL READ 12`, `WALL SPRAY your text`. Afterward you are back where you were.
- Every refusal says why, and what you can do instead.

For the sysop
- **Two settings pages on the BBS** (choice F). Changes work at once.
- See who sprayed what and delete right there. Look after the wall with a key of its own.
- Eight wall colors; the paints are fitted so they stay readable. New at logon: ask, tell, show, or nothing.
- New limits: longest spray, days a spray stays, and how strict the bad language check is.
- **Takes over your 2.6 wall** on the first start: sprays, names, dates, numbers, and who did not want to be asked at logon. The old file is not changed.
- The optional web page has a new template, and names are never on it. It is off until you turn it on.
- Text variables for your menus: `WALLCMD`, `WALLCNT`, `WALLNEW` and `WALLLAST`.

Fixed since 2.6
- A spray with a percent sign in it could stop the BBS.
- Cleaning the wall also erased what every caller had chosen.
- Sprays marked for deletion could stay on the wall.
- Numbers ended at 9999.
- Callers' text went into the web page unprotected, so it could hold HTML and scripts.
- The wall was copied to a `dial.log` file at every start.

Good to know
- The page has a new name in the Menu Tree: point your old Global Graffiti page to **DIALWALL Global Graffiti**.
- Tested on a simulated BBS, in ANSI, plain text and RIP. It has not run on a real board yet.
