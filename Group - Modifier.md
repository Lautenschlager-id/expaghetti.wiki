## Modifier Groups
Modifiers allow you to apply [[Flag]]s to specific subsections of an expression without affecting the global execution scope.

| Syntax | Description |
| :-: | - |
| `(?i-m)` | **Inline flag toggles.** Enables or disables flags from this point onward in the current group scope. You can combine enable and disable operations (e.g. `(?i-s)` enables `i` and disables `s`). |
| `(?i-m:abc)` | **Scoped modifiers.** Enables or disables flags *only* for the contents of the group `abc`. It behaves identically to a non-capturing group `(?:abc)` but temporarily overrides the execution flags. |

### Examples
```lua
-- Inline Flag Toggle (enable)
-- Enables case-insensitivity only after the toggle.
local match = Expaghetti.test("abc(?i)def", "abcDEF")
print(match) -- true

-- Inline Flag Toggle (disable)
-- Disables case-insensitivity after the toggle, even though the global flag is 'i'.
local match = Expaghetti.test("abc(?-i)def", "ABCdef", "i")
print(match) -- true

-- Scoped Modifier (enable)
-- Enables case-insensitivity strictly for the 'abc' sequence.
local match = Expaghetti.test("(?i:abc)def", "ABCdef")
print(match) -- true

-- Scoped Modifier (disable)
-- Disables case-insensitivity strictly for the 'def' sequence, even with the global 'i' flag.
local match = Expaghetti.test("abc(?-i:def)", "ABCdef", "i")
print(match) -- true

-- Fails because 'def' is outside the scope of the 'i' flag.
local match = Expaghetti.test("(?i:abc)def", "ABCDEF")
print(match) -- false
```
