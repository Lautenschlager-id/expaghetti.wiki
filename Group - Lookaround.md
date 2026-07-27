## Lookaround Groups

Lookaround groups are **zero-width assertions**. They test whether a condition is true at the current position without consuming any characters from the input.

## Lookahead

Lookaheads evaluate the characters immediately following the current position.

| Syntax | Description |
| :-: | - |
| `(?=abc)` | **Positive lookahead.** Succeeds only if the following characters match `abc`. |
| `(?!abc)` | **Negative lookahead.** Succeeds only if the following characters do **not** match `abc`. |

## Lookbehind

Lookbehinds evaluate the characters immediately preceding the current position.

| Syntax | Description |
| :-: | - |
| `(?<=abc)` | **Positive lookbehind.** Succeeds only if the preceding characters match `abc`. |
| `(?<!abc)` | **Negative lookbehind.** Succeeds only if the preceding characters do **not** match `abc`. |

> [!NOTE]
> Lookaround groups never consume characters and are never captured. They simply assert whether a condition is satisfied before allowing the remainder of the expression to continue matching.

### Examples

```lua
-- Positive lookahead
local match = Expaghetti.match("%w+(?=,)", "apple, banana")
print(match.value) -- "apple"

-- Negative lookahead
local match = Expaghetti.match("%w+(?!,)", "apple banana")
print(match.value) -- "banana"

-- Positive lookbehind
local match = Expaghetti.match("(?<=USD )%d+", "USD 100")
print(match.value) -- "100"

-- Negative lookbehind
local match = Expaghetti.match("(?<!USD )%d+", "EUR 100")
print(match.value) -- "100"

-- Positive lookahead doesn't consume characters
local match = Expaghetti.match("%w+(?= world) world", "hello world")
print(match.value) -- "hello world"

-- Positive lookbehind doesn't consume characters
local match = Expaghetti.match("(?<=Mr%. )%a+", "Mr. Smith")
print(match.value) -- "Smith"

-- Negative lookahead prevents a match
local match = Expaghetti.test("cat(?!fish)", "catfish")
print(match) -- false

-- Negative lookbehind prevents a match
local match = Expaghetti.test("(?<!Mr%. )Smith", "Mr. Smith")
print(match) -- false
```