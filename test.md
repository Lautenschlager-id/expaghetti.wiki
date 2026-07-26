## test

Tests whether a pattern matches a target string.
This is the fastest matching method, as it immediately aborts search upon finding a match and does not allocate any capture groups or tables.

### Signatures
```lua
local matched, err = Expaghetti.test(pattern, targetString, flags, startPosition)
local matched, err = pattern:test(targetString, startPosition)
```

### Parameters
- **`pattern`** (`string|Pattern`): The regular expression string or a compiled `Pattern` to search for.
- **`targetString`** (`string`): The string to search.
- **`flags`** (`string|RegexFlag[]|nil`): Optional regular expression flags (only used if `pattern` is a string).
- **`startPosition`** (`integer|nil`): The 1-based index at which to begin searching in `targetString`. Defaults to 1.

### Returns
- **`matched`** (`boolean|nil`): `true` if a match was found, `false` otherwise. Can be `nil` if an error occurs.
- **`errorMessage`** (`string|nil`): The compilation or matching error message if an error occurred.

### Example
```lua
-- Using a string pattern
local hasMatch = Expaghetti.test("user%d+", "Hello user123", "i")
print(hasMatch) -- true

-- Using a compiled pattern
local pattern = Expaghetti.compile("user%d+", "i")
local hasMatch = pattern:test("Hello user123")
print(hasMatch) -- true
```
