<p align="center"><img height="300" alt="image" src="https://github.com/user-attachments/assets/2ed8e2f3-fb6e-4be7-8da6-87c6858e641a" /></p>

**Expaghetti** is a regular expression & pattern - that explains the name - library written in pure Lua!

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
	- [String Library](API#string-library-extension)
	- [Config Table](API#config-table)
	- [Pattern Object](API#pattern-object)
- [[Parser]]
	- [Tree](Parser#tree)
- [[Matcher]]