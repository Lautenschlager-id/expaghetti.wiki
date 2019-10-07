## Alternate
Alternates will match one of the alternatives set in the expression. Works like a boolean OR operator.<br>
Use them inside groups to limit their ranges. They will transform the whole expression into alternatives, it's not char-by-char.

They will behave with backtracking when more than one alternative gets matched. To avoid this behavior, an [Atomic group](Group#atomic) has to be used.

- **(a|b|c)** → Matches `a`, `b`, or `c`.
- **hi|b|c** → Matches `hi`, `b`, or `c`.
- **h(i|ey|)** → Matches `hi`, `hey`, and `h`