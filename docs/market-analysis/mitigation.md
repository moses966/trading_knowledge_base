---
title: Mitigation
---

# Mitigation

Mitigation is the return of price to a previously identified Point of Interest (POI) or key zone. Within the LDM, this interaction is assessed through the price action formed at the area rather than the touch alone.

A mitigation event describes an observed interaction with a zone; it does not, by itself, establish the direction of the subsequent price movement.

## Timeframe hierarchy for judging mitigation

The timeframe on which mitigation is assessed is determined by the timeframe of the POI.

| POI timeframe | Mitigation assessment timeframe |
| --- | --- |
| Quarterly (3M) | Monthly (1M) |
| Monthly (1M) | Weekly (1W) |
| Weekly (1W) | Daily (1D) |
| Daily (1D) | H1 |
| H4 | M15 |
| H1 | M5 |

!!! important
    This hierarchy determines where to judge the mitigation. It is distinct from the lower-timeframe hierarchy used to inspect a spinning bar after identification.

## Types of mitigation

Mitigation is classified by the number of candles interacting with the same key zone on the assessment timeframe.

### 1. Single candle mitigation

Price approaches a previously identified POI, one candle interacts with the zone, and the subsequent price action moves away without a second consecutive candle touching the same zone in the illustrated formation.

The two subtypes are the pin bar and the spinning top/bottom. In both cases, the dominant wick interacts with the key zone. The wick-to-body ratio distinguishes the two patterns.

#### Pin bar

The dominant wick measures at least three times the candle body. An upper-wick pin bar interacts with a zone above price; a lower-wick pin bar interacts with a zone below price.

![Single Candle - Pin Bar](../assets/diagrams/market-analysis/mitigation.drawio)

#### Spinning top / bottom

The dominant wick measures more than one but less than three times the candle body. A spinning top mitigates with its upper wick, and a spinning bottom with its lower wick.

![Single Candle - Spinning Bar](../assets/diagrams/market-analysis/mitigation.drawio)

A single mitigation candle is examined on a lower timeframe for predefined patterns within its dominant wick. The following review hierarchy is primarily arranged for spinning tops and bottoms.

| Spinning bar timeframe | Lower timeframe for pattern inspection |
| --- | --- |
| Quarterly (3M) | Monthly (1M) |
| Monthly (1M) | Weekly (1W) |
| Weekly (1W) | Daily (1D) |
| Daily (1D) | H1 |
| H4 | M30 / M15 |
| H1 | M15 |
| M15 | M5 / M3 |

See [Spinning Bar](../foundations/spinning-bar.md) for the H4-to-M30 illustration and details.

### 2. Double candle mitigation

Price approaches a previously identified key zone and two consecutive candles both touch that same zone. Their combined formation is then assessed against the model's already predefined patterns.

![Double Candle Mitigation](../assets/diagrams/market-analysis/mitigation.drawio)

The individual candles need not each be a pin bar or spinning bar. The relevant question is whether their combined formation constitutes one of the established patterns, such as an inside bar or engulfing bar, subject to the pattern's own criteria.

## Classification summary

| Type | Interaction with key zone | Further examination |
| --- | --- | --- |
| Single candle | One mitigation candle | Inspect lower-timeframe patterns in the wick |
| Double candle | Both candles touch the same key zone | Assess predefined two-candle patterns |

!!! note "Scope"
    These are candle-count classifications. Exact penetration thresholds, cases involving more than two candles, and how to classify a touch that reaches the far boundary of a zone remain separate rules to define.
