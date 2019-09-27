## Anchor
Anchors are non-capturing operators that work on the current location that the string is being read.

| Anchor | Effect |
| :-:    | -      |
| ^      | Matches the beginning of the string, or of the line if the [[Flag]] `m` is being used.                                    |
| $      | Matches the end of the string, or of the line if the [[Flag]] `m` is being used.                                          |
| %b     | Matches a boundary between a word character and a non-word character. (Including the beginning and the end of the string) |
| %B     | Matches a boundary between two word or two non-word characters. (Including the beginning and the end of the string)       |