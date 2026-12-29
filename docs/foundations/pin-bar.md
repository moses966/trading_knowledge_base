---
title: Pin Bar
---

# Pin Bar

A pin bar is a single mitigation candle whose dominant wick is at least three times the length of its body. Within the LDM, the dominant wick represents the portion of the candle that interacts with a previously identified Point of Interest (POI).

## Qualification

Let **W** be the length of the dominant wick and **B** the length of the candle body.

- The dominant wick must measure at least three times the body: W ≥ 3B.
- The dominant wick interacts with a key POI when the candle is classified as a single-candle mitigation.
- The dominant wick determines whether the formation is an upper-wick or lower-wick pin bar.

Candle body colour alone does not determine whether a candle satisfies the pin-bar ratio. A zero-body candle requires a separate classification rule.

## Lower-wick pin bar

The dominant lower wick interacts with a POI below price. The wick zone extends from the candle's lower body edge to its low.

![Lower Wick](../assets/diagrams/foundations/pin-bar.drawio)

## Upper-wick pin bar

The dominant upper wick interacts with a POI above price. The wick zone extends from the candle's upper body edge to its high.

![Upper Wick](../assets/diagrams/foundations/pin-bar.drawio)

## Wick zone and Consequent Encroachment (CE)

Mark the entire dominant wick as a zone, using the adjacent body edge and the wick extreme as the boundaries. The CE is the midpoint (50%) of that zone and is marked as a POI in the diagrams.

| Variant | Upper boundary | Lower boundary |
| --- | --- | --- |
| Lower wick | Lower edge of candle body | Candle low |
| Upper wick | Candle high | Upper edge of candle body |

The primary POI interacted with by the pin bar and the CE of the pin bar's own wick are distinct levels; they need not coincide.

## Mitigation and lower-timeframe inspection

When a pin bar is identified as a single mitigation candle, its dominant wick is examined on a lower timeframe for predefined LDM patterns. The timeframe on which mitigation is judged depends on the timeframe of the original POI.

See [Mitigation](../market-analysis/mitigation.md) for the assessment and lower-timeframe inspection hierarchies. The detailed pattern-inspection hierarchy is primarily arranged for spinning bars; a dedicated pin-bar hierarchy has not yet been established.

## Trend-aligned pin bars

The original LDM notes propose the following observation:

- A bearish pin bar in a downtrend may be followed by a deeper retracement toward the primary POI that it mitigated.
- A bullish pin bar in an uptrend may be followed by a deeper retracement toward the primary POI that it mitigated.

!!! note "Research hypothesis"
    This is an observation to validate in the model's research, not a guaranteed price response. The definition of a deeper retracement and the conditions under which the observation holds remain to be established.

## Distinction from the spinning bar

| Feature | Pin bar | Spinning bar |
| --- | --- | --- |
| Dominant wick-to-body ratio | W/B ≥ 3 | 1 < W/B < 3 |
| Mitigation category | Single candle | Single candle |
| Wick orientation | Upper or lower | Upper or lower |

A ratio of exactly 3:1 qualifies as a pin bar rather than a spinning bar.

See [Spinning Bar](spinning-bar.md).
