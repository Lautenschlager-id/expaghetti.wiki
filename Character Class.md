## Character Class
Character classes delimit specific sets without the need of typing them directly.<br>
By using an upper case class, the expected behavior will be exactly the opposite of the real effect, reading `%A` as `anything but %a`.

| Class    | Effect                                                                                                                                                        |
| :-:      | -                                                                                                                                                             |  
| `%a`       | Matches insensitive case letters, equivalent to `[a-zA-Z]`.                                                                                                   |
| `%c`       | Matches any control character, equivalent to `[\0-\31\127]`.                                                                                                  |
| `%d`       | Matches integer numbers, equivalent to `[0-9]`.                                                                                                               |
| `%h` or `%x` | Matches a hexadecial number, equivalent to `[0-9a-fA-F]`.                                                                                                    |
| `%l`       | Matches lower case letters, equivalent to `[a-z]`.                                                                                                            |
| `%p`       | Matches any punctuation character, equivalent to ``[!-/:-@[-`{-~]``.                                                                                          |
| `%s`       | Matches any whitespace character, equivalent to `[\f\n\r\t ]`.                                                                                                |
| `%u`       | Matches upper case letters, equivalent to `[A-Z]`.                                                                                                            |
| `%w`       | Matches any alphanumeric character, equivalent to `[a-zA-Z0-9_]` or `[%a%d_]`.                                                                                |
| `.`        | Matches any character but EOL (end of line), equivalent to `[^\r\n]`.                                                                                         |
| `%%`       | Represents the literal character '%'.                                                                                                                         |
| `%magic`   | Represents the [[Magic Character]] as literal.                                                                                                                |
| `%1` - `%9`  | [Capture Reference](Group%20-%20Standard) — matches the exact string captured by the Nth group.                                                                            |
| `%k<name>` | [Named Capture Reference](Group%20-%20Named) — matches the exact string captured by the named group.                                                                    |
| `%bxy`     | **Balanced Match** — matches a sequence starting with `x` and ending with `y`, allowing for nesting.                                                  |
| `%f[set]`  | [Frontier Boundary](Anchor) — zero-width assertion that matches when moving from a character not in the set to one in the set.                              |
| `%F[set]`  | [Non-Frontier Boundary](Anchor) — zero-width assertion that matches when both sides share the same set membership.                                          |

### Examples
```lua
-- %a: Letters (case-insensitive) / %A: Non-letters
local match_a = Expaghetti.match("%a+", "123 apples")
print(match_a.value) -- "apples"
local match_A = Expaghetti.match("%A+", "apples 123")
print(match_A.value) -- " 123"

-- %c: Control characters / %C: Non-control characters
local match_c = Expaghetti.match("%c", "hello\nworld")
print(match_c.value) -- "\n"
local match_C = Expaghetti.match("%C+", "\nhello\n")
print(match_C.value) -- "hello"

-- %d: Digits / %D: Non-digits
local match_d = Expaghetti.match("%d+", "order 123")
print(match_d.value) -- "123"
local match_D = Expaghetti.match("%D+", "123 apples")
print(match_D.value) -- " apples"

-- %x (or %h): Hexadecimal / %X: Non-hexadecimal
local match_x = Expaghetti.match("%x+", "color #FF00aa")
print(match_x.value) -- "FF00aa"
local match_X = Expaghetti.match("%X+", "FF00aa!")
print(match_X.value) -- "!"

-- %l: Lowercase letters / %L: Non-lowercase letters
local match_l = Expaghetti.match("%l+", "HELLO world")
print(match_l.value) -- "world"
local match_L = Expaghetti.match("%L+", "hello WORLD")
print(match_L.value) -- " WORLD"

-- %p: Punctuation / %P: Non-punctuation
local match_p = Expaghetti.match("%p+", "wow!!! yay")
print(match_p.value) -- "!!!"
local match_P = Expaghetti.match("%P+", "wow!!!")
print(match_P.value) -- "wow"

-- %s: Whitespace / %S: Non-whitespace
local match_s = Expaghetti.match("%s+", "hello world")
print(match_s.value) -- " "
local match_S = Expaghetti.match("%S+", "hello world")
print(match_S.value) -- "hello"

-- %u: Uppercase letters / %U: Non-uppercase letters
local match_u = Expaghetti.match("%u+", "hello WORLD")
print(match_u.value) -- "WORLD"
local match_U = Expaghetti.match("%U+", "HELLO world")
print(match_U.value) -- " world"

-- %w: Alphanumeric / %W: Non-alphanumeric
local match_w = Expaghetti.match("%w+", "user_name_123!")
print(match_w.value) -- "user_name_123"
local match_W = Expaghetti.match("%W+", "user_name_123!")
print(match_W.value) -- "!"

-- . (Wildcard): Any character except newline
local match = Expaghetti.match("a.c", "abc and axc")
print(match.value) -- "abc"

-- %%: Literal percent sign
local match = Expaghetti.match("%d+%%", "I am 100% sure")
print(match.value) -- "100%"

-- %magic: Escaping magic characters
local match = Expaghetti.match("%$%d+", "costs $5")
print(match.value) -- "$5"

-- %1: Capture reference
local match = Expaghetti.test("([a-z])%1", "wood")
print(match) -- true (matches 'oo')

-- %k<name>: Named capture reference
local match = Expaghetti.test("(?<quote>['\"]).*?%k<quote>", "\"hello\"")
print(match) -- true

-- %bxy: Balanced match
local match = Expaghetti.match("%b{}", "function() { return { 1, 2 }; }")
print(match.value) -- "{ return { 1, 2 }; }"
```
