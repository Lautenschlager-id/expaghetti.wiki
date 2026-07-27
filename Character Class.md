## Character Class
Character classes delimit specific sets without the need of typing them directly.<br>
By using an upper case class, the expected behavior will be exactly the opposite of the real effect, reading `%A` as `anything but %a`.

| Class    | Effect                                                                                                                                                        |
| :-:      | -                                                                                                                                                             |  
| %a       | Matches insensitive case letters, equivalent to `[a-zA-Z]`.                                                                                                   |
| %c       | Matches any control character, equivalent to `[\0-\31\127]`.                                                                                                  |
| %d       | Matches integer numbers, equivalent to `[0-9]`.                                                                                                               |
| %h or %x | Matches a hexadecial number, equivalent to `[0-9a-fA-F]`.                                                                                                    |
| %l       | Matches lower case letters, equivalent to `[a-z]`.                                                                                                            |
| %p       | Matches any punctuation character, equivalent to ``[!-/:-@[-`{-~]``.                                                                                          |
| %s       | Matches any whitespace character, equivalent to `[\f\n\r\t ]`.                                                                                                |
| %u       | Matches upper case letters, equivalent to `[A-Z]`.                                                                                                            |
| %w       | Matches any alphanumeric character, equivalent to `[a-zA-Z0-9_]` or `[%a%d_]`.                                                                                |
| .        | Matches any character but EOL (end of line), equivalent to `[^\r\n]`.                                                                                         |
| %%       | Represents the literal character '%'.                                                                                                                         |
| %magic   | Represents the [[Magic Character]] as literal.                                                                                                                |
| %1 - %9  | [Capture Reference](Group#standard-groups) — matches the exact string captured by the Nth group.                                                                            |
| %k\<name\> | [Named Capture Reference](Group - Named) — matches the exact string captured by the named group.                                                                    |
| %bxy     | **Balanced Match** — matches a sequence starting with `x` and ending with `y`, allowing for nesting.                                                  |
| %f[set]  | [Frontier Boundary](Anchor) — zero-width assertion that matches when moving from a character not in the set to one in the set.                              |
| %F[set]  | [Non-Frontier Boundary](Anchor) — zero-width assertion that matches when both sides share the same set membership.                                          |

### Examples
```lua
-- Matching only numbers
local match = Expaghetti.match("%d+", "order 123")
print(match.value) -- "123"

-- Matching anything but whitespace (using the uppercase counterpart)
local match = Expaghetti.match("%S+", "hello world")
print(match.value) -- "hello"

-- Balanced match for nested curly braces
local match = Expaghetti.match("%b{}", "function() { return { 1, 2 }; }")
print(match.value) -- "{ return { 1, 2 }; }"
```
