## install

Installs Expaghetti's string library extensions globally in the environment.
This function replaces the standard pattern-matching functions in Lua's `string` library with Expaghetti-backed implementations.

### Extended Functions
When `install` is called, the following `string` library functions are monkey-patched:
- `string.find`
- `string.match`
- `string.gmatch`
- `string.gsub`
- `string.replace` *(New method injected)*
- `string.split` *(New method injected)*

### Preserving Originals
If an expression cannot be successfully compiled or matched by Expaghetti, it will safely fallback to the original Lua `string` functions to ensure backward compatibility.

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
