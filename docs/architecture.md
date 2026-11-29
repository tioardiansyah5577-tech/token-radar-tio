# Architecture

The build is one entry point and one library. This is what each part does, and
why the split is where it is.

## main.ts

The entry point. It:

1. reads the snapshot path from `--input`, or defaults to `/input`.
2. parses the snapshot into a document.
3. runs the probe: scores the board with the full candidate set.
4. reads the kept terms from the probe.
5. scores the board again with the kept set.
6. checks the board against its gate.
7. writes `board.json`, `zz-data.js`, and the dashboard slice.
8. copies the dashboard and the screenshots into the output tree.
9. builds the dossier.

The entry point holds no scoring logic. It is a pipeline: read, score, check,
write, record.

## lib/model.ts

The library. It holds:

- `parseSnapshotDoc` — the snapshot parser, with the caps checked.
- `buildBoard` — the fit, the walk-forward, the blind test, the odds, the plan.
- `radarDoc` — the document the page renders.
- `dataPayload` — the `window.RADAR` assignment.
- `boardFault` — the gate.
- `farmPlan` — the seven-step plan.
- `moneyShort`, `oddsShort` — the formatters.

The library is pure: no filesystem, no network, no clock. Given the same
document it returns the same board.

## vendor/makefun-board.ts

The dossier builder. It walks the output tree, reads the dashboard files, reads
the screenshots, and writes the record. It enforces the caps: the text cap, the
image count, the image bytes, the file count.

It is vendored, not imported from a package, so the build has no dependency on
a registry and no version drift.

## dashboard/

The page. `index.html` is the shell, `app.css` the styles, `app.js` the
renderer. The renderer binds to `window.RADAR` and computes everything from it:
the KPI strip, the funnel, the filters, the table, the drawer.

The page makes no network call. It renders one document and stops.

## screenshots/

Three captures: the board, a row's drawer, and a filtered view. They are
written by the build, not by hand, so they always match the board.

## Why this split

The split is the one that keeps the scoring testable. The library is pure, so
the fit can be tested without a filesystem. The entry point is a pipeline, so
the outputs can be checked without a browser. The page is a renderer, so the
layout can change without touching the model.

A reader who wants to check the model reads the library. A reader who wants to
check the outputs reads the entry point. A reader who wants to check the page
opens the page.

## The data document

`zz-data.js` is the board as `window.RADAR`. It is written by the build from the
same board the page renders, so the page and the record cannot disagree.

`dashboard/board.json` is a short slice of the same rows, in plain JSON, small
enough that the dossier shows it whole. It is the readable index into the full
document.

## Failure modes

Every stage fails loudly. A snapshot that misses its caps stops the build. A
board that misses its gate stops the build. A screenshot that misses its caps
stops the build. The build never writes a partial output tree and calls it a
success.

## Reproducing a build

```
node main.ts --input <snapshot.json>
```

with `MAKEFUN_OUTPUT_DIR` set to the output directory. The build is
deterministic, so the same snapshot produces the same tree.