## Tree
The regex is built as a tree in the following format:

```Lua
{ -- Tree
	{ -- Anchor
		type = "anchor", -- Anchor type
		isBeginning = true, -- Whether it is from the string start (^) or end ($)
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
		type = "group", -- Group's object name
		_behind = false, -- Whether the ground is a lookbehind
		effect = "", -- The group effect, if there's any: ':' (non-capturing), '=' (positive lookahead), '!' (negative lookahead)
		_index = 2, -- The number of characters in the group expression
		tree = { -- A tree
			_index = 2, -- The number of objects in the tree
			stack = {
				[1] = '', -- Literal character of the expression
				[2] = { ... }, -- An object, like sets or quantifiers.
			}
		}
	},
	{ -- Quantifier
		type = "quantifier", -- Quantifier's object name
		_index = 1, -- The current index of the quantifer: 1 or 2
		effect = '', -- If the quantifier is lazy, possessive or normal (greedy = nil)
		[1] = nil, -- The minimum value of the quantifier, if set
		[2] = nil -- The maximum value of the quantifier, if set
	},
	{ -- Alternate
		type = "alternate", -- Alternate's object name
		trees = { -- A list of alternative trees
			_index = 2, -- The number of alternatives
			[1] = { ... }, -- Tree 1
			[2] = { ... } -- Tree 2
		}
	},
	{ -- Position capture
		type = "position_capture", -- Position Capture's object name
	},
	{ -- Capture group by reference
		type = "capture_reference", -- Capture Group's object name
		value = 0 -- The number of the referenced group: from 0 to 9
	},
	[1] = '' -- Literal character
}
```