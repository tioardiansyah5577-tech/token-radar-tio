# Verification

How a build is verified, from the snapshot to the record. The checks, the
order, and what each one catches.

## Why verify

A board that is wrong in a small way is still wrong. A board that is wrong in a
large way is usually obvious. The checks exist for the small ways: a row that
missed a field, a plan that lost a step, a capture that missed its caps, a
record that was cut in the wrong place.

## The order

Verification runs in the order the build runs, so a failure is caught at the
stage that produced it.

1. The snapshot parses.
2. The snapshot is inside its caps.
3. The board is inside its gate.
4. The data document matches the board.
5. The page renders without errors.
6. The captures are inside their caps.
7. The record is inside its text cap.

A failure at any stage stops the build. Nothing is written after a failure.

## The snapshot

The snapshot is checked before it is read. A file that is over 100 MiB, a file
with over 100,000 entries, an archive over 1 GiB, a repository over 512 MiB:
each one stops the build with the file and the number.

## The board

The board is checked against its own gate:

- between 100 and 4,000 rows.
- every row carries rank, name, category, chains, TVL, implied value, band,
  odds, base rate, peers, breakdown, farm steps, verdict.
- every farm plan holds between 3 and 12 steps.
- every step is between 20 and 600 characters.
- the board is sorted by implied value, descending, with the watchlist pinned.

A board that misses any of these stops the build.

## The data document

The data document is checked against the board:

- the row count matches.
- the top row matches.
- the fields match.

The document and the board come from the one build, so a mismatch is a bug, not
a drift.

## The page

The page is rendered in a browser and checked for errors. A page that throws is
a page that does not render, and a record that does not render is not a record.

The page is checked at 1440 by 1024, which is the capture size, and at a narrow
width, which is the reader's size.

## The captures

The captures are checked against the caps:

- at most four.
- at most 524,288 bytes each.
- at least 800 pixels on the short edge.
- at most 1,440 pixels on the long edge.
- JPEG or PNG.

A capture that misses any of these stops the build.

## The record

The record is checked against the text cap:

- the text is at most 65,536 bytes.
- the cut is after a whole line.
- the cut line names the files and bytes left out.

A record that misses the cap stops the build.

## What the checks do not catch

The checks do not catch a model that is wrong. They catch a board that is
malformed. The model is checked by the walk-forward and the blind test, and the
model card names the errors.

A board can pass every check and still be a bad board. That is why the model
card is printed, and why the errors are on the page.

## The record of the checks

The build prints one line per stage. A stage that passes prints its output. A
stage that fails prints its reason and stops.

The record of a build is the tree it wrote and the dossier it holds. A reader
who wants to check the checks reads the dossier and runs the build.

## The one rule

Every number on the board has a derivation, and every derivation is in the
record. If a number cannot be derived from the record, it does not belong on the
board.

## The second rule

A failed build writes nothing. A partial tree is never handed on.

## The third rule

The record is the deliverable. The page is the argument. The board is the
ranking. Keep the three in step, and the build is done.