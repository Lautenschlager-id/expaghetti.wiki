## Match Object

The `Match` object is returned by methods such as [[match]], [[matchAll]], [[find]], and [[gmatch]]. It describes a successful match, including its bounds, the full matched value, and any captured groups.

### Schema

```lua
Match = {
	start = 1,            -- (integer) Start position of the match in the target string.
	stop = 5,             -- (integer) End position of the match in the target string.
	value = "hello",      -- (string) The matched substring.
	captures = {},        -- (k: Capture) Array of Capture objects, ordered by position.
	groups = {},          -- (x: Capture[][]) Captures organized by group index and name. Includes match history.
}
```

### Capture Object

Each entry in `captures` and `groups` is a `Capture` object:

```lua
Capture = {
	groupIndex = 1,       -- (integer) The group number this capture belongs to.
	name = nil,           -- (string|nil) The group name, if the group is named.
	start = 1,            -- (integer) Start position of the capture in the target string.
	stop = 5,             -- (integer) End position of the capture in the target string.
	value = "hello",      -- (string) The captured substring.
}
```

### Accessing Captures

Captures can be accessed numerically through `captures`, or by group number/name through `groups`.

| Access | Description |
| :-: | - |
| `match.captures[n]` | The Nth capture object, ordered by position in the string. |
| `match.captures[0]` | Special entry representing the entire match (equivalent to `match.value`). |
| `match.groups[n]` | An array of all captures from group number `n`. A group may fire multiple times (e.g. inside a quantifier). |
| `match.groups["name"]` | An array of all captures from the named group `"name"`. |

### Examples

```lua
-- Basic numbered captures
local match = Expaghetti.match("(%d+)-(%d+)", "2024-05")
print(match.value)               -- "2024-05"
print(match.start)               -- 1
print(match.stop)                -- 7
print(match.captures[1].value)   -- "2024"
print(match.captures[2].value)   -- "05"

-- Accessing named group captures
local match = Expaghetti.match("(?<year>%d+)-(?<month>%d+)", "2024-05")
print(match.groups.year[1].value)  -- "2024"
print(match.groups.month[1].value) -- "05"

-- The whole-match capture at index 0
print(match.captures[0].value)     -- "2024-05"
print(match.groups[0][1].value)    -- "2024-05"
```
