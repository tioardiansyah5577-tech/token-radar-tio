# Telemetry

What the build records about itself, and why. The build is deterministic, so the
telemetry is not a sample; it is the whole of what happened.

## The counters

The build keeps a small set of counters:

| counter | meaning |
| --- | --- |
| scanned | protocols in the snapshot |
| watchlisted | protocols on the operator's list |
| boarded | rows on the board |
| below floor | rows under the floor |
| live | live tokens set aside |
| priced | priced protocols the fit trained on |
| forward | forward scores the walk-forward collected |
| kept | terms the blind test kept |
| dropped | terms the blind test dropped |

The counters are printed on the page, in the KPI strip and the funnel, and in
the record.

## Why the counters matter

A ranking without a denominator is meaningless. Two hundred and nine rows out of
seven hundred and fifty-eight is a different statement from two hundred and nine
rows out of two hundred and nine. The counters are the denominator.

## The errors

The build records three errors:

| error | meaning |
| --- | --- |
| in-sample miss | the fit on its own rows |
| out-of-sample miss | the forward scores |
| calibration error | the odds against the observed frequency |

All three are printed, side by side, so the gap between them is visible.

## The terms

The build records the kept terms and the dropped terms, with their
coefficients. The kept terms are the model. The dropped terms are the model's
own account of what it rejected.

## The counts of the record

The build records the size of the record: the file count, the byte count, the
text bytes, the image count. The caps are checked against these.

## Why the telemetry is printed

A model that does not show its own counts cannot be checked. The telemetry is
the build's own account of what it did, and it is printed on the page and in the
record.

## What is not recorded

Nothing about the operator. Nothing about the reader. Nothing that leaves the
machine. The build makes no network call, so there is nothing to send.

## The shape of the record

```
{
  "scanned": 758,
  "watchlisted": 40,
  "boarded": 209,
  "below_floor": 169,
  "live": 24,
  "priced": 96,
  "forward": 118,
  "kept": 5,
  "dropped": 3
}
```

The numbers are the ones the page shows. A reader who wants to check the page
checks the record.

## The one rule

Every number on the board has a derivation, and every derivation is in the
record. The telemetry is part of the record, and it is the part that says how
much of the universe the board covers.

## The second rule

A build that cannot state its own counts is not a build. The counters are not
optional, and they are not decoration.

## The third rule

The record is the deliverable. The page is the argument. The board is the
ranking. The telemetry is the build's own account of itself, and it keeps the
three honest.