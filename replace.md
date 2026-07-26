## replace

Replaces the first occurrence of a pattern in a target string.
Supports replacement strings, callback functions, and lookup tables.

### Signatures
```lua
local result, countOrErr = Expaghetti.replace(pattern, targetString, replacement, flags, startPosition)
local result, countOrErr = pattern:replace(targetString, replacement, startPosition)
```

### Parameters
- **`pattern`** (`string|Pattern`): The regular expression string or a compiled `Pattern` to search for.
- **`targetString`** (`string`): The string to search.
- **`replacement`** (`string|function|table`): The replacement specification:
  - **`string`**: Replaces the match with this string. Supports backreferences (e.g. `%1`).
  - **`function`**: Invoked with the match object or captured groups; its return value replaces the match.
  - **`table`**: A lookup table using the first captured group (or entire match) as a key.
- **`flags`** (`string|RegexFlag[]|nil`): Optional regular expression flags (only used if `pattern` is a string).
- **`startPosition`** (`integer|nil`): The 1-based index at which to begin searching. Defaults to 1.

### Returns
- **`result`** (`string|nil`): The new string with the replacement performed. `nil` on error.
- **`replaceCountOrError`** (`integer|string|nil`): The number of replacements performed (0 or 1), or an error message if something failed.

### Example
```lua
local result = Expaghetti.replace("user(%d+)", "Hello user123", "Admin-%1")
print(result) -- Hello Admin-123
```
