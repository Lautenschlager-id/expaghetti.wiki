## Quantifier

Quantifiers specify how many times the preceding expression must match. Every quantifier is **greedy** by default, meaning it matches as much as possible while still allowing the overall expression to succeed.

## Greedy Quantifiers

| Syntax | Equivalent | Description |
| :-: | :-: | - |
| `*` | `{0,}` | Matches zero or more occurrences of the preceding expression. |
| `+` | `{1,}` | Matches one or more occurrences of the preceding expression. |
| `?` | `{0,1}` | Matches zero or one occurrence of the preceding expression. |
| `{n}` | — | Matches exactly `n` occurrences. |
| `{n,}` | — | Matches at least `n` occurrences. |
| `{,m}` | — | Matches at most `m` occurrences. |
| `{n,m}` | — | Matches between `n` and `m` occurrences (inclusive). |

## Lazy Quantifiers

Appending `?` to a quantifier makes it **lazy**, causing it to match the shortest possible sequence instead of the longest.

| Syntax | Description |
| :-: | - |
| `*?` | Lazy zero-or-more. |
| `+?` | Lazy one-or-more. |
| `??` | Lazy zero-or-one. |
| `{...}?` | Lazy explicit quantifier. |

## Possessive Quantifiers

Appending `+` to a quantifier makes it **possessive**. A possessive quantifier never backtracks. Once it consumes characters, they cannot be surrendered to satisfy the remainder of the expression.

| Syntax | Description |
| :-: | - |
| `*+` | Possessive zero-or-more. |
| `++` | Possessive one-or-more. |
| `?+` | Possessive zero-or-one. |
| `{...}+` | Possessive explicit quantifier. |

### Examples

```lua
-- Zero or more
local match = Expaghetti.match("ab*c", "abbbc")
print(match.value) -- "abbbc"

-- One or more
local match = Expaghetti.match("ab+c", "abbbc")
print(match.value) -- "abbbc"

-- Zero or one
local match = Expaghetti.match("colou?r", "color")
print(match.value) -- "color"

local match = Expaghetti.match("colou?r", "colour")
print(match.value) -- "colour"

-- Exactly n occurrences
local match = Expaghetti.match("%d{4}", "Year: 2026")
print(match.value) -- "2026"

-- At least n occurrences
local match = Expaghetti.match("a{2,}", "aaaa")
print(match.value) -- "aaaa"

-- At most m occurrences
local match = Expaghetti.match("a{,2}", "aaaa")
print(match.value) -- "aa"

-- Between n and m occurrences
local match = Expaghetti.match("%d{2,4}", "123456")
print(match.value) -- "1234"

-- Greedy quantifier
local match = Expaghetti.match("<.+>", "<first><second>")
print(match.value) -- "<first><second>"

-- Lazy quantifier
local match = Expaghetti.match("<.+?>", "<first><second>")
print(match.value) -- "<first>"

-- Lazy explicit quantifier
local match = Expaghetti.match("a{2,5}?", "aaaaaa")
print(match.value) -- "aa"

-- Lazy zero-or-one
local match = Expaghetti.match("ba??a", "baa")
print(match.value) -- "ba"

-- Possessive quantifier succeeds
local match = Expaghetti.test("a+mo", "aaamo")
print(match) -- true

-- Possessive quantifier prevents backtracking
local match = Expaghetti.test("a++amo", "aaamo")
print(match) -- false

-- Possessive explicit quantifier
local match = Expaghetti.test("a{2,4}+aa", "aaaa")
print(match) -- false
-- {2,4}+ consumes all four 'a' characters and refuses to backtrack.

-- Lazy zero-or-one
local match = Expaghetti.match("colou??r", "colour")
print(match.value) -- "color"
-- 'u??' prefers zero occurrences, so it matches "color" instead of "colour".
```