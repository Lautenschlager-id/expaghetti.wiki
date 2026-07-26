## gmatch

Iterates over every occurrence of a pattern in a target string.
Returns an iterator function that, each time it is called, returns the next match object until no further matches are found.

### Signatures
```lua
local iterator, err = Expaghetti.gmatch(pattern, targetString, flags, startPosition)
local iterator, err = pattern:gmatch(targetString, startPosition)
```

### Parameters
- **`pattern`** (`string|Pattern`): The regular expression string or a compiled `Pattern` to search for.
- **`targetString`** (`string`): The string to search.
- **`flags`** (`string|RegexFlag[]|nil`): Optional regular expression flags (only used if `pattern` is a string).
- **`startPosition`** (`integer|nil`): The 1-based index at which to begin searching. Defaults to 1.

### Returns
- **`iterator`** (`function|nil`): An iterator function that yields `Match` objects.
- **`errorMessage`** (`string|nil`): The compilation or matching error message if an error occurred.

### Example
```lua
for match in Expaghetti.gmatch("%w+", "hello world") do
	print(match.value)
end
-- Output:
-- hello
-- world
```
