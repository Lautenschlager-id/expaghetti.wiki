## split

Splits a target string into multiple substrings using a pattern as the delimiter.

### Signatures
```lua
local slices, err = Expaghetti.split(pattern, targetString, flags, startPosition)
local slices, err = pattern:split(targetString, startPosition)
```

### Parameters
- **`pattern`** (`string|Pattern`): The regular expression string or a compiled `Pattern` used as the delimiter.
- **`targetString`** (`string`): The string to split.
- **`flags`** (`string|RegexFlag[]|nil`): Optional regular expression flags (only used if `pattern` is a string).
- **`startPosition`** (`integer|nil`): The 1-based index at which to begin splitting. Defaults to 1.

### Returns
- **`slices`** (`string[]|nil`): An array containing the resulting substrings split by the delimiter.
- **`errorMessage`** (`string|nil`): The matching or compilation error message, if an error occurred.

### Example
```lua
local parts = Expaghetti.split("[,;]%s*", "apple, banana; cherry")
for _, part in ipairs(parts) do
	print(part)
end
-- Output:
-- apple
-- banana
-- cherry
```
