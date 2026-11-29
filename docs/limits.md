# Limits

What the board cannot do, and where the numbers stop being trustworthy.

## The model is fitted on a small sample

The fit is trained on the priced universe: the protocols that already have a
traded token. On the current snapshot that is 96 rows. Ninety-six rows is enough
to fit five terms, and not enough to fit fifty. The model card names the count,
so a reader can judge the fit for themselves.

## The walk-forward is short

The forward scores number 118. That is enough to report an out-of-sample miss
with a straight face, and not enough to claim the miss is stable to a decimal
place. The board prints the miss to two digits and no more.

## The odds are calibrated, not certain

The calibration error is 0.03. A stated 30% is right about 30% of the time, give
or take three points. That is a useful statement and a limited one.

## The implied value is not a price

The implied value is what the model says a protocol would be worth if it minted
today, given the terms. It is not a price, and it is not a target. A protocol
that mints at a different number is not a refutation of the model; it is a new
data point.

## The peer ratio depends on the peers

The peer ratio is the median market-cap-to-TVL of the protocol's peer set. If the
peer set is wrong, the ratio is wrong. The drawer shows the peers, so a reader
can check the set rather than the ratio.

## The farm plan is arithmetic, not advice

The plan sizes the position so a full loss is survivable, and it never pays a fee
to claim. It is not a recommendation, and it is not a forecast. It is the
mechanical sequence a position would follow, written so the arithmetic can be
checked.

## The floor is a choice

The floor is the point below which the implied value is too small to be worth a
position. It is a choice, not a law. The board shows how many rows fell below it,
so a reader can see what the choice costs.

## The board is a snapshot

The board is one build, from one snapshot, at one moment. It does not update. A
reader who wants today's board runs the build on today's snapshot.

## What would change the numbers

- A larger priced universe would tighten the coefficients.
- A longer history would lengthen the walk-forward.
- A better peer set would sharpen the peer ratio.
- A different floor would move the row count, not the ranking.

## What would not change the numbers

- A different rendering of the page.
- A different order of the columns.
- A different colour scheme.

The model is the model. The page is the page. The board keeps them separate.