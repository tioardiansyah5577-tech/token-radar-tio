# Decisions

The choices behind the board, and why each one was made. A reader who disagrees
with a choice should be able to find it here and argue with it.

## Why a fitted model, not a multiple

The obvious approach is a multiple of TVL. It is wrong in a way that matters:
the multiple is not constant. It varies by category, by chain, by age and by the
protocol's peers, and a single global multiple bakes the average of all of those
into every row.

A fitted model lets each of those terms speak, and lets the data decide how
loudly.

## Why walk-forward, not a single split

A single split is easy to overfit. Try enough splits and one will flatter the
model. Walk-forward fits on what came before and scores what came after, which
is the only validation that resembles the actual task: ranking a protocol whose
token does not exist yet.

## Why the blind test

A fit statistic says how well the model describes its own training rows. It does
not say whether the terms were doing work. The blind test removes each term in
turn and re-scores the forward rows. A term that does not change the ranking was
decoration.

## Why the band is printed

An implied value without a band pretends to be exact. The band is the spread the
fit produced, and printing it keeps the number honest.

## Why the floor is marked, not hidden

Hiding the rows below the floor would make the board look stronger than it is.
Marking them shows what the floor costs.

## Why live tokens are set aside

The board is about pre-token protocols. A protocol with a traded token is not
pre-token. Setting the live set aside, counting it and naming it keeps the scope
visible.

## Why the odds are calibrated

A probability that is not calibrated is decoration. The calibration error is
printed beside the odds so a reader can see whether a stated 30% means 30%.

## Why the farm plan carries a cost

A plan without a cost is a wish. The cost is the part a reader can check, and
writing it down makes the plan falsifiable.

## Why the plan never pays to claim

A claim that requires a fee is a claim that can be front-run, or a claim that is
not a claim. The plan uses only the protocol's own rewards page.

## Why the page makes no network call

A page that fetches is a page that changes. The board is a record of one build,
and it should render the same way a year from now.

## Why the board is dense

A board that shows four rows is a poster. The KPI strip is one row, the controls
are compact, and the table scrolls inside its own frame, so a reader sees a dozen
rows without scrolling the page.

## Why the drawer holds the long argument

A row is a summary. The drawer is the argument. Keeping them separate keeps the
board scannable and the argument one gesture away.

## Why the model card is printed

A model that does not name its dropped terms cannot be argued with. The card
names the kept terms, the dropped terms, the errors and the calibration.

## Why the record caps its text

So the record stays readable. The cap is 65,536 bytes and the cut is after a
whole line, so no character is split.

## Why the build is deterministic

So the record is stable. The same snapshot produces the same tree, byte for
byte, and a reader who re-runs the build gets the same board.

## What was rejected

- **A global multiple of TVL** — wrong in a way that matters.
- **A single held-out split** — easy to overfit.
- **A fit statistic as the only check** — says nothing about the terms.
- **A hidden floor** — makes the board look stronger than it is.
- **A page that fetches** — a record that changes.
- **A plan without a cost** — a wish.

## The one rule

Every number on the board has a derivation, and every derivation is in the
record. If a number cannot be derived from the record, it does not belong on the
board.