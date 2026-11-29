# Token odds

The odds column is a probability, and the probability is built from a base rate
plus an adjustment. This is the whole of it.

## The base rate

The base rate is the share of the priced universe that minted a token within the
horizon. It is computed once, over the priced protocols, and it is the number
the odds start from. On the current snapshot it is 0.12: about one priced
protocol in eight minted within the horizon.

The base rate is printed beside the odds on the board, so a reader can see how
far the signals moved the number.

## The signals

Four signals adjust the base rate:

- **age**, in log days. Older protocols have had more time to mint, and are
  more likely to have done so.
- **TVL**, in log dollars. Larger protocols are more likely to be worth minting
  for.
- **points programme**, whether the protocol has published one. A points
  programme is a promise, and promises are followed by tokens often enough to
  move the odds.
- **peer minting**, whether the protocol's peers have minted. A protocol whose
  peers have minted is in a cohort that mints.

Each signal is a coefficient in a logistic shift. The shift is fitted on the
priced universe, so the adjustment is not a guess.

## The calibration

A stated probability of `p` should mean `p` of the time. The calibration error
is the gap between the stated probability and the observed frequency in the
calibration slice. On the current snapshot it is 0.03.

The calibration error is printed beside the odds. A model that cannot calibrate
is a model whose odds are decoration, and the board says so.

## The range

The odds range from 0.02 to 0.71 on the current snapshot. The low end is a
protocol that has not minted and whose signals are weak. The high end is a
protocol whose peers have minted and whose signals are strong.

The range is not a claim. It is the spread the fitted shift produced.

## What the odds are not

They are not a forecast of a price. They are not a recommendation. They are a
probability, built from a base rate and four signals, with the calibration
error printed beside them.

## Reproducing the odds

The odds are deterministic given the snapshot. The same snapshot produces the
same base rate, the same coefficients, and the same odds. There is no sampling
and no network call.

## Where to look

- `lib/model.ts` — the fit and the calibration.
- `docs/method.md` — the method in prose.
- `dashboard/board.json` — the top of the board, with the odds.