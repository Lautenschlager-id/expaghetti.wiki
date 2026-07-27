## install

Installs Expaghetti's string library extensions globally in the environment.
This function replaces the standard pattern-matching functions in Lua's `string` library with Expaghetti-backed implementations.

> [!WARNING]
> `install()` permanently monkey-patches Lua's global `string` library until [[Expaghetti:uninstall()|uninstall]] is called.
>
> The patched functions no longer follow Lua's native pattern-matching behavior. They use Expaghetti's regular expression engine, syntax, parameters, and return values instead. As a result, existing code that relies on Lua patterns or the original `string` API may behave differently after installation.
>
> This function is intended as a convenience for applications that want Expaghetti to become the default pattern-matching engine. Libraries and shared codebases should use it with caution to avoid unexpected side effects.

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