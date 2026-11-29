# Data format

The snapshot, the board document, and the dossier. What each field means and
where it comes from.

## The snapshot

The snapshot is the sealed input. It holds three top-level keys.

### `protocols`

An array of every protocol in the pre-token universe. Each entry:

| field | type | meaning |
| --- | --- | --- |
| `slug` | string | the protocol's stable identifier |
| `name` | string | the display name |
| `category` | string | the protocol's own label |
| `chains` | array | the chains the protocol is deployed on |
| `tvl_usd` | number | total value locked, in dollars |
| `change_7d` | number | the seven-day change in TVL |
| `listed_at` | string | the date the protocol first appeared |
| `token_status` | string | whether a token exists, and its state |
| `peers` | array | the peer slugs the ratio is computed from |

### `watchlist`

An array of slugs. The operator's own list. Pinned to the top of the board.

### `priced`

An array of the protocols that already have a traded token. Each entry carries
the market cap the token carries and the date it started trading. This is the
set the fit is trained on and the walk-forward is scored against.

## The board document

The board document is what the page renders. It holds:

| field | type | meaning |
| --- | --- | --- |
| `rows` | array | the scored rows, ranked |
| `live_count` | number | the live tokens set aside |
| `scored_params` | object | the terms the blind test kept |

Each row carries the fields the page shows: rank, slug, name, category, chains,
TVL, the seven-day change, the implied value, the band, the odds, the base rate,
the calibration error, the peer set, the breakdown, the farm steps, the verdict.

## The dashboard slice

`dashboard/board.json` is a short slice of the same rows: the top forty, with
the fields the verdict is argued from. It is written by the build, from the same
board, so it cannot drift.

## The dossier

The dossier holds:

| field | type | meaning |
| --- | --- | --- |
| `schema` | string | the dossier schema version |
| `cover` | number | the index of the cover screenshot |
| `text` | string | the dashboard files and the source, capped |
| `images` | array | the screenshots, base64 |

The text is capped at 65,536 bytes. The cut is made after a whole line.

## Field derivations

- **implied value** — `exp(X beta)` from the fitted terms.
- **band** — the implied value times `exp(±MAD)`.
- **odds** — the base rate, shifted by the logistic adjustment.
- **base rate** — the share of the priced universe that minted.
- **calibration error** — the gap between stated and observed frequency.
- **peer ratio** — the median market-cap-to-TVL of the peer set.
- **verdict** — the plan's own summary, in one line.

## Stability

The build is deterministic. The same snapshot produces the same document, the
same board, the same dossier. There is no clock, no seed, and no network call in
the scoring path.

## Reading the record

A reader who wants to check a number reads the dossier: the source files are in
the text, the screenshots are the images, and the board slice is the index. A
reader who wants to check the model reads `lib/model.ts`. A reader who wants to
check the page opens `dashboard/index.html`.