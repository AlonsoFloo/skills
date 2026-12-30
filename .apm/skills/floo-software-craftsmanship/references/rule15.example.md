# Rule 15: One Level of Abstraction per Function — Reference Examples

Deep dive for [SKILL.md — Rule 15](../SKILL.md).

______________________________________________________________________

## Comments That Mark Phases

Comments that title each block usually name the missing functions.

**❌ DON'T**

```swift
func checkout(_ cart: Cart) async throws -> Receipt {
    // compute total
    var total = Decimal.zero
    for line in cart.lines {
        total += line.price * Decimal(line.quantity)
    }

    // pay
    let payment = try await gateway.charge(total)
    return Receipt(payment: payment)
}
```

**✅ DO**

```swift
func checkout(_ cart: Cart) async throws -> Receipt {
    let payment = try await gateway.charge(cart.total)
    return Receipt(payment: payment)
}
```

## Long but Fine

A long function that only lists steps, or an exhaustive `when` / `switch` with
one simple line per case, already reads at one level. Leave it whole.
