## Sets
Sets delimit a range of unique characters for the regular expression.

- **\[abc\]** → Normal set will check whether the character is `a`, `b` or `c`.
- **\[^abc\]** → Negated set will check whether the character is NOT `a`, `b` and `c`.

### Ranges
Ranges delimit a wider set of unique characters based on their bytes and can only be used inside sets.

- **\[0-9\]** → Normal range will check whether the character is `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8` or `9`, or more precisely, if its byte is within the values `48` and `57`.
- **\[abc0-9\]** → Range can be mixed with normal set, performing a check to determine whether the character is `a`, `b`, `c`, or if its byte is within `48` (0) and `57` (9).