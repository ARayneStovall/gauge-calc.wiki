# Pattern Rules

These rules protect the knittability of changes made to a pattern.

## Stitch patterns come first

Rescaled counts use the nearest valid count that fits the stitch-pattern repeat.
The pattern's edge stitches and leftover stitches must remain valid.

When a stitch pattern clashes with shaping, the stitch pattern wins and shaping
adjusts.

## Dependent counts stay together

Counts that form one calculation must be recomputed together. Examples include:

- `start + step * (more + 1) = end`
- Heel, instep, gusset, and toe totals
- Repeated steps with an original start and end
- Part lists that must add back to the whole

Do not rescale and round those numbers independently.

## Preserve the pattern's shape

Spread forced stitch changes evenly instead of bunching them at one end.
Every changed stitch count or new stitch must have a useful note for the knitter.

## Never silently repair a misprint

Carry a designer's error through by the same amount when possible. If no reliable
result is possible:

- Leave the printed number unchanged
- List it as missed
- Do not present a `should be` correction

## When unsure, leave it

GaugeCalc prefers a partly changed PDF over a dangerous guess. Unknown or
clashing numbers remain printed and appear in the results where appropriate.
