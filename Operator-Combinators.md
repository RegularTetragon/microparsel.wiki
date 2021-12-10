Some combinators are built as methods or Lua operators. Said combinators are listed here:
# Chain
```lua
Parser:chain(f: any -> Parser)
```
This is the monadic bind (>>= from Haskell).  It first consumes the parser to the left, and passes the result to f. The resulting parser is then consumed as well, and the result of that parser is the overall result.
# Map
```lua
Parser:map(f: any -> any)
```
This takes the result of a parser, and transforms it according to f.
# Right
```lua
Parser:right(next: Parser)
p >> next
p / next
```
(All of the above are equivalent)

This parser consumes itself but throws away the results. Then it consumes whatever is next. The result is whatever is next's result.
# Left
```lua
Parser:left(next: Parser)
p << left
p * left
```
(All of the above are equivalent)
This parser consumes itself and provides the result, only if the next parser is also consumed (but is thrown out)

# Result
```lua
Parser:result(value: any)
```
Regardless of what the parser parses, upon success the value with be what is given to the param `value`, and self will be consumed.