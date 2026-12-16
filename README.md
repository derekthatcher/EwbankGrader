# EwbankGrader
Find the overall Ewbank grade of a sport climb by breaking it down into sections.

This is a simple Ewbank version of the MASTERPIECE DarthGrader.

## Input & Grade Bands
Enter sections separated by rest letters—e.g. `25 N 25 G V6`—where:
- `N` = no rest
- `B` = bad rest
- `M` = medium rest
- `G` = good rest

You can also enter a **single V-grade** (`V0`–`V20`, e.g. `V8`) to convert it to Ewbank, or a **single Ewbank grade** (e.g. `25.8`) to see where it sits on the grade band.

Decimal grades map around `X.0` as the center of grade `X`:
- `(X-1).8` to `X.2` → `X`
- `X.2` to `X.4` → `X.hard`
- `X.4` to `X.6` → `X/(X+1)` (slash grade)
- `X.6` to `X.8` → `(X+1).soft`

## Combining Sections & Calibration
I did my own math using set points from DarthGrader (see: https://www.desmos.com/calculator/c3mshhgvzb). Sections are combined iteratively using a quadratic between `-8` and `+8` grades relative to the current grade (sections `>= 8` grades easier add nothing). When the incoming section is easier than the next (`0 < x < 8`), a small rest-weighted adjustment (`2 * easierStart[rest] * x * (1 - x / 8)`) is added and smoothly tapered to `0` at `x = 8` so the curve has no downward kink.

To calibrate this to a particular crag or style, think about two climbs of the same grade stacked on top of each other. Set `N` to the no-rest increase and `G` to the good-rest increase (`G <= N`). By default `N = 2.5` (two `25`s with no rest = `27.5`, a `27/28`) and `G = 1.75` (two `25`s with a good rest = `26.75`, a `soft 27`).

## V-Grade Conversion
V-grades (`V0`–`V20`; anything below `V0` such as `VM` or `VB` is rejected) are converted using a piecewise-linear mapping:
- `0 <= v < 8`: `ewbank = 1.25 * v + 20` (e.g. `V0 = 20`, `V4 = 25`, `V8 = 30`)
- `v >= 8`: `ewbank = v + 22` (e.g. `V8 = 30`, `V13 = 35`, `V18 = 40`)

## Mid-Route Boulder Adjustment
Previously, any V-grade that wasn't at the start of a route (`!isAtStart`) received a flat `+0.8` bump. That has been replaced with a context-aware adjustment applied **only to V-grades** (Ewbank sections are unaffected):

1. **Rest scaling**: Scales linearly with the rest leading into the boulder (`G = 0`, `M = +0.27` [1/3], `B = +0.53` [2/3], `N = +0.80` [full]). A good rest zeroes out the boulder penalty, leaving normal route fatigue (so `28 G V8` matches `28 G 30`).
2. **Approach taper**: Full boost when `boulder - approach <= 8`, tapering linearly to `0` across an 8–12 grade gap, and `0` when the approach is `12+` grades easier.

For `V8` (`30`) with default calibration:
- `10 N V8` = `30.00` (trivial approach adds nothing)
- `20 N V8` = `30.40` (mid-taper, 10-grade gap)
- `22 G V8` = `30.00`
- `22 M V8` = `30.27`
- `22 B V8` = `30.53`
- `22 N V8` = `30.80`

## Test Suite
`tests.html` runs the cases in `test-cases.json` (benchmarks, V-grade conversions, boulder boost, calibration/boundary cases, and invalid inputs) directly against `index.html`. Open `tests.html` over HTTP (e.g., `python3 -m http.server`) so the browser can fetch `test-cases.json` and access the `index.html` iframe.
