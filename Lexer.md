## Token Reference
* AZ = upper case letters A to Z
* az = lower case letters a to z
* 09 = numbers 0 to 9
* _ = underscore
* symbol = !%^&|*/+-=<>?
* brace = ()[]{}
* dot = .
* whitespace = space, tab
* newline = cr, lf
* line end = ;
* unusable = \
* ?? = #$@

No C++ style template operators (i.e. <>).

## Tokens
* Starts with AZaz
  * any combination of AZaz09_
  * ends with whitespace, newline, line end, symbol, brace, dot
* Starts with 09
  * if 0
    * if 0x or 0X (hex)
      * any combination of 09afAF -- ```0xD3ADBEEF```
    * if 0o or 0O (octal)
      * any combination of 07 -- ```0o07724```
    * if 0q or 0Q (quad)
      * any combination of 03 -- ```0q03320```
    * if 0b or 0B (binary)
      * any combination of 01 -- ```0b11010010```
    * if 0f or 0F (fixed point)
      * any combination of 09. -- ```0f1024.5```
  * else
    * any combination of 09. -- ```3.145```
  * ends with AZaz (sometimes), whitespace, newline, line end, symbol, brace, dot (sometimes)