# Appendix

The remaining detail: the exact constants, the exact order of operations, and
the exact shape of the record.

## Constants

| constant | value | meaning |
| --- | --- | --- |
| text cap | 65,536 bytes | the dossier's text limit |
| image cap | 4 | the most screenshots a dossier holds |
| image bytes | 524,288 | the most bytes one screenshot may be |
| short edge | 800 px | the least a screenshot's short side may be |
| long edge | 1,440 px | the most a screenshot's long side may be |
| board rows | 100 to 4,000 | the board's own gate |
| farm steps | 3 to 12 | the plan's own gate |
| step chars | 20 to 600 | a step's own gate |
| snapshot file | 100 MiB | the most one snapshot file may be |
| snapshot entries | 100,000 | the most entries one file may hold |
| archive | 1 GiB | the most the snapshot archive may be |
| repository | 512 MiB | the most the repository may be |

## Order of operations

1. Parse the snapshot.
2. Score the board with the full candidate set.
3. Read the kept terms.
4. Score the board with the kept set.
5. Check the board against its gate.
6. Write `board.json`.
7. Write `zz-data.js`.
8. Write `dashboard/board.json`.
9. Copy the dashboard into the output tree.
10. Copy the screenshots into the output tree.
11. Build the dossier.
12. Write `dossier.json`.

Each step names its output. A step that fails stops the build.

## The record's shape

```
{
  "schema": "...",
  "cover": 0,
  "text": "## Dashboard\n\nFiles: N (B bytes)\n\n- path (n bytes)\n\n## Source\n\n### file\n\n...",
  "images": [
    { "name": "board.jpg", "media_type": "image/jpeg", "sha256": "...", "base64": "..." }
  ]
}
```

The text is capped. The images are base64. The cover is the index of the first
screenshot.

## The board's shape

```
{
  "rows": [
    {
      "rank": 1,
      "slug": "...",
      "name": "...",
      "category": "...",
      "chains": ["..."],
      "tvl_usd": 0,
      "change_7d": 0,
      "listed_at": "...",
      "token_status": "...",
      "age_days": 0,
      "implied_value_usd": 0,
      "token_odds": 0,
      "odds_brier_cv": 0,
      "odds_brier_wf": 0,
      "odds_base_rate": 0,
      "on_watch": false,
      "value_low_usd": 0,
      "value_high_usd": 0,
      "value_p90_low_usd": 0,
      "value_p90_high_usd": 0,
      "peers": [],
      "breakdown": {},
      "farm_steps": [],
      "verdict": {}
    }
  ]
}
```

Every row carries the same keys. A row that misses one fails the gate.

## The page's shape

The page is one document. It binds to `window.RADAR` and renders:

- the masthead.
- the KPI strip.
- the funnel.
- the controls.
- the board.
- the coverage panel.
- the basket panel.
- the model card.
- the drawer.

The drawer is the long argument. Everything else is the short one.

## The screenshots

Three captures: the board, a row's drawer, and a filtered view. They are
rendered at 1440 by 1024, which is inside the caps, and written as JPEG.

## The failure modes

A snapshot that misses its caps stops the build. A board that misses its gate
stops the build. A screenshot that misses its caps stops the build. A dossier
that misses its text cap stops the build. Each failure names the file and the
number.

## The last word

The board is built to be checkable. Every number has a derivation, every term has
a test, and the model card names what was dropped. A reader who disagrees with
the ranking can find the term they disagree with and argue with it directly.

That is the whole of it. The rest is arithmetic.