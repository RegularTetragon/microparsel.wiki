This page assumes you import microparsel as so:
```lua
local P = require "microparsel"
```

There are 4 simple parsers built in:
## Empty
```lua
P.empty
```
This is the simplest parser. It consumes nothing and returns `nil`

## End of Stream
```lua
P.endOfStream
```

This parser consumes only the string "", and returns "".

## Any

```lua
P.any
```
This parser consumes any single character and returns it.

## Match
```lua
P.match(pattern: string)
```
This parser matches a lua string pattern (notably distinct from Perl/Js regex). It must match from the beginning onward.