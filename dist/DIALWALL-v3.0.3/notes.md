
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

