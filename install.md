## install

Installs Expaghetti's string library extensions globally in the environment.
This function replaces the standard pattern-matching functions in Lua's `string` library with Expaghetti-backed implementations.

### Extended Functions
When `install` is called, the following `string` library functions are monkey-patched:
- `string.test(targetString, pattern, flags, startPosition)`
- `string.match(targetString, pattern, flags, startPosition)`
- `string.matchAll(targetString, pattern, flags, startPosition)`
- `string.gmatch(targetString, pattern, flags, startPosition)`
- `string.find(targetString, pattern, flags, startPosition)`
- `string.replace(targetString, pattern, replacement, flags, startPosition)`
- `string.gsub(targetString, pattern, replacement, flags, limit, startPosition)`
- `string.split(targetString, pattern, flags, startPosition)`

### Signatures
```lua
Expaghetti:install()
```

### Example
```lua
local Expaghetti = require("expaghetti")
Expaghetti:install()

-- Now standard string methods support advanced regex!
local s, e = string.find("hello world", "(?<=hello )world")
```
