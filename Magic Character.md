## Magic Character
Magic characters carry special structural meaning within an expression, unless escaped to behave as literals.

| Character | Effect                                                                                                                                                        |
| :-:       | -                                                                                                                                                             |
| ^         | Matches the beginning of the string. If set after a `[`, its behavior is changed and negates an entire [[Set]].                                               |
| $         | Matches the end of the string.                                                                                                                                |
| [         | Opens a [[Set]].                                                                                                                                              |
| ]         | Closes a [[Set]].                                                                                                                                             |
| -         | Delimits a **range** <sub>(@[[Set]])</sub> and only is special inside [[Set]]s.                                                                               |
| (         | Opens a [[Group]].                                                                                                                                            |
| )         | Closes a [[Group]].                                                                                                                                           |
| .         | Represents any character but EOL (end of line).                                                                                                               |
| %         | Escapes magic characters to behave as literal characters or triggers [[Character Class]]es.                                                                   |
| {         | Opens a [[Quantifier]].                                                                                                                                       |
| }         | Closes a [[Quantifier]].                                                                                                                                      |
| ,         | Splits the arguments of a [[Quantifier]] and only is special inside [[Quantifier]]s.                                                                          |
| *         | Matches zero or more occurrences of the preceding expression. If set after `*`, `+`, or `?` its behavior is switched to **possessive** <sub>(@[[Quantifier]])</sub>. |
| +         | Matches one or more occurrences of the preceding expression. If set after `*`, `+`, or `?` its behavior is switched to **possessive** <sub>(@[[Quantifier]])</sub>. |
| ?         | Matches zero or one occurrences of the preceding expression. If set after `*`, `+`, or `?` its behavior is switched to **lazy** <sub>(@[[Quantifier]])</sub>. |
| \|        | Splits/transforms the whole expression into alternatives <sub>(@[[Alternate]])</sub>, where only one needs to match.                                          |