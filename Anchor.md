## Anchor
Anchors are zero-width assertions that match specific positions within the string, rather than consuming characters.

| Anchor     | Effect |
| :-:        | -      |
| `^`        | Matches the beginning of the string, or of the line if the [[Flag]] `m` is being used. |
| `$`        | Matches the end of the string, or of the line if the [[Flag]] `m` is being used. |
| `%f[set]`  | **Frontier (Boundary)** — a zero-width assertion that matches at a position where the previous character does **not** belong to `set` and the current character **does** (or vice-versa). For example, `%f[%w]` creates a boundary between word and non-word characters. |
| `%F[set]`  | **Non-Frontier** — the complement of `%f[set]`. Matches at a position where both sides belong to the same membership relative to `set` (both inside or both outside). For example, `%F[%w]` ensures a match occurs entirely within a word or entirely outside a word. |

### Examples
```lua
-- Start anchor ensures the match only happens at the very beginning
local match = Expaghetti.test("^hello", "well hello there")
print(match) -- false

-- Frontier boundary ensures we match the whole word 'cat', not 'category'
local match = Expaghetti.match("%f[%w]cat%f[%W]", "category")
print(match) -- nil
```