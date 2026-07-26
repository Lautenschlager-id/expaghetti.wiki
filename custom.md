## custom

Creates a custom API instance with overriding configuration limits.

### Description
The global `Expaghetti` instance uses a default configuration. By calling `custom(config)`, you receive a new, independent instance of the API that respects your overriding `config` limits for pattern parsing and execution.

This is particularly useful when parsing untrusted, extremely complex, or very long regular expressions where catastrophic backtracking must be heavily restricted.

### Signatures
```lua
local CustomAPI = Expaghetti.custom(config)
```

### Parameters
- **`config`** (`table|nil`): An optional table containing execution limits.
  - **`maxRecursionDepth`** (`integer`): Default `200`. Prevents stack overflows during deep recursion execution.
  - **`maxBacktrackDepth`** (`integer`): Default `50000`. Limits the number of times the engine can backtrack, mitigating catastrophic backtracking in poorly written patterns.
  - **`patternCacheSize`** (`integer`): Default `math.huge`. Restricts how many AST configurations are maintained in the memory cache.

### Returns
- **`api`** (`API`): The newly configured API instance.

### Example
```lua
local customAPI = Expaghetti.custom({
	maxRecursionDepth = 100,
	maxBacktrackDepth = 5000,
})

-- Now use the custom API instance exactly like the global one:
local pattern = customAPI.compile("(?R)?a")
```
