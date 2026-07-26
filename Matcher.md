## Matcher

The Matcher executes the compiled AST against a target string. It has been designed with a state-driven architecture, avoiding deep parameter nesting.

### MatchState

The `MatchState` object is the single source of truth during execution. It holds the string representation, engine modifiers, and execution metadata (such as captures, recursion limits, and backtracking steps).

```Lua
MatchState = {
	flags = {},                 -- Engine modifier flags (i, m, s, etc.)
	getTargetCharacter = fn,    -- Function to get the target character. byte for ASCII, table indexing for UTF-8.
	targetStringLength = 0,     -- Length of target string
	stringIndex = 0,            -- Current execution pointer
	initialStringIndex = 0,     -- Starting index of the current execution frame
	rootTree = {},              -- The AST root
	parsedMetadata = {},        -- AST parsing metadata
	metadata = {                -- Mutable state shared across execution branches
		captureStarts = {},
		captureEnds = {},
		captureCounts = {},
		positionCaptures = {},
		outerTreeReference = {},
		rootTree = {},
		parsedMetadata = {},
		groupNames = {},
		recursionDepth = 0,
		backtrackSteps = 0,
		maxRecursionDepth = X,
		maxBacktrackDepth = Y
	}
}
```

### State Branching

To implement non-destructive backtracking and alternate matching, the engine uses shallow cloning of state via `MatchState:branch(stringIndex, initialStringIndex)`.
This clones the pointers while keeping references to `metaData` shared, allowing clean recursion and backtracking without massive parameter lists. Backtracking properly undoes state changes when necessary.

### Target String Representation

By default (without the Unicode `u` flag), the matcher performs direct `string.byte()` integer comparisons internally for speed and minimal memory overhead, skipping character string allocations. When Unicode is requested, the expression uses proper UTF-8 decoding in the `utf8.transform` structures.
