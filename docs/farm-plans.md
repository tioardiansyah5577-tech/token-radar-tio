# Farm plans

The verdict column is a plan. This document says how the plan is built and why
each step is written the way it is.

## The shape of a plan

Every plan has seven steps, in the same order, each with a duration and a cost:

1. **Wallet** — create a dedicated farm wallet, funded with only the capital to
   be committed. Five minutes, no cost.
2. **Engagement** — make the one move the protocol actually rewards. Fifteen
   minutes, the capital plus the gas.
3. **Weekly action** — one qualifying action each week, so the activity lands in
   several checkpoints. Ten minutes a week, the gas per action.
4. **Hold** — do nothing, leave the position alone. The protocol's age span, no
   cost to hold.
5. **Horizon** — stay in through the likely launch window, sized so a full loss
   is survivable. The horizon in weeks, the capital at risk.
6. **Claim** — claim only through the protocol's own rewards page, never paying
   a fee. Five minutes, no fees.
7. **Log** — record every wallet, date and hash. Two minutes an action, no cost.

## Why the cost is written down

A plan without a cost is a wish. The cost is the part a reader can check: the
capital, the gas, the hours. Writing it down makes the plan falsifiable. A
reader who thinks the gas estimate is wrong can say so, and the plan can be
corrected.

## Why the position is sized to survive

The plan sizes the position so that a full loss is boring. That is not a
statement about the protocol. It is a statement about the reader: a position
that cannot be lost without consequence is a position that will be held too
long, or sold too early, or checked too often.

## Why the claim step never pays

A claim that requires a fee is a claim that can be front-run, or a claim that is
not a claim. The plan checks the protocol's own rewards page and uses only the
link it publishes. If the protocol asks for a fee to claim, the plan stops
there.

## Why the log step exists

The log is what makes the position repeatable. A position that cannot be
repeated cannot be compared, and a position that cannot be compared cannot be
improved. The log is a plain spreadsheet: wallet, date, hash, amount.

## The seven-day change

The board carries a seven-day change in TVL beside the implied value. It is not
part of the fit. It is there because a position that is growing is a different
position from one that is shrinking, even when the implied value is the same.

## The floor

Rows below the floor are kept in the record but marked. The floor is the point
below which the implied value is too small to be worth a position. The board
shows how many rows fell below it, so the shape of the universe is visible.

## What the plan is not

It is not advice. It is not a recommendation. It is the mechanical sequence a
position would follow, written so the arithmetic can be checked.