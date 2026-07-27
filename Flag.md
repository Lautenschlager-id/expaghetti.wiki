## Flag
Flags change the behavior of the regex in specific situations.

| Flag     | Behavior                                                                                                        |
| :-:      | -                                                                                                               |
| `i`        | Enables the _case-insensitive mode_, treating upper and lower case letters identically during the match.              |
| `m`        | Enables the _multiline mode_ that treats each line as a different string. ([[Anchor]]s' behavior gets modified) |
| `s`        | Enables the _dot-all mode_ (single-line mode). The wildcard `.` will match any character, including newlines.   |
| `n`        | Enables the _no auto-capture mode_. Standard capturing groups `(...)` will behave as non-capturing groups `(?:...)`. Named groups will still capture. |
| `u`        | Enables UTF-8 mode for the whole expression and target string. |

### Inline and Scoped Flags
Flags can also be toggled or scoped within the expression itself using modifier group syntax. The supported flags for toggling are `i`, `m`, `s`, and `n`.

For full documentation and examples on how to apply flags inline, see [[Group - Modifier]].

The `u` flag is not supported as an inline or scoped modifier. Pass it as a
matcher/parser flag when the whole expression should be interpreted as UTF-8.

### Examples
```lua
-- 'i' flag: Case insensitivity
local isMatch = Expaghetti.test("hello", "HELLO", "i")
print(isMatch) -- true

-- 'm' flag: Multiline alters ^ and $ to match line breaks
local isMatch = Expaghetti.test("^world$", "hello\nworld\ntoday", "m")
print(isMatch) -- true

-- 's' flag: Dot-all allows the '.' wildcard to match newlines
local isMatch = Expaghetti.test("hello.world", "hello\nworld", "s")
print(isMatch) -- true

-- 'n' flag: No auto-capture turns standard groups (...) into non-capturing groups
local match = Expaghetti.match("(apple)", "apple", "n")
print(#match.captures) -- 0

-- 'u' flag: UTF-8 mode evaluates multi-byte characters correctly
local match = Expaghetti.match(".", "🚀", "u")
print(match.value) -- "🚀" (Without 'u', it would only match the first byte)
```
