# Fair Value Gap (FVG)

A Fair Value Gap is a three-candle price imbalance
associated with a displacement in price delivery.

## Formation

### Bullish FVG

Formed when the high of candle 1 is below the low
of candle 3.

![Bullish FVG](../assets/diagrams/repricing-zones/fvg.drawio)

### Bearish FVG

Formed when the low of candle 1 is above the high
of candle 3.

![Bearish FVG](../assets/diagrams/repricing-zones/fvg.drawio)

## Zone Marking

Three levels of an FVG are important:

- Upper boundary.
- Consequent Encroachment (CE).
- Lower boundary.

Greater emphasis is placed on the CE, which
represents the 50% level of the FVG.

## Qualification

Under the LDM, an FVG must lead to at least one
of the following:

- Market Structure Shift (MSS).
- Change in State of Delivery (CISD).
- Displacement across a key Point of Interest (POI).

## Checkmarks

### Checkmark 1 — Proportionality

The height of the FVG must be greater than each
of the two portions of candle 2's body extending
beyond the respective FVG boundaries.

Both ends must be measured independently.

Let:

- **F** = FVG height.
- **A** = First body-end extension.
- **B** = Second body-end extension.

The condition is satisfied when F > A and F > B.

Equality does not satisfy this checkmark.

![Bullish Checkmark 1](../assets/diagrams/repricing-zones/fvg.drawio)

![Bearish Checkmark 1](../assets/diagrams/repricing-zones/fvg.drawio)

## Invalidations and Considerations

### 1. Partial Mitigation Before CE

When price taps into an FVG without reaching its
CE and subsequently continues in the original
direction, the FVG must be reassessed.

The reassessment involves:

1. Redrawing the FVG using the extreme of the tap
   as the new boundary.
2. Retaining the opposite original boundary.
3. Recalculating the CE.
4. Remeasuring both body-end extensions using
   the original candle 2.
5. Reapplying Checkmark 1.

If the remaining FVG fails Checkmark 1, it loses
its qualification under the LDM.

![Bullish Shallow Tap Redraw](../assets/diagrams/repricing-zones/fvg.drawio)

![Bearish Shallow Tap Redraw](../assets/diagrams/repricing-zones/fvg.drawio)

!!! important
    An FVG may lose its qualification even when
    price has not reached its original CE.

### 2. FVGs Paired with Opening Gaps

When an opening gap exists between the close of
candle 2 and the open of candle 3, the entire
opening gap must be contained within the FVG.

Partial coverage does not satisfy this condition.

![Bullish Opening Gap Coverage](../assets/diagrams/repricing-zones/fvg.drawio)

![Bearish Opening Gap Coverage](../assets/diagrams/repricing-zones/fvg.drawio)

!!! note
    Opening gap coverage does not replace
    Checkmark 1. Both conditions must be satisfied.