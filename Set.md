## Set
Sets define a collection of characters, matching any single character present within the specified set.

- **\[abc\]** → Matches the characters `a`, `b`, or `c`.
- **\[^abc\]** → Matches any character except `a`, `b`, or `c`.

### Range
Ranges define a continuous span of characters based on their byte values and can only be used inside sets.

- **\[0-9\]** → Matches any digit from `0` to `9`.
- **\[abc0-9\]** → Ranges can be mixed with standard sets, matching either `a`, `b`, `c`, or any digit from `0` to `9`.

### Examples
```lua
-- Standard set
local match = Expaghetti.match("[aeiou]+", "hello")
print(match.value) -- "e"

-- Negated set
local match = Expaghetti.match("[^%s]+", "hello world")
print(match.value) -- "hello"

-- Using ranges
local match = Expaghetti.match("[a-zA-Z0-9]+", "Token123")
print(match.value) -- "Token123"
```