# Reproducing a build

The build is deterministic. This is how to run it and what to expect.

## Requirements

- Node.js 22.18 or later.
- A browser, for the screenshots.
- The sealed snapshot.

No network access is needed. No API key is needed. The build reads one file and
writes one tree.

## Running

```
MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

The build prints one line per stage: the scan, the board, the outputs. If a gate
fails it prints the reason and exits non-zero.

## What it writes

```
out/
  board.json
  zz-data.js
  dashboard/
    index.html
    app.css
    app.js
    board.json
  screenshots/
    board.jpg
    detail.jpg
    filtered.jpg
  dossier.json
```

The dashboard files are copied from the repository, so the page in the output
tree is the page in the repository.

## Checking the outputs

- `board.json` holds every scored row.
- `zz-data.js` holds the same rows as `window.RADAR`.
- `dashboard/board.json` holds the top forty as plain JSON.
- `dossier.json` holds the record: the files, the source, the screenshots.

## Determinism

Run the build twice on the same snapshot and the tree is identical, byte for
byte. There is no clock in the scoring path, no random seed, and no network
call.

The screenshots are rendered from the same document, so they are identical too.

## If a gate fails

The build names the gate and the number. A board that misses its row count, a
farm plan that misses its step count, a screenshot that misses its caps: each
one stops the build before anything is written.

## If the text cap is hit

The dossier's text is capped at 65,536 bytes. The build writes the files in
code-unit order and cuts after a whole line, so the cut is stable and no
character is split. The cut line names how many files and bytes were left out.

## Running the page

Open `dashboard/index.html` in a browser. The page loads `../zz-data.js` and
`app.js`, and renders the board. No server is needed.

## Checking the page

The page renders without errors. The KPI strip, the funnel, the controls, the
table and the drawer all compute from the document. A reader who wants to check
the layout can resize the window; the board scrolls inside its own frame.