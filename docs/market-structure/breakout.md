---
title: Breakout
---

# Breakout

A breakout is a candle closure beyond the support or resistance zone that defines a previously established range.

- A **bullish breakout** requires a candle close above the resistance zone.
- A **bearish breakout** requires a candle close below the support zone.

A wick moving beyond the boundary without a close beyond it does not qualify as a breakout. For a channel, evaluate the closing price against the sloping boundary at the time of that candle. See [Range](range.md) for the construction of these boundaries.

!!! important
    An FVG is not a prerequisite for a breakout. The candle closure beyond the relevant boundary is the defining requirement.

## Types of breakout

### 1. Non-FVG breakout

The range boundary is broken by a candle close without an FVG associated with the breakout formation. The last kiss is expected at the broken support or resistance zone.

#### Bullish non-FVG breakout

![Bullish Breakout](../assets/diagrams/market-structure/breakout.drawio)

The broken resistance becomes the potential new support zone. The illustrated last kiss returns to that zone from above.

#### Bearish non-FVG breakout

![Bearish Breakout](../assets/diagrams/market-structure/breakout.drawio)

The broken support becomes the potential new resistance zone. The illustrated last kiss returns to that zone from below.

### 2. FVG breakout

The range boundary is broken by a candle close and the breakout is associated with the formation of a Fair Value Gap (FVG). An FVG involved in such a formation is assessed according to the existing LDM FVG rules and checkmarks.

The last kiss is expected at the FVG rather than necessarily at the original broken range boundary.

#### Bullish FVG breakout

![Bullish FVG Breakout](../assets/diagrams/market-structure/breakout.drawio)

#### Bearish FVG breakout

![Bearish FVG Breakout](../assets/diagrams/market-structure/breakout.drawio)

### 3. Liquidity-sweep breakout

A liquidity-sweep breakout occurs when the initial candle sweeps an established range boundary but closes on the original side of it. Following a short-term consolidation, a subsequent candle closes beyond the swept boundary and qualifies the breakout.

The breakout is not restricted to the immediately subsequent candle; the consolidation may involve additional candles. The two illustrations show the immediate subsequent-candle formations, and no fixed consolidation duration is defined.

#### Sequence

1. Identify the relevant swing high or swing low defining the range boundary.
2. The first candle sweeps the boundary without establishing a breakout by candle closure.
3. Price consolidates briefly, and a subsequent candle closes beyond the boundary.
4. Identify the qualifying array or candlestick formation at the breakout area.
5. Transfer focus from the original broken line to that formation as the new POI.

The old breakout line ceases to be the reference for the last kiss in this variation. For example, a swept swing high is not retained as the new support reference merely because a subsequent candle breaks it. The associated order block or engulfing candlestick formation takes precedence over the original swing level.

![Liquidity Sweep Breakout](../assets/diagrams/market-structure/breakout.drawio)

The illustrations show an order block and an engulfing formation as the new POI. The engulfing example marks the first candle's range, as shown in the supplied sketch. Each array or formation is assessed using its own LDM criteria. The bearish counterpart follows the mirrored principle: a sweep of support, a subsequent close below support, and a new qualifying POI.

!!! important
    The initial sweep alone does not qualify as a breakout. The subsequent candle closure establishes it. The change in POI is the defining distinction of this type.

## Last kiss

The last kiss is the anticipated post-breakout retracement to the relevant area of interest before price potentially continues in the direction of the breakout. The return is also described as a retest.

Its expected location is determined by the type of breakout:

| Breakout type | Expected last-kiss location |
| --- | --- |
| Bullish non-FVG | Broken resistance zone |
| Bearish non-FVG | Broken support zone |
| Bullish FVG | Bullish FVG associated with the breakout |
| Bearish FVG | Bearish FVG associated with the breakout |

### Support and resistance role reversal

Following a bullish breakout, the former range resistance may act as support when revisited from above. Following a bearish breakout, the former range support may act as resistance when revisited from below. This change of role is the basis for the broken-level last kiss in a non-FVG breakout.

When an FVG is involved, the anticipated last-kiss location is instead the associated FVG; price need not return all the way to the broken boundary in the illustrated scenario.

!!! note
    A last kiss is an expected retracement, not a condition required to establish that a breakout has already occurred. Neither a retest nor subsequent continuation is guaranteed.

## Breakout alternatives and invalidation considerations

- **Wick-only excursion:** price crosses the range boundary but closes on the original side. No breakout is established by that candle. The excursion may resemble a liquidity sweep.
- **Break followed by re-entry:** a candle first closes outside the range and establishes a breakout; subsequent price returns inside the range. The precise LDM invalidation rules for this scenario remain to be defined.

![Bullish Breakout Alternatives](../assets/diagrams/market-structure/breakout.drawio)

![Bearish Breakout Alternatives](../assets/diagrams/market-structure/breakout.drawio)

## Retracement considerations

The original LDM notes anticipate relatively shallow retracement in breakout setups compared with reversal setups. This is a research observation, not a quantified threshold or a guaranteed outcome.

## Relationship to structural events

A breakout is defined by closing beyond a range boundary. It does not automatically establish an MSS, CISD or BOS; those events are evaluated using their own definitions.

See [Structural Events](structural-events.md) and [Mitigation](../market-analysis/mitigation.md).
