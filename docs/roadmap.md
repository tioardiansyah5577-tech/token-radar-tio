# Roadmap

What would make the board better, in the order the work would be done. Each
item names the change, the reason, and what it would cost.

## 1. A larger priced universe

The fit is trained on 96 priced protocols. That is enough for five terms and not
enough for fifty. A larger universe would tighten the coefficients and narrow the
bands.

The cost is the snapshot: the universe has to be collected, cleaned and sealed.
The benefit is a model that is less sensitive to any one protocol.

## 2. A longer history

The forward scores number 118. A longer history would lengthen the walk-forward
and make the out-of-sample miss more stable.

The cost is time: the history has to accumulate. The benefit is a miss that can
be quoted with more confidence.

## 3. A better peer set

The peer ratio is the median market-cap-to-TVL of the protocol's peers. If the
peer set is wrong, the ratio is wrong. A better peer set would sharpen the term
that matters most after size.

The cost is curation: each peer set has to be checked by hand, or by a rule that
is itself checked. The benefit is a ratio that means what it says.

## 4. A wider category set

The category terms are small but they survive the blind test. A wider set, with
sub-categories, would let the fit say more about what a protocol does.

The cost is the snapshot's labels, which have to be consistent. The benefit is a
model that distinguishes a lending book from a perps venue more sharply.

## 5. A second odds model

The odds are a base rate plus four signals. A second model, fitted on a different
slice, would show whether the odds are stable or an artefact of the slice.

The cost is the build: two fits, two calibrations, two printed errors. The
benefit is a reader who can see whether the odds hold up.

## 6. A denser board

The board shows a dozen rows at 1440 by 1024. A denser board would show more,
and a reader who wants the whole board would scroll less.

The cost is legibility: the rows are already compact. The benefit is a board that
shows more of itself.

## 7. A wider drawer

The drawer holds the breakdown, the peers, the verdict and the plan. A wider
drawer would hold the model card beside them, so the argument and the model are
read together.

The cost is layout. The benefit is a reader who does not have to leave the row to
check the model.

## 8. A plain-text record

The dossier's text is capped at 65,536 bytes. A plain-text record beside it,
holding the whole board as CSV, would let a reader check the numbers in a
spreadsheet.

The cost is a file. The benefit is a record that a reader can sort.

## 9. A check on the captures

The captures are checked against their caps. A check that the capture matches the
board, by comparing the rendered row count with the board's, would catch a page
that renders a stale document.

The cost is a comparison in the build. The benefit is a record that cannot
disagree with itself.

## 10. Nothing else

The board is built to be checkable. The roadmap is the list of things that would
make it more checkable, not more impressive. A change that does not make the
board easier to check is not on the list.

## The order

The order is the order of cost. The cheap changes come first: a plain-text
record, a check on the captures, a wider drawer. The expensive ones come last: a
larger universe, a longer history, a better peer set.

## The one rule

Every number on the board has a derivation, and every derivation is in the
record. A change that breaks that rule is not a change to the board; it is a
change to the record, and the record is the deliverable.