---
title: Range
---

# Range

A **range** is an area of price action bounded by support and resistance, constructed by connecting successive swing points of the same type.

Price may oscillate between horizontal levels, move within a sloping channel, contract into a triangle, or expand into a broadening formation. In every case, the underlying principle is the same: the swing highs establish resistance and the swing lows establish support.

## How a range forms

As price moves, advances and declines produce alternating swing highs and swing lows. When these swing points establish two identifiable boundaries, the intervening price action forms a range.

The relationship between successive swings determines the shape:

- Repeated highs and lows at approximately the same levels produce a horizontal range.
- Progressively higher or lower swings may produce a sloping channel.
- Swing highs and lows moving toward each other produce a contracting range.
- Swing highs and lows moving away from each other produce an expanding range.

!!! important "Construct the range from price structure"
    Connect high to high and low to low. The boundaries follow the relevant swing points; the formation should not be forced into a predetermined shape.

## Construction

1. Identify the relevant swing highs and swing lows.
2. Connect at least two relevant swing highs to establish resistance.
3. Connect at least two relevant swing lows to establish support.
4. Extend the boundaries to frame the intervening price action.
5. Classify the range according to the direction of its boundaries and whether the distance between them remains approximately constant, contracts or expands.

A boundary may be represented as a zone rather than a single line where the relevant price levels have meaningful width.

## Classification of ranges

| Family | Variant | Resistance | Support | Range width |
| --- | --- | --- | --- | --- |
| Rectangle | Horizontal range | Approximately flat | Approximately flat | Approximately constant |
| Channel | Ascending channel | Rising | Rising | Approximately constant |
| Channel | Descending channel | Falling | Falling | Approximately constant |
| Triangle | Converging triangle | Falling | Rising | Decreasing |
| Triangle | Broadening triangle | Rising | Falling | Increasing |

The triangle diagrams illustrate symmetrical formations, in which the boundaries slope in opposite directions. A contracting triangle can also have one horizontal boundary, as in an ascending or descending triangle.

### 1. Horizontal range (rectangle)

Successive swing highs form at approximately the same price level, as do successive swing lows. Price repeatedly moves between these levels without establishing a sustained directional progression of the boundaries.

![Horizontal Range](../assets/diagrams/market-structure/range.drawio)

- **Resistance:** connection of the approximately equal swing highs.
- **Support:** connection of the approximately equal swing lows.

### 2. Ascending channel

Price forms progressively higher swing highs and higher swing lows. When the two upward-sloping boundaries are approximately parallel, they form an ascending channel.

![Ascending Channel](../assets/diagrams/market-structure/range.drawio)

The channel rises while its width remains approximately constant.

### 3. Descending channel

Price forms progressively lower swing highs and lower swing lows. When the two downward-sloping boundaries are approximately parallel, they form a descending channel.

![Descending Channel](../assets/diagrams/market-structure/range.drawio)

The channel falls while its width remains approximately constant.

### 4. Converging triangle

Successive swing highs become lower while successive swing lows become higher. The distance between resistance and support gradually decreases, representing price compression.

![Converging Triangle](../assets/diagrams/market-structure/range.drawio)

- Resistance slopes downward.
- Support slopes upward.
- The two boundaries converge toward an apex.

The illustrated shape is a **symmetrical triangle**. Other converging forms include:

- **Ascending triangle:** approximately horizontal resistance and rising support.
- **Descending triangle:** falling resistance and approximately horizontal support.

A triangle's shape alone does not establish the direction of its breakout.

### 5. Broadening triangle

Successive swing highs become higher while successive swing lows become lower. The range progressively expands as price forms increasingly wide swings.

![Broadening Triangle](../assets/diagrams/market-structure/range.drawio)

- Resistance slopes upward.
- Support slopes downward.
- The boundaries diverge instead of converging.

Unlike a converging triangle, the broadening formation does not compress price toward an apex ahead of the current structure.

## Related formations

The same principles of range construction also explain pennants, flags and wedges.

| Formation | Simple description |
| --- | --- |
| **Pennant** | A relatively small converging triangle that develops following a sharp directional move. The preceding move and the compact triangle provide the pennant's context. |
| **Flag** | A relatively short, approximately parallel-sided range that develops following a sharp directional move. It often slopes against that preceding move or remains horizontal. |
| **Rising wedge** | Two rising boundaries that converge, with support rising faster than resistance. |
| **Falling wedge** | Two falling boundaries that converge, with resistance falling faster than support. |

!!! note "Shape versus context"
    A pennant is a triangle in the context of a preceding impulse. A flag is a compact channel or rectangle in that context. A wedge has two boundaries sloping in the same direction while converging. A triangle does not have to develop into a flag, and none of these shapes guarantees continuation or reversal.

## Range invalidation

Under the LDM, an established range is invalidated **as the current bounded structure** when a candle closes beyond its support or resistance boundary. This is a [breakout](breakout.md).

For sloping boundaries, assess the close against the boundary's price at that candle's position, not against the price of an earlier swing point. Where the boundary is marked as a zone, the close must be beyond its outer edge.

| Price behaviour | Interpretation |
| --- | --- |
| Candle closes above resistance | Bullish breakout; the current range is invalidated. |
| Candle closes below support | Bearish breakout; the current range is invalidated. |
| Wick crosses a boundary, but candle closes inside | Potential liquidity sweep; no breakout by that candle. |
| Candle closes exactly on a boundary | No close beyond the boundary; breakout not established. |
| Candle closes outside, then price returns inside | A breakout occurred; the subsequent re-entry requires reassessment. Exact failed-breakout rules remain to be defined. |

!!! important "A wick is not enough"
    The decisive event is a candle closure beyond the range. The presence of an FVG is not required for the breakout itself.

For a converging triangle or wedge, the projected lines should not be treated as a continuing range after they intersect. If the structure reaches the intersection without a clear breakout, reassess the boundaries rather than extending them past the apex.

## What happens after invalidation?

The range no longer serves as the active enclosing structure. The relevant post-breakout POI depends on the breakout type:

- **Non-FVG breakout:** the former resistance may become support, or former support may become resistance. The broken boundary is the usual last-kiss reference.
- **FVG breakout:** the associated FVG becomes the expected last-kiss reference, subject to its own rules.
- **Liquidity-sweep breakout:** where an initial sweep is followed by consolidation and a subsequent qualifying close beyond the boundary, focus shifts to the qualifying array or candlestick formation, rather than the original broken line.

A last kiss is an anticipated retest, not a requirement for establishing that the range has already been broken.

See [Breakout](breakout.md) for the complete breakout classification, last kiss and role reversal.

## Key considerations

- A range can be horizontal, directional, contracting or expanding.
- The geometry is determined by the relationship between the actual swing points.
- The invalidation rule applies to all five illustrated range variants.
- The precise tolerance for approximately equal highs, parallel boundaries and zone width remains to be defined within the model.
