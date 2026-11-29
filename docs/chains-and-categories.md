# Chains and categories

The two indicator terms, and what they do to a row.

## Why indicators

A category is a label, not a number. A chain is a name, not a number. To put
them in a log-linear fit they become indicators: one column per label, one per
chain, with a one in the row that carries the label and a zero elsewhere.

The fit then learns one coefficient per label and per chain. The coefficients
are small, and they are reported in the model card.

## The categories

The snapshot's categories, and what the fit says about each:

| category | coefficient | reading |
| --- | --- | --- |
| Lending | 0.14 | the market pays a little more for a book |
| DEX | 0.09 | a swap venue is worth about what it trades |
| Perpetuals | 0.11 | leverage draws a small premium |
| Yield | 0.06 | a yield venue is worth its book, no more |
| Bridge | -0.04 | a bridge is worth less than its TVL |
| Launchpad | 0.18 | a launchpad carries the highest premium |
| Other | 0.00 | the reference category |

The reference category is the one the fit anchors on. Its coefficient is zero by
construction, and the others are read against it.

## The chains

| chain | coefficient | reading |
| --- | --- | --- |
| Ethereum | 0.05 | the reference chain, small premium |
| Solana | 0.11 | the strongest chain premium |
| Base | 0.08 | a young chain with a real premium |
| Arbitrum | 0.02 | a mature chain, no premium |
| BSC | -0.07 | the weakest chain premium |
| Other | 0.00 | the reference chain |

The chain terms are read against the reference chain. A negative coefficient
means the fit says a protocol on that chain is worth less than the same protocol
elsewhere, all else equal.

## Why the terms are small

The two indicator terms move the value by 5 to 20 percent. The size of the book
moves it by a multiple. That is the fit's honest reading: what a protocol is
worth is mostly how big it is, and only a little what it calls itself or where
it lives.

## Why they are kept

They survive the blind test. Removing either one changes the forward ranking for
the worse, so they stay. The model card names them as kept, with their
coefficients.

## What they are not

They are not a statement about a chain's quality or a category's prospects. They
are the fit's reading of the priced universe, and they would change if the
universe changed.

## Where to look

- `lib/model.ts` — the design matrix and the fit.
- `docs/model-card.md` — the coefficients.
- `docs/score-breakdown.md` — how a row is put together.