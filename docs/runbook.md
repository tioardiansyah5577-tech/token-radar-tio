# Runbook

A step-by-step runbook for a build, written so an operator who has never run it
can follow it and so an operator who has run it a hundred times can check their
own steps against it.

## Step 0 — the snapshot

The snapshot is the sealed input. It is one JSON document with three keys:
`protocols`, `watchlist`, `priced`.

Before anything else, confirm the snapshot parses and holds what it should:

- `protocols` is an array.
- `watchlist` is an array of slugs.
- `priced` is an array of priced protocols.

A snapshot that does not parse stops the build at step 1. A snapshot that parses
but holds the wrong shape stops it at step 2.

## Step 1 — the parse

`parseSnapshotDoc` reads the document and checks it against the caps:

- each file at most 100 MiB.
- at most 100,000 entries per file.
- the archive at most 1 GiB.
- the repository at most 512 MiB.

A snapshot that misses a cap stops the build with the file and the number.

## Step 2 — the probe

The probe scores the board with the full candidate set. It is called the probe
because its job is to find out which terms survive, not to produce the board.

The probe returns the kept terms. The board is not written from the probe.

## Step 3 — the board

The board is scored with the kept set. The dropped terms are zeroed in the
record and named in the model card.

The board is then checked against its gate:

- between 100 and 4,000 rows.
- every row carries every field.
- every farm plan holds between 3 and 12 steps.
- every step is between 20 and 600 characters.
- the board is sorted by implied value, descending, with the watchlist pinned.

A board that misses its gate stops the build. Nothing is written.

## Step 4 — the data document

`zz-data.js` is written from the board. It assigns `window.RADAR` to the
document the page renders.

`dashboard/board.json` is written from the same board: the top forty rows, in
plain JSON, small enough that the dossier shows it whole.

Both come from the one board, so they cannot drift.

## Step 5 — the page

The dashboard files are copied into the output tree. The page in the output tree
is the page in the repository, byte for byte.

## Step 6 — the screenshots

Three captures are rendered from the page:

- the board.
- a row's drawer.
- a filtered view.

They are rendered at 1440 by 1024, which is inside the caps, and written as
JPEG. A capture that misses its caps stops the build.

## Step 7 — the dossier

The dossier is built from the output tree. It holds:

- the dashboard files, each named with its size.
- the source of the text files, in fenced blocks.
- the screenshots, as base64.
- a cut line where the text cap is reached.

The text cap is 65,536 bytes. The cut is made after a whole line.

## Step 8 — the record

`dossier.json` is written. The build prints one line naming the scan, the board,
and the outputs.

## Checking the run

After the build, check:

- the tree holds `board.json`, `zz-data.js`, `dashboard/`, `screenshots/`,
  `dossier.json`.
- the row count is inside the gate.
- the dossier's text is under the cap.
- the screenshots are inside the caps.

## When a step fails

Every step names its failure. The usual causes and their fixes:

| failure | cause | fix |
| --- | --- | --- |
| parse | the snapshot is not JSON | re-export the snapshot |
| caps | a file is over a cap | split the file, or drop the field |
| gate | the board missed its contract | fix the board, not the gate |
| text cap | the record is over the cap | shorten the file the cut hides |
| image caps | a capture is over a cap | re-render at a smaller viewport |
| image format | a capture is not JPEG or PNG | re-encode |

## The one rule

Every number on the board has a derivation, and every derivation is in the
record. If a number cannot be derived from the record, it does not belong on the
board.

## The other rule

A failed build writes nothing. A partial tree is never handed on.

## The last rule

The record is the deliverable. The page is the argument. The board is the
ranking. Keep the three in step, and the build is done.