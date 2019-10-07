## Quantifier
Quantifiers will match consecutive expressions in a specified quantity.

- **{2,}** → Matches two or more occurrences of the expression.
- **{,2}** → Matches a maximum of two occurrences of the expression.
- **{2}** → Matches exactly two occurrences of the expression.
- **{1,2}** → Matches one or two occurrences of the expression.
- **\*** → Matches zero or more occurences of the expression. <sub>{0,}</sub>
- **+** → Matches one or more occurences of the expression. <sub>{1,}</sub>
- **?** → Matches zero or one occurences of the expression. <sub>{0,1}</sub>

### Lazy
The lazy operator `?` changes the behavior of the quantifiers and operators `*` <sub>\*?</sub>, `+` <sub>+?</sub>, and `?` <sub>??</sub> which essentially behave to match _as many as possible_ occurences of an expression, to match _as few as possible_ occurrences of an expression.

- **<.+>** @ `<testing> this out>` → Matches `<testing> this out>`.
- **<.+?>** @ `<testing> this out>` → Matches `<testing>`.

### Possessive
The possesive <sub>(atomic)</sub> operator `+` changes the behavior of the quantifiers and operators `*` <sub>\*+</sub>, `+` <sub>++</sub>, and `?` <sub>?+</sub> which essentially behave to _backtrack_ until all possibilities get checked, to only match the first valid possibility and ignore all the others.

- **a+mo** @ `aaamo` → Matches `aaamo`.
- **a+amo** @ `aaamo` → Doesn't match anything.
	- Because it captured the `aaa` from `a+` and didn't match the following `a` that would be handled with backtracking.