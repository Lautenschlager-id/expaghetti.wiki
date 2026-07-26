## Group
Groups combine a sequence of expressions to be manipulated together.<br>
They also work like captures, which are returned as data extraction.

### Standard Groups
- **\(abc\)** → Standard group. Groups `a`, `b` and `c` together, capturing the result as a single value.
- **\(?:abc\)** → Non-capturing group. Groups `a`, `b` and `c` together without capturing the result.
- **\(\)** → Position capture group will return the position of the string where it matches. (Similar to Lua's `()`).
- **%n** → Capture group by reference will match exactly what the Nth group has matched. <sub>1 <= n <= 9</sub>

### Named Groups
- **\(?\<name\>abc\)** → Named capturing group will capture `abc` under the name `name`.
- **%k\<name\>** → Named capture reference will match exactly what the named group has matched.

### Advanced Groups
- **\(?\>abc\)** → Atomic group will evaluate `abc` and prevent any backtracking into it once matched.
- **\(?\|abc\|def\)** → Branch reset group will reset the capture group numbering across its alternatives.
- **\(?# comment \)** → Inline comment group will ignore the contents completely.

### Recursive Groups
- **\(?R\)** or **\(?0\)** → Whole-pattern recursion.
- **\(?n\)** → Numbered recursive group. Executes the regex structure of the Nth capturing group (where N >= 1).
- **\(?&name\)** → Named recursive group. Executes the regex structure of the named capturing group.

### Modifier Groups
- **\(?i-m\)** → Inline flag toggles. Enables or disables flags from this point onward in the current scope.
- **\(?i-m:abc\)** → Scoped modifiers. Enables or disables flags only for the contents of the group `abc`, behaving as a non-capturing group.