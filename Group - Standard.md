## Standard Groups
Standard groups allow you to isolate expressions, capture extracted string sequences, and refer back to them.

| Syntax | Description |
| :-: | - |
| `(abc)` | **Standard group.** Groups `a`, `b` and `c` together, capturing the result as a single value. |
| `(?:abc)` | **Non-capturing group.** Groups `a`, `b` and `c` together without capturing the result. Useful for grouping alternatives or applying quantifiers without polluting the capture table. |
| `()` | **Position capture.** Captures the current string index at the time it matches. (Similar to Lua's `()`). |
| `%n` | **Capture reference.** Matches exactly what the Nth group previously captured. <sub>(1 <= n <= 9)</sub> |

### Examples
```lua
-- Capturing parts of a date
local match = Expaghetti.match("(%d+)-(%d+)-(%d+)", "2024-05-12")
print(match.captures[1].value) -- "2024"
print(match.captures[2].value) -- "05"
print(match.captures[3].value) -- "12"

-- Non-capturing group with an alternate
local match = Expaghetti.match("(?:apple|orange) juice", "orange juice")
-- The group successfully matched "orange" but did not capture it, so captures is empty.
print(#match.captures) -- 0

-- Capture reference (checking for repeated words)
local match = Expaghetti.test("([a-z]+) %1", "hello hello")
print(match) -- true

-- Position capture
local match = Expaghetti.match("()world", "hello world")
print(match.captures[1].value) -- 7
```
