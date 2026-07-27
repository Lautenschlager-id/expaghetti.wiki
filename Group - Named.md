## Named Groups
Named groups function similarly to standard capturing groups, but store their captured sequences under specific keys instead of numerical indices. This makes code easier to read and prevents index shifting when modifying expressions.

| Syntax | Description |
| :-: | - |
| `(?<name>abc)` | **Named capturing group.** Captures the sequence `abc` under the string key `"name"`. |
| `%k<name>` | **Named capture reference.** Matches exactly what the named group `"name"` previously captured. |

### Examples
```lua
-- Capturing fields by name
local match = Expaghetti.match("(?<year>%d+)-(?<month>%d+)-(?<day>%d+)", "2024-05-12")
print(match.groups.year[1].value) -- "2024"
print(match.groups.month[1].value) -- "05"

-- Named capture reference (checking for XML-style tags)
local match = Expaghetti.match("<(?<tag>[a-z]+)>.*?</%k<tag>>", "<body>content</body>")
print(match.value) -- "<body>content</body>"
print(match.groups.tag[1].value) -- "body"
```
