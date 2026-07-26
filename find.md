## find

Finds the first occurrence of a pattern in a target string and returns its bounds.
Unlike `match`, it only returns the start and end positions, making it slightly more lightweight when capture groups are not needed.

### Signatures
```lua
local matchStart, matchEnd = Expaghetti.find(pattern, targetString, flags, startPosition)
local matchStart, matchEnd = pattern:find(targetString, startPosition)
```

### Parameters
- **`pattern`** (`string|Pattern`): The regular expression string or a compiled `Pattern` to search for.
- **`targetString`** (`string`): The string to search.
- **`flags`** (`string|RegexFlag[]|nil`): Optional regular expression flags (only used if `pattern` is a string).
- **`startPosition`** (`integer|nil`): The 1-based index at which to begin searching. Defaults to 1.

### Returns
- **`matchStart`** (`integer|nil`): The 1-based starting index of the match, or `nil` if no match is found.
- **`matchEndOrError`** (`integer|string|nil`): The 1-based ending index of the match. If compilation or matching fails, this returns the error message string instead.

### Example
```lua
local s, e = Expaghetti.find("world", "hello world")
if s then
	print("Found from", s, "to", e) -- Found from 7 to 11
end
```
