## Tree
The regex is built as a tree in the following format:

```Lua
{ -- Tree
	_index = 9, -- The number of elements in the tree
	{ -- Anchor
		type = "anchor", -- Anchor type
		isStart = true, -- Whether it is from the string start (^) or end ($)
	},
	{ -- Boundary
		type = "boundary", -- Boundary type
		isNegated = false, -- Whether the boundary is negated (%F) or not (%f)
		set = { ... } -- The character set used as the frontier boundary
	},
	{ -- Set
		type = "set", -- Set type
		hasToNegateMatch = false, -- Whether it's a negated set
		rangeIndex = 4, -- The number of ranges (x-y) in the set
		ranges = { -- The list of range values
			[1] = 'x', -- The left value on the first range
			[2] = 'y', -- The right value on the first range
			[3] = 'w', -- The left value on the second range
			[4] = 'z' -- The right value on the second range
		},
		classIndex = 1, -- The number of character classes (Set) in the set
		classes = { -- The list of character classes (Set)
			[1] = ... -- The set that represents the first character class
		},
		values = { -- The list of literal characters
			[c] = true, -- Literal character as index,
		}
		quantifier = nil -- Optional quantifier
	},
	{ -- Group
		type = "group", -- Group type
		hasBehavior = true, -- Whether the group has a special behavior/parameter
		disableCapture = false, -- Whether the capture should be disabled for this group
		isAtomic = false, -- Whether the group is atomic
		isBranchReset = false, -- Whether the group is a branch reset
		isLookahead = false, -- Whether the group is a lookahead
		isLookbehind = false, -- Whether the group is a lookbehind
		isNegative = false, -- Whether the group is a negative lookaround
		fixedLength = nil, -- Fixed length for lookbehind
		name = "test", -- The name of the group
		index = 1, -- The group capture index
		isRecursion = false, -- Whether the group is a recursion
		isRecursionRoot = false, -- Whether the group is a root of recursion
		targetIndex = nil, -- The target group index for recursion
		targetName = nil, -- The target group name for recursion
		inlineFlags = nil, -- Table of inline flags
		scopedFlags = nil, -- Table of scoped flags
		quantifier = nil, -- Optional quantifier
		tree = { -- A tree
			_index = 1, -- The number of elements in the tree
			[1] = { ... } -- An element
		}
	},
	{ -- Alternate
		type = "alternate", -- Alternate type
		branches = { -- A list of alternative branches
			_index = 2, -- The number of alternatives
			[1] = { ... }, -- Tree 1
			[2] = { ... } -- Tree 2
		}
	},
	{ -- Position capture
		type = "position_capture", -- Position Capture type
		index = 1 -- The position capture index
	},
	{ -- Balanced Match
		type = "balanced", -- Balanced type
		lowerOpen = 40, -- Byte or char for the lower case opener
		upperOpen = 40, -- Byte or char for the upper case opener
		lowerClose = 41, -- Byte or char for the lower case closer
		upperClose = 41, -- Byte or char for the upper case closer
		quantifier = nil -- Optional quantifier
	},
	{ -- Capture group by reference
		type = "capture_reference", -- Capture Group type
		index = 0, -- The index or name of the referenced group
		quantifier = nil -- Optional quantifier
	},
	{ -- Any character
		type = "any", -- Any Character type
		quantifier = nil -- Optional quantifier
	},
	{ -- Literal character
		type = "literal", -- Literal type
		value = 99, -- Character byte value (or string if unicode)
		isCaseInsensitive = false, -- Whether it has case insensitive values
		lowerValue = 99, -- Lowercase value (optional)
		upperValue = 67, -- Uppercase value (optional)
		quantifier = { -- -- Optional quantifier
			type = "quantifier", -- Quantifier type
			min = 1, -- Minimum occurrences of the element
			max = 2, -- Maximum occurrences of the element
			mode = "lazy" -- The mode of the quantifier (nil | possessive | lazy)
		}
	}
}
```

## ParserState
The `ParserState` object holds the current state of parsing, managing the token stream, group indexing, and metadata.

```Lua
ParserState = {
	parser = nil,               -- Parser function used to parse subtrees

	expr = "",                  -- Original pattern or replacement template
	flags = {},                 -- Active execution flags

	isGroup = false,            -- Whether the current parser scope is a group
	isAlternate = false,        -- Whether the current parser scope is an alternate branch
	isBranchReset = false,      -- Whether the current parser scope belongs to a branch-reset group

	initialGroupIndex = 0,      -- Initial capture index for the current branch-reset scope

	metadata = {                -- Shared parsing metadata (inherited by child parser states)
		groupNames = {},         -- Maps group names to capture indices
		namedReferences = {},    -- Deferred named references awaiting resolution
		namedReferenceIndex = 0, -- Number of deferred named references

		groupIndex = 0,          -- Next automatic capture group index
		positionCaptureIndex = 0,-- Next position capture index

		groupTrees = {},         -- AST of every capturing group (used by recursion)
	},

	index = 1,                  -- Current parser position within the pattern

	patternChars = {},          -- Pattern split into bytes (or UTF-8 characters)
	patternLength = 0,          -- Number of entries in patternChars
}
```