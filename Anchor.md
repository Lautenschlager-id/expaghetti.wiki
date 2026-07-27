## Anchor
Anchors are zero-width assertions that match specific positions within the string, rather than consuming characters.

| Anchor     | Effect |
| :-:        | -      |
| `^`        | Matches the beginning of the string, or of the line if the [[Flag]] `m` is being used. |
| `$`        | Matches the end of the string, or of the line if the [[Flag]] `m` is being used. |
| `%bxy`     | **Balanced Match** — matches a balanced sequence starting with `x` and ending with `y`, correctly accounting for nested occurrences. (e.g. `%b()` matches `(a(b)c)`) |
| `%f[set]`  | **Frontier (Boundary)** — a zero-width assertion that matches at a position where the previous character does **not** belong to `set` and the current character **does** (or vice-versa). Generalizes regex `\b` to any character set. `%f[%w]` is equivalent to `\b`. |
| `%F[set]`  | **Non-Frontier** — the complement of `%f[set]`. Matches at a position where both sides belong to the same membership relative to `set` (both inside or both outside). Generalizes regex `\B`. |

### Examples
```lua
-- Start anchor ensures the match only happens at the very beginning
local match = Expaghetti.test("^hello", "well hello there")
print(match) -- false

-- Balanced match for nested curly braces
local match = Expaghetti.match("%b{}", "function() { return { 1, 2 }; }")
print(match.value) -- "{ return { 1, 2 }; }"

-- Frontier boundary ensures we match the whole word 'cat', not 'category'
local match = Expaghetti.match("%f[%w]cat%f[%W]", "category")
print(match) -- nil
```