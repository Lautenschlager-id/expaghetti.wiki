## Flag
Flags change the behavior of the regex in specific situations.

| Flag     | Behavior                                                                                                        |
| :-:      | -                                                                                                               |
| i        | Enables the _insensitive case mode_ that ignores both lower and upper cases during the regex match.             |
| ~~g~~    | _Global mode_. Will be implemented with the [[Function]] `gmatch`.                                              |
| m        | Enables the _multiline mode_ that treats each line as a different string. ([[Anchor]]s' behavior gets modified) |
| s        | Enables the _dot-all mode_ (single-line mode). The wildcard `.` will match any character, including newlines.   |
| n        | Enables the _no auto-capture mode_. Standard capturing groups `(...)` will behave as non-capturing groups `(?:...)`. Named groups will still capture. |
| u        | Enables UTF-8 mode for the whole expression and target string. |
| ~~y~~    | _Sticky mode_. Is not necessary for Lua, but might get an implementation as a field and not as a flag.          |

### Inline and Scoped Flags
Flags can be toggled or scoped within the expression itself using group syntax. The supported flags for toggling are `i`, `m`, `s`, and `n`.

- **`(?i)`** → **Inline Toggle:** Enables the `i` flag for the remainder of the current scope.
- **`(?-i)`** → **Inline Disable Toggle:** Disables the `i` flag for the remainder of the current scope.
- **`(?i-m)`** → Multiple flags can be enabled or disabled simultaneously (e.g., enables `i`, disables `m`).
- **`(?i:abc)`** → **Scoped Modifiers:** Enables the `i` flag only for the contents of the group `abc`. The previous flag state is restored when the group closes.
- **`(?-i:abc)`** → **Scoped Modifiers:** Disables the `i` flag only for the contents of the group. Multiple flags can be combined (e.g., `(?i-m:abc)`).

The `u` flag is not supported as an inline or scoped modifier. Pass it as a
matcher/parser flag when the whole expression should be interpreted as UTF-8.
