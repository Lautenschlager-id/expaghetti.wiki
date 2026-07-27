## Recursive Groups
Expaghetti implements PCRE-style recursion, allowing you to parse deeply nested structures, such as parentheses or balanced expressions, by executing the logic of a group from within itself.

| Syntax | Description |
| :-: | - |
| `(?R)` or `(?0)` | **Whole-pattern recursion.** Recursively evaluates the entire regular expression from the beginning. |
| `(?n)` | **Numbered recursive group.** Recursively evaluates the logic of the Nth capturing group (where N >= 1). |
| `(?&name)` | **Named recursive group.** Recursively evaluates the logic of the named capturing group. |

> [!WARNING]
> Recursive groups are strictly evaluated to match nested structures. They do **not** capture values themselves on subsequent iterations. They simply execute the parsing tree defined at their target.

### Examples
```lua
-- Whole-pattern recursion to match perfectly nested parentheses
-- (?:[^()]+|\(?R\))*
local pattern = [[^\((?:[^()]+|(?R))*\)$]]
print(Expaghetti.test(pattern, "(a(b)c)")) -- true
print(Expaghetti.test(pattern, "(a(bc)")) -- false (imbalanced)

-- Numbered recursion to match an 'A' wrapped in equal numbers of 'x' and 'y'
-- e.g. xxAyy
local pattern = [[(x(?1)?y|A)]]
print(Expaghetti.test(pattern, "xxAyy")) -- true
print(Expaghetti.test(pattern, "xAyy")) -- false
```
