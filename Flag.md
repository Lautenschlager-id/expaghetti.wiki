## Flag
Flags change the behavior of the regex in specific situations.

| Flag     | Behavior                                                                                                        |
| :-:      | -                                                                                                               |
| i        | Enables the _insensitive case mode_ that ignores both lower and upper cases during the regex match.             |
| ~~g~~    | _Global mode_. Will be implemented with the [[Function]] `gmatch`.                                              |
| m        | Enables the _multiline mode_ that treats each line as a different string. ([[Anchor]]s' behavior gets modified) |
| u        | Enables the _unicode/utf8 mode_ that treats strings as UTF8 and not as ASCII.                                   |
| ~~y~~    | _Sticky mode_. Is not necessary for Lua, but might get an implementation as a field and not as a flag.          |