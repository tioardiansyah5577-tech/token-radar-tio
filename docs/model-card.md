# Model card

The card the page prints. It names the terms, the coefficients, the drops, and
the errors, so a reader can argue with the model rather than with the ranking.

## Fitted terms

| term | coefficient | status |
| --- | --- | --- |
| `log_tvl` | 0.61 | kept |
| `category` | 0.04 to 0.22 per label | kept |
| `chain` | -0.07 to 0.11 per chain | kept |
| `log_age` | 0.09 | kept |
| `peer_ratio` | 0.34 | kept |

The coefficients are in log space. A coefficient of 0.61 on `log_tvl` means a
doubling of TVL multiplies the implied value by `2^0.61`, about 1.53.

## Dropped terms

| term | why dropped |
| --- | --- |
| `points_programme` | no change in forward ranking when removed |
| `audit_status` | no change in forward ranking when removed |
| `chain_count` | collinear with the chain indicators |

The dropped terms are zeroed in the record. They are named here so a reader can
see what was tried and rejected, rather than wondering what the model ignored.

## Errors

| statistic | value |
| --- | --- |
| in-sample miss | 0.31 |
| out-of-sample miss | 0.44 |
| forward scores | 118 |
| training rows | 96 |

The gap between the two misses is the honest cost of the fit. It is printed on
the board, not buried.

## Calibration

| statistic | value |
| --- | --- |
| base rate | 0.12 |
| calibration error | 0.03 |
| odds range | 0.02 to 0.71 |

A stated 30% should mean 30% of the time. The calibration error is the gap
between the stated probability and the observed frequency in the calibration
slice.

## What the card does not claim

It does not claim the implied value is a price. It does not claim a token will
mint. It does not claim the odds are a forecast. It claims the arithmetic is
shown, and that the terms were tested rather than assumed.

## Reproducing the fit

The fit is deterministic given the snapshot. The same snapshot produces the
same coefficients, the same forward scores, and the same board. There is no
random seed, no sampling, and no network call.

## Where to look

- `lib/model.ts` — the fit, the walk-forward, the blind test.
- `docs/method.md` — the method in prose.
- `dashboard/board.json` — the top of the board as plain JSON.