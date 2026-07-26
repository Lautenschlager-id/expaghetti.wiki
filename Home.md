<p align="center"><img height="300" alt="image" src="https://github.com/user-attachments/assets/2ed8e2f3-fb6e-4be7-8da6-87c6858e641a" /></p>

**Expaghetti** is a lightweight, pure-Lua regular expression engine offering advanced pattern matching capabilities.

Currently it's intended to run in <u>any</u> 5.x version of Lua without major differences.

## Regular Expressions
- [[Anchor]] <sub>^$</sub>
- [[Alternate]] <sub>|</sub>
- [[Character Class]] <sub>%x</sub>
- [[Group]] <sub>(abc)</sub>
- [[Magic Character]] <sub>^.+</sub>
- [[Quantifier]] <sub>x{1,2}</sub>
	- [Lazy](Quantifier#lazy) <sub>x+?</sub>
	- [Possessive](Quantifier#possessive) <sub>x++</sub>
- [[Set]] <sub>[abc]</sub>
	- [Range](Set#range) <sub>[a-c]</sub>
- [[Flag]] <sub>u, i, m, s, n</sub>

## Architecture & API
- [[API]]
	- [[compile]]
	- [[test]]
	- [[match]]
	- [[matchAll]]
	- [[gmatch]]
	- [[find]]
	- [[replace]]
	- [[gsub]]
	- [[split]]
	- [[custom]]
	- [[install]]
	- [[uninstall]]
- [[Parser]]
	- [Tree](Parser#tree)
- [[Matcher]]