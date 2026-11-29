# Glossary

The terms the board uses, and what they mean here.

**band** — the spread around the implied value, the fitted value times
`exp(±MAD)`. Not a confidence interval; the spread the fit produced.

**base rate** — the share of the priced universe that minted within the horizon.
The number the odds start from.

**below the floor** — a row whose implied value is under the floor. Kept in the
record, marked on the board.

**blind test** — the check that removes each term in turn and re-scores the
forward rows. A term that does not change the ranking was not load-bearing.

**board** — the scored rows, ranked by implied value, with the watchlist pinned.

**calibration error** — the gap between a stated probability and the observed
frequency in the calibration slice.

**category** — the protocol's own label. One of the fit's terms.

**chain** — the chain the protocol calls home. One of the fit's terms.

**coefficient** — a fitted number in log space. A coefficient of 0.61 on
`log_tvl` means a doubling of TVL multiplies the implied value by about 1.53.

**dossier** — the record: the dashboard files, the source, the screenshots.

**farm plan** — the seven-step plan in the verdict column, each step with its
duration and cost.

**floor** — the implied value below which a row is not worth a position.

**forward score** — a score on a token that started trading after the cut. The
walk-forward's validation set.

**implied value** — what the model says a protocol would be worth if it minted
today, given the terms.

**in-sample miss** — the median absolute log-error of the fit on its own
training rows.

**live set** — the protocols that already have a traded token. Set aside,
counted, named.

**MAD** — the median absolute residual of the fit. The band's unit.

**odds** — the probability that a token exists and is traded within the horizon.

**out-of-sample miss** — the median absolute log-error of the forward scores.

**peer ratio** — the median market-cap-to-TVL of the protocol's peer set.

**priced universe** — the protocols with a traded token. The fit's training set.

**rank** — the row's position on the board.

**snapshot** — the sealed input document.

**term** — a candidate column in the design matrix. Kept or dropped by the blind
test.

**TVL** — total value locked, in dollars.

**verdict** — the one-line summary of the farm plan.

**walk-forward** — the validation: fit on what came before, score what came
after.

**watchlist** — the operator's own list, pinned to the top of the board.