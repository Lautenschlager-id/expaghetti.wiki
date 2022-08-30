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
		shouldBeBetweenWord = true, -- Whether it is a boundary in a word (%B) or between a word and a space (%b)
		quantifier = false -- Can't be repeated by a quantifier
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
		isLookahead = false, -- Whether the group is a lookahead
		isLookbehind = false, -- Whether the group is a lookbehind
		isNegative = false, -- Whether the group is a negative lookaround
		name = "test", -- The name of the group
		index = 1, -- The group capture index
		quantifier = nil, -- Optional quantifier
		tree = { -- A tree
			_index = 1, -- The number of elements in the tree
			[1] = { ... } -- An element
		}
	},
	{ -- Alternate
		type = "alternate", -- Alternate type
		trees = { -- A list of alternative trees
			_index = 2, -- The number of alternatives
			[1] = { ... }, -- Tree 1
			[2] = { ... } -- Tree 2
		}
	},
	{ -- Position capture
		type = "position_capture", -- Position Capture type
		index = 1, -- The position capture index
		quantifier = false -- Can't be repeated by a quantifier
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
		value = 'c', -- Character
		quantifier = { -- -- Optional quantifier
			type = "quantifier", -- Quantifier type
			min = 1, -- Minimum occurrences of the element
			max = 2, -- Maximum occurrences of the element
			mode = "lazy" -- The mode of the quantifier (nil | possessive | lazy)
		}
	}
}
```