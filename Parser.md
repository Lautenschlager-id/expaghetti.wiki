## Tree
The regex is built as a tree in the following format:

```Lua
{ -- Tree
	_index = 9, -- The number of elements in the tree
	{ -- Anchor
		type = "anchor", -- Anchor type
		isBeginning = true, -- Whether it is from the string start (^) or end ($)
		quantifier = false -- Can't be repeated by a quantifier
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
		[c] = true, -- Literal character as index,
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
	expr = "",                  -- Original expression
	flags = {},                 -- Engine flags
	isGroup = false,            -- Whether it's parsing a group
	isAlternate = false,        -- Whether it's parsing an alternate branch
	isBranchReset = false,      -- Whether it's inside a branch reset scope
	index = 1,                  -- Token pointer
	patternChars = {},          -- Split expression characters (or strings for UTF-8)
	patternLength = 0,          -- Length of pattern characters
	initialGroupIndex = 0,      -- Starting group index for branching
	metadata = {                -- Shared parsing metadata
		groupNames = {},
		namedReferences = {},
		namedReferenceIndex = 0,
		groupIndex = 0,
		positionCaptureIndex = 0,
		groupTrees = {},
	}
}
```