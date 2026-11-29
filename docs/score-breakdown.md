# Score breakdown

How a row's implied value is put together, term by term, so a reader can take a
row apart and see which term moved it.

## The arithmetic

The fit is log-linear. For a row:

```
log(value) = b0 + b1*log_tvl + b2*log_age + b3*peer_ratio
             + sum(category terms) + sum(chain terms)
value = exp(log(value))
```

The coefficients are the ones in the model card. The category and chain terms
are indicators: one per label, one per chain, zero elsewhere.

## Reading a row

Take a row with:

- TVL of 300 million dollars.
- age of 900 days.
- peer ratio of 1.8.
- category `Lending`.
- chain `Ethereum`.

The contributions are:

| term | value | contribution |
| --- | --- | --- |
| intercept | — | 2.10 |
| log_tvl | 19.52 | 11.91 |
| log_age | 6.80 | 0.61 |
| peer_ratio | 1.80 | 0.61 |
| category | Lending | 0.14 |
| chain | Ethereum | 0.05 |
| total | — | 15.42 |

`exp(15.42)` is the implied value, about 4.96 billion dollars. The band is that
times `exp(±0.44)`, so roughly 3.2 to 7.7 billion.

## Why the intercept is large

The intercept is the fitted value for a protocol with TVL of one dollar, age of
one day, no peers, and no category or chain. It is not a meaningful number on
its own. It is the anchor the terms move from.

## Why log TVL dominates

A protocol's size is the strongest single predictor of what it would be worth.
The coefficient of 0.61 means a doubling of TVL multiplies the value by about
1.53. A tenfold increase multiplies it by about 4.1.

## Why age matters less

Age is a weaker term. A protocol that has existed for two years is not four
times as valuable as one that has existed for six months. The coefficient of
0.09 means a doubling of age multiplies the value by about 1.06.

## Why the peer ratio matters

The peer ratio is the median market-cap-to-TVL of the protocol's peers. A
protocol whose peers trade at 1.8 times their TVL is in a cohort the market
prices richly. The coefficient of 0.34 means a peer ratio of 1.8, against a
median of 1.0, multiplies the value by about 1.24.

## Why category and chain are small

They are not nothing, but they are not the story. A category term of 0.14
multiplies the value by about 1.15. A chain term of 0.05 multiplies it by about
1.05. They sharpen the estimate; they do not drive it.

## The band

The band is the fitted value times `exp(±MAD)`, with `MAD` the median absolute
residual of the fit. On the current snapshot `MAD` is 0.44, so the band is
roughly a factor of 1.55 either way.

A narrow band is a model that is confident. A wide band is a model that is not.
The board prints the band beside the value and does not hide either case.

## The verdict

The verdict is the plan's summary. It names the horizon, the capital, and the
one risk that matters. It is not a prediction; it is the plan in one line.

## Checking a row

A reader who wants to check a row opens it. The drawer shows the breakdown, the
peers, the verdict and the plan. Every number in the breakdown is in the model
card, and every coefficient is in `lib/model.ts`.