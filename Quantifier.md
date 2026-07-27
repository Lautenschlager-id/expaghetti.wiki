## Quantifier
Quantifiers specify how many times the preceding expression must match.

- **{2,}** → Matches two or more consecutive occurrences of the preceding expression.
- **{,2}** → Matches up to two consecutive occurrences of the preceding expression.
- **{2}** → Matches exactly two consecutive occurrences of the preceding expression.
- **{1,2}** → Matches between one and two consecutive occurrences of the preceding expression.
- **\*** → Matches zero or more occurrences of the preceding expression. <sub>{0,}</sub>
- **+** → Matches one or more occurrences of the preceding expression. <sub>{1,}</sub>
- **?** → Matches zero or one occurrence of the preceding expression. <sub>{0,1}</sub>

### Lazy
The lazy operator `?` modifies quantifiers (`*?`, `+?`, `??`) to match the shortest possible sequence, rather than the longest.

- **<.+>** @ `<testing> this out>` → Matches `<testing> this out>`.
- **<.+?>** @ `<testing> this out>` → Matches `<testing>`.

### Possessive
The possessive (atomic) operator `+` modifies quantifiers (`*+`, `++`, `?+`) to prevent backtracking. Once a sequence is matched, it will not be surrendered even if it causes the rest of the pattern to fail.

- **a+mo** @ `aaamo` → Matches `aaamo`.
- **a+amo** @ `aaamo` → Doesn't match anything.
	- Because it captured the `aaa` from `a+` and didn't surrender the last `a` during backtracking to allow the following `a` in the pattern to match.

### Examples
```lua
-- Exact quantities
local match = Expaghetti.match("%d{3}-%d{2}-%d{4}", "123-45-6789")
print(match.value) -- "123-45-6789"

-- Lazy matching (stops at the first closing bracket instead of the last)
local match = Expaghetti.match("%[.*?%]", "[link] text [other]")
print(match.value) -- "[link]"
```