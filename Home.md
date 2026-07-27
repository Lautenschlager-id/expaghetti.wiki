<p align="center"><img height="300" alt="image" src="https://github.com/user-attachments/assets/2ed8e2f3-fb6e-4be7-8da6-87c6858e641a" /></p>

**Expaghetti** is a lightweight, pure-Lua regular expression engine offering advanced pattern matching capabilities.

Currently it's intended to run in <u>any</u> 5.x version of Lua without major differences.

## Regular Expressions
- [[Alternate]] <sub>|</sub>
- [[Anchor]] <sub>^$</sub>
- [[Character Class]] <sub>%x</sub>
- [[Flag]] <sub>i, m, n, s, u</sub>
- [[Group]]
	- [[Standard|Group - Standard]]
	- [[Named|Group - Named]]
	- [[Advanced|Group - Advanced]]
	- [[Recursive|Group - Recursive]]
	- [[Modifier|Group - Modifier]]
- [[Magic Character]] <sub>^.+</sub>
- [[Quantifier]] <sub>x{1,2}</sub>
	- [Lazy](Quantifier#lazy) <sub>x+?</sub>
	- [Possessive](Quantifier#possessive) <sub>x++</sub>
- [[Set]] <sub>[abc]</sub>
	- [Range](Set#range) <sub>[a-c]</sub>

## Architecture & API
- [[API]]
	- [[compile]]
	- [[custom]]
	- [[find]]
	- [[gmatch]]
	- [[gsub]]
	- [[install]]
	- [[match]]
	- [[matchAll]]
	- [[replace]]
	- [[split]]
	- [[test]]
	- [[uninstall]]
- [[Match Object]]
- [[Matcher]]
- [[Parser]]
	- [Tree](Parser#tree)