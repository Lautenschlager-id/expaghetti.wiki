## API

The Expaghetti engine provides a robust API for compiling and executing regular expressions. 
The methods below can be accessed either via the global `Expaghetti` module (which compiles strings on the fly) or via a compiled `Pattern` instance.

### Core Methods
- [[compile]] — Compiles a regular expression into a reusable `Pattern` instance.
- [[test]] — Tests whether a pattern matches a target string.
- [[match]] — Finds the first occurrence of a pattern and returns the match object.
- [[matchAll]] — Finds every occurrence of a pattern and returns an array of matches.
- [[gmatch]] — Returns an iterator that yields matches one by one.
- [[find]] — Finds the first occurrence and returns the start and end positions.
- [[replace]] — Replaces the first occurrence of a pattern.
- [[gsub]] — Replaces occurrences globally or up to a specified limit.
- [[split]] — Splits a string into substrings using a pattern.

### Advanced
- [[custom]] — Creates a new, configured API instance with custom execution limits.
- [[install]] — Installs Expaghetti's string library extensions (`string.replace`, `string.gsub`, etc).
- [[uninstall]] — Restores Lua's original string library.
