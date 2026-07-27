# Magic Characters

Magic characters carry special structural meaning within a regular expression. Some are **always magic**, while others are only interpreted specially in specific contexts. Unless escaped with `%`, magic characters perform their documented behavior instead of matching themselves literally.

| Character | Meaning |
| :-: | - |
| `%` | Escapes magic characters to behave as literal characters or introduces [[Character Class]]es. |
| `$` | Matches the end of the string. |
| `^` | Matches the beginning of the string. Immediately after `[`, negates the entire [[Set]]. |
| `(` | Opens a [[Group]]. |
| `)` | Closes a [[Group]]. |
| `+` | Matches one or more occurrences of the preceding expression. When placed after another quantifier (`*`, `+`, `?`, or `{...}`), it makes that quantifier **possessive**. <sub>(@[[Quantifier]])</sub> |
| `*` | Matches zero or more occurrences of the preceding expression. When placed after another quantifier (`*`, `+`, `?`, or `{...}`), it makes that quantifier **possessive**. <sub>(@[[Quantifier]])</sub> |
| `?` | **Context-dependent:**<br>• Matches zero or one occurrence of the preceding expression.<br>• When placed after a quantifier, makes it **lazy**. <sub>(@[[Quantifier]])</sub><br>• Immediately after `(`, introduces a special [[Group]] behavior (such as non-capturing groups, lookarounds, recursion, comments, named groups, and scoped flags). |
| `,` | Separates the minimum and maximum values inside a [[Quantifier]]. |
| `-` | Delimits a range inside a [[Set]]. Within scoped flag declarations (`(?i-ms:...)`), separates enabled and disabled flags. Otherwise behaves as a literal character. |
| `.` | Matches any character except EOL (end of line). |
| `[` | Opens a [[Set]]. |
| `]` | Closes a [[Set]]. |
| `{` | Opens an explicit [[Quantifier]]. |
| `}` | Closes an explicit [[Quantifier]]. |
| `\|` | Separates alternatives, where only one branch needs to match. <sub>(@[[Alternate]])</sub> Inside a branch-reset group (`(?\|...)`), forms part of the group behavior syntax. |
| `:` | Behaves as a literal character unless used within a special group, where it denotes a non-capturing group (`(?:...)`) or separates scoped flags from the group body (`(?i:...)`). |
| `!` | Behaves as a literal character unless used within a special group, where it denotes a negative lookahead (`(?!...)`) or negative lookbehind (`(?<!...)`). |
| `=` | Behaves as a literal character unless used within a special group, where it denotes a positive lookahead (`(?=...)`) or positive lookbehind (`(?<=...)`). |
| `<` | Behaves as a literal character unless used within a special group, where it begins a named group (`(?<name>...)`) or a lookbehind assertion (`(?<=...)`, `(?<!...)`). |
| `>` | Behaves as a literal character unless used within a special group, where it denotes an atomic group (`(?>...)`) or closes a named group declaration (`(?<name>...)`). |
| `#` | Behaves as a literal character unless used within a special group, where it begins a comment (`(?#...)`). |
| `&` | Behaves as a literal character unless used within a special group, where it denotes named recursion (`(?&name)`). |
| `R` | Behaves as a literal character unless used within a special group, where it denotes recursion of the entire expression (`(?R)`). |
| `0` | Behaves as a literal character unless used within a special group, where it is an alias for whole-pattern recursion (`(?0)`). |

## Examples

```lua
-- Escaping magic characters to match them literally
local match = Expaghetti.match("%$100%.00", "Cost is $100.00")
print(match.value) -- "$100.00"

-- Using the '.' wildcard
local match = Expaghetti.match("a.c", "abc and axc")
print(match.value) -- "abc"

-- Non-capturing group
local match = Expaghetti.match("(?:cat|dog)", "dog")
print(match.value) -- "dog"

-- Named group
local match = Expaghetti.match("(?<word>%a+)", "hello")
print(match.captures.word.value) -- "hello"

-- Lazy quantifier
local match = Expaghetti.match("<.+?>", "<a><b>")
print(match.value) -- "<a>"

-- Negated set
local match = Expaghetti.match("[^0-9]+", "abc123")
print(match.value) -- "abc"
```