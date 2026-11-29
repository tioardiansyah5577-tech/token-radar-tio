# Operations

Running the build day to day: what to check, what to do when a check fails, and
how the outputs are verified before they are handed on.

## Before a build

1. Confirm the snapshot is present and readable.
2. Confirm the output directory is empty, or holds a previous build you are
   willing to overwrite.
3. Confirm Node.js is on the PATH and reports 22.18 or later.
4. Confirm a browser is installed, for the screenshots.

The build checks all four itself. The list is here so a failure is expected
rather than surprising.

## The build

```
MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

The build prints one line per stage. A stage that fails prints the reason and
stops. Nothing is written after a failure, so a partial tree is never left
behind.

## After a build

Check the tree:

- `board.json` exists and parses.
- `zz-data.js` exists and assigns `window.RADAR`.
- `dashboard/` holds `index.html`, `app.css`, `app.js`, `board.json`.
- `screenshots/` holds three JPEGs.
- `dossier.json` exists and parses.

Check the numbers:

- the row count is inside the gate.
- every farm plan holds between three and twelve steps.
- every step is between twenty and six hundred characters.
- the board is sorted by implied value, descending.

Check the record:

- the dossier's text is under the cap.
- the screenshots are inside the size caps.
- the cut line, if present, names the files and bytes left out.

## When a gate fails

The build names the gate and the number. The usual causes:

- **row count** — the snapshot's universe changed, or the floor moved.
- **farm steps** — a plan was edited and lost a step.
- **step length** — a step was shortened below twenty characters, or grew past
  six hundred.
- **sort** — a row was added without a rank.

Fix the cause, not the gate. The gate is the board's own contract.

## When the text cap is hit

The dossier's text is capped at 65,536 bytes. The build writes the dashboard
files in code-unit order and cuts after a whole line. The cut line names how
many files and bytes were left out.

If the cut hides something a reader needs, the fix is to shorten the file, not
to raise the cap. The cap is the record's contract.

## When a screenshot misses its caps

The build checks the count, the bytes, and the edges. A screenshot that is too
large is re-encoded. A screenshot that is too small is re-rendered at a larger
viewport. A screenshot that is the wrong format is re-encoded.

The build does not ship a screenshot that misses its caps.

## Verifying the page

Open `dashboard/index.html` in a browser. The page renders the board from
`../zz-data.js`. Check:

- the KPI strip shows the scan, the watchlist, the board, the miss, the base
  rate, the live count.
- the funnel shows scanned, watchlisted, boarded, below the floor, live.
- the controls filter, search and sort.
- the table scrolls inside its own frame.
- the drawer opens on a row and shows the breakdown, the peers, the verdict and
  the plan.

A page that renders without errors is a page that matches the record.

## Handing on

The record is the dossier. Hand on the dossier and the tree it describes. A
reader who wants to check the build reads the dossier, opens the page, and reads
the source files in the text.

## The one rule

Every number on the board has a derivation, and every derivation is in the
record. If a number cannot be derived from the record, it does not belong on the
board.