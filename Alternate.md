## Alternate
Alternation acts as a boolean OR operator, matching any one of the specified branches.<br>
When used inside a group, alternation is isolated to that group's scope. Otherwise, it divides the entire expression into separate branches.

They will behave with backtracking when more than one alternative gets matched. To avoid this behavior, an [Atomic group](Group#atomic) has to be used.

- **(a|b|c)** → Matches `a`, `b`, or `c`.
- **hi|b|c** → Matches `hi`, `b`, or `c`.
- **h(i|ey|)** → Matches `hi`, `hey`, and `h`