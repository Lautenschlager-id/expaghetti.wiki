## matchAll

Finds every occurrence of a pattern in a target string.
Returns an array containing every match object found in search order.

### Signatures
```lua
local matches, err = Expaghetti.matchAll(pattern, targetString, flags, startPosition)
local matches, err = pattern:matchAll(targetString, startPosition)
```

### Parameters
- **`pattern`** (`string|Pattern`): The regular expression string or a compiled `Pattern` to search for.
- **`targetString`** (`string`): The string to search.
- **`flags`** (`string|RegexFlag[]|nil`): Optional regular expression flags (only used if `pattern` is a string).
- **`startPosition`** (`integer|nil`): The 1-based index at which to begin searching. Defaults to 1.

### Returns
- **`matches`** (`Match[]|nil`): An array of `Match` objects for all occurrences found.
- **`errorMessage`** (`nil|string`): The compilation or matching error message if an error occurred.

### Example
```lua
local matches = Expaghetti.matchAll("%d+", "123 and 456")
for _, match in ipairs(matches) do
	print(match.value)
end
-- Output:
-- 123
-- 456
```
