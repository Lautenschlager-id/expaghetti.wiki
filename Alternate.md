## Alternate
Alternation acts as a boolean OR operator, matching any one of the specified branches.<br>
When used inside a group, alternation is isolated to that group's scope. Otherwise, it divides the entire expression into separate branches.

They will behave with backtracking when more than one alternative gets matched. To avoid this behavior, an [Atomic group](Group#atomic) has to be used.

| Syntax | Description |
| :-: | - |
| `(a\|b\|c)` | Matches `a`, `b`, or `c`. |
| `h(i\|ey\|)` | Matches `hi`, `hey`, or `h` (an empty branch matches nothing). |

### Examples
```lua
-- Matching any of three options
local match = Expaghetti.match("cat|dog|bird", "I have a dog")
print(match.value) -- "dog"

-- Using alternation inside a group to isolate scope
local match = Expaghetti.match("I love (apples|oranges)", "I love oranges")
print(match.captures[1].value) -- "oranges"
```