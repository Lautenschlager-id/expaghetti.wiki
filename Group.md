## Group

Groups combine a sequence of expressions so they can be treated as a single unit. Depending on their type, they can capture values, alter backtracking behavior, apply execution modifiers, perform lookarounds, or even recurse into other groups.

Expaghetti supports a wide variety of grouping constructs, ranging from standard capturing groups to PCRE-style recursion and zero-width assertions.

## Group Types

- [[Group - Standard]] — Standard capturing, non-capturing, position captures, and backreferences.
- [[Group - Named]] — Named groups and named backreferences.
- [[Group - Lookaround]] — Positive and negative lookaheads and lookbehinds.
- [[Group - Advanced]] — Atomic groups, branch reset groups, and inline comments.
- [[Group - Recursive]] — Whole-pattern, numbered, and named recursion.
- [[Group - Modifier]] — Inline flag toggles and scoped modifiers.