## Set

Sets define a collection of characters, matching **exactly one** character from the specified collection.

## Basic Sets

| Syntax | Description |
| :-: | - |
| `[abc]` | Matches `a`, `b`, or `c`. |
| `[^abc]` | Matches any character except `a`, `b`, or `c`. |

## Ranges

Ranges define a continuous span of characters based on their byte values. They are only recognized inside a set.

| Syntax | Description |
| :-: | - |
| `[0-9]` | Matches any digit from `0` to `9`. |
| `[a-z]` | Matches any lowercase ASCII letter. |
| `[A-Z]` | Matches any uppercase ASCII letter. |
| `[a-zA-Z]` | Matches any ASCII letter. |
| `[a-z0-9]` | Matches any lowercase ASCII letter or digit. |
| `[a-zA-Z0-9_]` | Matches any ASCII letter, digit, or underscore. |

Ranges and individual characters may be freely combined within the same set.

## Character Classes

Character classes may be mixed with literal characters and ranges inside a set.

| Syntax | Description |
| :-: | - |
| `[%d%a]` | Matches any digit or letter. |
| `[%w.-]` | Matches any word character, `.`, or `-`. |
| `[%s_]` | Matches any whitespace character or `_`. |

## Examples

```lua
-- Basic set
local match = Expaghetti.match("[abc]", "dog and cat")
print(match.value) -- "a"

-- Negated set
local match = Expaghetti.match("[^abc]+", "xyzabc")
print(match.value) -- "xyz"

-- Numeric range
local match = Expaghetti.match("[0-9]+", "Room 204")
print(match.value) -- "204"

-- Alphabetic range
local match = Expaghetti.match("[a-z]+", "Hello")
print(match.value) -- "ello"

-- Multiple ranges
local match = Expaghetti.match("[a-zA-Z0-9]+", "Token123")
print(match.value) -- "Token123"

-- Mixing literal characters and ranges
local match = Expaghetti.match("[abc0-9]+", "9cab")
print(match.value) -- "9cab"

-- Mixing character classes and literals
local match = Expaghetti.match("[%w.-]+", "file-name.txt")
print(match.value) -- "file-name.txt"

-- Mixing character classes and ranges
local match = Expaghetti.match("[%dA-F]+", "ABC123xyz")
print(match.value) -- "ABC123"
```