# FAQ

The questions the board gets asked, answered.

## Is the implied value a price target?

No. It is what the model says a protocol would be worth if it minted today, given
the terms. A protocol that mints elsewhere is a new data point, not a refutation.

## Why is the band so wide?

Because the fit's residuals are wide. The band is the fitted value times
`exp(±MAD)`, and `MAD` is 0.44 on the current snapshot. A wide band is an honest
statement that the model does not know the value to a factor of 1.5.

## Why does the board show rows below the floor?

Because hiding them would make the board look stronger than it is. The floor is a
choice, and the board shows what the choice costs.

## Why are live tokens set aside?

Because the board is about pre-token protocols. A protocol with a traded token is
not pre-token. The live set is counted and named, so the scope is visible.

## How are the odds computed?

A base rate, shifted by four signals: age, TVL, a points programme, and peer
minting. The shift is fitted on the priced universe and calibrated, so a stated
30% is right about 30% of the time.

## What is the calibration error?

The gap between a stated probability and the observed frequency in the
calibration slice. On the current snapshot it is 0.03.

## Why is the peer ratio in the drawer?

Because it is evidence, not a headline. The drawer shows the peers, their TVL,
their market caps, and the ratio each contributed.

## What is the blind test?

Removing each term in turn and re-scoring the forward rows. A term that does not
change the ranking was not load-bearing. A term that changes it for the worse was
load-bearing in the wrong direction and is dropped.

## Why does the model card name dropped terms?

Because a model that does not name what it rejected cannot be argued with. The
card names the kept terms, the dropped terms, the errors and the calibration.

## Is the build deterministic?

Yes. The same snapshot produces the same board, the same dossier and the same
screenshots, byte for byte. No clock, no seed, no network call in the scoring
path.

## Does the page make network calls?

No. It renders one document and stops. The record is stable because the page is.

## Why is the board dense?

Because a board that shows four rows is a poster. The KPI strip is one row, the
controls are compact, and the table scrolls inside its own frame.

## Why are the screenshots part of the record?

Because they are what the board looked like when it was built. They are written
by the build, not by hand, so they cannot drift.

## What is the dossier for?

It is the record a reader checks. It holds the dashboard files, the source of the
text files, and the screenshots, with a cut line where the text cap is reached.

## Why is the text capped?

So the record stays readable. The cap is 65,536 bytes and the cut is made after a
whole line, so no character is split.

## What if I disagree with a row?

Open it. The drawer shows the breakdown, the peers, the verdict and the plan. The
coefficients are in the model card and in `lib/model.ts`.

## What if I disagree with the model?

The card names the terms and the errors. Argue with the term, not the ranking.
That is what the card is for.

## What would change the numbers?

A larger priced universe, a longer history, a better peer set, a different floor.
The first three change the fit; the last changes the row count, not the ranking.

## What would not change the numbers?

A different rendering, a different column order, a different colour scheme. The
model is the model and the page is the page.

## Is this advice?

No. It is a ranking with its arithmetic shown. A reader who wants advice should
read the arithmetic and decide for themselves.

## Where do I start?

`docs/method.md` for the method, `docs/model-card.md` for the terms, and
`dashboard/board.json` for the top of the board.