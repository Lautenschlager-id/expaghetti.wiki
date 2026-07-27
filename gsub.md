## gsub

Replaces occurrences of a pattern in a target string.
Functions identically to [[replace]], but performs replacements globally until no further matches are found, or until a specified limit is reached.

### Signatures
```lua
local result, countOrErr = Expaghetti.gsub(pattern, targetString, replacement, flags, limit, startPosition)
local result, countOrErr = pattern:gsub(targetString, replacement, limit, startPosition)
```

### Parameters
- **`pattern`** (`string|Pattern`): The regular expression string or a compiled `Pattern` to search for.
- **`targetString`** (`string`): The string to search.
- **`replacement`** (`string|function|table`): The replacement specification:
  - **`string`**: Replaces the match with this string. Supports backreferences (e.g. `%1`).
  - **`function`**: Invoked with the match object or captured groups; its return value replaces the match.
  - **`table`**: A lookup table using the first captured group (or entire match) as a key.
- **`flags`** (`string|RegexFlag[]|nil`): Optional regular expression flags (only used if `pattern` is a string).
- **`limit`** (`integer|nil`): The maximum number of replacements to perform. If `nil`, all occurrences are replaced.
- **`startPosition`** (`integer|nil`): The 1-based index at which to begin searching. Defaults to 1.

### Returns
- **`result`** (`string|nil`): The resulting string with replacements applied, or `nil` on error.
- **`replaceCountOrError`** (`integer|string|nil`): The total number of replacements performed, or an error message if something failed.

### Example
```lua
local str = "user1 and user2"
local result, count = Expaghetti.gsub("user(%d+)", str, "admin%1")
print(result) --> admin1 and admin2
print(count)  --> 2

local result, count = Expaghetti.gsub("user(%d+)", str, { "1" = "_one", "2" = "_two" })
print(result) --> admin_one and user_two
print(count)  --> 2

local result, count = Expaghetti.gsub("[aeiou]", str, function(match)
    if match.value == 'u' then return nil end
    return '?'
end, nil, 2)
print(result) --> us?r1 ?nd user2
print(count)  --> 2
```
