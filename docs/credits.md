# Credits

What the build stands on, and what it does not.

## The snapshot

The snapshot is the sealed input. It is collected, cleaned and sealed by the
operator. The build reads it and nothing else.

## The fit

The fit is ordinary least squares on the log target. It is not a library call;
it is written in `lib/model.ts`, so the arithmetic is visible and checkable.

## The walk-forward

The walk-forward is the validation. It is written in `lib/model.ts`, and it
orders the priced universe by the date each token started trading.

## The blind test

The blind test is the check. It removes each term in turn and re-scores the
forward rows. It is written in `lib/model.ts`, and the record names the terms it
kept and the terms it dropped.

## The page

The page is one HTML file, one CSS file and one script. It makes no network call
and loads no font, no icon set and no framework.

## The captures

The captures are rendered by the build, from the page, at 1440 by 1024. They are
written as JPEG and checked against the caps.

## The record

The record is the dossier. It holds the dashboard files, the source of the text
files, and the screenshots, with a cut line where the text cap is reached.

## What is not used

- No network call, at build time or at read time.
- No font, icon set or framework.
- No telemetry, no analytics, no cookies.
- No key, no token, no credential.

## The license

MIT. See `LICENSE`.

## The one rule

Every number on the board has a derivation, and every derivation is in the
record. If a number cannot be derived from the record, it does not belong on the
board.

## The second rule

The record is the deliverable. The page is the argument. The board is the
ranking. Keep the three in step, and the build is done.

## The third rule

A failed build writes nothing. A partial tree is never handed on.

## The last word

The board is built to be checkable. Every number has a derivation, every term has
a test, and the model card names what was dropped. A reader who disagrees with
the ranking can find the term they disagree with and argue with it directly.

That is the whole of it. The rest is arithmetic.