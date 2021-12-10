Arguably the most important part of the library are parser combinators. Combinator means different things in different contexts, but we're using it's intuitive definition, a function which combines two or more things into one thing (in this case, a thing is a parser)!

# try
```lua
P.try(parser : Parser)
```
Some parsers, upon an erroneous state, will maintain the location of the failure in the stream being parsed. Try, upon failure, will provide you with the same error message but will backtrack to the initial value of input upon parsing.

# charPred
```lua
P.charPred(description: string, predicate: string -> bool)
```
This parser consumes a single character, and succeeds depending on whether or not the predicate returns something truthy. It does not backtrack on its own.

# choice
```lua
P.choice(...: [Parser])
a + b
```
This parser sequentially tries parsers it is provided, and returns the result of the first one which succeeds. If none of them succeed, error information provided contains all of the errors produced by each parser.

# many and many1
```lua
P.many(p: Parser)
```
This parser accepts a sequence of several `p`s, or nothing. Similar to * in regular expressions.

```lua
P.many1(p: Parser)
```
This parser is like many but it requires at least 1 match.

# sepBy and sepBy1
```lua
P.sepBy(separator: Parser, content: Parser)
```
This parses multiple `content`s into a list-like table, separated by the parser `separator`.
```lua
P.sebBy1(separator: Parser, content: Parser)
```
Like the previous example but at least one of `content` must be matched.

# optional
```lua
P.optional(parser: Parser, default: any)
```
This parser *may* parse according to its first argument. If that fails, then instead no input is consumed, and `default` is provided as its result.

# sequence
```lua
P.sequence(...: [Parser])
a .. b
```
This parser combinator acts in order of the parsers given. The result is given as a list of what each parser returns. Should any of the parsers in the sequence fail, so will the entire parser.