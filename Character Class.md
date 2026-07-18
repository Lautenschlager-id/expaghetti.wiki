## Character Class
Character classes delimit specific sets without the need of typing them directly.<br>
By using an upper case class, the expected behavior will be exactly the opposite of the real effect, reading `%A` as `anything but %a`.

| Class    | Effect                                                                                                                                                        |
| :-:      | -                                                                                                                                                             |  
| %a       | Matches insensitive case letters, equivalent to `[a-zA-Z]`.                                                                                                   |
| %c`X`    | Matches an escaped control character, and the parameter `X` needs to be a letter within `A` and `Z`. <sub>assuming `A`=`\001` and `Z`=`\026`</sub>            |
| %d       | Matches integer numbers, equivalent to `[0-9]`.                                                                                                               |
| %e`FFFF` | Matches an unicode character, and the parameter `FFFF` needs to be (a codepoint) exactly four valid hexadecimal characters. <sub>equivalent of `\uFFFF`</sub> |
| %h or %x | Matches an hexadecial number, equivalent to `[0-9a-fA-F]`.                                                                                                    |
| %l       | Matches lower case letters, equivalent to `[a-z]`.                                                                                                            |
| %p       | Matches any puntuaction character, equivalent to ``[!-/:-@[-`{-~]``.                                                                                          |
| %s       | Matches any whitespace character, equivalent to `[\f\n\r\t ]`.                                                                                                |
| %u       | Matches upper case letters, equivalent to `[A-Z]`.                                                                                                            |
| %w       | Matches any alphanumeric character, equivalent to `[a-zA-Z0-9_]` or `[%a%d_]`.                                                                                |
| .        | Matches any character but EOL (end of line), equivalent to `[^\r\n]`.                                                                                         |
| %%       | Represents the literal character '%'.                                                                                                                         |
| %magic   | Represents the [[Magic Character]] as literal.                                                                                                                |
| %1 - %9  | [[Group#standard-groups\|Capture Reference]] — matches the exact string captured by the Nth group.                                                                            |
| %k\<name\> | [[Group#named-groups\|Named Capture Reference]] — matches the exact string captured by the named group.                                                                    |
| %bxy     | [[Anchor\|Balanced Match]] — matches a sequence starting with `x` and ending with `y`, allowing for nesting.                                                  |
| %f[set]  | [[Anchor\|Frontier Boundary]] — zero-width assertion that matches when moving from a character not in the set to one in the set.                              |
| %F[set]  | [[Anchor\|Non-Frontier Boundary]] — zero-width assertion that matches when both sides share the same set membership.                                          |
