# Board notes

Notes on the board's shape, its columns, and the choices behind them.

## Why the board is dense

A board that shows four rows is a poster. A board that shows a dozen is a board.
The density is deliberate: the KPI strip is one row, the controls are compact,
and the table scrolls inside its own frame, so a reader sees a dozen rows
without scrolling the page.

The density is not achieved by shrinking the type below legibility. The rows are
compact because each row carries only what the ranking needs: rank, name,
category, chains, TVL, implied value, band, odds, verdict.

## Why the band is printed

An implied value without a band is a number that pretends to be exact. The band
is the spread the fit actually produced, and it is printed beside the value so a
reader can see how much the number is worth.

A narrow band is a model that is confident. A wide band is a model that is not.
Both are honest, and the board does not hide either.

## Why the peer set is in the drawer

The peer set is the evidence for the peer ratio term. It belongs in the drawer,
where the argument is long, not on the board, where the argument is short.

The drawer shows each peer, its TVL, its market cap, and the ratio it
contributed. A reader who disagrees with the peer ratio can see the peers it was
computed from.

## Why the funnel is printed

The funnel is the shape of the universe: scanned, watchlisted, boarded, below
the floor, live. It is printed because a ranking without a denominator is
meaningless. Two hundred and nine rows out of seven hundred and fifty-eight is a
different statement from two hundred and nine rows out of two hundred and nine.

## Why the floor is marked, not hidden

Rows below the floor stay in the record, marked. Hiding them would make the
board look stronger than it is. Marking them lets a reader see how much of the
universe fell below the floor, and decide whether the floor is set right.

## Why the live set is set aside

Protocols that already have a traded token are not pre-token protocols. They are
set aside, counted, and named, so the board's scope is visible. A reader who
wants the live set can see how many there were.

## Why the sort is implied value

The board is sorted by implied value, descending, with the watchlist pinned. The
sort is the ranking. A reader who wants a different sort can use the control,
but the default is the model's own ordering.

## Why the watchlist is pinned

The watchlist is the operator's own list. Pinning it means the reader sees the
operator's picks first, then the model's ranking. The two are different
statements, and the board keeps them separate.

## Why the drawer opens on click

A row is a summary. The drawer is the argument. Opening on click keeps the board
scannable and the argument one gesture away.

## Why the page makes no network call

A page that fetches is a page that changes. The board is a record of one build,
and it should render the same way a year from now. No network call means the
record is stable.

## Why the screenshots are part of the record

The screenshots are what the board looked like when it was built. They are
written by the build, not by hand, so they cannot drift from the data.

## Why the dossier caps its text

The dossier's text is capped so the record stays readable. The cap is 65,536
bytes, and the cut is made after a whole line, so no character is split and the
cut is stable.

## Why the model card is printed

A model that does not name its dropped terms is a model that cannot be argued
with. The card names the kept terms, the dropped terms, the errors, and the
calibration, so a reader can disagree with something specific.