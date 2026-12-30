# Rule 14: One Decision Lives in One Place — Reference Examples

Deep dive for [SKILL.md — Rule 14](../SKILL.md).

______________________________________________________________________

## Same Decision or Same Shape?

| Case                                                        | Change one, must the other change? | Action                                |
| ----------------------------------------------------------- | ---------------------------------- | ------------------------------------- |
| Minimum password length in sign-up and reset                | Yes                                | Share it                              |
| One calculation copied for each year, only the rates differ | Yes, the calculation               | Share the calculation, pass the rates |
| Two screens with a similar save button                      | No                                 | Keep both                             |
| Two services that each register their own scheduled jobs    | No                                 | Keep both                             |

## Same Calculation, Different Data

**❌ DON'T**

```kotlin
fun shippingCost2025(weight: Double): Double {
    val tiers = listOf(Tier(1.0, 4.90), Tier(5.0, 7.90))
    return tiers.first { weight <= it.maxWeight }.price
}

fun shippingCost2026(weight: Double): Double {
    val tiers = listOf(Tier(1.0, 5.20), Tier(5.0, 8.40))
    return tiers.first { weight <= it.maxWeight }.price
}
```

**✅ DO**

```kotlin
class ShippingRates(private val tiers: List<Tier>) {
    fun cost(weight: Double): Double =
        tiers.first { weight <= it.maxWeight }.price
}
```

## Limits

Copies in separately deployed projects may have to stay. Say so next to the
copy instead of building a shared library for two lines.
