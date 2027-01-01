---
title: Pattern Invalidation
---

## Pattern invalidation and reclassification

A candlestick formation may initially resemble an inside bar, an engulfing bar or a pin bar, but its wick-to-body proportions can disqualify that initial classification. In such cases, apply the rules of the resulting pattern instead.

This is **pattern reclassification**, not an invalidation of the underlying market structure or the original POI.

![Pattern Invalidation](../assets/diagrams/foundations/pattern-invalidation.drawio)

Let **B** represent the body length of the candle being assessed. Measure each wick separately from its adjacent body edge to the candle's extreme.

| Initial classification | Disqualifying condition | New classification |
| --- | --- | --- |
| [Engulfing Bar](engulfing-bar.md) (illustrated Type B) | The relevant wick of Candle 2 measures at least 3B. | Pin bar |
| [Inside Bar](inside-bar.md) | The relevant wick of the child candle measures at least 3B. | Pin bar |
| [Pin Bar](pin-bar.md) | Both wicks meet the illustrated long-wick condition: one is at least 3B and the other exceeds 3B. | Spinning bar |

### Classification precedence

- When an engulfing or inside-bar formation is disqualified, assess the second candle as a pin bar rather than retaining the original two-candle pattern's POI construction.
- When the pin bar is disqualified by the opposite long wick, assess it under the [Spinning Bar](spinning-bar.md) framework.
- Apply the mirrored principle to upper-wick and lower-wick formations.

!!! important "The spinning-bar exception"
    The two-sided long-wick case is an exception to the ordinary spinning-bar wick-ratio definition. A pin bar with one qualifying long wick is not automatically a spinning bar. Both wicks must meet the illustrated condition.

    The case where both wicks measure exactly 3B has not yet been expressly defined.

The resulting pattern determines the applicable POI-marking and mitigation-assessment rules. Reclassification does not, by itself, establish an entry or guarantee a price response.
