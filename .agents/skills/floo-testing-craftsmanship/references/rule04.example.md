# Rule 4: A Test Must Fail When the Behavior Breaks — Reference Examples

Deep dive for [SKILL.md — Rule 4](../SKILL.md).

______________________________________________________________________

## Proving It

1. Run the test on the finished code: it passes.
1. Break the behavior the test claims to protect. For a bug fix, undo the fix.
1. Run only that test: it must fail on its assertion, not on a compile error.
1. Restore the code, check that the diff no longer contains the break, and run
   the test again.

If the test still passes at step 3, fix the test before going on.

## Useful Ways to Break the Code

| Code        | Break                |
| ----------- | -------------------- |
| Comparison  | `>=` becomes `>`     |
| Condition   | Negate it            |
| Calculation | `+` becomes `-`      |
| Result      | Return a fixed value |

## When to Skip It

Skip it for wiring, layout and plain data mapping. The proof costs more than it
protects there.
