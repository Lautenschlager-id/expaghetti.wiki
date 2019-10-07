## Tree
The regex is built as a tree in the following format:

```Lua
{ -- Tree
	{ -- Anchor
		type = "anchor", -- Anchor's object name
		anchor = '' -- The anchor character: ^, $, %b or %B
	},
	{ -- Set
		type = "set", -- Set's object name
		_hasValue = false, -- Whether the set is still empty
		_negated = false, -- Whether it's a negated set
		_rangeIndex = 1, -- The number of ranges in the set
		_min = { -- The list of minimum values of the ranges
			[1] = '', -- Minimum value of the first range
		},
		_max = { -- The list of maximum values of the ranges
			[1] = '', -- Maximum value of the first range
		},
		_setIndex = 1, -- The number of sets (character classes) in the set
		_set = { -- The list of sets (character classes)
			[1] = ... -- The set that represents the first character class
		},
		[c] = true -- Literal character as index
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