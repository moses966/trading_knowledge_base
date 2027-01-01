---
title: Engulfing Bar
---

# Engulfing Bar

An **engulfing bar** is a two-candle formation in which the second candle challenges or overcomes part of the first candle's price structure.

Within the LDM, engulfing formations are classified by the relationship between the two candles' bodies and wicks, the extremes taken by the second candle, and the location of its close. The classification determines how the Point of Interest (POI) is constructed.

!!! important "The formation determines the POI"
    An engulfing bar does not have a universal POI zone. Depending on the variant, the reference may be the first candle's full range, its body, or a combination of specific prices. Always establish the correct boundaries before identifying the midpoint.

## Anatomy

| Term | Meaning |
| --- | --- |
| Candle 1 (C1) | The first candle; establishes the reference structure. |
| Candle 2 (C2) | The second candle; its body, wicks and close determine the variant. |
| Range | The distance between a candle's high and low, including its wicks. |
| Body | The distance between a candle's open and close. |
| CE | Consequent Encroachment: the 50% level of the specified zone. |
| POI | Point of Interest: a price level or area of relevance within the model. |
| SOD | State of Delivery; a structural level that must qualify according to the model's confirmation rules. |

The diagrams below illustrate the bullish formations. The candle prices and their relative positions are schematic, not live market data.

## Type A — Engulfing with a swept low and a close above the high

Candle 2 takes both extremes of Candle 1 and closes above its high. The bullish body engulfs the preceding bearish body in the illustrated formation.

![Type A](../assets/diagrams/foundations/engulfing-bar.drawio)

### Identification

- C1 is bearish and C2 is bullish.
- C2's low extends below C1's low.
- C2's close is above C1's high.
- The illustrated bodies share a lower boundary: C1's close and C2's open.

### POI marking

The **full range of C1** is the reference zone for calculating CE.

| Level | Classification |
| --- | --- |
| CE of C1's full range | POI |
| Shared body boundary (C1 close / C2 open) | SOD, subject to third-candle confirmation |
| C2 low | Swing low, subject to third-candle confirmation |

!!! note "Structural confirmation"
    The marked body level and C2 low are not automatically confirmed structural levels. The third candle must provide the applicable confirmation before they are recognised as SOD and a swing low.

## Type B — Two-sided sweep with a close inside the reference range

Candle 2 takes both C1's high and low but closes within C1's range. Unlike Type A, the illustrated second candle has a smaller body and does not close above the first candle's high.

![Type B](../assets/diagrams/foundations/engulfing-bar.drawio)

### Identification

- C1 is bearish and C2 is bullish.
- C2's high extends above C1's high.
- C2's low extends below C1's low.
- C2 closes within C1's range, as shown.
- The illustrated lower body edges coincide.

### POI marking

| Level | Construction |
| --- | --- |
| Upper POI | C1 high |
| Middle POI | CE of C1's full high-to-low range |
| Lower POI | Shared body boundary (C1 close / C2 open) |

!!! important "Distinguish the reference range from the marked POIs"
    The CE is calculated from C1's high and low, **not** from the upper and lower marked POIs. The lower POI is the shared body boundary rather than C1's low.

!!! tip "Closure relative to CE"
    C2's close may be above or below the reference CE. Its position relative to CE does not invalidate this formation.

## Type C — Body-boundary engulfing

Candle 2 engulfs the first candle's body and closes above its high, while its low remains above the first candle's low in the illustrated formation.

![Type C](../assets/diagrams/foundations/engulfing-bar.drawio)

### Identification

- C1 is bearish and C2 is bullish.
- C2 closes beyond C1's high.
- C2 does not sweep C1's low in the illustrated arrangement.
- The zone is constructed from the specified body prices rather than the full candle range.

### POI marking

| Level | Construction |
| --- | --- |
| Upper POI | C1 open (the top of the bearish body) |
| Middle POI | CE between C1 open and C2 open |
| Lower POI | C2 open |
| Weak POI | C1 high |

!!! important "Body-boundary construction"
    The upper boundary is the top of C1's bearish body, and the lower boundary is C2's open. C1's high is retained separately as a **weak POI**; it is not the upper boundary of the main zone.

## Type D — Engulfing with a wick beyond the high

Candle 2 engulfs C1's body and extends its upper wick above C1's high, but its close remains below that high. The reference zone extends from C1's high to C1's close.

![Type D](../assets/diagrams/foundations/engulfing-bar.drawio)

### Identification

- C1 is bearish and C2 is bullish.
- C2's high exceeds C1's high.
- C2 closes above C1's open but below C1's high.
- C2's low remains above C1's low in the illustrated formation.

### POI marking

| Level | Construction |
| --- | --- |
| Upper POI | C1 high |
| Middle POI | CE between C1 high and C1 close |
| Lower POI | C1 close |

!!! important "Use C1's close"
    This variant explicitly uses the first candle's close as the lower boundary. The midpoint belongs to the zone extending from C1's high to C1's close, not to the full candle range.

## Type E — Engulfing with FVG

An engulfing formation may produce a Fair Value Gap (FVG) when the second candle engulfs the first candle's body and the third candle confirms the gap between the first and third candles.

In this variant, the **FVG itself becomes the POI zone**, rather than a rectangle constructed from the engulfing candle's body or the first candle's full range.

![Type E](../assets/diagrams/foundations/engulfing-bar.drawio)

### Identification

- Candle 2 is the engulfing candle.
- For a bullish formation, Candle 3's low is above Candle 1's high.
- For a bearish formation, Candle 3's high is below Candle 1's low.
- A sweep of Candle 1's low (bullish) or high (bearish) by Candle 2 is optional.

### POI construction

| Level | Bullish | Bearish |
| --- | --- | --- |
| Upper POI | Candle 3 low | Candle 1 low |
| CE (50%) | FVG midpoint | FVG midpoint |
| Lower POI | Candle 1 high | Candle 3 high |

!!! important "Sweep or no sweep"
    The presence or absence of a sweep of Candle 1's opposite extreme does not determine the validity of this variant. The FVG must still satisfy the existing LDM FVG checkmark and considerations.

    Measure the FVG against each portion of Candle 2's body that extends beyond its boundaries. The FVG must be larger than each of those two portions individually. Apply the existing FVG rules for partial mitigation and opening gaps where relevant.


## Classification at a glance

| Type | C2 relative to C1, as illustrated | Reference for CE |
| --- | --- | --- |
| [A](#type-a-engulfing-with-a-swept-low-and-a-close-above-the-high) | Sweeps both extremes; closes above the high | C1 high → C1 low |
| [B](#type-b-two-sided-sweep-with-a-close-inside-the-reference-range) | Sweeps both extremes; closes within the range | C1 high → C1 low |
| [C](#type-c-body-boundary-engulfing) | Closes above the high; leaves C1 low unswept | C1 open → C2 open |
| [D](#type-d-engulfing-with-a-wick-beyond-the-high) | Wicks above the high; closes inside the range above C1 open; leaves C1 low unswept | C1 high → C1 close |

### POI reference sheet

| Type | Upper POI | Middle POI | Lower POI | Additional consideration |
| --- | --- | --- | --- | --- |
| A | — | C1 range CE | — | Shared body boundary as SOD and C2 low as swing low, both conditional |
| B | C1 high | C1 range CE | Shared body boundary | C2 close relative to CE does not matter |
| C | C1 open | Zone CE | C2 open | C1 high is a weak POI |
| D | C1 high | Zone CE | C1 close | Lower boundary is anchored to C1 |

A dash indicates that the diagram does not explicitly designate that boundary as a POI. The reference rectangle alone does not make every boundary a POI.

## Classification workflow

1. Identify C1's open, close, high and low.
2. Examine whether C2 takes C1's high, low or both.
3. Determine where C2 closes in relation to the C1 body and high.
4. Match the observed structure to the appropriate illustrated variant.
5. Construct the reference zone and calculate its CE.
6. Mark only the POIs specified for the variant, distinguishing weak levels and conditional structural levels.

## Application within the LDM

### Double-candle mitigation

Engulfing bars are among the predefined formations examined during [double-candle mitigation](../market-analysis/mitigation.md#2-double-candle-mitigation), where both candles interact with a key zone. The formation identifies the relevant POIs within that mitigation context.

### Breakout following a liquidity sweep

When a liquidity sweep precedes a breakout, the previously broken level may cease to be the primary POI under the model's breakout rules. An engulfing formation at that level can instead supply the newly relevant POI construction.

## Considerations

- A zone's CE is not necessarily the midpoint of either candle's body.
- Coinciding opens and closes in the drawings describe the illustrated formations; treatment of gaps or unequal body boundaries requires explicit rules.
- Bearish counterparts, equal highs or lows, and other unillustrated arrangements are not independently classified here.
- Trade examples and full execution criteria belong in separate example pages; the formation alone does not establish a complete setup.
