## compile

Compiles a regular expression string into a reusable `Pattern` instance.
When compiled, the pattern can be matched against multiple target strings without having to re-parse the regular expression every time. The compiled AST is cached internally.

### Signatures
```lua
local pattern = Expaghetti.compile(regex, flags)
```

### Parameters
- **`regex`** (`string`): The regular expression string to compile.
- **`flags`** (`string|RegexFlag[]|nil`): Optional flags (e.g. `"i"`, `"m"`, `"s"`, `"n"`, `"u"`) to alter the pattern's behavior. See [[Flag]] for details.

### Returns
- **`pattern`** (`Pattern|nil`): The compiled pattern instance on success.
- **`errorMessage`** (`nil|string`): An error message if compilation fails (e.g. due to syntax errors).

### Example
```lua
-- Compile the pattern once
local pattern, err = Expaghetti.compile("user(%d+)", "i")
if not pattern then
	error(err)
end

-- Reuse the compiled pattern
local match1 = pattern:match("User123")
local match2 = pattern:match("user456")
```
