## Flag
Flags change the behavior of the regex in specific situations.

| Flag     | Behavior                                                                                                        |
| :-:      | -                                                                                                               |
| i        | Enables case-insensitive mode, treating upper and lower case letters identically during the match.              |
| m        | Enables the _multiline mode_ that treats each line as a different string. ([[Anchor]]s' behavior gets modified) |
| s        | Enables the _dot-all mode_ (single-line mode). The wildcard `.` will match any character, including newlines.   |
| n        | Enables the _no auto-capture mode_. Standard capturing groups `(...)` will behave as non-capturing groups `(?:...)`. Named groups will still capture. |
| u        | Enables UTF-8 mode for the whole expression and target string. |

### Inline and Scoped Flags
Flags can be toggled or scoped within the expression itself using group syntax. The supported flags for toggling are `i`, `m`, `s`, and `n`.

- **`(?i)`** → **Inline Toggle:** Enables the `i` flag for the remainder of the current scope.
- **`(?-i)`** → **Inline Disable Toggle:** Disables the `i` flag for the remainder of the current scope.
- **`(?i-m)`** → Multiple flags can be enabled or disabled simultaneously (e.g., enables `i`, disables `m`).
- **`(?i:abc)`** → **Scoped Modifiers:** Enables the `i` flag only for the contents of the group `abc`. The previous flag state is restored when the group closes.
- **`(?-i:abc)`** → **Scoped Modifiers:** Disables the `i` flag only for the contents of the group. Multiple flags can be combined (e.g., `(?i-m:abc)`).

The `u` flag is not supported as an inline or scoped modifier. Pass it as a
matcher/parser flag when the whole expression should be interpreted as UTF-8.

### Examples
```lua
-- Global flag for case insensitivity
local pattern = Expaghetti.compile("hello", "i")
print(pattern:test("HELLO")) -- true

-- Multiline flag alters ^ and $ to match line breaks
local pattern = Expaghetti.compile("^world$", "m")
print(pattern:test("hello\nworld\ntoday")) -- true
```
