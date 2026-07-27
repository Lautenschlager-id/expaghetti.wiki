## Magic Character
Magic characters carry special structural meaning within an expression, unless escaped to behave as literals.

| Character | Effect                                                                                                                                                        |
| :-:       | -                                                                                                                                                             |
| $         | Matches the end of the string.                                                                                                                                |
| %         | Escapes magic characters to behave as literal characters or triggers [[Character Class]]es.                                                                   |
| (         | Opens a [[Group]].                                                                                                                                            |
| )         | Closes a [[Group]].                                                                                                                                           |
| *         | Matches zero or more occurrences of the preceding expression. If set after `*`, `+`, or `?` its behavior is switched to **possessive** <sub>(@[[Quantifier]])</sub>. |
| +         | Matches one or more occurrences of the preceding expression. If set after `*`, `+`, or `?` its behavior is switched to **possessive** <sub>(@[[Quantifier]])</sub>. |
| ,         | Splits the arguments of a [[Quantifier]] and only is special inside [[Quantifier]]s.                                                                          |
| -         | Delimits a **range** <sub>(@[[Set]])</sub> and only is special inside [[Set]]s.                                                                               |
| .         | Represents any character but EOL (end of line).                                                                                                               |
| ?         | Matches zero or one occurrences of the preceding expression. If set after `*`, `+`, or `?` its behavior is switched to **lazy** <sub>(@[[Quantifier]])</sub>. |
| [         | Opens a [[Set]].                                                                                                                                              |
| ]         | Closes a [[Set]].                                                                                                                                             |
| ^         | Matches the beginning of the string. If set after a `[`, its behavior is changed and negates an entire [[Set]].                                               |
| {         | Opens a [[Quantifier]].                                                                                                                                       |
| \|        | Splits/transforms the whole expression into alternatives <sub>(@[[Alternate]])</sub>, where only one needs to match.                                          |
| }         | Closes a [[Quantifier]].                                                                                                                                      |

### Examples
```lua
-- Escaping magic characters to match them literally
local match = Expaghetti.match("%$100%.00", "Cost is $100.00")
print(match.value) -- "$100.00"

-- Using the '.' wildcard
local match = Expaghetti.match("a.c", "abc and axc")
print(match.value) -- "abc"
```