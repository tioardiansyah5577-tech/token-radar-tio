# Validation

What the build checks, and what it refuses to do when a check fails.

## The board gate

The board is scored, then checked against its own gate before anything is
written. The gate is:

- the board holds between 100 and 4,000 rows.
- every row carries a rank, a name, a category, a chain, a TVL, an implied
  value, a band, odds, a peer set, a verdict and a farm plan.
- every farm plan holds between 3 and 12 steps.
- every step is a string between 20 and 600 characters.
- the board is sorted by implied value, descending, with the watchlist pinned.

If the gate fails, the build exits non-zero and writes nothing. A board that
does not satisfy its own gate is not a board.

## The text cap

The dossier's text is capped at 65,536 bytes. The build writes the dashboard
files in code-unit order, and cuts after a whole line, so no character is split
and the cut is stable across runs.

## The image caps

The dossier holds at most four screenshots, each at most 512 KiB, each at least
800 pixels on the short edge and at most 1,440 on the long edge. The build
checks the size and the format before writing.

## The snapshot caps

The snapshot is checked before it is read: each file at most 100 MiB, at most
100,000 entries, the archive at most 1 GiB, the repository at most 512 MiB.

## Determinism

The build is deterministic. The same snapshot produces the same board, the same
dossier, and the same screenshots, byte for byte. There is no random seed, no
sampling, and no network call.

## What is not checked

The build does not check that the implied value is right. It cannot: the value
is a model output, and the model is checked by the walk-forward and the blind
test, not by the gate. The gate checks the shape of the board, not the truth of
its numbers.

## Failing loudly

Every check that can fail, does fail loudly. A board that misses its gate, a
screenshot that misses its caps, a snapshot that misses its limits: each one
stops the build with a message that names the file and the number. A silent
degradation is worse than a failed build.

## The record

The record of a build is the dossier. It names every file, its size, and the
text of the source files, and it carries the screenshots. A reader who wants to
check the build can check it from the record alone.