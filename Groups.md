## Groups
Groups combine a sequence of expressions to be manipulated together.<br>
They also work like captures, which are returned as data extraction.

- **\(abc\)** → Normal group will agroup `a`, `b` and `c` and return it as a single value.
- **\(?:abc\)** → Non-capturing group will agroup `a`, `b` and `c` but won't return it.
- **\(\)** → Position capture group will return the position of the string where it matches.
- **%n** → Capture group by reference will match exactly what the Nth group has matched. <sub>0 <= n <= 9</sub>