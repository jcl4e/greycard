# The curve test's `mean_level` guards its empty histogram (2026-12-09)

`mean_level` in the curve panel's tests divides a channel's weighted
sum by the histogram's total. An empty histogram — all counts zero —
makes that `0.0 / 0.0`, a NaN, which would then fail (or pass,
depending on the assertion) for the wrong reason. Nothing outside the
test module calls the function, so no shipped code can reach it today;
the guard keeps the helper total for whoever calls it next.

## What changed

`mean_level` returns `0.0` when the total is not positive, and a test
asserts an all-zero histogram's mean is `0.0`, not a NaN.
