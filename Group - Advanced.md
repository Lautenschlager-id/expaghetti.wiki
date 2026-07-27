## Advanced Groups
Expaghetti supports advanced groups for fine-tuning backtracking logic, preventing capture pollution, and documenting expressions.

| Syntax | Description |
| :-: | - |
| `(?>abc)` | **Atomic group.** Evaluates `abc` as a single unit. Once it successfully matches, it discards any backtracking alternatives within it. This is highly effective at preventing catastrophic backtracking. |
| `(?\|abc\|def)` | **Branch reset group.** Groups alternatives (`abc` or `def`) but resets the capture group numbering across all branches. This means the first capture in branch A and the first capture in branch B will both be assigned to index 1. |
| `(?# comment )` | **Inline comment.** The parser entirely ignores the contents of this group. Useful for documenting complex regular expressions. |

### Examples
```lua
-- Atomic Group
-- "a+" matches "aaa". Because it's atomic, it will not surrender the last "a" during backtracking.
-- Therefore, the subsequent "a" fails to match.
local match = Expaghetti.test("(?>a+)a", "aaaa")
print(match) -- false

-- Branch Reset Group
-- Whether it matches the first or second branch, the resulting capture is always at index 1.
local match = Expaghetti.match("(?|(apple)|(orange))", "orange")
print(match.captures[1].value) -- "orange"

-- Inline Comment
local match = Expaghetti.test("hello(?# this is just a greeting ) world", "hello world")
print(match) -- true
```
