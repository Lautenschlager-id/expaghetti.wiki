## match

Finds the first occurrence of a pattern in a target string.
Returns a `Match` object that describes the match, including its bounds and any captured groups.

### Signatures
```lua
local match, err = Expaghetti.match(pattern, targetString, flags, startPosition)
local match, err = pattern:match(targetString, startPosition)
```

### Parameters
- **`pattern`** (`string|Pattern`): The regular expression string or a compiled `Pattern` to search for.
- **`targetString`** (`string`): The string to search.
- **`flags`** (`string|RegexFlag[]|nil`): Optional regular expression flags (only used if `pattern` is a string).
- **`startPosition`** (`integer|nil`): The 1-based index at which to begin searching. Defaults to 1.

### Returns
- **`match`** (`Match|nil`): The first match found, or `nil` if no match is found or an error occurs. See [[Match Object]] for the full schema.
- **`errorMessage`** (`nil|string`): The compilation or matching error message if an error occurred.

### Example
```lua
local match = Expaghetti.match("user(%d+)", "Hello user123")
if match then
	print("Found:", match.value) -- "user123"
	print("Captured Number:", match.captures[1].value) -- "123"
end
```
