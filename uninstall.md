## uninstall

Restores Lua's original string library by undoing the changes made by [[install()|install]].

### Description
Calling `Expaghetti.uninstall()` removes all patched extensions from the global `string` library (`string.find`, `string.match`, `string.replace`, etc.) and restores the default Lua functions that were present before installation.

### Signatures
```lua
Expaghetti.uninstall()
```

### Example
```lua
local Expaghetti = require("expaghetti")
Expaghetti:install()

-- ... use the patched library ...

-- Revert back to Lua's original string methods
Expaghetti:uninstall()
```
