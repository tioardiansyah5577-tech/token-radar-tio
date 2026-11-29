# Errata

Corrections and clarifications to earlier drafts of this documentation. Each
entry names what was wrong, what it said, and what is true.

## The band is not a confidence interval

An earlier draft called the band a confidence interval. It is not. It is the
fitted value times `exp(±MAD)`, the spread the fit produced. A confidence
interval is a statement about the procedure; the band is a statement about the
residuals.

## The odds are not a forecast

An earlier draft called the odds a forecast. They are a probability, built from a
base rate and four signals, calibrated on the priced universe. A forecast is a
claim about the future; the odds are a claim about frequency.

## The implied value is not a price

An earlier draft called the implied value a target. It is what the model says a
protocol would be worth if it minted today, given the terms. A target is a claim
about the future; the implied value is a claim about the model.

## The floor is a choice

An earlier draft called the floor a threshold. It is a choice, and the board
shows what the choice costs. A threshold sounds like a law; the floor is not.

## The plan is not advice

An earlier draft called the plan a recommendation. It is the mechanical sequence
a position would follow, written so the arithmetic can be checked. A
recommendation is a claim about what a reader should do; the plan is a claim
about what a position would do.

## The live set is not a failure

An earlier draft called the live set a leakage. It is not. The live set is the
protocols that already have a traded token, counted and named, so the board's
scope is visible.

## The dropped terms are not a weakness

An earlier draft called the dropped terms a gap. They are the model's own account
of what it rejected. A model that names its rejections is stronger than one that
hides them.

## The page is not the record

An earlier draft called the page the deliverable. The record is the deliverable.
The page is the argument, and the board is the ranking, and the record holds all
three.

## The build is not a service

An earlier draft called the build a service. It is a command. It reads one file
and writes one tree, and it makes no network call.

## The caps are not suggestions

An earlier draft called the caps guidelines. They are contracts. A build that
misses a cap writes nothing.

## The telemetry is not analytics

An earlier draft called the telemetry analytics. It is the build's own account of
what it did, printed on the page and in the record. Analytics is a claim about
readers; the telemetry is a claim about the build.

## The one rule, restated

Every number on the board has a derivation, and every derivation is in the
record. If a number cannot be derived from the record, it does not belong on the
board.

## The second rule, restated

A failed build writes nothing. A partial tree is never handed on.

## The third rule, restated

The record is the deliverable. The page is the argument. The board is the
ranking. Keep the three in step, and the build is done.

## The last word

The board is built to be checkable. Every number has a derivation, every term has
a test, and the model card names what was dropped. A reader who disagrees with
the ranking can find the term they disagree with and argue with it directly.

That is the whole of it. The rest is arithmetic.