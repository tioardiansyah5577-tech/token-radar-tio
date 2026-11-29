# Method

How the board is built, in the order the build does it. Every number on the
page is recomputable from the snapshot and this document.

## 1. The snapshot

The build reads one sealed document. It holds:

- `protocols`: every protocol in the pre-token universe, with its slug, name,
  category, chains, TVL, the date it first appeared, whether a token exists, and
  its peer set.
- `watchlist`: the slugs the operator flagged for the board.
- `priced`: the protocols that already have a traded token, with the market cap
  the token carries and the date it started trading.

Nothing else is read. The build makes no network call, so the board is a
function of the snapshot alone.

## 2. The candidate terms

The fit is a log-linear regression. The target is the log market
capitalisation of a priced protocol. The candidates are:

| term | meaning |
| --- | --- |
| `log_tvl` | log of the protocol's total value locked |
| `category` | one indicator per category label |
| `chain` | one indicator per home chain |
| `log_age` | log of the days since the protocol's first block |
| `peer_ratio` | median market-cap-to-TVL of the protocol's peer set |

Each candidate is a column in a design matrix. The build does not assume all of
them belong. It fits with all of them, then fits again with each one removed in
turn, and compares the two fits on a held-out slice.

## 3. The fit

The fit is ordinary least squares on the log target. With `X` the design matrix
and `y` the log target:

```
beta = (X'X)^-1 X'y
```

The coefficients are reported in the model card. The fitted value for a row is
`exp(X beta)`, and the band around it is the fitted value times `exp(±k·MAD)`,
where `MAD` is the median absolute residual of the fit and `k` is one. The band
is not a confidence interval in the textbook sense; it is the spread the fit
actually produced, and it is labelled as such on the page.

## 4. Walk-forward

A single split is easy to overfit. The validation is walk-forward:

1. Order the priced universe by the date each token started trading.
2. For each cut, fit on the tokens trading before the cut.
3. Score the tokens that started trading after the cut and before the next one.
4. Collect the forward scores.

The reported out-of-sample miss is the median absolute log-error of the forward
scores. The in-sample miss is the same statistic over the fit's own training
rows. Both are printed, side by side, so the gap between them is visible.

A model that memorised its training rows has a small in-sample miss and a large
out-of-sample miss. A model that learned something has both small, and close
together.

## 5. The blind test

The blind test is a decision, not a statistic. For each candidate term:

1. Remove the term.
2. Re-fit on the same training rows.
3. Re-score the forward rows.
4. Compare the ranking of the forward rows with the full model's ranking.

If the ranking does not change, the term was not load-bearing. If it changes for
the worse, the term was load-bearing in the wrong direction. If it changes for
the better, the term was a net negative and is dropped.

The record names the kept terms and the dropped terms. The board is then scored
with the kept set only, and the dropped terms are zeroed in the model card.

## 6. Token odds

The odds are a base rate plus an adjustment. The base rate is the share of the
priced universe that minted within the horizon. The adjustment is a logistic
shift over the protocol's own signals:

- age, in log days.
- TVL, in log dollars.
- whether the protocol has published a points programme.
- whether its peers have minted.

The shift is calibrated on the priced universe, so that a stated probability of
`p` corresponds to a frequency of `p` in the calibration slice. The board
prints the calibration error beside the odds, and the base rate beside that, so
the movement from base rate to odds is visible.

## 7. The farm plan

For each protocol the board writes a plan. The plan is a sequence of steps, each
with a duration and a cost:

1. Create a dedicated farm wallet, funded with only the capital to be committed.
2. Make the engagement move the protocol actually rewards, once.
3. Repeat one qualifying action each week, so the activity lands in several
   checkpoints.
4. Hold, doing nothing, for the protocol's age span.
5. Stay in through the likely launch window, sized so a full loss is survivable.
6. Claim only through the protocol's own rewards page, never paying a fee.
7. Log every wallet, date and hash.

The cost of each step is written in dollars, and the capital at risk is written
beside the horizon. The plan is arithmetic, not advice.

## 8. The board

The board is the scored rows, sorted by implied value descending, with the
watchlist pinned to the top. Each row carries:

- rank, name, category, chains.
- TVL, and its seven-day change.
- implied value, with its band.
- token odds, with the base rate and the calibration error.
- the peer set, with each peer's ratio.
- the farm verdict, with its plan.

Rows below the floor are kept in the record but marked, so the board's shape is
visible: how many protocols were scanned, how many were watchlisted, how many
made the board, how many fell below the floor, and how many live tokens were set
aside.

## 9. The page

The page renders the board document. It does not fetch anything. It computes
the KPI strip, the funnel, the filters and the drawer from the document alone.

The layout is dense on purpose. The KPI strip is one row. The board starts high
on the page, and the table scrolls inside its own frame, so a reader sees a
dozen rows without scrolling the page. The drawer holds the long argument: the
score breakdown, the peer set, the verdict, the plan, the model card.

## 10. The dossier

The dossier is the record a judge reads. It holds:

- the dashboard files, each named with its size.
- the source of the text files, in fenced blocks.
- the screenshots, as base64 JPEG or PNG.
- a cut line where the text cap is reached.

The text cap is 65,536 bytes. The build writes the files in code-unit order, so
the order is stable, and the cut is made after a whole line, so no character is
split.

## 11. Why this shape

The board is built to be checkable. Every number has a derivation, every term
has a test, and the model card names what was dropped. A reader who disagrees
with the ranking can find the term they disagree with and argue with it
directly, rather than with the ranking as a whole.

That is the whole method. The rest is arithmetic.